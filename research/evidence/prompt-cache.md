# Prompt Cache 证据说明

## 研究范围

本 topic 只研究当前仓库里 Claude Code 怎样把 prompt cache 实现成一套“稳定请求前缀”的构造约束，重点覆盖：

- 请求前缀由哪些客户端可观测材料组成。
- 请求构造层如何显式维持这些材料的稳定性。
- cache break 如何被检测、归因、记录，以及哪些情况不会被升级成 break。
- cached microcompact、fork、resume、sidechain transcript、content replacement state 怎样服务于前缀复用。

不研究：

- Anthropic 服务端真实 cache key 的完整公式。
- 服务端内部如何存储或执行 `cache_reference` / `cache_edits`。
- prompt cache 的通用产品介绍或 API 文档层行为。

## 直接证据

- `src/services/api/claude.ts`
  - `buildSystemPromptBlocks()` 把 system prompt 组装成 block，并附加 `cache_control`。
  - `should1hCacheTTL()`、AFK/fast-mode/cache-editing 相关 sticky-on latch 逻辑，说明 TTL 与 beta header 被显式稳定化，避免中途翻转打碎 cache key。
  - 调用 `recordPromptState()` 前会过滤掉 `defer_loading` tools，注释明确说这些工具不会进入实际 prompt，纳入 break 检测会造成误报。
  - `addCacheBreakpoints()` 强制每个请求只有一个 message-level `cache_control` marker；`skipCacheWrite` 时将 marker 前移到倒数第二条消息。
  - `addCacheBreakpoints()` 会先重放 `pinnedEdits`，再把本轮新的 `cache_edits` 插入最后一个 user message，并立刻 `pinCacheEdits()`；之后再为 cached prefix 中的 `tool_result` 增加 `cache_reference`。

- `src/services/api/promptCacheBreakDetection.ts`
  - `recordPromptState()` 记录 system、tools、cache-control hash、tool names、per-tool hashes、model、fast mode、global cache strategy、betas、auto mode、overage、cached MC、effort、extra body params 等状态。
  - `checkResponseForCacheBreak()` 只有在 `cache_read_input_tokens` 相比上一轮下降超过 5%，且绝对下降超过阈值时才判定 break。
  - `checkResponseForCacheBreak()` 对以下情况明确不升级为 break：下降不足阈值；`cacheDeletionsPending` 为真时的 expected drop；prompt unchanged 但跨过 TTL 时间窗时仅写为 possible TTL expiry；prompt unchanged 且未跨 TTL 时写为 likely server-side。
  - `notifyCacheDeletion()` 专门把 cached microcompact 引起的缓存读取下降标记为 expected。

- `src/services/compact/microCompact.ts`
  - `cachedMicrocompactPath()` 明确写着“Does NOT modify local message content”；它只生成 `pendingCacheEdits`，并在下一次 API 调用时由 API 层插入。
  - `consumePendingCacheEdits()` 会取走本轮新 edits；`getPinnedCacheEdits()` / `pinCacheEdits()` 维护已固定位置的 edits 块。
  - `cachedMicrocompactPath()` 在触发删除后调用 `notifyCacheDeletion()`，说明它被视为 prompt-cache 路径的一部分，而非普通压缩。
  - time-based microcompact 则直接改消息内容，前提是缓存已冷，不再尝试维持原前缀。

- `src/tools.ts`
  - `assembleToolPool()` 的注释明确说明 built-ins 要保持连续前缀，MCP tools 作为独立后缀排序，以维持 prompt-cache stability，避免 MCP tool 插入 built-in 区间导致 downstream cache keys 变化。

- `src/utils/messages.ts`
  - `normalizeMessagesForAPI()` 会重排 attachment、剥离 virtual messages、合并连续 user turn、根据 tool-search beta 情况剥离不合法 `tool_reference`，并在特定情形下注入或迁移 turn-boundary 文本。
  - `ensureToolResultPairing()` 会补 synthetic `tool_result`、去除 orphaned/duplicate tool results、必要时补占位 user message，以维持合法的 tool protocol 与 role alternation。

