# Claude Code 如何把工具调用实现成 query loop 的续跑协议

`tool-protocol` 在这个仓库里不是工具清单，也不是“Claude API 里有 `tool_use` / `tool_result` 两种 block”的语法说明。它真正解决的问题是：assistant 一旦在本轮消息里发出了 `tool_use`，Claude Code 就必须把这次行动执行完，或者至少把它补成一个可继续推理的结果位置，否则 query loop 既不知道这一轮是否已经结束，也无法把下一轮上下文组织成合法历史。

所以，这里的核心实现不是“调用工具”，而是把工具调用编码成一条不能断的闭环：`tool_use -> execution -> tool_result -> next turn`。这条闭环有三个硬约束。第一，是否续跑不能依赖模型声称自己停在什么原因上，而要依赖本地已经看到哪些待结清的 `tool_use`。第二，执行层可以有串行、并行、流式、fallback 等不同内部形态，但对主循环只能暴露一种统一回执，也就是带 `tool_use_id` 的结果消息。第三，结果内容可以被替换、缩减、落盘甚至清空，但这次工具调用在历史里的配对位置不能丢，因为下一轮是否还能成立，取决于这根配对骨架还在不在。

从当前 checkout 能直接确认的实现来看，Claude Code 把这件事分成六个连续层次：主循环先登记“协议债务”，执行层再把不同来源的工具统一跑成结果，query loop 只把规范化后的 user 侧观察带进下一轮，随后再补齐缺失回执、治理过大结果、在 compact / resume 后重建同一批 replacement 决策。正文要解释的，就是这六层如何连成一个协议，而不是单看任何一个工具是否跑成功。

## 1. 主循环先判断有没有未结清的 `tool_use`，而不是相信 `stop_reason`

Claude Code 在 `src/query.ts` 里直接把 `stop_reason === 'tool_use'` 标成不可靠。真正驱动 query loop 继续的，是流式接收 assistant 输出时本地累计出的 `toolUseBlocks` 和 `needsFollowUp`。只要 assistant message 里出现了至少一个 `tool_use` block，本轮就被视为还没结束，后面必须进入执行层；如果流结束后这两个本地状态都没有形成，query loop 才能按普通回答收束。

这意味着 `tool_use` 在这里不是普通内容块，而是一种待结清的协议债务。Claude Code 不把“模型说自己该停了”当成结束条件，而把“本地已经看见哪些行动请求还没回执”当成结束条件。这样做的意义在于，续跑判断被收归到本地可验证状态，而不是交给服务端停止原因这个不稳定信号。

fallback 也围绕这个原则组织。无论是 streaming fallback 还是 model fallback，query loop 都会清空当前 attempt 里暂存的 `assistantMessages`、`toolResults`、`toolUseBlocks` 和 `needsFollowUp`，并丢弃旧的 `StreamingToolExecutor`。它要防的不是单纯“重复跑一次工具”，而是旧 attempt 里已经产生的半成品 `tool_result`、旧 `tool_use_id` 或不再合法的 thinking block 混进新 attempt，导致下一次请求出现孤儿结果、重复 pairing 或签名失配。这里守住的是“每次 attempt 的协议闭环必须自洽”。

## 2. 执行层内部可以分叉，但对 query loop 只暴露一个回执出口

一旦主循环认定本轮必须续跑，执行层内部其实可以有不同策略。开启 streaming tool execution 时，`StreamingToolExecutor` 会在 assistant 还没输出完时就把新到达的 `tool_use` 加入队列，并依据工具自己的 `isConcurrencySafe` 决定并行还是独占执行。不开启时，query loop 会等 assistant 输出结束，再把这一轮累计的 `toolUseBlocks` 一次性交给 `runTools()`。

但这些分叉都被压在执行层内部，对外仍然收敛到同一个出口：`runToolUse()`。它先按当前对模型可见的工具池查找工具，必要时兼容旧 alias，然后沿同一条路径处理未知工具、schema 校验失败、值校验失败、权限拒绝、执行异常和 abort。无论底层是 built-in tool 还是 MCP tool，到了这层都会被包装成带 `tool_use_id` 的结果消息往外送。

