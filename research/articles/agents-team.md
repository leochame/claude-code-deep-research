# Claude Code 如何把多个 agent 组装成一套本地 team runtime

先说明证据边界。本文只依据当前 checkout 中可以直接确认的仓库实现写作，并与 `research/evidence/agents-team.md` 保持一致。当前能够直接确认的事实包括：`TeamCreateTool` 会同时写入 team config、初始化共享 task list，并在 leader 会话里建立 `AppState.teamContext`；`spawnTeammate()` 会先生成统一 teammate identity，再把成员落到不同 backend；共享 task list 与 mailbox 都是带锁的本地文件协议；process teammate 会依赖 CLI 注入的动态身份恢复 `teamContext`，in-process teammate 则依赖 `AsyncLocalStorage` 隔离自己的运行态。本文会把这些直接证据写成主线；凡是源码没有直接写出设计理由、只能从结构与边界提炼出来的部分，都会控制表述强度。另一个必须单独说明的边界是：当前 checkout 能直接证明 in-process teammate 存在 idle 循环、会处理 mailbox 并自主 claim 任务，但不能把这套循环细节逐项外推到所有 pane backend。

本文只回答一个问题：Claude Code 里的 `agent team`，究竟是不是 leader 临时维护的一层协作抽象。就当前仓库的实现看，更准确的答案是，它是一套以本地磁盘状态、会话内 `AppState` 与 mailbox 消息流共同成立的 team runtime。team 并不是“多开几个 agent”这么简单；它需要先有 team roster，随后让每个成员拿到统一身份，再让这些成员通过共享 task list 和结构化 mailbox 协作，最后由各自会话中的 `teamContext` 把本地状态装配成当前运行态。只有这几层同时存在，Claude Code 才把这些执行体视为一个 team。

## 1. TeamCreate 做的不是命名，而是初始化整个 team runtime

`src/tools/TeamCreateTool/TeamCreateTool.ts` 的关键动作不是“生成一个 team_name”，而是一次性建立后续协作依赖的公共基础设施。

第一层基础设施是 team config。创建时，`TeamCreateTool` 会先生成确定性的 `leadAgentId`，再把 `team_name`、`leadSessionId` 和 leader 自身的成员记录写入 `getTeamFilePath(finalTeamName)` 指向的 team file。`src/utils/swarm/teamHelpers.ts` 进一步说明，这不是一份静态配置，而是 team 的本地运行时注册表。`TeamFile` 里不仅有成员名单，还有 `hiddenPaneIds`、`teamAllowedPaths`、成员的 `backendType`、`isActive`、`mode`、`worktreePath` 等运行时元数据；`setMemberActive`、`setMemberMode`、`removeTeammateFromTeamFile`、`cleanupSessionTeams`、`cleanupTeamDirectories` 这些操作则表明，team 在实现上有明确的生命周期管理，而不是 UI 上顺手挂出的临时分组。

第二层基础设施是共享 task list。创建 team 时，系统会先 `resetTaskList(sanitizeName(finalTeamName))`，随后调用 `setLeaderTeamName(...)`。这一步的意义来自 `src/utils/tasks.ts` 中的 `getTaskListId()`。它把任务目录的解析优先级明确写成一条统一链路：显式 task list id 优先，其次是 in-process teammate 的 team name，再其次是 process teammate 的 team name，再之后才是 leader 在 TeamCreate 时登记的 `leaderTeamName`，最后才回退到 session id。这个优先级非常关键，因为它说明 TeamCreate 并不是给 leader 单独开了一个待办目录，而是从一开始就把 leader、in-process teammate 和 pane teammate 绑定到同一个 team 级任务池。

第三层基础设施是 leader 会话内的控制面。TeamCreate 完成后会立即把 `teamContext` 写入 `AppState`，其中至少包含 `teamName`、`teamFilePath`、`leadAgentId` 以及 leader 自己在 `teammates` map 里的条目。源码里还特意说明，不能把 leader 伪装成普通 teammate，否则会破坏 inbox polling 等行为。这个细节说明 leader 虽然属于 team runtime，但职责并不等同于普通成员。它更像 team 的控制面入口，要负责把本地 team 状态投影到当前会话，并为之后的 spawn、轮询和清理建立锚点。

