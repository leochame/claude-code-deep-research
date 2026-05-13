# Claude Code 的 subagent，不是命名 prompt，而是由 `AgentTool` 装配出来的隔离执行实例

这篇文章只回答一个问题：在当前仓库里，一次 `AgentTool` 调用是怎样被装配成一个真正运行中的 subagent worker 的。

先给结论。当前实现里的 subagent 不是“挑一份 agent definition，再把 prompt 丢给模型”。更接近源码事实的描述是：`AgentTool.call()` 先判定这次请求要走普通 subagent、fork、background、worktree、remote 还是 teammate 路径；`loadAgentsDir.ts` 只把 frontmatter 保存成 `AgentDefinition` 这种声明；`runAgent.ts` 才把 declaration、当前 permission/MCP 视图、运行参数和候选工具池合成为这一轮 worker 的实际 system prompt、模型、工具面、权限行为、hooks、skills、MCP client 与 sidechain transcript；`createSubagentContext()` 再为它造出独立的执行载体。也就是说，subagent 在仓库里首先是一条 runtime assembly path，其次才是一份 definition。

证据边界也先收住。当前 checkout 对普通 subagent、fork、background、resume、worktree isolation、in-process teammate 借用 definition 的分流与装配，都有直接证据。对 `remote`，当前只能确认 `AgentTool` 在入口把请求转交远程 session/task 注册路径，不能确认远端内部是否复用了与本地等价的 `runAgent()` 内核。对 teammate 是否完整拥有普通 subagent 的 `memory` 语义，也暂不能下结论；正文只会写到当前代码能支持的强度，并与 `research/evidence/subagents.md` 保持一致。

## 1. 真正的起点是 `AgentTool.call()`：先分流执行形态，再决定是否实例化这个 worker

这篇 topic 最容易写偏的地方，是把 subagent 当成一个静态“agent 类型”。但从源码看，真正的入口不是 agent 文件，而是 `AgentTool.call()` 里的分流。

这一层先做的事情不是解释 prompt，而是决定执行路径。带 `team_name + name` 的请求直接进入 `spawnTeammate()`；没有显式 `subagent_type` 且 fork gate 打开时，进入 fork path；其余请求在选定 agent 之后，再结合 `run_in_background`、definition 里的 `background`、`isolation` 和当前会话模式，决定是否走同步 subagent、后台 subagent、worktree isolation 或 remote isolation。对 `remote`，入口甚至在本地 `runAgent()` 之前就终止，直接去注册远程任务。

因此，“subagent”在实现里首先不是某个固定类目，而是 `AgentTool` 在入口处作出的运行时分流结果。真正被实例化的对象，不是“一个名字”，而是“这次请求准备走哪条装配链”。

这层还同时编码了两类约束，而且它们针对的是不同问题。

第一类约束是当前会话能不能生成某个 agent。`filterDeniedAgents(...)` 和 `getDenyRuleForAgent(...)` 会把权限规则里的 `Agent(foo)` deny 施加到 agent 选择阶段，所以仓库里存在某个 definition，并不等于当前这次调用一定允许生成它。

第二类约束是这个 worker 之后还能再生成谁。它不发生在入口 deny，而发生在 agent 自己的工具规格里。`resolveAgentTools()` 处理 `tools` 时，如果遇到 `Agent(worker, researcher)` 这类 spec，不会把它当成普通工具名，而是单独解析成 `allowedAgentTypes` 元数据。它约束的是子 worker 未来还能再委派哪些 agent type，而不是本轮能不能调用 `Read`、`Bash` 之类的普通工具。

所以入口层真正做的是三件事：确认请求属于哪种执行形态，确认当前会话是否允许生成这个 agent，再把后续运行时装配所需的初始参数准备好。这也是为什么 subagent 更像“实例化路径”而不是“命名 prompt 模板”。

## 2. `loadAgentsDir.ts` 只保存声明，`runAgent()` 才把声明变成运行时行为

当前实现里有一个很明确的责任分层：agent definition 负责声明，`runAgent()` 负责把声明落成这次执行。

`loadAgentsDir.ts` 的职责是把 markdown 或 JSON frontmatter 解析成 `AgentDefinition`。这一层会保留 `tools`、`disallowedTools`、`model`、`effort`、`permissionMode`、`mcpServers`、`hooks`、`skills`、`initialPrompt`、`memory`、`background`、`isolation` 等字段，但这些字段在这一层仍然只是声明式数据。它说明“这个 agent 希望怎样被运行”，还没有启动任何运行时副作用。

