# Claude Code 如何把多个 agent 组装成一套本地 team runtime

先说明证据边界。本文只依据当前 checkout 中可以直接确认的仓库实现写作，并与 `research/evidence/agents-team.md` 保持一致。当前可以直接确认的事实是：`TeamCreateTool` 会同时写 team config、初始化共享 task list，并在 leader 会话里建立 `AppState.teamContext`；`spawnTeammate()` 会先生成统一 teammate identity，再把成员放进不同 backend；共享 task list 与 mailbox 都是带锁的本地文件协议；process teammate 会依赖 CLI 注入的动态身份恢复 `teamContext`，in-process teammate 则依赖 `AsyncLocalStorage` 保存自己的运行态。源码没有直接写出设计动机的地方，本文只做受控提炼。另一个必须单独说明的边界是：当前 checkout 能直接证明 in-process teammate 存在 idle 循环、会处理 mailbox 并自主 claim 任务，但不能把这套轮询细节逐项外推到所有 pane backend。

本文只回答一个问题：Claude Code 里的 `agent team`，到底是不是 leader 临时维护的一层协作抽象。就当前实现看，更准确的答案是，它是一套本地 team runtime。这个 runtime 不是靠 leader 在内存里“记住谁是谁”就能成立，而是依赖四类部件一起工作：team config 负责成员注册与生命周期事实，共享 task list 负责团队工作池，mailbox 负责结构化协作消息，每个会话里的 `AppState.teamContext` 负责把这些共享事实装配成本会话当前可运行的状态。team 之所以不是 subagent 的别名，也正是因为它多了这套本地协议层。

## 1. TeamCreate 做的不是命名，而是把 team runtime bootstrap 出来

`src/tools/TeamCreateTool/TeamCreateTool.ts` 里的 `TeamCreateTool` 并不是先起个 team 名字、再让后续逻辑自己想办法协作。它在一次 tool call 里同时建立了 team runtime 需要的三个基础锚点。

第一个锚点是 team config。创建过程中，系统会生成确定性的 `leadAgentId`，然后把 `teamName`、`leadSessionId`、leader 成员记录和 team 级元数据写入 `getTeamFilePath(finalTeamName)` 对应的配置文件。`src/utils/swarm/teamHelpers.ts` 表明这份文件不是静态配置，而是团队运行时注册表。`TeamFile` 里直接保存 `leadSessionId`、`hiddenPaneIds`、`teamAllowedPaths`，以及每个成员的 `backendType`、`isActive`、`mode`、`worktreePath` 等信息；`setMemberActive`、`setMemberMode`、`cleanupSessionTeams`、`cleanupTeamDirectories` 进一步说明 team 有明确的生命周期与清理路径。

第二个锚点是共享 task list。创建 team 时，`TeamCreateTool` 会先 `resetTaskList(sanitizeName(finalTeamName))`，再调用 `setLeaderTeamName(...)`。这一步要和 `src/utils/tasks.ts` 里的 `getTaskListId()` 一起看。任务目录解析优先级不是简单按 session id 走，而是优先把 in-process teammate、process teammate 和 leader 都收敛到同一个 team 级 task list。换句话说，TeamCreate 在 runtime 出生时就把团队工作池建好了，而不是等 leader 之后临时给不同成员分配各自任务区。

第三个锚点是 leader 会话内的控制面。创建完成后，leader 的 `AppState` 会立即写入 `teamContext`，其中至少包含 `teamName`、`teamFilePath`、`leadAgentId` 和 leader 自己在 `teammates` map 里的身份记录。源码里还专门区分了 leader 与普通 teammate，避免把 leader 当成普通成员处理而破坏 inbox polling 等行为。这说明 leader 在 runtime 里的角色不是“第一个 worker”，而是 team 控制面的入口。

因此，TeamCreate 的结果不是“从现在起可以多人协作”这种语义开关，而是直接把 team roster、共享任务池和 leader 控制面一起落地。没有这一步，后续的 teammate 发现、共享任务、mailbox 路由、权限往返和恢复链路都没有共同依附的运行时基础。

## 2. Claude Code 先统一 teammate 身份，再把成员分发到不同 backend

`src/tools/shared/spawnMultiAgent.ts` 暴露出 team runtime 的第二个关键事实：Claude Code 对 teammate 的抽象，先是“团队成员身份”，然后才是“这个成员跑在哪个执行载体上”。

`spawnTeammate()` 在 backend 分流之前，先固定一组团队级身份字段，例如 `agentId`、`agentName`、`teamName`、颜色、model、`planModeRequired` 和 `parentSessionId`。这组字段不是附属元数据，而是 team runtime 的统一身份层。team file 需要它们维护 roster；leader 的 `AppState.teamContext.teammates` 需要它们维护当前成员视图；mailbox 需要它们确定收件人与发件人；恢复逻辑也要靠这些字段把新会话重新接回原来的 team。

