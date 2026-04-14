# Claude Code 的 Agent Team，如何被实现成一套本地 team runtime

先说明证据边界。本文以当前 checkout 中可直接确认的仓库证据为主，并与 [research/evidence/agents-team.md](/Users/leocham/Documents/code/claude-code/research/evidence/agents-team.md) 保持一致。源码侧可以直接确认 team config、shared task list、mailbox、teammate backend 和 `AppState.teamContext` 这些部件如何落地；“文档侧”这里不引用仓库外站，而只引用当前仓库随功能分发的用户提示文案，例如 `TeamCreateTool`、`SendMessageTool` 和 bundled skill 的说明文字。它们不足以证明完整产品语义，但足以证明当前仓库自己怎样定义 `team`、`teammate` 和 `subagent` 的边界。凡是只靠结构提炼出的设计理由，下文都只按高可信推断来写。

本文只回答一个问题：Claude Code 里的 `agent team`，到底是不是“leader 多开几个 subagent”的调度技巧，还是一套把多个独立执行体持续组织起来的本地协作 runtime。当前仓库给出的答案明显偏向后者。可见文案把 teammate 定义成带直接通信、共享任务池和并行协作能力的成员；源码则把这条边界落实成 team config、共享 task list、mailbox、teammate 启动链和每个会话自己的 `teamContext`。因此，`team != subagent` 不是措辞差异，而是由运行时结构决定的实现事实。

## 1. 文案侧和源码侧都在把 team 从 subagent 里拆出来

当前 checkout 里最直接的文案证据，来自面向模型的内置使用说明。`src/tools/TeamCreateTool/prompt.ts` 把 team workflow 讲得很具体：创建 team 时同时创建 team file 和 task list；之后通过 `Agent` 工具带 `team_name` 与 `name` 去 spawn teammate；成员完成一轮后会进入 idle 并自动通知；团队关闭要通过 `shutdown_request` 协议消息完成。这套定义的核心不是“再叫出几个 worker”，而是“让多个成员围绕共享 task list 与自动消息投递长期协作”。同一个 prompt 还直接写出“Team = TaskList”，并要求 teammate 周期性查看共享任务池、认领任务、更新状态。

`src/tools/SendMessageTool/prompt.ts` 又把通信边界钉得更死。它明确说明普通文本输出不会被其他 agent 看见；要与 teammate 通信，必须显式调用消息工具；消息会在接收方下一轮自动投递。这里的重点不是某个具体 API 名，而是系统把“成员间通信”做成了一条专门协议路径，而不是默认依附在 caller 和 worker 之间的结果回传上。

仓库里的 bundled guidance 也在重复这条边界。`src/skills/bundled/skillify.ts` 把 `Teammate` 描述成“true parallelism and inter-agent communication”，而把 `Task agent` 单列为 straightforward subagents。它不是正式产品文档，但它确实表明当前仓库自己向模型暴露的能力分类里，teammate 与 subagent 已经不是同一种东西的不同包装。

源码侧的入口分流和这些文案完全对得上。`src/tools/AgentTool/AgentTool.tsx` 在调用入口就把两条路径分开：带 `team_name` 且带 `name` 的请求会进入 `spawnTeammate()`；否则才继续走普通 subagent path。并且 teammate 不能继续无限套娃式地 spawn teammate，in-process teammate 也被限制不能再起 background subagent。这里的实现后果很明确：team 不是 subagent path 上附带的一个选项，而是从入口开始就独立装配的一套运行时。

因此，就当前仓库可见证据而言，“team != subagent” 是双侧一致的。文案侧强调的是独立成员、共享任务池、直接通信和自动 idle/shutdown 协议；源码侧落实的是专门的 spawn 分流、team roster、mailbox 和 task list。两边证据形式不同，但划出的边界是一条线。

## 2. Team 创建不是命名动作，而是把 runtime 的共享地基一次性落地