因此，在 `tool-protocol` 这个主题里，built-in 和 MCP 的关键差异不在 query loop 外层。`assembleToolPool()` 先把它们放进同一个工具池，`runToolUse()` 再从当前可见工具集合里统一查找和执行。对主循环而言，真正重要的问题不是“它来自哪类工具”，而是“它最后有没有被做成一条可以回灌给下一轮的结果消息”。

deferred tools 需要更克制地表述。当前 checkout 能直接确认的，是它们主要在“schema 什么时候暴露给模型”这一层与普通工具不同，而不是在 query loop 外层另起一条独立闭环。`isDeferredTool()` 会把 MCP 工具和 `shouldDefer: true` 的工具归入 deferred 集合；`claude.ts` 只会把已发现的 deferred tools 放进本轮发送给模型的工具列表；`buildSchemaNotSentHint()` 也明确把常见失败解释成“schema 没发进 prompt，模型按字符串生成参数，客户端 parser 拒绝”。所以更稳妥的结论是：deferred tools 的直接差异主要落在 schema 暴露与工具可见性层，执行出口仍复用同一个 `tool_use -> tool_result` 协议。

## 3. 执行层会产出很多事件，但只有规范化后的结果观察才能进入下一轮

Claude Code 没有把执行器里产生的所有东西都直接塞回模型。执行层一边产生 progress，一边产生最终结果；`StreamingToolExecutor` 会把 progress 单独缓存并优先向外 yield，让 UI 或 transcript 能及时看到“工具正在执行”。但 query loop 在真正构造下一轮输入时，会把这些更新先送过 `normalizeMessagesForAPI()`，然后只把其中仍然是 `user` 的消息累计进 `toolResults`。progress 会在这个规范化阶段被过滤掉。

这一步其实是在把“执行事件流”与“协议观察流”拆开。前者服务于交互体验，后者才服务于下一轮推理。只有已经被整理成 user 侧观察的内容，才算这次工具调用对 assistant 的正式回执；中间态虽然会被展示，但不自动进入下一轮 prompt。

这也是为什么 Claude Code 能同时支持流式工具执行和稳定的 query loop 协议。流式执行负责尽早启动工具、尽早回显进度；规范化边界负责把这些杂乱事件收束成下一轮真正可消费的结果消息。二者不是一回事，混在一起就会破坏协议边界。

## 4. `tool_result` 必须先把 pairing 闭合，其他观察输入才能排在后面

工具执行结束后，query loop 不会立刻随意追加别的 user 消息。代码里直接写明：如果把常规 user message 与 `tool_result` 交错，API 会报错。因此 Claude Code 先把这批工具调用全部执行完、回灌完，再统一追加 attachments、task notifications、memory prefetch 和 skill discovery。

这个顺序约束说明，`tool_result` 在实现里不是普通 user 输入的一种可有可无变体，而是 assistant 本轮行动请求的法定回执。其他观察信息当然也能进入下一轮，但它们不承担“给某个 `tool_use` 配对”的责任，所以只能排在 pairing 闭合之后。

这种组织方式的意义不只是避免 API 报错，而是把下游顺序约束提前固化成主循环结构。Claude Code 先保证“这次行动已经有结果位置”，再追加“还有哪些额外观察值得下一轮知道”。这样，后面的 budget、microcompact、resume 都能围绕一个稳定顺序工作，而不是面对一段已经被交错污染的历史。

## 5. 协议完整性高于执行成败，所以失败路径也必须产出 `tool_result`

Claude Code 真正守的不是“工具尽量跑成功”，而是“assistant 已经发出的 `tool_use` 不能失去后继消息”。如果工具不存在，`runToolUse()` 和 `StreamingToolExecutor.addTool()` 都会立即生成 error `tool_result`。如果输入 schema 校验失败、工具自己的值校验失败、执行前就已 abort，或者执行过程中抛异常，执行层也不会把错误留在内部，而是产出带 `tool_use_id` 的错误回执。

流式执行进一步把“没来得及正常跑完”也纳入协议修补范围。`StreamingToolExecutor` 在 sibling error、用户中断或 streaming fallback 时，会为相关工具调用补 synthetic error message。这里的含义是：失败不会撤销已经发生过的 `tool_use`，失败只会改变这次行动回执的内容，从成功结果改成错误结果。

