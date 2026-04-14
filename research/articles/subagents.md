# Claude Code 的 subagent，不是 prompt 模板，而是一条运行时装配链

这篇文章只回答一个问题：Claude Code 当前仓库里，一次 `AgentTool` 调用怎样变成一个真正运行中的 subagent worker。

先给结论。当前实现里的 subagent 不是“选中一个 agent definition，再把 prompt 发给模型”这么简单。源码把这件事拆成一条分层装配链：`AgentTool.call()` 先决定这次请求走哪条执行路径；`loadAgentsDir.ts` 把 frontmatter 解析成声明式 `AgentDefinition`；`runAgent.ts` 再把这些声明和本次调用的运行参数组合，改写成实际会生效的模型、权限视图、工具集、system prompt 与附加资源；最后 `createSubagentContext()` 给它分配独立 sidechain 上下文。fork、background、resume、worktree isolation、teammate 都不是新的 agent 概念，而是在这条链上的不同分叉。

证据边界也先收住。当前 checkout 对普通 subagent、fork、background、resume、worktree isolation、teammate 借用 definition 的入口与装配分叉都有直接证据；对 `remote`，只能确认 `AgentTool` 在入口处改走远程 task/session 注册路径，不能确认远端内部是否复用了与本地等价的 `runAgent()` 内核；对 teammate 是否完整复用普通 subagent 的 `memory` 语义，也暂时不能下结论。下面正文与 `research/evidence/subagents.md` 保持一致。

## 1. subagent 的起点不是 definition，而是 `AgentTool` 的执行路径分流

从实现顺序看，subagent 首先是一条 execution path，而不是一份静态 agent 文件。

`AgentTool.call()` 进入后，先做的是执行形态分流。带 `team_name` 且带 `name` 的请求会直接进入 `spawnTeammate()`；普通 subagent、fork、background、worktree、remote 才继续留在 `AgentTool` 自己的路径里判断。这一步已经说明，teammate 从入口开始就不是普通 subagent 的同一路径。

普通 subagent 在真正启动前，还要经过两层守门。

第一层是“当前会话允许生成哪些 agent”。`filterDeniedAgents(...)` 和 `getDenyRuleForAgent(...)` 会把权限规则里的 `Agent(foo)` deny rule 作用到 agent 选择阶段。也就是说，仓库里存在某个 definition，不等于当前请求就允许实例化它。

第二层是“这个 worker 之后还能再生成哪些 agent”。这不是入口权限，而是 agent 自身工具规格的一部分。`resolveAgentTools()` 解析 `tools` 时，如果遇到 `Agent(worker, researcher)` 这样的 spec，不会把它当作普通工具，而是抽成 `allowedAgentTypes` 元数据。这个字段限制的是该 worker 后续还能再调用哪些 agent type，不是限制它当前能否使用 `Read`、`Bash` 之类常规工具。

fork 也是入口阶段就确定的例外。它不是“选择一个特殊 definition，再按普通 subagent 继续运行”，而是显式继承父线程的消息、父 system prompt 和父工具数组，并把 `useExactTools: true` 交给后续运行时。比较稳妥的提炼是：fork 的重点不是重新组装一个新 worker，而是尽量保持与父线程一致的上下文前缀。

所以，Claude Code 对 subagent 的真实判断顺序更接近这样一条链：先决定执行路径，再确认当前允许生成哪些 agent，然后才把选中的 definition 交给运行时装配。

## 2. `AgentDefinition` 只负责声明；`runAgent()` 才把声明改写成运行时

`loadAgentsDir.ts` 和 `runAgent.ts` 的职责拆分，是这套机制最重要的组织方式。