`src/tools/TeamCreateTool/TeamCreateTool.ts` 做的不是“给当前会话起一个 team 名”，而是把后续协作要依赖的几类共享载体一起建出来。

第一块是 team config，也就是团队成员注册表。创建时系统会生成 `leadAgentId`，把 team 名、lead session、lead agent 和初始成员写入 `~/.claude/teams/{team}/config.json` 这一类 team file。`src/utils/swarm/teamHelpers.ts` 进一步表明，这份文件不是静态配置，而是持续维护的 roster：成员使用什么 backend、是否活跃、处于什么权限模式、工作目录在哪、绑定哪个 session，都会在这里更新。与之配套的活跃状态切换、模式更新、成员移除和 team 目录清理逻辑，也说明 team 不是 UI 上的临时标签，而是带生命周期的本地状态系统。

第二块是共享任务池。创建 team 时，`TeamCreateTool` 会重置团队级 task list，并通过 `setLeaderTeamName(...)` 让 leader 后续把任务解析到 team 级目录，而不是自己的 session 目录。`src/utils/tasks.ts` 里的 `getTaskListId()` 也支持这条约束：leader、in-process teammate 和 process teammate 最终都能收敛到同一个 team 级 task list。它的意义不是“顺便建一个待办列表”，而是从 team 出生那一刻起就固定了“成员看到的是同一个共享工作池”。

第三块是 leader 当前会话里的本地控制面，也就是 `AppState.teamContext`。创建 team 后，leader 会立即得到一份本地 team 视图，用来表明自己当前属于哪个 team、谁是 lead、有哪些 teammate 已纳入当前控制面。源码还专门避免把 leader 伪装成普通 teammate，因为这样会破坏 inbox polling 等行为。这说明 leader 的确属于 team runtime，但它承担的是控制面角色，而不是与其他成员完全对称的执行角色。

所以，team 创建完成后，系统拿到的不是一个名字，而是一套已经具备成员注册表、共享工作池和 leader 本地控制面的运行时地基。后面的 spawn、direct message、idle、shutdown、权限往返和恢复，都是在这组共享地基上继续展开。

## 3. Teammate 的加入，不是“再起一个 agent”，而是接入统一身份和统一协议

`src/tools/shared/spawnMultiAgent.ts` 里的 `spawnTeammate()`，更准确地说是在“把一个执行载体接到 team runtime 上”。

第一步先固定统一身份。无论最终 backend 是 in-process、tmux、split-pane 还是 iTerm2，系统都会先确定一组稳定成员身份：这个成员在 team 里叫什么、属于哪个 team、使用什么模型、需要什么权限模式、挂在哪个父 session 下。字段名本身并不是重点，重点是 backend 差异被放在身份模型之后处理。执行体跑在哪里可以变，但它接入 team runtime 时怎样被识别，必须先统一。

第二步把成员登记进 team config，并同步到 leader 当前会话的本地 team 视图。这个动作不只是为了让 UI 里先多一个名字，而是为了让共享任务池、mailbox、模式切换和清理流程都能认出这个成员。team config 解决的是跨 session 可共享的成员事实，leader 本地 `teamContext` 解决的是“当前这个会话现在如何消费这些事实”。

第三步才是启动执行载体。pane backend 会把 agent 身份压进 CLI 参数，拉起独立 Claude Code session；in-process backend 则在同一进程内建立隔离的 teammate runtime。`src/utils/swarm/backends/registry.ts` 里固定的 backend 选择与回退顺序说明，backend 是可替换承载层，不是 team 机制本体。

第四步才算真正接入长期协作协议。process teammate 的首条 prompt 不直接硬塞进启动命令，而是在 session 启动后通过 mailbox 投递；in-process teammate 则直接进入 runner。两条路径的启动方式不同，但“真正加入 team”发生在它能按统一身份读 team config、共享同一 task list、参与同一套 mailbox 协议之后。

