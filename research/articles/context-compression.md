# Claude Code 的 context-compression：把多条压缩路径收敛成同一种“会话重写协议”

这篇文章要回答的不是“Claude Code 里有哪些 compact 功能”，而是更具体的问题：当会话已经逼近上下文上限时，系统如何把原来的长历史改写成一份还能继续执行的新上下文；自动压缩、手动 `/compact`、局部 summarize 和 session memory compaction 又是怎样接到同一套实现上的。

基于当前仓库，`context-compression` 更接近一层统一的会话再表示机制，而不是单个命令。不同入口确实有不同触发条件，但压缩完成后都会尽量收敛为同一组结果部件：`compact_boundary`、summary message、可选的 `messagesToKeep`，以及压缩后重新附着的 attachments / hooks。`CompactionResult` 和 `buildPostCompactMessages()` 直接把这套结果固定成 `boundaryMarker -> summaryMessages -> messagesToKeep -> attachments -> hookResults`，说明主循环真正接受的是一种“压缩后的标准会话形态”，而不只是“一段摘要文本” ([src/services/compact/compact.ts:299](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L299), [src/services/compact/compact.ts:330](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L330))。

## 一、这套机制先解决的是“如何声明一个新的上下文起点”

Claude Code 没把 compact 做成“在旧 transcript 后面追加说明”。`getMessagesAfterCompactBoundary()` 会从最近一次 `compact_boundary` 开始截取模型侧上下文；一旦 boundary 出现，boundary 之前的历史就不再属于后续请求的当前输入 ([src/utils/messages.ts:4643](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L4643))。这意味着 compact 的语义不是“保留原会话，再补一段总结”，而是显式写出“从这里开始，后续推理应以新的压缩表示为准”。

这个新起点不是隐含规则，而是落进消息元数据。`createCompactBoundaryMessage()` 会把触发来源 `trigger`、压缩前 token 数 `preTokens`、用户补充上下文 `userContext`、以及本次压缩覆盖的消息数 `messagesSummarized` 放进 `compactMetadata`；如果需要把新链路接回旧 transcript，还会记录 `logicalParentUuid` ([src/utils/messages.ts:4530](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L4530))。局部 summarize 还会把 `direction` 等信息写进 summary message 的 `summarizeMetadata`，让系统和界面都知道这次改写覆盖的是前缀还是后缀，而不是只看到一段孤立摘要 ([src/services/compact/compact.ts:1028](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L1028))。

