# Claude Code 的 prompt cache，实际实现是一套“稳定请求前缀”约束

这篇文章只回答一个问题：在当前仓库里，Claude Code 怎样把 prompt cache 做成一套请求构造约束，而不是一个独立的“缓存优化功能”。

从代码能直接确认的事实看，客户端真正维护的不是抽象的 hit rate，而是“下一次请求还能不能继续复用前一轮已经发过的那段前缀”。这段前缀不是只有 system prompt。它同时包含 system block 上的 `cache_control`、工具定义的排列方式、消息在发往 API 前被规范化后的 wire shape、唯一的 message-level cache marker，以及围绕历史 `tool_result` 追加的 `cache_reference` 和 `cache_edits`。同一个 topic 里之所以会出现 cached microcompact、fork、resume、sidechain transcript 和 break detection，不是因为它们都“和缓存有关”，而是因为它们都在处理同一件事：怎样让这段前缀继续稳定，或者怎样判断它已经不再稳定。

本文只讨论客户端可证实的实现。当前 checkout 可以证明 Claude Code 如何构造、维持、检测这段前缀；但不能证明 Anthropic 服务端真实 cache key 的完整公式，也不能证明服务端内部如何解释 `cache_reference` 或 `cache_edits`。

## 1. prompt cache 在这里先被定义成“哪些请求材料必须稳定重发”

如果这个机制只是“给 system prompt 开缓存”，当前实现不会把这么多请求材料一起纳入约束。Claude Code 实际上先在请求构造层回答了“什么算可复用前缀”，然后才围绕它追求 cache hit。

第一部分是 system prompt 自身，以及 system block 的缓存元数据。`src/services/api/claude.ts` 里的 `buildSystemPromptBlocks()` 会把 system prompt 组装成 API block，并按条件附上 `cache_control`；`recordPromptState()` 又会同时记录剥离后的 system 内容和单独的 `cacheControlHash`。这说明在客户端视角里，真正 cache-critical 的不是“可见文案”，而是完整的 system block 形态，包括 TTL 和 scope 之类的缓存控制信息。

第二部分是工具定义，而且不只是“有哪些工具”，还包括它们在前缀里的顺序。`src/tools.ts` 的 `assembleToolPool()` 明确把 built-in tools 保持为连续前缀，再把 MCP tools 排到后缀。注释直接解释原因：服务端会在 prefix-matched built-in tool 之后设置全局 cache breakpoint；如果让 MCP tool 插进 built-in 区间，后面的 cache key 会整体变化。也就是说，工具池在这里不是普通配置集合，而是前缀的一部分。

第三部分是 API 真正看到的消息形态。`src/utils/messages.ts` 的 `normalizeMessagesForAPI()` 不会原样发送本地 transcript，而是先做 API 侧的结构归一化：附件重排、virtual message 剥离、连续 user turn 合并、无效 `tool_reference` 清理、必要时补 turn-boundary 文本。紧接着，`ensureToolResultPairing()` 继续修复协议合法性，处理缺失或重复的 `tool_use` / `tool_result` 配对，必要时补 synthetic `tool_result` 或占位 user message。对 prompt cache 来说，真正被重发的不是“本地消息历史”，而是这套规范化之后的请求载荷。

第四部分是前缀边界的显式标记。`addCacheBreakpoints()` 会保证每个请求只有一个 message-level `cache_control` marker，并且只给 marker 之前的 `tool_result` 增加 `cache_reference`。这相当于客户端显式划出“哪一段历史仍然被当成共享前缀”。如果 cached microcompact 产出了 `cache_edits`，它们也会被插回消息内容并在后续调用里继续重发，所以“可复用前缀”不是模糊概念，而是一段带有明确边界和附加结构的请求前半段。

因此，这个机制最先实现的不是“缓存命中率统计”，而是“哪些请求材料必须以后继续长得一样”。命中率只是这套约束成立后的结果。

## 2. 客户端会主动维持这段前缀稳定，而不是假设它自然不变

当前 topic 的重点不是“缓存能省多少 token”，而是 Claude Code 怎样显式减少前缀抖动。仓库里的关键实现不是一个 cache 开关，而是一组主动稳定请求形态的构造规则。