这也是 team 与“多开几个 agent”最容易混淆的地方。Claude Code 并不是先有一批 worker，再给它们套上同一个 team 名；更准确的说法是，它把不同 backend 上的独立执行体接入了一套共享身份、共享状态和共享协议。

## 4. Team 协作靠的是 task list 和 mailbox 两套协议，但“自主 claim”目前只能直接确认 in-process 路径

如果只把 team 理解成“几个 agent 同时跑”，还没有触到当前实现的核心。真正构成协作闭环的是两套并行协议：共享任务池协议和 mailbox 协议。

共享任务池协议解决“工作如何公开、如何被认领”。`src/utils/tasks.ts` 把 task list 做成 `~/.claude/tasks/{taskListId}/` 下的一组独立 JSON 文件，`createTask`、`claimTask`、`updateTask`、`resetTaskList` 都通过文件锁保护并发访问。这直接说明 task list 一开始就是按跨进程共享工作池设计的，而不是 leader 进程内的一份数组。

但这里必须正面回应证据边界。当前能直接看到“成员空闲后主动扫描任务池并认领未领取任务”的显式逻辑，核心证据来自 `src/utils/swarm/inProcessRunner.ts`。在这条路径里，in-process teammate 完成一轮后会进入 idle 循环，优先处理 shutdown 和其他 mailbox 消息，然后再 `listTasks(...)`，挑选可认领任务并执行 `claimTask(...)`。因此，当前最稳妥的直接结论是：在已确认的 in-process teammate backend 中，调度不是 leader 串行派工，而是允许成员在共享任务池中自主发现并接活。

对 process teammate，本轮证据能直接确认两件事。第一，它与 leader 和其他 teammate 共享同一个 team 级 task list。第二，它也通过 mailbox 接收 prompt、通过 stop hook 或 inbox 回报状态，并参与同一套 shutdown、权限和计划审批协议。至于它是否像 in-process runner 那样存在同等级明确的 idle-claim 循环，本轮证据还不够。更稳妥的写法，是只把 process teammate 写成已经直接确认共享同一任务池与同一控制消息系统，而不把“自主 claim”无差别外推到所有 backend。

mailbox 协议解决的则是点对点控制消息，而不是公开工作状态。`src/utils/teammateMailbox.ts` 把 inbox 放在 `~/.claude/teams/{team}/inboxes/{agent}.json`，写入和标记已读都带锁，并把消息显式分成几组协议动作：一组是生命周期消息，例如 idle 通知和 shutdown 请求/批准；一组是权限与计划控制消息，例如 permission、sandbox permission、plan approval、mode set；再加上一组普通成员消息。这样理解比直接罗列消息类型更接近实现本质，因为系统真正需要的是“谁向谁发起了什么控制动作，以及何时消费它”。

leader 侧的 `src/hooks/useInboxPoller.ts` 进一步证明 mailbox 是协议层而不是聊天附属物。它会根据当前 `teamContext` 决定自己该以谁的身份轮询 inbox，然后把 unread message 分流成权限请求、权限响应、shutdown、plan approval、模式切换和普通消息，再分别回写本地 `AppState`、team file 或任务状态。交互式 REPL 和 print/headless 模式都要显式做这件事，说明团队协作的控制面确实建立在文件消息流之上。

因此，当前最稳妥的机制总结是：team 协作的核心并不是 leader 挨个给成员派下一步，而是“共享任务池 + mailbox”一起工作。其中自主 claim 已由 in-process 路径直接证实；process teammate 至少明确共享同一任务池和同一控制消息系统，但本轮不应把它写成已经直接确认了同样的 idle-claim 循环。

## 5. 不同 backend 能被压成一个 runtime，因为身份解析和恢复路径被做成了标准件

同一个 team 同时容纳 in-process teammate 和 process teammate，只有在“成员启动后怎样认出自己是谁、怎样在恢复后接回 team”这件事被标准化时才成立。当前仓库确实把这层做成了统一路径。