最后一道守门发生在 API 调用前。`ensureToolResultPairing()` 会再次扫描整段历史：给缺失结果的 `tool_use` 补 synthetic `tool_result`，删除找不到前置 assistant 的孤儿结果，处理重复 `tool_use_id`，必要时还会插入占位 user message，维持合法的 role alternation。Claude Code 因而不是假设上游永远正确，而是把“发送给 API 的历史必须是合法闭环”做成提交前校验。协议完整性被放在执行成败之上。

## 6. 结果内容可以被治理，但治理动作始终围绕 `tool_use_id` 保留回执骨架

一条 `tool_result` 在 Claude Code 里不是一次性文本，而是后续还要穿过大结果持久化、message-level budget、microcompact 和 resume 的协议对象。所以代码刻意把两件事拆开处理：一件事是“这次结果的正文长什么样”，另一件事是“它是不是某次 `tool_use` 的有效回执”。前者可以改，后者不能丢。

第一层治理发生在单个结果刚形成时。过大结果会通过 `persistToolResult()` 落盘，然后用 preview 与引用形式替换原内容；空结果也会被改写成简短提示，避免 prompt 尾部出现空 `tool_result`。这里改变的是内容载荷，不是它与 `tool_use_id` 的配对关系。

第二层治理发生在 query loop 进入 API 之前。`applyToolResultBudget()` 会对聚合后的结果消息执行 message-level budget 控制，并把新产生的 replacement 决策通过 `recordContentReplacement()` 记入 transcript。这里不是简单“太长就截断”，而是冻结这条 `tool_use_id` 未来应该以什么 replacement 形式出现，保证后续轮次重复使用同样的替代内容，维持 prompt 前缀稳定。

第三层治理是 microcompact。cached microcompact 不改本地消息正文，而是在 API 层按 `tool_use_id` 生成 `cache_edits`；time-based microcompact 则直接把旧 `tool_result.content` 改成 `[Old tool result content cleared]`。两条路径一个偏向保留缓存前缀，一个偏向在缓存已冷时直接删正文，但共同点都很明显：删减的是结果内容，不是结果位置，更不是这条 `tool_use` 曾经发生过的事实。

恢复逻辑延续的也是同一个原则。`reconstructContentReplacementState()` 会从 transcript 里的 replacement records 重建哪些 `tool_use_id` 已被替换、替换成什么内容；`sessionRestore.ts` 在 fork-session 情况下还会补写这些 records，避免恢复后把原本已经降级过的结果重新当作完整正文发送。当前证据足够支持“客户端会重建并沿用 replacement 决策”，但不足以把服务端 cache-edit 内部命中机制写成已确认事实，这个边界必须保留。

## 7. 这套实现可以被概括成循环式工具推理，但主题边界必须收住

如果只看结构，Claude Code 的 `tool-protocol` 很明显呈现出一种循环式工具推理：assistant 先发出行动请求，执行层把行动转成观察，query loop 再把观察带进下一轮继续推理。这个概括来自本地 `tool_use` 登记、统一执行出口、`tool_result` pairing 修补，以及对失败路径和压缩路径的一整套闭环维护。

但这里的表述强度需要受控。当前仓库并没有显式声明自己实现了某个名为 CodeAct 的框架，所以更合适的写法只是说它呈现出 CodeAct-like 的“先行动、再观察、再续跑”结构，而不是把这种结构类比写成仓库已确认采用的框架结论。

同样，本文也不应越界写成 deferred tools 的完整发现机制说明，或 cached microcompact 的服务端实现分析。当前 topic 能稳定成立的主结论只有一个：Claude Code 把工具调用实现成 query loop 的主协议，不是因为它会调很多工具，而是因为 assistant 一旦发出 `tool_use`，系统就必须在历史里保住一个与之配对的结果位置。工具可以失败，结果内容可以被 preview、清空、替换和恢复，但 `tool_use_id` 所代表的回执骨架必须一直存在；只有这样，`tool_use -> execution -> tool_result -> next turn` 这条闭环才不会在失败、压缩和恢复过程中断开。
