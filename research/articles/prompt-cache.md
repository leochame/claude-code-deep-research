# Claude Code 的 prompt cache，本质上是一套“稳定请求前缀”约束

这篇文章只回答一个问题：在当前仓库里，Claude Code 为什么没有把 prompt cache 实现成一个独立的“缓存优化功能”，而是把它做成一套请求构造约束。

当前 checkout 能直接确认的，不是 Anthropic 服务端真实 cache key 的完整计算公式，而是 Claude Code 客户端怎样定义一段可复用前缀，怎样在请求发出前主动维持这段前缀的稳定，怎样在 microcompact、fork、resume 这些高风险路径里继续复用它，以及怎样在前缀失稳后做检测、归因和留痕。凡是涉及服务端内部语义的地方，下文都只写到仓库证据能支撑的强度。

## 1. Claude Code 先定义的不是“缓存开关”，而是“哪一段请求必须保持可重复发送”

如果把 prompt cache 当成 API 黑盒能力，最自然的写法会变成“打开缓存，所以请求更快”。但当前仓库里真正被工程化定义出来的对象，不是“是否命中”，而是“哪一段请求前缀会被后续请求反复重发，而且必须尽量保持稳定”。

这段前缀的第一部分是 system prompt 的发送形态，而不是抽象意义上的 system 文本。`src/services/api/claude.ts` 里的 `buildSystemPromptBlocks()` 会把 system prompt 组装成 block，并在启用 prompt cache 时附上 `cache_control`。对应地，`src/services/api/promptCacheBreakDetection.ts` 的 `recordPromptState()` 不只记录 system hash，也单独记录 `cacheControlHash`。这说明客户端判断前缀是否稳定时，看的是最终发送结构，而不是只看 system 文案是否语义相同。

第二部分是工具 schema 及其顺序。`src/tools.ts` 的 `assembleToolPool()` 明确要求 built-in tools 保持连续前缀，MCP tools 作为独立后缀排序；注释直接说明，如果让 MCP tools 插进 built-in 区间，下游 cache keys 会整体变化。也就是说，这里被稳定化的不是“工具集合大体没变”，而是“工具定义在请求中的排列方式也不能乱”。

第三部分是发给 API 的消息线缆形态。`src/utils/messages.ts` 的 `normalizeMessagesForAPI()` 会重排 attachment、剥离 virtual messages、合并连续 user turn，并按 beta 条件移除不合法的 `tool_reference`；随后 `ensureToolResultPairing()` 会补 synthetic `tool_result`、清理 orphaned 或 duplicate `tool_result`，必要时补一个占位 user message，确保 `tool_use -> tool_result` 协议仍然成立。因此，真正参与前缀复用的不是本地 transcript 的原样文本，而是规范化之后的 API 发送形态。

第四部分是前缀边界本身。`src/services/api/claude.ts` 的 `addCacheBreakpoints()` 会强制每个请求只保留一个 message-level `cache_control` marker，并只给 marker 之前的 `tool_result` 增加 `cache_reference`。源码没有暴露服务端对这些字段的内部解释，但客户端层面已经很明确：Claude Code 不只是在重发历史，它还在显式标出“哪一段历史仍然被当作共享前缀”。

因此，在当前仓库里，prompt cache 的基础对象不是抽象的命中率，而是由 system blocks、工具 schema 及其顺序、规范化后的消息形态、唯一 marker，以及围绕历史 `tool_result` 的 `cache_reference` / `cache_edits` 共同组成的一段可复用请求前缀。

## 2. 请求构造层不会假设前缀会自然稳定，而是提前把敏感变量锁住

如果前缀稳定只是偶然结果，代码没必要在请求发出前追踪那么多状态，也没必要把一些会话中途可能翻转的 header、beta、TTL 相关选项刻意锁成稳定形态。当前实现明显不是“先发请求，再看看有没有命中”，而是“先把可能打碎前缀的因素收敛，再发请求”。

最直接的证据就是 `recordPromptState()`。它记录的不是一个模糊的“当前 prompt”，而是 system、tools、tool names、per-tool hashes、model、fast mode、global cache strategy、betas、auto mode、overage、cached microcompact、effort、extra body params 等具体字段。更关键的是，`src/services/api/claude.ts` 在调用它之前会先过滤掉 `defer_loading` tools，因为这些工具不会真正出现在 API prompt 里。如果连这类不会上行的工具也计入快照，后续 break detection 就会把“客户端内部状态变化”误判成“请求前缀变化”。这说明 Claude Code 记录的是实际发送前缀，而不是进程里所有理论上存在的上下文。

同一个文件里，AFK、fast mode、cache editing、1 小时 TTL 等相关开关还会通过 sticky-on latch 被锁成 session-stable。注释直接给出的原因是避免 mid-session toggle 打碎 cache key。更谨慎地说，当前仓库能直接确认 Claude Code 把这些选项视为缓存前缀的敏感变量，并尽量避免它们在一个会话里来回翻转；至于服务端真实 cache key 是否完全按同一组字段计算，仓库没有直接证据。