- `src/utils/toolResultStorage.ts`
  - `ContentReplacementState` 的注释直接说明它跨轮保存 replacement 决策是为了 preserve prompt cache prefix。
  - `cloneContentReplacementState()` 和 `reconstructForSubagentResume()` 都明确把“让 fork / resume 后继续做相同 replacement 决策”当作目标。

- `src/utils/forkedAgent.ts`
  - `CacheSafeParams` 注释直接写明，这些参数必须与父请求一致，才能共享父 prompt cache；其中包括 `systemPrompt`、`userContext`、`systemContext`、`toolUseContext`、`forkContextMessages`。
  - 同一文件还明确提醒，thinking config 也是 cache key 组成部分，fork 若通过 `maxOutputTokens` 改掉 budget clamp，会破坏 cache sharing。
  - `runForkedAgent()` 会把 `forkContextMessages` 与子 prompt 拼成初始消息，并通过 `recordSidechainTranscript()` 记录 sidechain transcript。

- `src/tools/AgentTool/forkSubagent.ts`
  - `FORK_AGENT` 注释说明 fork path 不重新计算 system prompt，而是复用 `toolUseContext.renderedSystemPrompt`，因为重建可能生成不同字节并 bust prompt cache。
  - `buildForkedMessages()` 明确保留父 assistant 的完整内容，为每个 `tool_use` 构造完全相同的 placeholder `tool_result`，只让最后的 directive 文本成为 child-specific 差异。

- `src/tools/AgentTool/resumeAgent.ts`
  - resume fork 时优先使用 `toolUseContext.renderedSystemPrompt`，注释直接写着这样做是为了保持 cache-identical prefix。
  - resume 时把 `forkContextMessages` 设为 `undefined`，注释说明 transcript 已经包含原 fork 时继承的父上下文切片，重复提供会制造重复 `tool_use` IDs。
  - `reconstructForSubagentResume()` 被用于恢复 replacement state，使 resume 后继续沿用原来的 tool-result 发送形态。

## 高可信推断

- prompt cache 在当前仓库里更像跨模块的请求前缀 discipline，而不是局部优化开关。这个判断不是某个单点注释直说的结论，而是来自多个模块的共同结构：工具排序、header latch、break detection、cached microcompact、fork/resume 都围绕“让请求前缀稳定复用”组织。
- `cache_edits` 的关键价值不是“删除了哪些 tool result”，而是“这些删除引用会以稳定的位置和结构被反复发送”。源码直接证据能确认其插入、pin、重放流程；把这种流程概括为“位置稳定机制”属于受控提炼。
- sidechain transcript 与 content replacement state 本身不是 prompt cache 的主机制，而是支撑层。源码直接能确认它们负责记录与恢复；把它们归纳为“为了恢复同一发送形态而存在的支撑层”属于高可信推断。
- break detection 的设计目标更接近工程排障而非 hit/miss 统计。源码直接能确认它有前后两阶段、归因字符串、analytics 事件和 diff 文件；将其概括为“面向排障的归因链”属于受控提炼。

## 暂不能下结论

- 服务端真实 cache key 的完整计算公式。`CacheSafeParams` 的注释列出了客户端认为重要的组成部分，但仓库里没有服务端实现，不能把这当成完整且最终的 cache key 公式。
- 服务端内部如何解释 `cache_reference` / `cache_edits`，以及它们在缓存存储中的精确语义。客户端只能确认自己如何发送这些结构。
- `addCacheBreakpoints()`、`assembleToolPool()` 等注释里提到的服务端策略，在所有模型、所有 provider、所有部署环境中是否都完全一致。当前 checkout 只能确认 Claude Code 客户端按这些假设构造请求。
- prompt unchanged 但被归类为 `likely server-side` 的 break，具体是路由、驱逐、计费口径差异还是其他服务端因素，仓库里没有进一步证据。
