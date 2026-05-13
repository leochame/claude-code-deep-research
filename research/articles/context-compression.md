# Claude Code 如何把上下文压缩实现成可继续运行的会话重写

`context-compression` 在当前仓库里，解决的不是“怎样生成一段更短的总结”，而是另一个更硬的问题：当会话已经积累了大量消息、工具结果、文件状态和运行时附件后，系统怎样在接近上下文上限时，把旧会话改写成更短的新表示，同时不破坏后续继续执行所需的结构约束。

当前实现把这件事做成了一层统一的会话重写机制。触发入口可以来自自动压缩、手动 `/compact`、session memory、消息选择器里的局部 summarize，但这些入口最后都不是各写各的后处理逻辑，而是尽量收敛到同一种压缩产物：一个 `compact_boundary` 边界消息，加上一组摘要消息，按需要保留一段原始消息，再把运行时附件和 session start hooks 的结果重新补回去。也就是说，这里的“压缩”本质上不是删历史，而是把旧 transcript 重写成一份新的、还能继续被系统消费的上下文基线。

## 先分清：仓库里有哪些压缩入口，谁负责决定走哪条路

第一层是触发与分流。

自动压缩由 `src/services/compact/autoCompact.ts` 守门。这里的阈值不是直接使用模型名义窗口，而是基于有效上下文窗口减去 `AUTOCOMPACT_BUFFER_TOKENS` 计算，说明系统在判断“是否该压缩”时，已经把压缩动作本身需要保留的余量算进去了。`shouldAutoCompact()` 还带了几层明确抑制条件：`querySource === 'session_memory'` 或 `querySource === 'compact'` 时直接返回 `false`，避免 fork agent 之间互相触发；`REACTIVE_COMPACT` 的 reactive-only 模式和 `CONTEXT_COLLAPSE` 模式启用后，也会压制 proactive autocompact，把上下文治理权交给别的分支。

真正进入 `autoCompactIfNeeded()` 后，系统并不是一上来就走传统摘要。它先检查连续失败计数，超过阈值就熔断，避免不可恢复的超限会话在每轮都重打一遍 doomed compaction。随后它会先尝试 `trySessionMemoryCompaction()`；只有这条路径返回 `null`，才回退到 `compactConversation()`。

手动 `/compact` 的分流顺序也类似。`src/commands/compact/compact.ts` 先通过 `getMessagesAfterCompactBoundary()` 把待处理历史裁到最近一次压缩边界之后，避免旧历史被重复总结；如果用户没有提供自定义指令，就优先尝试 session memory compaction；若失败，再决定是否切到 reactive-only 路径，或者走传统 compact。传统 compact 前还会先跑 `microcompactMessages()`，说明仓库里存在一层“先缩短高成本上下文，再做完整摘要”的预处理。不过当前 checkout 只能确认它是传统 compact 的前置步骤，不能据此完整下结论它对每类工具结果的最终替换形态。

消息选择器里的局部 summarize 没有绕开这套体系。`partialCompactConversation()` 只是把“哪一段被总结、哪一段被保留”参数化了：`from` 方向总结后半段、保留前半段；`up_to` 方向总结前半段、保留后半段，并且会主动剔除保留段中的旧 `compact_boundary` 与旧 compact summary，避免新的摘要链被旧边界抢走。它仍然会生成新的 boundary、summary、attachments 和 hook results，所以它不是一个独立的小功能，而是同一套会话重写机制在局部场景下的变体。

如果把这些入口收束起来，可以得到一个更准确的理解：Claude Code 不是有几种彼此无关的“压缩功能”，而是在不同触发条件下，把会话导入同一条重写流水线，只是优先级和保留策略不同。

## 真正的实现核心：把旧会话重写成统一的后压缩结构

这一层的核心证据在 `src/services/compact/compact.ts` 的 `CompactionResult` 和 `buildPostCompactMessages()`。后者把压缩后的消息顺序固定成：

1. `boundaryMarker`
2. `summaryMessages`
3. `messagesToKeep`
4. `attachments`
5. `hookResults`

这个顺序本身已经说明，Claude Code 里的压缩结果不是“一条摘要字符串”，而是一份结构化的会话再表示。