所以，TeamCreate 的结果不是“从现在开始可以多 agent 协作”，而是把一个 team 所需的公共地基一次性落好。没有这一步，后续的 teammate 发现、共享任务、mailbox 路由、权限往返和恢复链路都没有共同依附的对象。

## 2. 不同 backend 的 teammate 先被统一成同一种身份，再被放进不同执行载体

`src/tools/shared/spawnMultiAgent.ts` 说明，Claude Code 对 teammate 的抽象不是“再起一个 Claude 进程”，而是“先生成 team 成员身份，再决定这个身份由哪个 backend 承载”。

`spawnTeammate()` 先固定一组团队级身份字段，例如 `agentId`、`agentName`、`teamName`、颜色、model、`planModeRequired` 和 `parentSessionId`。这一步发生在 backend 分流之前，因为 team runtime 的其余部件都依赖同一组身份字段。team file 需要这些字段来登记 roster；leader 的 `AppState.teamContext.teammates` 需要这些字段来维护当前可见成员；mailbox 需要用 agent name 路由消息；恢复逻辑也必须依赖 `agentId/agentName/teamName` 把新会话接回原来的 team。

身份固定后，系统才进入 backend 选择。`src/utils/swarm/backends/registry.ts` 显示，这里有一套固定优先级和回退策略：在 tmux 内优先 tmux，满足 iTerm2 条件时走 iTerm2，无法使用 pane backend 时回退到 in-process。这个分流体现的重点不在于“支持多少种启动方式”，而在于这些方式都被约束在同一 teammate 模型之下。对于 pane backend，`spawnMultiAgent.ts` 会把 `--agent-id`、`--agent-name`、`--team-name`、`--agent-color`、`--parent-session-id` 等身份参数显式拼进 CLI；对于 in-process backend，则通过 `spawnInProcessTeammate()` 和 `startInProcessTeammate()` 在同一进程里启动隔离 runner。两条路径的执行载体不同，但成员身份模型保持一致。

`src/utils/teammate.ts` 和 `src/utils/teammateContext.ts` 进一步把这种统一落成了 API 级约束。对 in-process teammate，身份来自 `AsyncLocalStorage` 中的 `TeammateContext`；对 process teammate，身份来自 CLI 注入后保存的 `dynamicTeamContext`。`getAgentId()`、`getAgentName()`、`getTeamName()`、`getParentSessionId()` 都明确按“in-process 上下文优先，动态身份次之”的顺序解析。这意味着 backend 的差异被压缩在身份装配之前，而不是渗透到上层协议里。对 task list、mailbox、teamContext 来说，成员首先是一个具有稳定 `agentId/agentName/teamName` 的 teammate，然后才是“它跑在 tmux、iTerm2 还是同进程”。

两条 spawn 路径在首条 prompt 投递方式上确实不同。pane teammate 在启动后通过 mailbox 收到第一条 prompt；in-process teammate 则直接进入 runner，不依赖首次 mailbox 投递。这种差异恰好说明，决定一个执行体是否属于 team 的，并不是首条任务经由哪条通道抵达，而是它是否已经被登记进 team file、接入统一 identity，并开始共享同一套 task list 与 mailbox 协议。

## 3. Team 协作不是 leader 的内存调度，而是 task list 加 mailbox 两条本地协议

如果只看表面，很容易把 team 理解成 leader 起多个 worker 然后串行派工。但当前实现的关键事实是：协作中心并不在 leader 进程的内存调度器里，而是放在两条可跨进程共享的本地协议上。

