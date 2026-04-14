# Subagents 证据说明

## 研究范围

本文只覆盖当前仓库里由 `AgentTool` 触发的 subagent 运行时装配机制，重点包括：

- `AgentTool.call()` 如何在普通 subagent、fork path、background path、teammate path、worktree/remote isolation 之间分流。
- `loadAgentsDir.ts` 如何把 agent frontmatter 解析成 `AgentDefinition`。
- `runAgent.ts` 如何把 definition 落成运行时行为，包括 model、permission view、system prompt、hooks、skills、agent-specific MCP、transcript 与上下文隔离。
- `assembleToolPool`、`filterToolsForAgent`、`resolveAgentTools` 如何共同决定 subagent 的工具池。
- `resumeAgent.ts` 如何基于 sidechain transcript 与 metadata 恢复后台 subagent。
- in-process teammate 路径如何借用一部分 agent definition，以及它没有走哪些 subagent 装配步骤。

不覆盖：

- team runtime 的 mailbox、task list、pane backend、tmux/iTerm2 协作细节；这些属于 `agents-team` topic。
- 远程 CCR session 内部执行细节；当前 topic 只讨论 `AgentTool` 何时把请求转交 remote path。

## 直接证据

- `src/tools/AgentTool/AgentTool.tsx`
  - `call()` 先分支 `team_name + name` 到 `spawnTeammate()`，再处理 fork path、普通 subagent、background、worktree 与 remote isolation。
  - 普通 subagent 在进入 `runAgent()` 前，会用 worker 自己的 permission mode 调 `assembleToolPool(...)` 重新计算 `workerTools`。
  - fork path 传入 `availableTools: toolUseContext.options.tools` 并设置 `useExactTools: true`，同时把父消息 `toolUseContext.messages` 作为 `forkContextMessages` 传下去。
  - worktree path 在调用 `runAgent()` 前创建独立 worktree，并把 `worktreePath` 写入运行参数；remote isolation 则直接注册 remote task 并返回，不再走本地 `runAgent()`。

- `src/tools/AgentTool/loadAgentsDir.ts`
  - `parseAgentFromJson()` 和 `parseAgentFromMarkdown()` 会把 `tools`、`disallowedTools`、`model`、`effort`、`permissionMode`、`mcpServers`、`hooks`、`skills`、`initialPrompt`、`memory`、`background`、`isolation` 等字段落到 `AgentDefinition`。
  - 当 auto-memory 打开时，definition 解析阶段会为 `memory` agent 补进 `Read/Edit/Write` 工具，并把 memory prompt 拼进 `getSystemPrompt()` 返回值。
  - `hooks` 在这一层只做结构解析；`mcpServers` 在这一层只保留配置；`skills` 在这一层只保留名字列表。

- `src/tools/AgentTool/runAgent.ts`
  - `getAgentModel(...)` 在运行时解析最终模型。
  - `agentGetAppState()` 会在运行时派生 agent 的 permission view：可覆盖 permission mode、给异步 agent 设置 `shouldAvoidPermissionPrompts`、在允许弹框的异步场景设置 `awaitAutomatedChecksBeforeDialog`，并在传入 `allowedTools` 时重写 session allow rules。
  - `resolveAgentTools(...)` 在运行时从 `availableTools` 计算 agent 最终工具；若 `useExactTools` 为真，则直接使用传入工具而不再过滤。
  - `executeSubagentStartHooks(...)`、`registerFrontmatterHooks(...)`、skills preload、`initializeAgentMcpServers(...)` 都发生在 `runAgent()` 中，而不是 definition 解析阶段。
  - `initializeAgentMcpServers()` 只在 agent 定义包含 `mcpServers` 时连接新增 MCP client，并在 `finally` 中清理新建 client。
  - `runAgent()` 调 `createSubagentContext(...)` 生成子上下文，并用 `recordSidechainTranscript(...)`、`writeAgentMetadata(...)` 持续记录 transcript 与 metadata。

- `src/tools/AgentTool/agentToolUtils.ts`
  - `filterToolsForAgent()` 先施加框架级禁用：`ALL_AGENT_DISALLOWED_TOOLS`、`CUSTOM_AGENT_DISALLOWED_TOOLS`、`ASYNC_AGENT_ALLOWED_TOOLS`，并给 in-process teammate async 路径留出少数特例工具。
  - `resolveAgentTools()` 再处理 definition 自己的 `disallowedTools` 和 `tools`；若 `tools` 内包含 `Agent(worker, researcher)` 这类 spec，还会解析出 `allowedAgentTypes` 元数据。