`loadAgentsDir.ts` 做的事情，是把 markdown 或 JSON 里的配置保存成 `AgentDefinition`。这一层会解析出 `tools`、`disallowedTools`、`model`、`effort`、`permissionMode`、`mcpServers`、`hooks`、`skills`、`initialPrompt`、`memory`、`background`、`isolation` 等字段，但这些字段大多还只是声明，不是已经可以运行的实例。比如 `tools` 还不是最终工具池，`permissionMode` 还没有和本次会话权限视图合并，`hooks` 还没注册进生命周期，`skills` 也还只是名字列表，`mcpServers` 更只是待连接的配置。

`memory` 是少数会在解析阶段提前影响 definition 的字段。当前直接证据表明，auto-memory 开启时，解析器会为带 memory 的 agent 补入 `Read/Edit/Write` 能力，并把 memory prompt 拼进 `getSystemPrompt()` 返回值。但这只说明 memory 有一部分前置展开，不足以证明它的完整运行时语义都已经在 definition 阶段完成。

真正把声明变成运行环境的是 `runAgent()`。它接收的输入基线至少有四类：

1. 原始 `AgentDefinition`，也就是这个 agent 声明了什么。
2. 调用方本次传入的运行参数，例如 `model` override、`isAsync`、`allowedTools`、`useExactTools`、`forkContextMessages`、`worktreePath`。
3. 当前会话状态，也就是 `toolUseContext.getAppState()` 读出来的 permission context、effort、MCP 视图与宿主运行环境。
4. 当前路径已经算出的可用工具集合，也就是传进来的 `availableTools`。

`runAgent()` 的核心价值，不是再读一遍 definition，而是基于这四类输入重新派生一个只属于本次 worker 的运行时对象。

首先被改写的是模型和权限视图。`getAgentModel()` 会把 definition 的 `model`、主线程模型和本次调用传入的 override 合并成最终模型。`agentGetAppState()` 则不是简单返回父线程 `AppState`，而是为 worker 派生一层新的 permission view：definition 指定了 `permissionMode` 时会覆盖当前模式；异步 agent 默认会加上 `shouldAvoidPermissionPrompts`；异步但允许弹框的场景会额外打开 `awaitAutomatedChecksBeforeDialog`；如果调用方显式传入 `allowedTools`，它还会重写 session allow rules，避免父线程已有的 session 级 allow 规则直接泄漏给 worker。

然后被改写的是最终工具集和 system prompt。`runAgent()` 会基于传入的 `availableTools` 计算 `resolvedTools`，再用它们和当前工作目录、模型等信息生成 agent 专属 system prompt。这里的 system prompt 已经不是 definition 文本本身，而是把运行时环境一起编码进去了。

最后才是附加资源注册。`executeSubagentStartHooks(...)` 会收集启动时附加上下文；`registerFrontmatterHooks(...)` 把 frontmatter 里的 hooks 注册到 agent 生命周期；`skills` 会在这里被真正预加载并作为初始消息注入；`initializeAgentMcpServers(...)` 会连接 agent-specific MCP clients，把新增 MCP 工具并到本次 worker 的工具面；`recordSidechainTranscript(...)` 和 `writeAgentMetadata(...)` 会把 transcript 与 metadata 持续写入 sidechain 存储。

为什么这些事不能在 definition 解析阶段提前做完？因为它们依赖的不是静态 frontmatter，而是本次调用路径。普通 subagent、fork、background、resume、teammate 传入 `runAgent()` 的参数并不一样；当前会话 permission context 可能不同；异步路径和同步路径的权限提示行为不同；是否传入 `allowedTools`、是否 `useExactTools`、是否带 `forkContextMessages`，都会直接改变最后装配出来的运行环境。definition 只负责声明，`runAgent()` 才负责把声明和当前上下文合成一个可执行实例。

## 3. subagent 的工具池是三段连续变换，不是 frontmatter 一步决定

“工具池是运行时交集”这句话如果不拆开讲，读者很容易只记住结论口号。当前实现里，更准确的描述是三段连续状态变换。