身份固定后，系统才按 backend 能力分流。`src/utils/swarm/backends/registry.ts` 说明这里有一套固定优先级：tmux 环境优先 tmux，满足 iTerm2 条件时走 iTerm2，无法使用 pane backend 时回退到 in-process。这里真正重要的不是“支持多少种启动方式”，而是这些方式都被压进同一个身份模型里。对 pane backend，`spawnMultiAgent.ts` 会把 `--agent-id`、`--agent-name`、`--team-name`、`--agent-color`、`--parent-session-id` 等身份参数显式拼进 CLI；对 in-process backend，则通过 `spawnInProcessTeammate()` / `startInProcessTeammate()` 在同进程里启动隔离 runner。

`src/utils/teammate.ts` 与 `src/utils/teammateContext.ts` 把这种统一继续落成 API 约束。in-process teammate 从 `AsyncLocalStorage` 里的 `TeammateContext` 读取身份，process teammate 从 CLI 注入的 `dynamicTeamContext` 读取身份；`getAgentId()`、`getAgentName()`、`getTeamName()` 明确把两种来源收敛到同一套 teammate identity API。也就是说，backend 差异被限制在“身份如何注入”这一层，而 task list、mailbox、teamContext 这些上层协议面对的是同一种成员对象。

这里有一个重要但需要收住强度的观察。pane teammate 的首条 prompt 通过 mailbox 投递，in-process teammate 的首轮工作则由 runner 直接启动；两者起步方式不同，但这并不改变它们都先被登记进 team file、拥有同一组 team 身份、共享同一套 task list 与 mailbox 协议。就实现结构看，决定一个执行体是否属于 team 的，不是它第一条 prompt 从哪里来，而是它是否已经进入这套 team runtime。

## 3. Team 协作的中心不是 leader 内存调度，而是 task list 与 mailbox 两条本地协议

这篇 topic 最核心的实现事实，是 Claude Code 没有把 team 协作做成 leader 进程内的一套临时派工逻辑，而是拆成两条跨会话共享的本地协议。

第一条协议是共享 task list。`src/utils/tasks.ts` 把任务池落在 `~/.claude/tasks/{taskListId}/` 下，每个任务都是独立 JSON 文件；`createTask`、`claimTask`、`updateTask`、`resetTaskList` 都通过文件锁串行化。这个实现直接说明 task list 从一开始就面向跨进程并发访问，而不是单进程内存数组。只要多个执行体解析到同一个 `taskListId`，它们看到的就是同一份团队工作池。

这条协议在 in-process teammate 路径上还有直接运行时证据。`src/utils/swarm/inProcessRunner.ts` 里，teammate 完成一轮工作后不会退出，而是进入持续轮询：先检查 `shutdown_request`，再优先处理 leader 消息，再处理 peer 消息，最后尝试从 task list 里 claim 未领取任务。至少对这条路径，可以直接确认两点。第一，teammate 在 idle 后仍然保留为持续存在的团队成员，而不是“一次 prompt 跑完即销毁”的调用结果。第二，空闲成员可以自主从共享任务池取活，而不是只能等待 leader 下一次显式派发。

第二条协议是结构化 mailbox。`src/utils/teammateMailbox.ts` 把 inbox 放在 `~/.claude/teams/{team}/inboxes/{agent}.json`，写入和标记已读同样带锁。更关键的是，mailbox 里放的不是普通聊天文本，而是一组显式协议消息。当前能直接确认的类型包括 `idle_notification`、`permission_request/response`、`sandbox_permission_request/response`、`shutdown_request/shutdown_approved/shutdown_rejected`、`mode_set_request`、`plan_approval_request/response`；`isStructuredProtocolMessage()` 进一步把它们定义成“协议消息”，而不是普通对话内容。

leader 侧的 `src/hooks/useInboxPoller.ts` 则证明 mailbox 不是附属信道，而是控制面主通道。leader 会从 inbox 中消费 shutdown 响应、plan approval 响应、permission 响应等消息，并据此更新 team file、task 状态和 `AppState`。`src/utils/swarm/teammateInit.ts` 还表明 process teammate 停止时会通过 Stop hook 给 leader 发 `idle_notification`，并把自己在 team file 中标记为 idle。换句话说，很多关键控制动作并不是通过共享内存直连完成的，而是靠 mailbox 这种本地消息协议完成收束。

所以，team 协作的中心事实不是“leader 会不会聪明地调度 worker”，而是 Claude Code 先把共享工作池和结构化消息流做成了本地协议。leader 很重要，但它不是唯一调度者；成员可以自己 claim 任务、直接互发消息、响应 shutdown、参与 permission 与 plan approval 往返。这也是 team runtime 带有明显去中心化特征的原因。