`memory` 是需要单独点出的边界例外。当前代码表明，auto-memory 打开时，definition 解析阶段会为带 `memory` 的 agent 补进 `Read/Edit/Write` 工具，并把 memory prompt 拼进 `getSystemPrompt()` 的结果。更稳妥的写法是：memory 的一部分展开在 declaration 层已经发生，但这还不足以推出完整 memory 语义都在这里完成。

真正把这些字段变成运行时行为的是 `runAgent()`。这一层接收的不是单独一份 definition，而是一组本次实例化所需的运行态输入：

- agent 自己的 `AgentDefinition`
- 入口层传下来的运行参数，例如 `isAsync`、`allowedTools`、`useExactTools`、`forkContextMessages`、`worktreePath`
- 当前会话的 app state，也就是 permission mode、MCP 视图、effort、工作目录和环境信息
- 入口层预先算出的 `availableTools`

`runAgent()` 先把这几类输入收敛成当前 worker 的运行配置。`getAgentModel()` 解析最终模型；`agentGetAppState()` 派生这个 worker 自己的 permission 视图。如果 definition 指定了 `permissionMode`，这里才真正覆盖父线程模式，但它不会盖过 `bypassPermissions`、`acceptEdits`，以及 classifier 打开时的 `auto`。异步 agent 默认会被加上 `shouldAvoidPermissionPrompts`；而异步但允许展示权限弹框的路径，则会启用 `awaitAutomatedChecksBeforeDialog`。如果调用方显式传入 `allowedTools`，这一层还会重写 session allow rules，把父线程已有的 session 级放权切断，只保留本轮明确允许的规则。

然后才轮到真正的 prompt 与工具装配。`runAgent()` 会用当前模型、当前工具集和运行上下文生成 agent 实际使用的 system prompt。到这里，生效的 prompt 已经不再是 definition 里的静态正文，而是“definition + 当前运行环境”共同合成的运行时产物。

最后才是运行期副作用真正发生的地方。`executeSubagentStartHooks(...)` 在启动时收集附加上下文；`registerFrontmatterHooks(...)` 把 frontmatter hooks 注册进会话；`skills` 在这一层被 preload；`initializeAgentMcpServers(...)` 只有在这里才会连接 agent-specific MCP server，并在 `finally` 中清理本轮新建的 client；`recordSidechainTranscript(...)` 和 `writeAgentMetadata(...)` 则持续记录 sidechain transcript 与 metadata，供后台任务和 resume 使用。

这里最关键的实现取舍是：agent definition 不是“完整运行实例的序列化文件”，它只是运行时装配的输入之一。真正的 subagent，是 `runAgent()` 在当前会话状态下临时拼出来的 worker。

## 3. 工具池不是 frontmatter 的直接展开，而是一个运行时交集

当前 topic 的另一条主线，是把工具池写成运行时计算结果，而不是 `tools` frontmatter 的直译结果。

普通 subagent 在进入 `runAgent()` 之前，`AgentTool.call()` 就会先按 worker 自己的 permission mode 重建一份 `workerPermissionContext`，然后调用 `assembleToolPool(...)` 计算 `workerTools`。这里回答的问题是：在当前 permission 视图和当前 MCP 视图下，这个 worker 理论上能看到哪些工具。它给出的是候选集，而不是最终工具池。

到 `runAgent()` 里，如果没有开启 `useExactTools`，`availableTools` 还会继续经过 `resolveAgentTools(...)` 收缩。这个过程可以拆成两层。

第一层是框架级过滤。`resolveAgentTools()` 会先调用 `filterToolsForAgent()`。这里统一施加 `ALL_AGENT_DISALLOWED_TOOLS`、`CUSTOM_AGENT_DISALLOWED_TOOLS`、`ASYNC_AGENT_ALLOWED_TOOLS` 这些框架默认边界。也就是说，即便某个工具在当前会话里可见，框架也仍然可能默认不让 agent 拿到它。只有 in-process teammate 的 async 路径有少量特例，例如允许 `AgentTool` 和部分 team/task 协作工具继续保留。

第二层是 definition 自己的 allowlist / denylist。框架过滤之后，`resolveAgentTools()` 才继续叠加 `disallowedTools` 和 `tools`。如果 `tools` 是 `*` 或未定义，含义不是绕过前面所有限制，而是接受“前两层剩下来的全部工具”；如果 `tools` 写的是具体列表，就只保留当前仍然能从可用工具池里解析出来的那一部分。

所以普通 subagent 的最终工具池，至少是下面三层约束的交集：