第一段是候选工具池。普通 subagent 进入 `runAgent()` 前，`AgentTool.call()` 会先按选中 agent 的 `permissionMode` 派生 `workerPermissionContext`，再调用 `assembleToolPool(...)` 生成 `workerTools`。这一层回答的是：在 worker 自己的 permission 视图和当前 MCP 视图下，理论上有哪些工具可见。它操作的对象是“候选全集”，不是 definition 自己的 `tools` 字段。

第二段是框架级过滤。`resolveAgentTools()` 不是直接拿 definition 去裁 `availableTools`，它会先调用 `filterToolsForAgent()`。这一步产生的是“框架允许 agent 拿到的工具集合”。`ALL_AGENT_DISALLOWED_TOOLS` 会去掉所有 agent 都不能直接拥有的工具，`CUSTOM_AGENT_DISALLOWED_TOOLS` 会进一步收窄 custom agent，`ASYNC_AGENT_ALLOWED_TOOLS` 会把异步 agent 压缩到更窄的工具面。只有 in-process teammate 的异步路径有少数专门例外，它可以重新拿回 `AgentTool` 和若干 team/task 协作工具。

第三段才是 agent 自身声明的收窄。`resolveAgentTools()` 在框架过滤后的集合上，再叠加 definition 的 `disallowedTools` 和 `tools` allowlist。这里得到的才是“这个 definition 在当前运行环境下最终保留下来的工具集合”。如果 `tools` 是 `*` 或未定义，含义不是“跳过所有限制”，而是“接受前两层已经保留下来的全部工具”。

把这三层连起来看，普通 subagent 的最终工具池是：

1. `assembleToolPool(...)` 产出的候选工具池。
2. `filterToolsForAgent()` 产出的框架级允许集合。
3. `resolveAgentTools()` 在其上叠加 definition allowlist / denylist 后得到的最终集合。

这三层必须独立存在，不能被 frontmatter 一步取代。原因很直接。第一层依赖当前会话权限和 MCP 状态，它不是 definition 能静态表达的；第二层是框架对所有 agent 统一施加的安全边界，也不是某个 definition 自己能覆盖的；第三层才是 agent 作者自己声明的能力范围。如果把三层压成一步，Claude Code 就无法同时表达“当前会话能看到什么”“框架默认不让 agent 拿什么”“这个 agent 还想进一步收窄到什么”。

`Agent(worker, researcher)` 这种 spec 也发生在第三层，但语义要单独理解。它不会向工具池里加入一个普通工具，而是产出 `allowedAgentTypes` 元数据，让该 worker 后续只能再生成指定类型的 agent。与此同时，入口权限阶段的 `Agent(foo)` deny rule 还会再压一层。两套规则叠加后，才构成“它还能再生成谁”的真实边界。

fork 是这条链上的明确例外。它把父线程当前的 `toolUseContext.options.tools` 直接当作 `availableTools` 传给 `runAgent()`，并设置 `useExactTools: true`。这意味着 fork 跳过的不是 `assembleToolPool(...)` 这一层，而是 `runAgent()` 内部那条“从 `resolveAgentTools()` 继续做框架过滤和 definition 收窄”的普通路径，直接使用父线程传进来的精确工具集合。源码把它做成例外，和 fork 需要尽量保持父线程请求前缀一致、提高 prompt cache 命中的目标是吻合的。

## 4. `createSubagentContext()` 提供的是独立 sidechain，但不是完全脱离宿主

前面几层解决的是“这个 worker 带什么配置运行”，`createSubagentContext()` 解决的是“它在什么执行载体里运行”。如果不把这层写清楚，“独立上下文”很容易被误读成“只是新开了一个函数调用栈”。

当前实现里，subagent 的独立性主要来自“新 sidechain”提供的三类能力。

第一类是独立 transcript。`createSubagentContext()` 会给子线程分配新的 `agentId` 和新的消息数组；`runAgent()` 又会持续调用 `recordSidechainTranscript(...)`、`writeAgentMetadata(...)` 把这条 sidechain 的消息和元数据写入会话存储。这使得 subagent 的历史不是继续附着在父链上，而是能被单独记录、单独恢复。