需要明确边界的地方也在这里。当前 checkout 可以直接证明 in-process teammate 会在 idle 循环中自主 claim task，并逐步消费 mailbox；对 pane backend，只能直接确认它们共享同一 task list、同一 mailbox、同一身份模型与相同的控制消息类型，不能据此写成“所有 backend 都逐项复现了 in-process 的轮询顺序”。

## 4. Team 之所以能跨 session 成立，是因为状态被拆成三层载体

如果把 team runtime 只理解成一个 `teamContext` 对象，就会误判它是 leader 会话里的单进程抽象。当前实现更接近“三层状态拼装”。

第一层是磁盘上的稳定事实。team file 保存 roster、leader 身份和成员运行元数据；task list 保存团队工作池；inbox 文件保存尚未消费的协议消息。因为这三类状态都落在 `~/.claude` 下的本地目录，team 才能跨 session 存活，而不会被某个进程的内存边界截断。

第二层是每个会话自己的 `AppState.teamContext`。它不是 team file 的被动镜像，而是本会话真正用来运行 team 功能的控制面。leader 依赖它知道自己当前带的 team、需要轮询哪个 inbox、应该展示哪些 teammates；teammate 依赖它知道自己属于哪个 team、自己的 `selfAgentId/selfAgentName` 是什么、leader 是谁。`src/utils/swarm/reconnection.ts` 直接证明了这种会话级重建过程：`computeInitialTeamContext()` 会在会话启动时读取动态身份和 team file，生成新的 `teamContext`；恢复路径里的 `initializeTeammateContextFromSession()` 也会根据 transcript 中留下的 `teamName/agentName` 重新建立这层状态。

第三层是 mailbox 驱动的时序控制流。虽然 mailbox 物理上也落盘，但它与 team file、task list 的职责不同。permission、sandbox permission、shutdown、mode set、plan approval 这些动作都有明显的请求方、响应方与消费顺序，不适合退化成 team file 的静态字段，也不适合直接附着在 task 本身上。Claude Code 把这类控制流拆进独立 inbox 协议，说明这套 runtime 从一开始就区分了“稳定团队事实”“共享工作池”和“时序化协作消息”。

把三层合起来看，team runtime 才真正成立。每个成员可能跑在同一进程，也可能跑在 tmux、iTerm2 或其他 pane backend 里，但它们仍然能构成一个 team，因为共享事实在磁盘上，会话控制面在 `AppState` 里，时序化协作通过 mailbox 续接。这也解释了为什么 team 不是 leader 单独持有的一块内存对象。

## 5. `team != subagent` 的根本差异，是运行时组织方式不同

`src/tools/AgentTool/AgentTool.tsx` 把这条边界实现得很直接。带 `team_name` 且带 `name` 的调用会进入 `spawnTeammate()`；否则才走普通 agent/subagent 路径。源码还额外限制 teammate 不能继续 spawn teammate，并限制 in-process teammate 不得再启动 background subagent。这说明 team 和 subagent 在实现里不是同一个机制开不同开关，而是两条不同运行时路径。

subagent 更接近一次受控委派。调用者把 prompt 交给一个隔离执行体，等待它处理并把结果回给 caller。它当然也可能有独立 transcript、独立工具执行和独立 worktree，但默认结构仍然是 caller/worker。

teammate 的单位则是“协作成员”。一旦进入 `spawnTeammate()`，它就必须被登记进 team roster，获得稳定身份，加入共享 task list，接入 direct message、idle 通知、shutdown 协商、permission 往返和 plan approval 这类 mailbox 协议。对这类成员来说，单次 prompt 不是唯一存在理由；它属于一个持续存在的 team runtime。

因此，`team != subagent` 在当前仓库里不是文案层面的区分，而是结构层面的边界。team 依赖 team config、共享 task list、mailbox 与 `teamContext` 共同成立；subagent 默认不进入这套长期协作基础设施。两者都叫 agent，但一个是团队协作成员，一个是一次任务委派出来的 worker。

## 结论

Claude Code 当前仓库里的 `agent team`，本质上不是 leader 临时维护的一组并行 worker，而是一套本地 team runtime。`TeamCreateTool` 先把 team config、共享 task list 和 leader 控制面 bootstrap 出来；`spawnTeammate()` 再把不同 backend 的执行体接入统一身份模型；共享 task list 与结构化 mailbox 共同承担团队协议；每个会话里的 `AppState.teamContext` 则把这些共享事实装配成当前运行态。

这套实现真正关键的地方，不是“可以同时开几个 agent”，而是 Claude Code 把多成员协作做成了一套可恢复、可跨 session、可跨 backend 共享的本地协议系统。就当前 checkout 的证据边界而言，in-process teammate 已经直接证明 team 成员可以在 idle 后继续存活并主动消费团队协议；process teammate 则已明确共享同一份 team roster、task list 和 mailbox，并通过动态身份与 team file 在新会话中恢复 `teamContext`。超出这个边界的产品设计动机不宜写死，但仅就实现结构而言，`agent team` 已经明显不是 subagent 的变体。