1. `assembleToolPool(...)` 给出的候选工具池
2. `filterToolsForAgent()` 施加的框架默认边界
3. `resolveAgentTools()` 叠加 definition allowlist / denylist 后的结果

`Agent(worker, researcher)` 也正是在第三层里被单独解释。它虽然长得像一个 tool spec，但语义不是“给 worker 一把新工具”，而是解析成 `allowedAgentTypes`，限制它未来还能再生成哪些 agent。入口 deny rule 与这里的 allowlist 会在运行时叠加，形成真正的 agent-of-agents 边界。

fork 是这套计算里的明确例外。fork path 直接把父线程的 `toolUseContext.options.tools` 当作 `availableTools` 传给 `runAgent()`，并设置 `useExactTools: true`。这意味着 fork 的目标不是重新求一份子线程专属工具池，而是尽量维持与父线程字节级一致的工具定义和请求前缀，以服务 prompt cache。也因此，fork 在工具池语义上更像“复制父线程执行面”，而不是“重新解释一份子 agent 配置”。

## 4. `createSubagentContext()` 隔离的是 sidechain 执行载体，不是把它升级成一个平等 teammate

如果前两节讲的是“这个 worker 拿什么能力运行”，那么 `createSubagentContext()` 讲的是“它在什么执行载体里运行”。

这层最重要的，不是简单复制一份 `ToolUseContext`，而是为 subagent 造出一条独立 sidechain。`createSubagentContext()` 会生成新的 `agentId`、新的消息数组、新的 `queryTracking.chainId`；默认克隆 `readFileState`；复制或重建 `contentReplacementState`；并把大多数会直接修改宿主 UI 或宿主局部状态的回调替换成 no-op。这样得到的结果是：subagent 虽然仍在同一进程与同一总体会话里执行，但它的 transcript、query chain 和局部执行状态已经从父线程分离出来。

`contentReplacementState` 的处理尤其说明这不是“全新空白会话”。默认逻辑不是 fresh state，而是克隆父状态；resume 路径还会把从 sidechain transcript 重建出来的 replacement state 重新塞回来。更准确的提炼是：这套隔离关注的是“把可变执行面切开，同时保持 transcript 一致性”，而不是把历史全部抹掉。

不过它也不是绝对断开。实现里专门保留了 `setAppStateForTasks` 指向 root store，这样后台任务的注册、进度更新和清理仍然能回到宿主会话。换句话说，subagent 拥有独立 transcript、独立 query chain、独立 tool execution 与独立 permission behavior，但它仍是宿主调用链上的一个 sidechain worker，不是多 agent 协作网络中的平等节点。

这条边界对理解 teammate 很重要。subagent 的“独立”主要来自 sidechain 隔离；它并不自动拥有 mailbox、共享 task list、跨 agent 直接通信之类的团队协作能力。那些能力属于 teammate runtime，而不是 `createSubagentContext()` 本身。

## 5. fork、background、resume、worktree 复用同一内核，但它们各自只改一层

`topic.md` 要求把这些相近执行形态拆开。更好的拆法不是做术语表，而是看它们分别修改装配链的哪一层。

fork 改的是上下文继承方式。入口层不会为它选一个普通 custom/built-in agent，而是走 `FORK_AGENT` 路径，继承父线程消息、父 system prompt 和父工具数组，并把 `useExactTools: true` 一起传给 `runAgent()`。当前更稳妥的结论是：fork 的首要目标是保留与父线程尽量一致的 API request prefix，从而共享 prompt cache，而不是创建一个重新计算能力边界的新 worker。

background 改的是生命周期，而不是执行内核。`AgentTool.call()` 会结合 `run_in_background`、definition 里的 `background: true`、coordinator 模式和若干强制异步条件，决定这次 worker 是同步附着在当前 tool call 上，还是先注册为本地后台任务。进入后台之后，核心执行仍然是 `runAgent()`；变化的是外层多了 task 注册、进度跟踪、通知与清理。

resume 改的是初始化来源。`resumeAgentBackground()` 不会按名字新建一个“同类 agent”，而是先读取 `getAgentTranscript(...)` 与 `readAgentMetadata(...)`，过滤不该继续保留的消息，再用 `reconstructForSubagentResume()` 重建 replacement state，然后重新进入 `runAgent()`。如果恢复对象本来是 fork，它还会专门重建父 system prompt，并继续使用 `useExactTools: true`。因此 resume 恢复的是已有 sidechain 的运行现场，而不是语义上类似的一次新 spawn。