最直接的证据是 `recordPromptState()` 记录的内容远不止 prompt 文本。它会在调用前保存 system、tool schema、tool names、per-tool hashes、`cacheControlHash`、model、fast mode、global cache strategy、betas、auto mode、overage、cached microcompact header、effort 和 extra body params。`claude.ts` 在调用前还会先过滤掉带 `defer_loading` 的 tools，因为 API 会把这些定义从实际 prompt 中剥掉；如果仍把它们纳入快照，break detection 就会把“不在真实请求里”的变化误报成前缀破裂。这里的设计重点很明确：系统追踪的是实际发送出去的前缀，而不是进程内理论上存在的所有状态。

同一层还会把一些本来可能在会话中途翻转的开关锁成稳定值。`claude.ts` 里的 AFK、fast mode、cache editing 和 1 小时 TTL 相关逻辑都采用 sticky-on latch。注释写得很直接，这么做是为了避免 mid-session toggle 改掉服务端 cache key。换句话说，Claude Code 不把这些动态参数当成“用户本来就不太会改”的偶然稳定项，而是显式把它们变成会话内持续一致的请求参数。

连 cache marker 放在哪里，也是一个稳定前缀的构造问题。`addCacheBreakpoints()` 默认把唯一 marker 放在最后一条消息；但当 fork 走 `skipCacheWrite` 路径时，会把 marker 前移到倒数第二条消息，因为 fork 的最后那条尾部消息不应该被写成未来还要共享的前缀。这里维护的不是“marker 一律放尾部”，而是“marker 必须落在最后一个仍然值得共享的位置”。

工具定义和消息规范化之外，历史 `tool_result` 的发送形态也被刻意稳定化，但这里要控制表述强度。源码没有直接写“设计中心就是 tool_result 形态稳定”，更稳妥的结论是：多个模块都在避免历史 `tool_result` 以后每一轮换一种发法。

这件事首先体现在 API 规范化阶段。`normalizeMessagesForAPI()` 和 `ensureToolResultPairing()` 会把历史消息修成单一、合法、可重复发送的协议形态，避免 resume、合并、异常中断之后出现另一种 wire shape。其次体现在 `src/utils/toolResultStorage.ts` 的 `ContentReplacementState`。它不是普通压缩状态，而是跨轮保存内容替换决策。`cloneContentReplacementState()` 的注释直接说明：cache-sharing fork 必须继承与父链相同的 replacement state，这样 `enforceToolResultBudget` 才会做出 same wire prefix。再往后，`reconstructForSubagentResume()` 会用 sidechain transcript 和 replacement records 恢复这份状态，让 resume 后继续沿用原来的发送决策。

据此更稳妥的写法是：Claude Code 并不是只在“保留 system prompt 不变”，而是在请求构造层尽量让整段前缀都继续长成同一种 API 形态，其中历史 `tool_result` 的发送方式是一个被专门保护的敏感部分。这一归纳来自多个模块的共同结构，属于高可信推断，不应写成源码已经明说的设计宣言。

## 3. cached microcompact、fork 与 resume，都是在特殊路径里继续守住同一段前缀

进入压缩、分叉和恢复路径之后，最容易发生的不是“功能失败”，而是前缀被无意改写。当前仓库把这些路径都做成了 prompt-cache 约束的一部分。

### 3.1 cached microcompact 不是直接改历史，而是把“删除意图”固定进前缀

如果把 cached microcompact 理解成普通压缩，很容易写偏。`src/services/compact/microCompact.ts` 里的 `cachedMicrocompactPath()` 注释明确写着，这条路径“Does NOT modify local message content”。它只识别哪些旧 `tool_result` 可以被移出缓存前缀，生成 `pendingCacheEdits`，然后交给 API 层在后续请求里追加 `cache_edits` 与 `cache_reference`。同时它还会调用 `notifyCacheDeletion()`，告诉 break detection：下一轮 `cache_read_input_tokens` 下降是预期现象。

真正关键的是 `claude.ts` 中 `addCacheBreakpoints()` 的插入顺序。它会先重放所有已 pin 的历史 `cache_edits`，再把本轮新的 edits 插入最后一个 user message，并立即 `pinCacheEdits()`，保证这些删除描述以后仍在同一位置被重发。之后它才给 cached prefix 内的 `tool_result` 添加 `cache_reference`。这套顺序说明，客户端并不把 `cache_edits` 当成一次性的压缩补丁，而是把它们当成后续请求前缀的一部分来维持位置稳定。