第一条协议是共享 task list。`src/utils/tasks.ts` 把任务池实现成 `~/.claude/tasks/{taskListId}/` 下的一组 JSON 文件，每个任务独立存储；`createTask`、`claimTask`、`updateTask`、`resetTaskList` 都通过文件锁串行化。这样的实现意味着 task list 从一开始就是面向并发访问的团队级资源，而不是单会话内存数组。只要多个执行体解析到同一个 `taskListId`，它们看到的就是同一份工作池。

这条协议对 in-process teammate 的运行时行为还有直接证据。`src/utils/swarm/inProcessRunner.ts` 里，teammate 完成一轮任务后不会自动退出，而是进入持续循环：优先检查 `shutdown_request`，然后处理 leader 消息，再处理 peer 消息，最后尝试从 task list 中 claim 新任务。至少在这条路径上，可以直接确认两件事。第一，成员在 idle 后仍然是 team 的持续组成部分，不是“一次 prompt 跑完就销毁”的子调用。第二，成员可以在空闲时主动扫描共享任务池并领取工作，而不是只能等待 leader 再次显式发令。

第二条协议是结构化 mailbox。`src/utils/teammateMailbox.ts` 把 inbox 放在 `~/.claude/teams/{team}/inboxes/{agent}.json`，写入和已读标记都带锁。更重要的是，mailbox 中定义的是结构化协议消息，而不是普通聊天文本。当前可以直接确认的消息类型包括 `idle_notification`、`permission_request/response`、`sandbox_permission_request/response`、`shutdown_request/shutdown_approved/shutdown_rejected`、`mode_set_request`、`plan_approval_request/response`。`isStructuredProtocolMessage()` 进一步说明，这些消息会被当成协议处理，而不是简单塞回对话上下文。

leader 侧的 `src/hooks/useInboxPoller.ts` 则说明 mailbox 不是附属通信工具，而是控制面的主要流转通道。leader 会从 inbox 中解析权限请求、sandbox 权限请求、shutdown 响应和 plan approval 响应，再据此更新 team file、任务状态和 `AppState`。与此同时，`src/utils/swarm/teammateInit.ts` 给 process teammate 注册了 Stop hook：会话结束时，它会先把自己在 team config 中标记为 idle，再给 leader 发一条 `idle_notification`。这说明协作的很多关键动作并不是通过共享内存直连完成的，而是必须通过 mailbox 这种可跨会话消费的本地消息协议收束。

需要保持克制的地方也在这里。当前 checkout 能直接证明 in-process teammate 会在 idle 循环中自主 claim task，并逐步消费 mailbox；对 process teammate，则能直接证明它共享同一 task list、同一 mailbox、同一 idle 通知与控制消息机制，但不足以据此断言所有 pane backend 都逐项实现了与 in-process runner 完全相同的轮询顺序。因此更稳妥的结论是：team 协作的协议层是共享 task list 与 mailbox；其中“空闲成员主动 claim 任务”的直接运行时证据目前主要落在 in-process teammate。

## 4. 这套 runtime 之所以能跨 session 成立，是因为状态被故意拆成三层

Claude Code 里的 team runtime 不是一个集中式大对象，而是被拆到三种不同状态载体里，每一层都只解决自己负责的问题。

第一层是磁盘上的稳定事实，也就是 team file、task list 和 inbox 文件。team file 保存成员 roster 与团队生命周期事实；task list 保存团队共享工作池；inbox 保存尚未消费的协议消息。因为这些状态落在 `~/.claude` 下的本地目录，多个独立 session 才能共享同一个 team，而不会被 leader 进程的生命周期截断。

第二层是当前会话里的 `AppState.teamContext`。它不是 team file 的简单镜像，而是会话级控制面。leader 依赖它知道自己当前是否正在带队、该轮询哪个 inbox、UI 里应显示哪些 teammates；teammate 则依赖它知道自己属于哪个 team、自己的 `selfAgentId/selfAgentName` 是什么、leader 是谁。`src/utils/swarm/reconnection.ts` 很直接地证明了这一点：`computeInitialTeamContext()` 会在会话启动时读取 `dynamicTeamContext` 和 team file，同步计算出本 session 的 `teamContext`；`initializeTeammateContextFromSession()` 则在恢复场景里根据 transcript 中保留的 `teamName/agentName` 重建同样的会话状态。也就是说，team 并不是通过 leader 进程把某个内存对象“传给”其他成员，而是每个成员都用自己的本地身份和共享文件重新装配出当前运行态。