`compact_boundary` 的职责，是声明“会话在这里被重新编码过一次”。`createCompactBoundaryMessage()` 会记录触发来源、压缩前 token、可选的用户补充上下文、以及本次总结了多少消息。它本身不负责承载历史细节，但负责把 transcript 切成“压缩前”和“压缩后”两段，让后续加载、恢复和展示逻辑知道新的上下文基线从哪里开始。

摘要消息负责替代被折叠掉的大段历史，但它们在仓库里不是不可见内部 prompt。传统 compact 会生成带 `isCompactSummary` 标记的用户消息；局部 summarize 还会附带 `summarizeMetadata`，记录总结方向、消息数量和用户上下文。`src/components/CompactSummary.tsx`、`src/components/messages/CompactBoundaryMessage.tsx` 以及 `src/remote/sdkMessageAdapter.ts` 都表明，这些压缩产物会作为显式会话事件进入 transcript，远端 session 模式也不会把 `compact_boundary` 吞掉。这意味着压缩在当前实现里是一种可见的 transcript 重写，而不是后台偷偷替换 prompt。

更关键的是 `messagesToKeep`。系统并不假设“摘要足够强，所以历史都可以丢”。session memory compaction 会从 `lastSummarizedMessageId` 往后保留最近一段消息，局部 summarize 也会保留未被总结的一侧原始消息。`calculateMessagesToKeepIndex()` 不是简单按摘要边界截断，而是先满足最小 token 配额和最小文本消息数，再通过 `adjustIndexToPreserveAPIInvariants()` 向前修补，避免把 `tool_result` 和对应的 `tool_use` 拆开，也避免把同一 `message.id` 的 thinking 片段切断。换句话说，保留段的职责不是“尽量多留一点最近消息”，而是“保留一段仍然满足 API 结构不变量的原始语义”。

`annotateBoundaryWithPreservedSegment()` 进一步说明，保留原始消息不是简单数组拼接。被保留的消息在磁盘上仍带着旧的 parent 链，所以新的 boundary 还要额外记录 `preservedSegment` 元数据，告诉加载器怎样把“新摘要头部”和“旧保留段尾部”重新接起来。否则 transcript 在恢复时会沿着旧链路回溯，导致压缩后的消息图断裂。

附件和 hooks 则承担“把摘要无法可靠携带的运行能力重新装回去”的职责。传统 compact 和 partial compact 都会在重写后补回文件附件、异步 agent 附件、plan、plan mode 指令、invoked skills、deferred tools、agent listing、MCP instructions，以及 `processSessionStartHooks('compact')` 产出的 hook 消息。这里最重要的取舍是：Claude Code 并不赌“自然语言摘要足够完整”，而是显式区分两类信息。摘要负责交代压缩前发生了什么；附件和 hooks 负责恢复压缩后系统还能依赖什么。

这也是为什么 `context-compression` 更适合被理解成“会话再表示层”。统一它们的，不是摘要模型，而是这套固定的后压缩结构。

## session memory 的作用，不是再造一套压缩系统，而是把摘要工作前移

如果只看 `/compact`，很容易误以为 session memory 是另一种独立压缩实现。源码显示它更像传统 compact 的前置替代输入。

`src/services/SessionMemory/sessionMemory.ts` 里，session memory 通过 post-sampling hook 在平时异步维护，而不是在会话逼近上限时临时生成。提取过程会 fork 一个 `querySource: 'session_memory'` 的隔离 agent 去更新 memory 文件；成功后，只有在安全条件满足时才更新 `lastSummarizedMessageId`。这说明 session memory 平时就在维护“哪些历史已经被稳定抽取过”。

真正压缩时，`trySessionMemoryCompaction()` 会先等待正在进行的抽取完成，再读 memory 文件。如果文件不存在、内容仍是模板、`lastSummarizedMessageId` 在当前消息数组里找不到、或者自动压缩场景下重写后的 token 规模仍然超过阈值，它都会直接返回 `null`，把控制权交回上层的传统 compact。也就是说，session memory 在接口层面就被实现成一个可以失败、并且应该快速失败的可选优化分支。

它成功时也没有绕开统一结果结构。`createCompactionResultFromSessionMemory()` 仍然构造 `compact_boundary`、compact summary、`messagesToKeep`、plan attachment 和 session start hook 结果，再经 `buildPostCompactMessages()` 合成为新的会话表示。差别只在于摘要内容不再来自这次 compact API 调用，而是来自此前已经维护好的 session memory 文件，并且在插入前还会经过 `truncateSessionMemoryForCompact()` 的 section 级截断，防止 memory 自己吃掉整个 post-compact token budget。