源码能直接证明插入、pin、重放和“先 edits 后 references”的流程；据此可以做高可信推断：`cache_edits` 的关键价值不只是表达“哪些结果被删掉”，而是把删除意图本身也变成一个可稳定重发的结构。相应地，time-based microcompact 才会选择直接改本地消息，因为那条路径默认缓存已经冷掉，不再追求保住原前缀。

### 3.2 fork 的重点不是复制语义，而是复制 cache-safe 前缀

fork 被纳入这个 topic，也不是因为它是“多 agent 功能”的一部分，而是因为子链一旦启动，就必须回答：它的第一批请求能不能继续共享父链已经稳定下来的前缀。

`src/utils/forkedAgent.ts` 里的 `CacheSafeParams` 直接把这件事写明了。注释说这些参数必须与父请求一致，fork 才能 share the parent's prompt cache；其中包括 `systemPrompt`、`userContext`、`systemContext`、`toolUseContext` 和 `forkContextMessages`。同一文件还明确提醒，thinking config 也是 cache key 的组成部分，所以如果 fork 通过 `maxOutputTokens` 改动 budget clamp，就会破坏 cache sharing。这里的约束对象不是“子 agent 语义上差不多”，而是“子请求在 cache-critical 维度上尽量字节一致”。

`src/tools/AgentTool/forkSubagent.ts` 则把这种一致性落实成具体构造。`FORK_AGENT` 的注释解释，fork path 不重新计算 system prompt，而是复用 `toolUseContext.renderedSystemPrompt`，因为重新调用 `getSystemPrompt()` 可能得到语义相同但字节不同的结果，从而 bust prompt cache。`buildForkedMessages()` 也不是做摘要，而是保留父 assistant 的完整内容，为每个 `tool_use` 生成完全相同的 placeholder `tool_result`，只让最后的 directive 文本成为 child-specific 差异。它的设计取舍很清楚：把变化尽量压到共享前缀之后。

### 3.3 resume 与 sidechain transcript，解决的是“恢复后仍按原来的发法继续”

resume 路径沿用的是同一原则。`src/tools/AgentTool/resumeAgent.ts` 在恢复 fork agent 时优先传入父链已经渲染好的 system prompt，注释直接写着这是为了保持 `cache-identical prefix`。同一个路径还会把 `forkContextMessages` 设为 `undefined`，因为 transcript 已经包含 fork 时继承的父上下文切片，再重复提供只会制造重复的 `tool_use` ID，反而破坏前缀。

与此同时，resume 不只是恢复消息文本，还会恢复内容替换决策。`reconstructForSubagentResume()` 会基于 sidechain transcript 里的 `contentReplacements` 重建 `ContentReplacementState`，让恢复后的子链继续沿用之前对历史 `tool_result` 的处理方式。sidechain transcript 因而不是 prompt cache 的主机制，但它确实承担了支撑作用：它保存的是 fork 之后继续恢复同一发送形态所需的上下文与替换记录。把它概括为“前缀复用的支撑层”是高可信推断；把它直接等同于 cache key 本身则超出了证据边界。

## 4. cache break detection 检测的不是“命中率低了”，而是“这段前缀何时真的被打碎”

如果 prompt cache 的主要目标只是做 hit/miss 统计，`src/services/api/promptCacheBreakDetection.ts` 不需要前后两阶段，也不需要把归因和证据留到 analytics、diff 文件和 warn 日志里。当前实现更像一条排障链，用来回答“前缀哪里变了、是否真的导致缓存读取下降、这个判断最后怎样被记录”。

第一阶段发生在请求发出前。`recordPromptState()` 会把本次调用的 cache-critical 快照记录下来，并计算 `pendingChanges`。它不仅比较 system 和 tool schema，还比较 model、fast mode、global cache strategy、betas、auto mode、overage、cached microcompact header、effort 和 extra body params。也就是说，系统先把“前缀有哪些变化”记下来，而不是等 miss 之后再猜。