`addCacheBreakpoints()` 对前缀边界也做同样的显式控制。默认情况下，唯一 marker 会落在最后一条消息上；但在 `skipCacheWrite` 路径里，它会被前移到倒数第二条消息，因为最后那条 fork 尾部消息不应该被继续视为未来会复用的前缀。这里维持稳定的重点不是“marker 永远放最后”，而是“marker 必须落在最后一个仍值得共享的边界点上”。

消息规范化与 tool result 发送策略也属于同一层前缀治理。`normalizeMessagesForAPI()` 与 `ensureToolResultPairing()` 负责把异常 transcript 收束成可以稳定重发的合法协议形态；`src/utils/toolResultStorage.ts` 的 `ContentReplacementState` 注释则直接说明，replacement 决策会跨轮保存，以 preserve prompt cache prefix。换句话说，Claude Code 维护的不只是“这一轮请求合法”，而是“后续轮次仍能沿用同一发送形态”。

所以，请求构造层真正追求的不是“尽量提高 cache hit”，而是“把后续请求继续锚定在同一段前缀和同一种发送结构上”。

## 3. microcompact、fork、resume 之所以属于 prompt-cache 话题，是因为它们最容易打碎前缀

把这些机制放进 prompt cache 主题，最常见的写法是把它们并排列成“相关功能清单”。但从当前实现看，它们之所以需要一起讨论，不是因为它们都和缓存沾边，而是因为压缩、分叉、恢复都会改写历史；如果不额外约束，这些路径最容易把已经建立好的前缀直接打碎。

### 3.1 cached microcompact 维护的是“稳定删除结构”，不是“更短历史”

`src/services/compact/microCompact.ts` 的 `cachedMicrocompactPath()` 有一句关键信号非常明确：它“Does NOT modify local message content”。也就是说，cached microcompact 不直接改本地 transcript，而是生成 `pendingCacheEdits`，并调用 `notifyCacheDeletion()` 提前告诉 break detection，下一次缓存读取下降是预期行为。

真正把这些删除动作变成请求结构的是 `src/services/api/claude.ts` 的 `addCacheBreakpoints()`。它会先重放已经 pinned 的 `cache_edits`，再把本轮新生成的 edits 插入最后一个 user message，然后立刻 `pinCacheEdits()`，最后才给 cached prefix 中的 `tool_result` 增加 `cache_reference`。源码能直接确认这条顺序链。基于这条链，可以做一个受控提炼：`cache_edits` 的关键价值不只是表达“哪些旧结果不必再原样发送”，而是把删除意图固定在一个以后还能原位重发的位置上。

这也是 cached microcompact 与 time-based microcompact 的根本区别。后者会直接改消息正文，因为那时缓存已经冷，不再优先维持原前缀；前者则仍然把“前缀是否可复用”当成第一约束。因此 cached microcompact 不是普通压缩功能的顺手优化，而是 prompt-cache 机制内部的一条特化路径。

### 3.2 fork 复用的是父请求前缀，不是“语义上差不多”的上下文

`src/utils/forkedAgent.ts` 里的 `CacheSafeParams` 注释已经把约束写得很直白：如果 fork 想共享父请求的 prompt cache，`systemPrompt`、`userContext`、`systemContext`、`toolUseContext`、`forkContextMessages` 等参数都必须和父请求一致。同一文件还提醒，thinking config 也是 cache key 的组成因素；如果 fork 通过 `maxOutputTokens` 改掉 budget clamp，就会破坏 cache sharing。

`src/tools/AgentTool/forkSubagent.ts` 把这套约束落实到了构造细节。fork path 不重新生成 system prompt，而是直接复用 `toolUseContext.renderedSystemPrompt`，因为重新渲染即便语义相同，也可能得到字节不同的结果。`buildForkedMessages()` 也不是把父上下文重新摘要一遍，而是保留父 assistant 内容，为每个 `tool_use` 构造完全一致的 placeholder `tool_result`，只把真正 child-specific 的差异压缩到最后一条 directive 文本。这个实现说明，fork 想共享缓存，并不满足于“上下文意思差不多”，而是尽量把差异推迟到共享前缀之后。

### 3.3 resume 和 sidechain transcript 解决的是“恢复后继续按原形发送”

resume fork 继续沿用同一条主线。`src/tools/AgentTool/resumeAgent.ts` 会优先使用 `toolUseContext.renderedSystemPrompt`；注释直接说明这样做是为了保持 `cache-identical prefix`。同一条路径把 `forkContextMessages` 设为 `undefined`，原因不是简单减参，而是 resumed transcript 已经包含原 fork 时继承的父上下文切片；如果再额外补一次，只会制造重复的 `tool_use` IDs，反而破坏前缀稳定。