这也是为什么简单删历史在这里不够用。Claude Code 需要的不是“少几条消息”，而是一条被明确标记的新边界。`sdkMessageAdapter`、`CompactBoundaryMessage` 和 `CompactSummary` 都说明 compact 结果会被作为显式会话事件渲染出来，而不是隐藏在内部状态里 ([src/remote/sdkMessageAdapter.ts:133](/Users/leocham/Documents/code/claude-code/src/remote/sdkMessageAdapter.ts#L133), [src/components/messages/CompactBoundaryMessage.tsx:1](/Users/leocham/Documents/code/claude-code/src/components/messages/CompactBoundaryMessage.tsx#L1), [src/components/CompactSummary.tsx:1](/Users/leocham/Documents/code/claude-code/src/components/CompactSummary.tsx#L1))。从实现结构上看，系统希望“会话已被改写”本身就是一种可见、可恢复、可继续追加的新状态。

## 二、统一协议的关键不只是 summary，而是四类压缩后部件

`CompactionResult` 暴露的结果字段已经说明 compact 的核心产物不是单一摘要，而是一组必须一起成立的结构件 ([src/services/compact/compact.ts:299](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L299))。

第一类是 `compact_boundary`。它负责声明新起点，并携带压缩后仍要保留的结构信息。完整 compact 和 session memory compact 还会把 `preCompactDiscoveredTools` 写回 boundary，因为摘要文本本身不会保留原来的 tool discovery 细节，但后续 schema 过滤仍然要知道压缩前已经出现过哪些 deferred tools ([src/services/compact/compact.ts:587](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L587), [src/services/compact/sessionMemoryCompact.ts:454](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L454))。

第二类是 summary message。它把被折叠掉的历史改写成新的自然语言表示，但源码并没有把它当成 compact 的全部结果，而只是 post-compact 数组里的一个部分。这个区分很重要，因为很多运行态无法只靠自然语言摘要可靠恢复。

第三类是 `messagesToKeep`，也就是保留段。`annotateBoundaryWithPreservedSegment()` 会把保留段的 `headUuid`、`tailUuid` 和新的 `anchorUuid` 写入 boundary；不同压缩方向只是在锚点选择上不同，协议本身没有变 ([src/services/compact/compact.ts:349](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L349))。这说明“保留原消息链的一部分”在这里不是实现细节，而是压缩协议的正式组成部分。

第四类是 attachments 和 hooks。完整 compact 与局部 compact 在摘要生成后都会重建 read-file 状态、异步 agent 附件、plan、plan mode、skills、deferred tool delta、agent listing、MCP instructions，并重新运行 session-start hooks，让压缩后的第一轮请求仍处于合法运行环境中 ([src/services/compact/compact.ts:907](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L907), [src/services/compact/compact.ts:950](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L950), [src/services/compact/compact.ts:973](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L973))。因此，Claude Code 的 compact 更像“重建一个可继续执行的最小会话”，而不是“总结一下刚才聊了什么”。

## 三、所谓“多条压缩路径”，本质上是在三处发生分化

如果只看入口，当前仓库确实有几条不同的压缩路径。但把它们写成功能列表会错过主线，因为它们最终都往同一份 `CompactionResult` 收敛。真正发生差异的地方只有三类：什么时候触发、摘要从哪里来、哪些原消息要保留。

自动压缩负责的是触发时机。`autoCompactIfNeeded()` 先判断是否达到阈值，再优先尝试 session memory compaction；只有这条快路径不可用时，才退回传统 compact ([src/services/compact/autoCompact.ts:241](/Users/leocham/Documents/code/claude-code/src/services/compact/autoCompact.ts#L241), [src/services/compact/autoCompact.ts:282](/Users/leocham/Documents/code/claude-code/src/services/compact/autoCompact.ts#L282))。同一个文件里还明确做了递归守门和连续失败熔断，说明 auto path 的职责是“在合适时机启动压缩，并避免把会话拖进自激循环”，而不是定义另一种结果格式 ([src/services/compact/autoCompact.ts:169](/Users/leocham/Documents/code/claude-code/src/services/compact/autoCompact.ts#L169), [src/services/compact/autoCompact.ts:257](/Users/leocham/Documents/code/claude-code/src/services/compact/autoCompact.ts#L257))。

手动 `/compact` 改的是发起方式，不是压缩后结构。命令入口会先把消息投影到最近一次 boundary 之后，避免已经被旧 compact 覆盖的历史再次参与总结；若用户没有自定义 instructions，则先试 session memory compaction，再根据模式选择 reactive path 或传统 compact，而传统 compact 前还会先跑一次 `microcompactMessages()` ([src/commands/compact/compact.ts:46](/Users/leocham/Documents/code/claude-code/src/commands/compact/compact.ts#L46), [src/commands/compact/compact.ts:58](/Users/leocham/Documents/code/claude-code/src/commands/compact/compact.ts#L58), [src/commands/compact/compact.ts:92](/Users/leocham/Documents/code/claude-code/src/commands/compact/compact.ts#L92))。因此 `/compact` 更像人工显式触发统一协议。

局部 summarize 改的是保留段方向。`partialCompactConversation()` 根据 `from` 和 `up_to` 选择“保留前缀”还是“保留后缀”，但最终仍然创建 boundary、summary、messagesToKeep、attachments 和 hookResults；只是在 `anchorUuid` 的选取上区分 prefix-preserving 与 suffix-preserving ([src/services/compact/compact.ts:772](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L772), [src/services/compact/compact.ts:1080](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L1080))。这说明消息选择器里的 summarize 不是轻量 UI 特效，而是统一压缩协议的局部改写模式。

session memory compaction 改的是摘要来源。`trySessionMemoryCompaction()` 不再在临界点临时总结整段历史，而是读取后台已维护的 session memory，按 `lastSummarizedMessageId` 和最小保留条件计算 `messagesToKeep`，再把结果封装回同样的 `CompactionResult` ([src/services/compact/sessionMemoryCompact.ts:514](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L514), [src/services/compact/sessionMemoryCompact.ts:571](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L571), [src/services/compact/sessionMemoryCompact.ts:592](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L592))。

所以，如果要把 `context-compression` 解释成实现方案，最准确的说法不是“仓库里有几种压缩功能”，而是“仓库定义了一种统一的会话重写协议，几条入口只在触发时机、摘要来源和保留段选择上分化”。

## 四、保留段和状态回灌一起保证“压缩后还能继续跑”

当前实现里，`messagesToKeep` 不是“最近几条消息”的近似词，而是一段经过约束修正的最小可运行尾部。`calculateMessagesToKeepIndex()` 会从 `lastSummarizedMessageId` 开始向前扩展，直到满足最小 token 和最小文本消息配额；`adjustIndexToPreserveAPIInvariants()` 还会继续回退起点，避免把 `tool_use` / `tool_result` 对拆开，也避免切断与 assistant 同 id 的 thinking 片段 ([src/services/compact/sessionMemoryCompact.ts:232](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L232), [src/services/compact/sessionMemoryCompact.ts:324](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L324))。直接证据能支持的结论是：这里保留的是“满足 API 和链路约束的尾部段”，而不是单纯按条数截断。

磁盘恢复也围绕 preserved segment 做了专门修补。`sessionStorage` 中的 relink 逻辑会读取 boundary 上的 `preservedSegment` 元数据，把保留段 head 挂回新的 anchor；如果链路状态已经不可靠，则放弃 relink，转而保留完整 pre-compact 历史，避免恢复出错误链路 ([src/utils/sessionStorage.ts:1843](/Users/leocham/Documents/code/claude-code/src/utils/sessionStorage.ts#L1843))。这进一步说明 preserved segment 不是内存层小技巧，而是 transcript 恢复协议的一部分。

但只保存消息链仍然不够，所以 attachments / hooks 也必须一起回灌。完整 compact 和 partial compact 都会显式重建文件、计划、技能、工具和 MCP 相关附件；session memory compact 虽然更轻，但仍会重新运行 `processSessionStartHooks('compact', ...)`，并把 compact 后还需要的附件重新拼回消息数组 ([src/services/compact/sessionMemoryCompact.ts:584](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L584), [src/services/compact/sessionMemoryCompact.ts:592](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L592))。从实现上看，Claude Code 不相信“模型读完摘要就能自己恢复环境”，而是把恢复动作编码进 compact 协议本身。

## 五、session memory 的位置不是旁支，而是优先快路径

`trySessionMemoryCompaction()` 的控制流很清楚：先检查 feature gate，初始化配置，等待正在进行的抽取结束，再读取 session memory 文件；如果文件不存在、内容仍是空模板，或 `lastSummarizedMessageId` 无法在当前消息数组中定位，就直接返回 `null`，把控制权交回传统 compact ([src/services/compact/sessionMemoryCompact.ts:514](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L514), [src/services/compact/sessionMemoryCompact.ts:534](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L534), [src/services/compact/sessionMemoryCompact.ts:551](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L551))。这说明 session memory 在当前实现里是优先尝试的快速路径，但并不是不可失败的主路径。

它之所以值得单独讲，是因为摘要生产被前移到了平时。`extractSessionMemory()` 作为 post-sampling hook 异步运行，只在主 REPL 线程和 gate 打开时触发；成功后会在安全条件下推进 `lastSummarizedMessageId` ([src/services/SessionMemory/sessionMemory.ts:266](/Users/leocham/Documents/code/claude-code/src/services/SessionMemory/sessionMemory.ts#L266), [src/services/SessionMemory/sessionMemory.ts:336](/Users/leocham/Documents/code/claude-code/src/services/SessionMemory/sessionMemory.ts#L336))。真正把 session memory 塞回 compact summary 前，`truncateSessionMemoryForCompact()` 还会按 section 做截断，避免 session memory 自己把压缩后的预算再次吃满 ([src/services/SessionMemory/prompts.ts:248](/Users/leocham/Documents/code/claude-code/src/services/SessionMemory/prompts.ts#L248))。

源码没有把设计理由直接写成注释，因此这里需要控制表述强度。基于“后台维护 session memory，压缩时优先复用，若压缩后仍超过阈值则回退传统 compact”这条控制流，可以做一个高可信推断：session memory 的主要作用应当是把摘要生成的一部分成本和不确定性前移到日常维护阶段，而不是等会话逼近极限时再临时总结全部旧历史 ([src/services/compact/sessionMemoryCompact.ts:598](/Users/leocham/Documents/code/claude-code/src/services/compact/sessionMemoryCompact.ts#L598))。

## 六、失败切换和传输保护说明它首先是一套生存机制

`context-compression` 在这里的优先目标不是“总结得漂亮”，而是“在快超限时把会话救下来并继续执行”。失败链路很能说明这一点。

第一层切换发生在压缩入口。自动压缩先试 session memory，失败再退回传统 compact；连续失败过多则直接触发熔断，避免会话在每轮都重复发起注定失败的压缩 ([src/services/compact/autoCompact.ts:257](/Users/leocham/Documents/code/claude-code/src/services/compact/autoCompact.ts#L257), [src/services/compact/autoCompact.ts:282](/Users/leocham/Documents/code/claude-code/src/services/compact/autoCompact.ts#L282), [src/services/compact/autoCompact.ts:338](/Users/leocham/Documents/code/claude-code/src/services/compact/autoCompact.ts#L338))。

第二层切换发生在摘要请求本身。完整 compact 与 partial compact 都处理 `prompt_too_long` 场景：如果连压缩请求自己都太长，就裁掉最老的一组 API round 后重试，而不是直接放弃 ([src/services/compact/compact.ts:451](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L451), [src/services/compact/compact.ts:472](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L472), [src/services/compact/compact.ts:863](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L863), [src/services/compact/compact.ts:882](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L882))。这说明当前实现承认“压缩也会太长”，并把退路编码到了 compact 过程内部。

第三层保护发生在远端 transport。`useRemoteSession` 会把重复的 `status='compacting'` 当作 keep-alive，不重复渲染成消息，并在收到 `compact_boundary` 后清掉 compacting 状态 ([src/hooks/useRemoteSession.ts:219](/Users/leocham/Documents/code/claude-code/src/hooks/useRemoteSession.ts#L219))。更底层的 `SessionsWebSocket` 还对 compaction 期间可能出现的 `4001 session not found` 做有限次重连，因为服务器可能在 worker 忙于 compaction API 调用时短暂把 session 视为 stale ([src/remote/SessionsWebSocket.ts:18](/Users/leocham/Documents/code/claude-code/src/remote/SessionsWebSocket.ts#L18), [src/remote/SessionsWebSocket.ts:238](/Users/leocham/Documents/code/claude-code/src/remote/SessionsWebSocket.ts#L238))。这部分直接证据说明，仓库作者把“压缩过程中连接不要误判为死掉”也当成了 context-compression 的配套恢复链路。

把这些路径连起来看，Claude Code 当前仓库里的 `context-compression` 更适合被理解成一层统一的会话重写与恢复协议。自动压缩、手动 `/compact`、局部 summarize 和 session memory compaction 不是几套互不相干的功能，而是围绕同一份压缩后结构在不同入口上做分工：有的决定何时触发，有的改变摘要来源，有的改变保留段方向；而 preserved segment、状态回灌、PTL retry 和远端重连则共同保证改写后的会话仍然能继续运行。

## 证据边界

基于当前 checkout，可以直接确认的部分是：当前仓库确实存在多条压缩入口，但它们会收敛到统一的 `CompactionResult` 和 post-compact 消息顺序；`compact_boundary`、summary、`messagesToKeep`、attachments / hooks 共同组成压缩后的新会话起点；session memory compaction 在控制流上是优先尝试、失败可回退的快速路径；远端模式也显式为 compaction 中的暂态断连提供了容错。

需要控制强度的部分同样明确。第一，`microcompact` 在不同工具结果上的具体替换策略、以及与缓存联动的细节，这一轮没有展开到对应实现文件，只能确认它在传统 compact 前执行，不能进一步写成已证实事实。第二，传统 compact 的摘要质量控制、`formatCompactSummary()` 的完整裁剪规则，以及服务端 compaction API 内部实现，当前 checkout 没有直接证据。第三，关于“session memory 主要用于前移摘要成本”这一点，源码没有直接设计宣言；这里依据的是控制流和回退顺序，因此应理解为高可信推断，而不是作者明示结论。