第二类是独立 query 链。`createSubagentContext()` 会生成新的 `queryTracking.chainId`，让这个 worker 的 query 生命周期、统计和恢复线索都落在自己的链路上，而不是复用父线程那条 query chain。

第三类是独立工具执行上下文。它会克隆 `readFileState`，复制或重建 `contentReplacementState`，并为子线程生成自己的 `abortController` / `getAppState` 组合。对普通异步 subagent 来说，大多数会直接修改父线程 UI 或局部状态的回调都会被替换成 no-op，因此工具调用虽然仍在同一进程里执行，但其局部运行状态已经和父线程分离。

但这并不等于它与宿主完全断开。当前实现同样明确保留了几条窄接口。

一条是任务框架回接。`setAppStateForTasks` 会继续指向 root store，使后台 task 的注册、进度更新与清理仍能回到宿主会话。也就是说，subagent 没有直接控制宿主 UI 的权限，但它的后台任务状态仍能被宿主看到和管理。

另一条是恢复框架回接。因为 transcript、metadata、replacement state 都会被 sidechain 存储记录，resume 才能从这些持久化现场重新进入同一套运行时内核，而不是临时再新建一个“同名 agent”。

于是，“独立”和“非完全断开”的边界就清楚了。subagent 拥有独立 transcript、独立 query 链和独立工具执行上下文；但它没有 team mailbox、没有跨 agent 直接通信能力，也没有直接操纵宿主 UI 的完整控制权。它是一个隔离 worker，不是团队协作网络里的平等节点。

## 5. teammate 会复用 `runAgent()`，但它复用的是重组后的 definition，不是普通 subagent 路径

teammate 是当前 topic 里最容易被写模糊的一段，因为它确实和普通 subagent 共享底层执行内核，但共享的位置比表面看起来更靠后。

第一层分叉发生在入口。带 `team_name + name` 的请求不会走普通 subagent 选择逻辑，而是直接进入 `spawnTeammate()`。这说明 teammate 从一开始就不属于 `AgentTool.call()` 的普通 spawn path。

第二层分叉发生在 definition 处理。in-process teammate 最终确实仍会调用 `runAgent()`，但它传进去的不是原始 custom agent definition，而是 team runtime 先重组出来的 `resolvedAgentDefinition`。这份 definition 至少保留了三类字段：

- 正文 prompt：custom agent 的 `getSystemPrompt()` 会被追加到 teammate 自己的 system prompt 之后。
- `tools`：custom agent 的工具声明会和 `SendMessage`、team/task 协作工具合并，保证 teammate 即使带显式工具列表，也还能响应 shutdown、回消息和通过任务列表协作。
- `model`：custom agent 的 `model` 会作为 fallback 继续传给 `getAgentModel()`。

同时，它也明确改写或裁掉了若干字段。

- `permissionMode` 不沿用原 definition，而是先被重写成 `'default'`，之后每轮再根据当前 task state 改成当下的 permission mode。
- 当前有直接证据表明，`skills` 不会按普通 subagent 的 frontmatter 预加载路径生效，因为 teammate 传给 `runAgent()` 的重组 definition 里并没有把这组字段继续带下去。
- `mcpServers` 也不会按普通 subagent 的 agent-specific MCP 初始化路径生效，原因相同：传进去的已经不是那份包含 `mcpServers` 配置的原始 definition。

这就是为什么“teammate 也调用了 `runAgent()`”不能推出“teammate 大体等价于 subagent”。它复用的是更底层的 query / tool / transcript 执行内核，但没有复用“从原始 definition 出发，把 hooks、skills、agent-specific MCP 逐项装配起来”的那条前置链路。