worktree isolation 改的是运行环境。`AgentTool.call()` 会在进入 `runAgent()` 前创建独立 worktree，把 `worktreePath` 写进运行参数，并在执行结束后按是否有变更决定保留还是清理。它隔离的是文件系统工作面，不是新的 agent 类型，也不是新的权限体系。

`remote` 需要继续保守。当前直接证据只支持“入口改走远程注册路径并立即返回”；正文不能把远端内部写成已经确认复用了同一套本地 runtime core。

把这些路径放在一起看，能提炼出一个清楚的设计取舍：Claude Code 不是为每种“agent 形态”单独造一套 runtime，而是在同一 subagent 内核外面，只修改各自真正需要修改的那一层。这样才能同时保留共享执行基础设施，又维持 fork、background、resume、worktree 之间不一样的边界。

## 6. teammate 会借用 custom agent definition，但它不是普通 subagent 的另一种叫法

这一节必须单独写，因为这是当前 topic 最容易混淆的边界。

第一处分叉发生在入口。带 `team_name + name` 的调用，在 `AgentTool.call()` 里直接进入 `spawnTeammate()`，不会继续沿普通 subagent 的实例化路径往下走。所以 teammate 从一开始就不是“普通 subagent 再加一个 team 标记”。

第二处分叉发生在 definition 进入运行时之前。`spawnMultiAgent.ts` 只会在 `agent_type` 命中 custom agent 时，把那份 definition 当作 teammate 的一个输入数据源传下去。真正给 in-process teammate 用的，不是原始 definition，而是 `inProcessRunner.ts` 重新拼出来的 `resolvedAgentDefinition`。

这份重组后的 definition 至少保留了三类内容：

- custom agent 的正文 prompt，会被追加到 teammate 自己的 system prompt 后面
- custom agent 的 `tools`，但会与 `SendMessage`、team/task 协作工具强制并集
- custom agent 的 `model`，作为 `getAgentModel()` 的 fallback

同时它也显式改写了边界。`permissionMode` 会被写成 `'default'`，确保 teammate 始终保留完成团队协作所需的基础能力；team-essential 工具会被强制注入，保证它能收消息、回消息、认领任务、更新任务与关停；而普通 subagent 路径里的那套“原样消费 definition 后再装配”的语义，已经被 teammate runner 的重组步骤打断了。

这也是为什么不能把“teammate 借用了 custom agent definition”简化成“teammate 就是 subagent”。更准确的说法是：teammate 与普通 subagent 共享更底层的 `runAgent()` 查询执行内核，但不共享完整的装配前置步骤。它使用的是另一套运行时组织方式：system prompt 先被 teammate runtime 改写，工具面先被 team-essential 规则重写，权限模式先被 teammate 语义重新设定，然后才进入共享的 `runAgent()` 内核。

对 `skills`、`mcpServers` 和 `memory`，正文也必须控制强度。当前证据足够支持的判断是：teammate 不是“把原始 definition 原封不动交给普通 subagent runtime”；它先经过了自己的一层重组，因此不能把两条路径写成完全等价。至于 teammate 对 `memory` 是否最终与普通 subagent 等价，当前代码证据仍不足以下强结论。

## 7. 作为技术方案，subagent 真正被实现成“可分流、可装配、可恢复的隔离 worker”

把上面的实现重新压成方案，可以得到一个比“命名 prompt”更准确的结构。

第一步是入口分流。主线程先判断这次调用属于普通 subagent、fork、background、worktree、remote 还是 teammate。

第二步是 declaration loading。`loadAgentsDir.ts` 负责把 frontmatter 解析成 `AgentDefinition`，但不直接承担运行期副作用。

第三步是 runtime assembly。`runAgent()` 把 definition、当前 permission/MCP 视图、调用参数和候选工具池收敛成这一次 worker 的实际模型、system prompt、工具面、hooks、skills、MCP client 与 side effects。

第四步是 sidechain isolation。`createSubagentContext()` 给它独立 transcript、独立 query chain 和独立局部执行状态，同时只保留极少数必须回接宿主的全局通道。

第五步是 path specialization。fork 改上下文继承，background 改生命周期，resume 改初始化来源，worktree 改运行环境，teammate 则借用部分 definition 但接入另一套团队运行时。

因此，Claude Code 的 subagent 本质上不是“带名字的 prompt 模板”，而是一个由入口分流、声明解析、工具池计算、运行时装配、sidechain 隔离和路径特化共同成立的隔离执行实例。也正因为这些层被拆开，仓库才能一边复用同一套执行内核，一边把 subagent、fork worker、background agent、resume path 和 teammate 的能力边界维持得足够清楚。
