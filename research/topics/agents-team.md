# Topic
agents-team

## Theme
研究 Claude Code 的 multi-agent team。这里的主题不应停留在“多个 agents 一起工作”的泛泛描述，而是要回答：Claude Code 如何把多个独立执行体组装成一个 team runtime，这个 runtime 依赖哪些本地协议与状态载体，teammate 又是怎样被创建、发现、调度、通信和收束的。

这篇研究的重点应当是把 `team` 写成一个真正的运行时系统，而不是一个 UI 概念。源码和官方文档都表明，team 的本质不是“多个 subagent 的集合”，而是“独立 sessions + direct communication + shared task list”构成的协作机制；因此文章应围绕 team config、task list、mailbox、teammate backend、AppState 这几类部件展开。

## Core Question
Claude Code 里的 `agent team`，本质上是不是一个由主线程临时维护的协作抽象？还是一套以本地磁盘状态、会话内 AppState 与 mailbox 消息流为基础、能够把多个独立 Claude Code execution runtime 组织起来的本地协议系统？

## Research Focus
1. team 是如何被创建的：创建动作如何落到 team config、task list 初始化与 leader runtime。
2. team lead、teammate、task list、mailbox 这四个核心部件如何被组装成 team runtime。
3. teammate 是怎样被 spawn 的：in-process、split-pane、tmux、iTerm2 等路径各自如何落地。
4. team 协作依赖什么具体协议：共享 task list、自主 claim、direct message、idle 通知、shutdown 请求、权限往返。
5. team 协作时哪些状态存放在磁盘，哪些存在于 AppState，哪些通过 mailbox 驱动。
6. 这套机制与 subagent 的根本区别是什么，以及为什么官方文档与源码都支持“team != subagent”的划分。

## Suggested Structure
### 1. Team Creation Is Runtime Initialization, Not Just a Semantic Grouping
- 解释 `TeamCreateTool` 如何从一次 tool call 创建 team：生成 team name、lead agent ID、写入 team config、初始化 task list、建立 leader 的 `AppState.teamContext`。
- 指出 team 创建完成后，不只是“有了一个名字”，而是已经具备后续 teammate 发现、task sharing、mailbox routing 所需的基础设施。
- 把“team 的出生”写成 runtime bootstrap，而不是一个纯配置动作。

### 2. The Team Runtime Has Four Core Components
- team lead：负责创建 team、维护主界面、接收 idle/shutdown/permission 等反馈、必要时调度新 teammate。
- teammate：独立执行体，可以是 in-process，也可以是 pane/tmux/iTerm2 中的独立 session。
- shared task list：团队级工作池，支持创建、列出、claim、更新、完成。
- mailbox：团队成员之间的直接消息通道，用于 prompt 投递、direct message、shutdown request/response、permission request/response 等。
- 这一节的目标是把 team runtime 的最小骨架讲清楚。

### 3. Teammate Spawn Has Multiple Backends, but a Shared Identity Model
- 写清 `spawnMultiAgent` 如何统一处理 teammate spawn，再分流到不同 backend。
- in-process 路径：同进程内的独立 teammate context，由 `inProcessRunner` 驱动，使用共享代码路径但保留独立 task/runtime 状态。
- split-pane / tmux / iTerm2 路径：通过 pane backend 启动独立 Claude Code session，再通过 mailbox 发送初始 prompt。
- 强调无论 backend 如何，teammate 都会获得一致的身份结构：agentId、agentName、teamName、color、model、prompt、backend metadata。

### 4. Collaboration Is Implemented as Protocol, Not as Metaphor
- 共享 task list：leader 或 teammate 创建任务，teammate 在 idle 阶段自主发现并 claim。
- direct message：成员之间通过 mailbox 发送点对点消息，而不是只能通过 leader 转发。
- idle notification：teammate 通过 hook/mailbox 告诉 leader 自己进入 idle，可继续接活。
- shutdown request：leader 向 teammate 发送 shutdown 请求，teammate 决定 approve/reject。
- permission synchronization：某些权限决策通过 mailbox 往返，而不是通过共享内存直接传递。
- 这一节应明确指出，team 协作的“协议层”是这个 topic 最核心的实现事实。

### 5. State Lives in Three Different Places
- 磁盘状态：
  - team config，例如 `~/.claude/teams/{team-name}/config.json`
  - shared task list，例如 `~/.claude/tasks/{team-name}/...`
  - inbox/mailbox 文件
- AppState：
  - 当前会话的 `teamContext`
  - teammate 面板状态、运行时 UI 状态、in-process teammate task state
- mailbox 驱动消息流：
  - direct message
  - shutdown / idle / permission 消息
- 这一节要强调：team runtime 不是单一内存对象，而是“磁盘持久化 + 进程内状态 + 文件消息流”的组合。

### 6. Team Coordination Is Decentralized in an Important Sense
- leader 负责 team 生命周期与主视图，但并不包办所有调度。
- teammate 可以自己 claim 任务、给其他成员发消息、报告 idle、响应 shutdown、参与权限协商。
- 说明这不是一个“主 agent 串行调用子 agent”的树状模型，而是一个带共享状态和点对点通信的协作网络。
- 这一节很适合用来和 subagent 做预对比。

### 7. Why Team Is Fundamentally Different from Subagent
- subagent：由 `AgentTool` 直接生成，拥有独立 context，但默认只把结果回报给 caller。
- teammate：是独立 session 或独立 teammate runtime，拥有 direct communication 与 shared task list。
- team 的单位是“协作成员”，subagent 的单位是“被调用 worker”。
- 即使两者都叫 agent，它们在状态位置、通信方式、生命周期、调度模型上都不同。

### 8. Official Docs and Source Code Agree on the Boundary
- 官方文档明确把 agent teams 定义为由 separate sessions、direct communication、shared task list 组成的协作系统。
- 官方文档同时明确把 subagent 与 teammate 区分开：subagent 不能像 teammate 一样直接互相通信。
- 回到源码，证明这种区别不是文档措辞，而是由 team config、mailbox、task list 与多 backend teammate runtime 共同决定的实现事实。

## Writing Goal
最终文章应让读者理解三件事：

1. `agent-team` 的本质不是“同时开几个 agent”，而是一套本地协作协议系统。
2. team runtime 的关键不是抽象调度思想，而是 team config、task list、mailbox、teammate backend、AppState 之间的分工。
3. 为什么 team 和 subagent 虽然都属于 Claude Code 的多 agent 能力，但在运行时结构上是两类完全不同的机制。
