# Topic
subagents

## Theme
研究 Claude Code 的 subagents。这里的主题不应停留在“subagent 是什么”的概念说明，而是要回答：主线程如何通过 `AgentTool` 生成一个真正运行中的 subagent，agent definition 里的声明式配置又是如何落到运行时，最终形成一个具备独立上下文、独立工具池与独立权限边界的 worker。

这篇研究还要把 `subagent`、`fork worker`、`background agent`、`resume path`、`teammate` 这些相近但并不相同的执行形态拆开，解释它们在源码里共享了哪些基础设施，又分别在哪些地方分叉。重点不是做术语罗列，而是梳理“生成路径、运行时装配、能力边界、恢复链路、协作限制”这五条主线。

## Core Question
Claude Code 里的 subagent，本质上是不是一个“带名字的 prompt 模板”？还是一个由 `AgentTool`、`runAgent`、`createSubagentContext`、tool pool 过滤器、session storage 与 sidechain transcript 共同装配出来的隔离执行实例？

## Research Focus
1. `AgentTool` 怎样从一次 tool call 生成一个 subagent 执行实例。
2. subagent 的 system prompt、model、memory、hooks、MCP servers、skills 如何从 agent definition 落到运行时。
3. subagent 的工具池如何计算：默认继承什么、`tools` allowlist 与 `disallowedTools` denylist 如何组合、框架还会额外剔除哪些工具。
4. `Agent(worker, researcher)` 这类“允许再生成哪些 agent”的限制在源码里如何解析、传播与约束。
5. subagent 与 fork path、resume path、background path、worktree/remote isolation 的关系分别是什么。
6. subagent 真正拥有哪些能力，哪些能力只属于 teammate。
7. teammate 借用 subagent definition 时，哪些 frontmatter 生效，哪些不会生效，以及为什么源码会得出和官方文档一致的结论。

## Suggested Structure
### 1. Entry Point: AgentTool Does Not “Describe” a Subagent, It Instantiates One
- 解释 `AgentTool.call()` 如何区分普通 subagent、fork path、teammate spawn、background launch、remote/worktree isolation。
- 说明一次 tool call 至少要决定三件事：选哪个 agent definition、走哪条执行路径、给这个 worker 什么运行时上下文与工具池。
- 明确“subagent”在实现上首先是一个 execution path，而不是一个静态类型。

### 2. From Agent Definition to Runtime
- 追踪 `loadAgentsDir` 如何解析 frontmatter：`tools`、`disallowedTools`、`model`、`permissionMode`、`mcpServers`、`hooks`、`skills`、`memory`、`background`、`isolation`。
- 追踪 `runAgent` 如何把这些字段落实为运行时行为：构建 system prompt、预加载 skills、注册 frontmatter hooks、初始化 agent-specific MCP servers、注入 memory prompt、解析最终 model。
- 区分“agent definition 提供声明”和“runAgent 做执行时装配”这两层责任。

### 3. Tool Pool Is a Computed Runtime Artifact
- 先写 worker 的原始工具池如何得到：`assembleToolPool` 基于 worker 自己的 permission mode 和当前 MCP 工具重新计算，而不是简单复用父 agent 的限制结果。
- 再写 agent 级过滤如何发生：`filterToolsForAgent` 先做框架级剔除，`resolveAgentTools` 再叠加 `tools` allowlist 与 `disallowedTools` denylist。
- 单独解释哪些工具会被框架额外剔除：例如 async agent 默认不能拥有的工具、所有 agent 都不能直接拥有的工具、custom agent 额外受限的工具。
- 把“工具池是运行时交集，不是单一 frontmatter 结果”作为这节结论。

### 4. Agent-of-Agents Restrictions
- 解释 `Agent(worker, researcher)` 这类约束不是 UI 文案，而是 `resolveAgentTools` 从 `Agent(...)` spec 中解析出 `allowedAgentTypes`，再由主线程与请求层一路传播。
- 说明这种限制只约束“还能再生成哪些 agent”，不等于给子 agent 一个新的 agent definition 集合。
- 结合 deny rule 再写一层：`Agent(x)` allowlist 与 permission rule 里的 `Agent(foo)` denylist 是两套会在运行时叠加的约束。

### 5. Subagent Context: Independent, but Not a Teammate
- 解释 `createSubagentContext` 如何创建隔离上下文：新 `agentId`、新 messages、克隆 file state、默认 no-op 的 UI/state 回调、独立 query chain。
- 说明 subagent 拥有独立 transcript、独立 tool execution、独立 permission behavior，但并不拥有 team mailbox、task-list coordination、跨 agent 直接通信等 teammate 能力。
- 强调“独立 context”不等于“多 agent 协作网络中的平等节点”。

### 6. Fork, Background, Resume: They Reuse the Same Core, but for Different Reasons
- fork path：强调它的目标是共享父上下文与 prompt cache 前缀，因而会继承父 system prompt、父工具定义与 sidechain prefix。
- background path：强调它主要改变的是生命周期与交互方式，agent 继续运行但转入 task/notification 体系。
- resume path：强调它是从 sidechain transcript 和 metadata 重建 subagent，而不是重新新建一个“同名 agent”。
- worktree/remote isolation：写清楚这是运行环境隔离层，不等于新的 agent 类型。

### 7. Teammate Reuses Some Agent Definition Fields, but It Is Not the Same Loading Path
- 解释 teammate 也可能带 `agent_type`，但这条路径不会完整走 subagent 的 runtime 装配链。
- 重点比较 teammate 借用 definition 时真正生效的字段：正文 prompt、`tools`、`model`。
- 重点比较不会生效的字段：`skills`、`mcpServers`，以及前者不会触发 preload、后者不会触发 agent-specific MCP init。
- 如果源码证据足够，再补充 hooks/memory 在 teammate 路径上的处理差异，避免把“复用 definition”误写成“完全等价于 subagent”。

### 8. Official Docs and Source Code Converge on the Same Boundary
- 用官方文档确认 subagent 与 teammate 的边界：subagent 有独立 context、工具和权限，但不能像 team teammate 那样直接互相通信。
- 用官方文档确认 teammate 借用 subagent definition 时，`skills` 和 `mcpServers` 不生效。
- 再回到源码证明这些结论不是文档口径，而是由不同 runtime path 决定的结果。

## Writing Goal
最终文章应把 `subagent` 写成一个“运行时装配机制”而不是一个“概念名词表项”。读者看完后应该能回答三件事：

1. 一次 `AgentTool` 调用究竟如何长成一个 subagent。
2. 为什么看起来都叫“agent”，但 subagent、fork worker、background agent、teammate 在能力和边界上并不相同。
3. 为什么 teammate 虽然能借用 subagent definition，却不能被简单视为“另一种 subagent”。