`memory` 需要继续保守表述。当前可以直接确认的是：如果 custom prompt 已经把 memory prompt 拼进 `getSystemPrompt()`，teammate 可能间接拿到这部分内容；同时 teammate 路径里也有 memory loaded 相关埋点。但这些证据仍不足以证明 teammate 完整复用了普通 subagent 的 memory 语义，因此不能把它写成“只差 `skills` 和 `mcpServers`”。

## 6. background、resume、worktree 复用同一内核，但改动的层不同

把这些相近名词拆开时，重点不是做术语表，而是看它们各自修改了装配链的哪一层。

background 改的是生命周期。`AgentTool.call()` 会综合 `run_in_background`、definition 里的 `background: true`、coordinator 模式以及若干强制异步条件，决定这次 worker 是同步附着在当前 tool call 上，还是注册成后台 task。进入后台后，核心执行仍然是 `runAgent()`，只是外面包上了任务注册、通知和状态管理。

resume 改的是初始化来源。`resumeAgentBackground()` 会先读取 sidechain transcript 和 metadata，再用 `reconstructForSubagentResume()` 重建 replacement state，之后重新进入 `runAgent()`；如果恢复对象是 fork，还会重建父 system prompt，并继续使用 `useExactTools: true`。所以 resume 恢复的是一个已经存在过的 sidechain 现场，而不是重新根据名字创建一个新 agent。

worktree isolation 改的是运行环境，而不是 agent 类型。`AgentTool.call()` 会先创建独立 worktree，把 `worktreePath` 传给 `runAgent()`，运行结束后再通过 `cleanupWorktreeIfNeeded()` 判断这个 worktree 是否有改动：没有改动就删除，并清掉 metadata 里的 `worktreePath`；有改动就保留。这说明 worktree 是会话期环境隔离资源，不是 definition 的静态组成部分。

`remote` 仍需保守。当前只能直接确认隔离模式为 `remote` 时，`AgentTool` 改走远程 task/session 注册路径并立即返回；远端内部是否复用了与本地等价的 subagent 内核，当前证据不足。

## 7. 当前正文主要覆盖成功装配与恢复链路；失败链路只写到资源清理边界

这个 topic 的直接证据对“如何成功装配”和“如何从 sidechain 恢复”最充分，对所有失败场景的内部策略并没有同等细度。因此这里需要把边界写明，而不是假装已经看见完整失败设计。

当前至少能直接写清两类清理边界。

一类是 agent-specific MCP。`initializeAgentMcpServers()` 发生在 `runAgent()` 运行时，并且通过清理函数在 `finally` 路径回收新增 MCP client。这说明它是会话期附加资源，不是 definition 被解析后永久存在的一部分。

另一类是 worktree isolation。`cleanupWorktreeIfNeeded()` 会在完成、报错或 finally 路径里判断 worktree 是否有改动，再决定删除还是保留。这体现的是环境隔离生命周期，而不是另一种 agent 类型。

因此，当前正文对失败路径的覆盖应保守理解为：已经写清资源初始化后的收口边界，尤其是 agent-specific MCP 和 worktree 的清理；但对更多失败场景，当前只掌握到清理语义，没有足够证据展开成完整失败策略说明。

## 结论

Claude Code 的 subagent，本质上不是一个带名字的 prompt 模板，而是一条由 `AgentTool` 装配出来的隔离 worker 运行时。

这条链先在 `AgentTool.call()` 决定执行路径与入口守门，再由 `loadAgentsDir.ts` 提供声明式 definition，由 `runAgent.ts` 把 definition、调用参数、当前 permission view 和可用工具集合合成为实际运行环境，最后由 `createSubagentContext()` 赋予它独立 sidechain。普通 subagent、fork、background、resume、worktree、teammate 之所以都能挂在同一套基础设施上，是因为 Claude Code 把“声明”“运行时改写”“上下文隔离”“生命周期/环境分叉”拆成了不同层：同一内核可以复用，但每条路径只改动自己需要改的那一层。