第三层是 mailbox 驱动的时序化控制流。虽然 mailbox 物理上也是磁盘文件，但它与 team file、task list 的职责明显不同。permission、sandbox permission、plan approval、shutdown、mode set 这些动作都有明确的请求方、响应方和消费顺序；它们不适合写成 team file 里的静态字段，也不适合直接附着在 task 上。Claude Code 把这类信息拆成独立 inbox 协议，说明实现上有一个清晰分工：team file 负责稳定成员事实，task list 负责可共享工作池，mailbox 负责时序化协作控制。

把这三层合起来看，team runtime 的真正特征就很明确了。它不是由 leader 进程独占的一块内存，而是“磁盘事实 + 会话内控制面 + 文件消息流”的组合。成员可能跑在同一 Node 进程，也可能跑在 tmux 或 iTerm2 的独立 pane 中，但它们仍然能构成同一个 team，因为三层状态载体把跨进程协作所需的信息分开放置并保持一致。

## 5. `team != subagent` 的根本差异，在于运行时组织方式而不是名字

`src/tools/AgentTool/AgentTool.tsx` 把这条边界写得很硬。带 `team_name` 且带 `name` 的调用会进入 `spawnTeammate()`；否则才进入普通 agent/subagent 路径。源码还额外限制 teammate 不能继续 spawn teammate，并限制 in-process teammate 不得再启动 background subagent。这表明 team 和 subagent 在实现里不是同一种东西的不同参数组合，而是两条不同的运行时路径。

subagent 的基本单位更接近一次受控委派。调用者把 prompt 交给一个隔离执行体，等待它处理并返回结果。它当然也可能拥有独立 transcript、独立工具执行、甚至独立 worktree，但它默认仍然处在 caller/worker 关系里，运行的中心是单次任务委派。

teammate 的单位则是 team 成员。一旦走进 `spawnTeammate()` 这条路径，它就必须被登记进 team roster，获得统一 identity，加入同一个 task list，并开始参与 direct message、idle 通知、shutdown 协商、permission 往返和 plan approval 这类 mailbox 协议。这里的核心不再是“调用者把一个 prompt 交给它”，而是“它进入了一个共享状态和持续协作都已存在的 team runtime”。

因此，`team != subagent` 在当前仓库里不是产品层面的措辞选择，而是实现结构差异。team 依赖 team file、共享 task list、mailbox 和 `teamContext` 共同成立；subagent 默认不接入这套长期协作基础设施。两者都叫 agent，但运行时地位完全不同。

## 结论

Claude Code 当前仓库里的 `agent team`，本质上不是 leader 临时维护的一组并行 worker，而是一套本地 team runtime。`TeamCreateTool` 负责把 team config、共享 task list 和 leader 控制面一次性 bootstrap 出来；`spawnTeammate()` 负责把不同 backend 的执行体接入同一套 identity；共享 task list 和结构化 mailbox 负责真正的协作协议；每个会话里的 `AppState.teamContext` 再把这些落盘事实装配成当前运行态。

这套实现最关键的地方，不是“可以同时开几个 agent”，而是 Claude Code 把多成员协作拆成了一套可恢复、可跨会话访问、可由不同 backend 共享的本地协议系统。就当前 checkout 能直接确认的证据看，in-process teammate 已经证明了 team 成员可以在 idle 后继续存活并主动消费团队协议；process teammate 则已明确共享同一份 team roster、task list 和 mailbox，并通过动态身份与 team file 在新会话中恢复 `teamContext`。超出这个证据边界的设计动机仍然不宜写死，但就实现结构本身而言，`agent team` 已经明显不是 subagent 的别名。