第二阶段发生在响应回来后。`checkResponseForCacheBreak()` 会比较本轮和上一轮的 `cache_read_input_tokens`，只有当读取量相对下降超过 5%，并且绝对下降也超过阈值时，才把这次调用升级成 break。字段变化本身不自动等于 break；它必须伴随可观测的缓存读取下降。这一步把“请求形态变了”和“前缀复用真的被打碎了”分成了两层判断。

归因逻辑也体现出同样的边界控制。如果 `cacheDeletionsPending` 为真，说明 cached microcompact 刚刚主动发送过 `cache_edits`，这次 cache read 下降会被记成 expected drop，不升级为 break。若 prompt unchanged 但跨过 5 分钟或 1 小时 TTL 窗口，系统只写成 `possible 5min TTL expiry` 或 `possible 1h TTL expiry`；若 prompt unchanged 且未跨 TTL，则只写成 `likely server-side`。这说明实现明确区分了三类情况：客户端能直接确认的变化、只能高可信推断的 TTL 类解释，以及仓库里无法进一步确认的服务端原因。

更重要的是，break 判断不是停留在一条临时日志里。`checkResponseForCacheBreak()` 会发出 `tengu_prompt_cache_break` analytics 事件，把变化类型、tool 增删、时间窗和 token 读数等信息打出去；如果有可 diff 的前后内容，`writeCacheBreakDiff()` 会把 system prompt 和 tool schema 的差异写到临时 diff 文件；同时它还会生成一条 `[PROMPT CACHE BREAK] ...` 的 warn 级摘要日志，把 reason、source、call number、前后 token 值和 diff 路径串起来。于是 break detection 在这里不是“看到 miss 了”，而是“围绕前缀稳定性做验证、归因并保留复盘材料”。

## 结论

Claude Code 里的 prompt cache，更准确的理解方式不是“打开了一个缓存优化”，而是“客户端持续维护一段可复用的请求前缀”。

这段前缀由 system block、`cache_control`、工具定义顺序、消息规范化后的 wire shape、唯一 marker、历史 `tool_result` 的稳定发送形态，以及 `cache_reference` / `cache_edits` 等结构共同组成。请求构造层会通过工具排序、消息规范化、状态快照、sticky-on latch 和 marker 策略主动维持它；cached microcompact、fork、resume 与 sidechain transcript 则负责在特殊路径里继续沿用它；break detection 最后再围绕“这段前缀是否真的被打碎”做观测、归因和记录。

所以，命中率在这里更像结果指标，而不是设计中心。当前仓库真正被工程化实现出来的，是“让下一轮请求继续复用上一轮前缀”的一整套构造纪律。

## 证据边界

直接证据可以确认：

- 客户端把 system block、`cache_control`、工具定义、消息规范化结果、唯一 marker、`cache_reference` 和 `cache_edits` 共同纳入实际请求形态，其中多项还被显式记录进 break detection 快照。
- 请求构造层会通过 sticky-on latch、过滤 `defer_loading` tools、保持 built-in tool 前缀连续、单 marker 策略和 edits pin/replay 机制，主动减少前缀波动。
- cached microcompact 不直接改本地 transcript，而是把删除意图交给 API 层，以 `cache_edits` 与 `cache_reference` 的形式稳定重放。
- fork / resume 路径会复用已渲染的 system prompt、保留父上下文切片，并恢复既有 content replacement 决策，以尽量维持 cache-identical 或至少 cache-friendly 的请求前缀。
- cache break 一旦成立，会同时落到 analytics 事件、warn 日志和可选 diff 文件，而不是只停留在内存判断。

高可信推断：

- prompt cache 在当前仓库里更像跨模块的“稳定请求前缀” discipline，而不是若干独立优化项的拼装。
- `cache_edits` 的关键价值不只是表达删除结果，更在于把删除意图本身固定成后续请求前缀的一部分。
- sidechain transcript 和 `ContentReplacementState` 不是 prompt cache 的主机制，但它们是 fork / resume 路径继续维持同一发送形态的重要支撑层。
- 历史 `tool_result` 的发送形态在实现上被持续稳定化；这一点来自多个模块的共同结构，而不是单点源码的直接设计宣言。

暂不能下结论：

- Anthropic 服务端真实 cache key 的完整计算公式。
- 服务端内部如何存储或解释 `cache_reference`、`cache_edits`。
- 被归类为 `likely server-side` 的 break 在服务端侧究竟对应哪一种具体原因。