`src/utils/teammate.ts` 与 `src/utils/teammateContext.ts` 给出的不是几组零散 helper，而是一套统一身份 API。in-process teammate 的身份放在 `AsyncLocalStorage`；process teammate 的身份放在 `dynamicTeamContext`；读取身份时，上层逻辑先查前者，再查后者。这种组织方式的实际作用是：调用方通常不需要先判断 backend，就能按同一套接口读取 agent id、agent name、team name 和 parent session。

process teammate 的启动与恢复链把这种标准化做得更完整。`src/main.tsx` 会把 CLI 注入的 teammate 身份写入动态上下文；`src/utils/swarm/reconnection.ts` 的 `computeInitialTeamContext()` 则在首屏渲染前读出这组身份，再去 team file 补齐 lead agent、team file 路径和初始 `teamContext`。如果是恢复旧 session，`initializeTeammateContextFromSession(...)` 还会根据 transcript 中保存的 `teamName` 与 `agentName` 回读 team file，把当前会话重新接回 team runtime。这个结构说明 process teammate 不是 leader 进程内的临时对象；它退出再恢复后，仍能凭本地持久化状态找回自己的团队身份。

in-process teammate 的接入方式不同，但没有脱离同一结构。它不经 CLI 注入身份，而是通过 `AsyncLocalStorage` 建立隔离上下文；进入运行后同样解析 team 级 task list、读写 mailbox，并遵守同样的 shutdown、权限和计划审批协议。backend 差异主要发生在“启动时如何拿到身份”，而不是“之后是否属于同一套协作系统”。

因此，把 team runtime 的统一性归因于“它们都是 agent”并不准确。真正把 tmux、pane、iTerm2 和 in-process teammate 压进同一个系统的，是统一身份模型、统一 task list、统一 mailbox 和统一恢复链。

## 6. Team 不是单一对象，因为状态被故意拆成四类，而且 `AppState.teamContext` 不能省

理解 team 为什么是 runtime，最关键的一步是不要把它想成一个巨大的共享内存对象。当前实现至少把状态拆在四类载体里，而且这四层不能轻易并掉。

第一层是 team config，也就是跨 session 的成员事实。它回答“team 里有哪些人、各自的 backend 和模式是什么、当前是否活跃、属于哪个 session”。这层必须持久化，否则 process teammate 重启或恢复后就没有稳定地方重新找回自己，leader 也无法维持稳定 roster。

第二层是 task list，也就是跨进程共享工作池。它回答“现在有哪些公开任务、谁已认领、哪些任务完成或阻塞”。这层必须独立成带锁文件集合，因为多个成员会并发创建、认领和更新任务。把它并进 team config，会让高频并发更新与工作池扫描混在一起；把它只留在某个进程内存里，则会直接失去跨进程共享能力。

第三层是 mailbox，也就是点对点协议通道。它回答“谁向谁发起了 shutdown、权限请求、计划审批、模式切换或普通消息”。它不能被 task list 取代，因为这些动作天然带方向性和时序性；它也不能被 team config 取代，因为 roster 适合存相对稳定的成员事实，不适合承载待消费的请求/响应往返。

第四层是每个会话内的 `AppState.teamContext`，也就是本地运行态投影。这一层最容易被误写成“读盘后的缓存”，但源码里的消费位置说明它更像本地控制面的入口。leader 侧的 `useInboxPoller()` 需要依赖 `teamContext` 判断当前会话是否是 team lead、该以哪个 agent name 轮询 inbox、以及收到的 unread message 应归入哪个 team；没有这层本地投影，当前会话连“我现在该以谁的身份收消息”都无法稳定决定。process teammate 的 `computeInitialTeamContext()` 和 `initializeTeammateContextFromSession()` 也在做同一件事：把 team file 和动态身份转换成本进程启动时立刻可消费的本地 team 视图，否则恢复后的会话无法在首屏前接回自己的 swarm 能力。源码还专门强调 in-process teammate 不应复用 `useInboxPoller()`，因为它与 leader 共享 React context 和 `AppState`；如果继续按普通轮询路径收消息，路由会混乱。这反过来说明 `teamContext` 不是可有可无的缓存，而是消息路由和角色判定规则的一部分。