- `src/utils/forkedAgent.ts`
  - `createSubagentContext()` 默认克隆 `readFileState`，新建 `agentId`、`queryTracking.chainId` 和消息数组，并把大多数状态变更回调设为 no-op。
  - 它仍然保留 `setAppStateForTasks` 指向 root store，用于后台任务注册与清理。
  - 它默认复制或重建 `contentReplacementState`，说明子线程并不是完全空白上下文，而是会保留一部分与 transcript 一致性相关的运行状态。

- `src/tools/AgentTool/resumeAgent.ts`
  - `resumeAgentBackground()` 会先读取 `getAgentTranscript(...)` 和 `readAgentMetadata(...)`，再用 `reconstructForSubagentResume(...)` 重建 replacement state。
  - 它根据 metadata 中的 `agentType` 选择恢复哪个 agent，并重新调用 `runAgent()`；fork resume 还会专门重建父 system prompt，并继续使用 `useExactTools: true`。

- `src/tools/shared/spawnMultiAgent.ts` 与 `src/utils/swarm/inProcessRunner.ts`
  - in-process teammate 路径只在 `agent_type` 存在且命中 custom agent 时，把 definition 作为 `agentDefinition` 传给 teammate runner。
  - teammate runner 会把 custom prompt 追加到 teammate system prompt，把 custom `tools` 与 team/task 工具并在一起，并把 custom `model` 作为 fallback。
  - teammate runner 自己构造 `resolvedAgentDefinition`，其中 `permissionMode` 被显式写成 `'default'`。
  - 当前 teammate runner 直接调用 `runAgent()`，但没有调用 `registerFrontmatterHooks()`、skills preload 或 `initializeAgentMcpServers()` 这套“把 agentDefinition 原样交给 runAgent”的路径；它传入的是一份自行重组后的 definition。

## 高可信推断

- subagent 在实现上首先是一条 execution path，而不是静态 definition 本身。直接证据是 `AgentTool.call()` 先做分流，再决定是否进入 `runAgent()`。
- “definition 层”与“运行时层”是刻意分开的两层职责。`loadAgentsDir.ts` 负责把 frontmatter 保存为声明，`runAgent.ts` 负责把其中一部分字段转成运行时副作用。
- subagent 的最终工具池是三层约束的交集：
  - `assembleToolPool` 决定 worker 在当前 permission/MCP 视图下理论上能看到哪些工具。
  - `filterToolsForAgent` 决定框架默认不让 agent 拿哪些工具。
  - `resolveAgentTools` 再把 definition 的 allowlist/denylist 叠加到框架允许范围之内。
- `Agent(worker, researcher)` 这类 spec 约束的是“还能再生成哪些 agent”，而不是普通工具名过滤；其证据是 `resolveAgentTools()` 把它单独解析成 `allowedAgentTypes` 元数据。
- subagent 的隔离重点是执行上下文载体，而不是整个协作系统。直接证据是 `createSubagentContext()` 生成独立消息、query chain、agentId，并清空大多数 UI/state callback；同时 `runAgent()` 的结果仍旧作为 `AgentTool` 调用的一部分向父线程回传。
- fork、background、resume、worktree 复用的是同一套 subagent 内核，但各自改动的层不同：fork 偏向前缀与上下文继承，background 偏向生命周期，resume 偏向初始化来源，worktree 偏向运行环境。
- teammate 可以借用一部分 agent definition 数据源，但它不是“完整走了一遍 subagent runtime”。直接证据是 in-process teammate 先把 custom definition 重组为 `resolvedAgentDefinition`，再进入自己的 runner 循环；由此可高可信推断它与普通 subagent 共享底层 `runAgent()`，但不共享完整的装配前置步骤。

## 暂不能下结论

- 不能仅凭当前代码确认 teammate 对 `memory` 的支持是否与普通 subagent 等价。当前只能直接确认 custom prompt 可能已包含 memory prompt，且 teammate runner 会记录 memory loaded 埋点；但这不足以证明 teammate 完整复用了 subagent 的 memory 语义。
- 不能仅凭当前 topic 范围确认 tmux / split-pane teammate 与 in-process teammate 在 custom agent definition 支持上是否完全一致；当前直接证据主要落在 in-process 路径。
- 不能把 remote isolation 写成“远端也复用了与本地等价的 subagent 内核”。当前仓库对本 topic 足够直接的证据，只能支持“`AgentTool` 在 remote isolation 时改走另一条远程注册路径”。
- 不能把 resume 的所有内部设计理由写成源码明说。当前能直接确认的是“读取 transcript + metadata 后重进 `runAgent()`”；至于它为何被设计成这种恢复方式，只能做受控提炼。