基于这组实现结构，可以做一个受控的高可信推断：session memory 的设计目的，应该是把“总结旧历史”的成本提前分摊到平时，从而让真正接近上下文上限时的重写更快、更稳定。源码没有把这个理由直接写成设计宣言，但“后台异步抽取、压缩时优先尝试、失败立即回退”的实现顺序足以支撑这种判断。

## 压缩为什么能从失败里恢复，而不是把会话压死

这套实现成立，不仅因为成功路径完整，也因为失败路径被单独编码了。

第一层恢复是分支回退。session memory compaction 的所有边界异常几乎都统一收敛到 `null`，上层因此可以无缝退回传统 compact，而不是把一次 session memory 失败升级成整个压缩失败。

第二层恢复是传统 compact 自己对 prompt-too-long 的兜底。`compactConversation()` 和 `partialCompactConversation()` 在请求摘要时都处理了 “prompt too long” 返回；若第一次摘要请求已经太长，会用 `truncateHeadForPTLRetry()` 从最老的 API round 开始剥离历史，再重试生成摘要。这是有损恢复，但它把系统目标从“完美保留所有旧历史”降级为“先把用户从完全卡死状态里拉出来”。

第三层恢复是自动压缩上的熔断。`autoCompactIfNeeded()` 会统计连续失败次数，达到上限后停止再试，避免每一轮都重复触发注定失败的压缩请求。这里保护的不是摘要质量，而是整个会话循环的可持续性。

第四层恢复出现在远端 session 模式。`src/remote/SessionsWebSocket.ts` 明确把 compaction 期间的 `4001 session not found` 当成可能的暂态错误，并给出有限重连预算。这不属于本地 compact 算法本身，但它说明仓库作者预期“压缩期间会话身份短暂失效”是系统层面需要容忍的现象，因此在远端传输层额外补了一层恢复逻辑。

因此，当前仓库里的上下文压缩不是一次摘要调用，而是一条带分支优先级、结构重写、状态修补和失败回退的会话重写流水线。

## 为什么这套机制必须写成“重写”，而不是“总结”

把整套实现压缩成一句话，Claude Code 的做法是：在上下文快满时，不直接依赖模型“记住一切”，而是显式把旧会话改写成一份新的结构化表示，再把继续运行必须依赖的上下文重新装回去。

这套方案能成立，至少依赖四个条件同时满足：

1. 触发层要能在真正撞线前决定何时重写，以及当前该优先尝试哪条分支。
2. 重写层要把不同入口统一成 `boundary + summary + kept messages + attachments + hooks` 这种共同产物，而不是每条路径都输出不同形状的结果。
3. 保留层要维护 API 所需的消息配对和 transcript 链路，而不是只保留“看起来最近”的若干消息。
4. 恢复层要把摘要难以完整承载的运行时状态重新注入，避免压缩后模型只得到一个会说故事、却无法继续工作的上下文。

缺掉其中任何一层，压缩都会退化成“把历史换成摘要文本”；而当前仓库实现出来的，是一层能让会话继续运行的再表示机制。

## 证据边界

本文直接依据源码可以确认的部分包括：自动压缩阈值和抑制条件、session memory 优先于传统 compact 的入口顺序、`CompactionResult` 与 `buildPostCompactMessages()` 定义的统一后压缩结构、`messagesToKeep` 的 API 不变量修补、`preservedSegment` 的链路重接、partial summarize 的双方向处理、session memory 的 `null` 回退策略，以及远端 `4001 session not found` 的有限重连容错。

本文的受控提炼主要有两点。第一，`context-compression` 更适合被理解成统一的会话再表示层，而不只是 `/compact` 功能集合；第二，session memory 的核心价值应是把摘要成本前移，降低临界时刻的压缩延迟和不确定性。这两点都来自实现结构和调用顺序，而不是源码中的直接设计宣言，因此应视为高可信推断，而不是作者明文声明。

当前不能下结论的部分也需要明确保留边界：`microcompact` 对不同工具结果的最终替换细节、传统 compact 调用的模型侧摘要质量控制、以及服务端 compaction API 的内部实现，在当前 checkout 中都没有足够直接证据，本文不把这些部分写成已确认事实。