resume 还会恢复先前的 tool result replacement 决策。`src/utils/toolResultStorage.ts` 的 `reconstructForSubagentResume()` 会结合 resumed transcript 与 sidechain records 重建 `ContentReplacementState`，让恢复后的子链继续沿用原来的 tool-result 发送形态。仓库没有直接证据表明 sidechain transcript 本身就是 cache key 的组成部分，因此这里不能写成已确认事实；但从实现结构可以高可信地判断，它们是 prompt-cache 的支撑层，因为 resume 想继续复用前缀，首先要能恢复“之前是怎样发的”。

## 4. cache break 不是简单的 miss，而是“前缀因素变化 + 缓存读取下降 + 可归因记录”

`src/services/api/promptCacheBreakDetection.ts` 显示，Claude Code 并没有把 prompt cache 做成一个简单的命中统计器。它更像一条排障链：调用前记录潜在变化，调用后确认缓存读取是否显著下降，再把结果归因并写出调试痕迹。

第一阶段发生在调用前。`recordPromptState()` 会把 system、tools、cache-control、model、betas、effort、extra body params 等状态快照下来，与上一轮比较，得到潜在变化集合。这一步只回答“哪些 cache-critical 因素变了”，还不等于已经发生 cache break。

第二阶段发生在响应返回后。`checkResponseForCacheBreak()` 会比较本轮与上一轮的 `cache_read_input_tokens`。只有当相对下降超过 5%，且绝对下降也超过阈值时，事件才会升级成 cache break。于是，在当前实现里，“请求材料发生变化”不是结论；只有“前缀因素变化”和“缓存读取显著下降”同时成立，系统才把它认定为前缀真的被打碎。

第三阶段是归因，而且归因逻辑显然不是单一路径。若 `cacheDeletionsPending` 为真，说明这次下降来自 cached microcompact 主动删除历史，应被记为 expected drop，而不是 break。若 prompt unchanged 但跨过 5 分钟或 1 小时 TTL 窗口，只会被记成 possible TTL expiry。若 prompt unchanged 且未跨 TTL，则会被标成 likely server-side。只有当前缀因素确实变化时，原因才会落到 system prompt changed、tools changed、betas changed、effort changed、extra body params changed 等客户端可观测项上。

最后，这条链会留下可排障的证据。`checkResponseForCacheBreak()` 会发 analytics、写 warn 日志，并在可比较时产出 system prompt 或 tool schema diff。于是，Claude Code 里的 cache break 检测并不是“看到 miss 就报错”，而是把“变化发生在哪、读取降了多少、该归到哪一类原因”串成一套可追踪记录。

## 结论

Claude Code 里的 prompt cache，不适合被理解成一个附属性能开关。当前仓库真正被实现出来的，是一套围绕“稳定请求前缀”展开的工程约束。

这套约束先定义什么进入前缀：system blocks、工具 schema 及其顺序、规范化后的 API 消息形态、唯一 marker，以及围绕历史 `tool_result` 的 `cache_reference` / `cache_edits`；然后在请求发出前通过状态快照、sticky-on latch、消息规范化、边界控制和 replacement state 维持这段前缀的稳定；再把 microcompact、fork、resume 这些最容易改写历史的路径收进同一套 discipline；最后只在“前缀因素变化”和“缓存读取明显下降”同时成立时，才把事件认定为真正的 cache break。

因此，在 Claude Code 里，命中率更像结果。真正被设计和维护的，是请求前缀的可复用性。

## 证据边界

直接证据可以确认：

- system block、工具 schema 及其顺序、规范化后的 API 消息形态、message-level marker、`cache_reference`、`cache_edits` 都进入了客户端可观测的请求构造。
- `recordPromptState()` 与 `checkResponseForCacheBreak()` 组成了“调用前记录变化、调用后用缓存读取下降确认 break”的两阶段链路。
- cached microcompact 不直接修改本地消息，而是通过 `cache_edits` 的生成、插入、pin 和重放来维持缓存友好结构。
- fork / resume 会复用已渲染的 system prompt、保持 cache-safe 参数一致，并恢复既有 replacement 决策，以延续父链前缀。

高可信推断：

- prompt cache 在当前仓库里更像跨模块的前缀稳定 discipline，而不是几个局部优化点的简单拼接。
- `cache_edits` 的关键意义不只是表达删除，而是把删除意图固定成后续请求仍可继续重发的位置稳定结构。
- sidechain transcript 与 `ContentReplacementState` 不是 prompt cache 的主机制，但它们是 fork / resume 继续沿用同一发送形态的支撑层。

暂不能下结论：

- Anthropic 服务端真实 cache key 的完整计算公式。
- 服务端内部如何解释 `cache_reference` / `cache_edits`，以及它们在缓存存储中的精确语义。
- 被标记为 `likely server-side` 的 break，在服务端究竟对应路由、驱逐、计费口径差异还是其他因素。