所以，更稳妥的结论不是抽象地说“四类状态各有职责”，而是：team config 负责跨 session 成员事实，task list 负责跨进程共享工作池，mailbox 负责点对点控制消息，`AppState.teamContext` 负责把这些共享状态变成当前进程当下就能消费的本地控制面。少了最后这一层，leader inbox 轮询、teammate 恢复接入、当前会话的团队身份判断都会失去稳定入口；少了前三层中的任意一层，则跨 session 成员恢复、跨进程任务共享或点对点控制消息中的某一条机制链会直接断掉。

## 7. Team 与 subagent 的根本区别，是运行时结构不同，不是成员数量不同

回到最初的问题，team 和 subagent 虽然都属于 Claude Code 的多 agent 能力，但它们的运行时单位并不一样。

subagent 的默认单位，是一次 caller 发起、worker 执行、结果回流的隔离执行实例。它可以有独立上下文和独立 transcript，但默认不进入 team roster，也不天然拥有 shared task list 与 teammate mailbox 这套长期协作基础设施。换句话说，subagent 更像一次受控委派。

team 的单位则是“协作成员”。一个 teammate 不是只为当前这次 tool call 存在，而是会被写进 team config、接进共享任务池、纳入 mailbox 协议、出现在 leader 本地 team 视图里，并被纳入 idle、shutdown、权限往返和恢复流程。即使某些底层执行能力会复用一般 agent 路径，也不能把它倒推成普通 subagent，因为它在运行前已经先被装配进 team 协议系统。

从实现后果看，差异至少有四点。第一，team 需要额外的 team config、shared task list、mailbox 和 `teamContext`，subagent 默认没有。第二，team 的通信拓扑不是简单 caller/worker，至少文案定义和源码协议层都允许成员直接互发消息，并参与 shutdown、计划审批和权限往返。第三，team 有显式生命周期管理，成员加入、活跃状态变化、恢复和清理都被编码进实现。第四，team backend 可以替换，但身份和协议必须统一；subagent 的主要目标则是完成一次隔离执行，而不是维持一套跨载体一致的协作 runtime。

因此，就当前 checkout 能确认的实现而言，`agent team` 不是“subagent 的加强版”，也不是“多个 subagent 的集合”。它是一套单独的多成员协作运行时结构。

## 8. 结论

Claude Code 当前仓库中的 `agent team`，本质上不是 leader 临时维护的一组 worker，而是一套本地 team runtime。文案侧把它定义成带共享任务池、直接通信和自动协议消息的 teammate 系统；源码侧则把这种边界落实成 team config、shared task list、mailbox、统一 teammate 身份模型和会话内 `AppState.teamContext` 的组合。

更具体地说，`TeamCreateTool` 负责把 team 的共享地基一次性落地；`spawnTeammate()` 负责把不同 backend 上的独立执行体接到统一身份和统一协议上；task list 和 mailbox 共同构成协作协议层，其中 in-process teammate 的自主 claim 已有直接证据，而 process teammate 目前只可直接确认共享同一任务池和同一控制消息系统；`AppState.teamContext` 则把共享状态转成当前会话可立即消费的本地控制面，支撑 inbox routing、leader 视角和恢复接入。

如果只把这套机制理解成“leader 同时开了几个 agent”，就会错过当前实现真正成立的条件。Claude Code 实现的不是一个调度技巧，而是一套由磁盘持久化状态、文件消息流和会话内状态投影共同组成的本地协作协议系统。
