# Agent Loop：Claude Code 如何把一次回复实现成可继续、可恢复的运行链

这篇文章只回答一个问题：在当前仓库里，一次 agent 回复为什么不是“一次模型请求 + 一次返回”，而是被实现成一条可继续、可中断、可终止、可恢复的 loop。

基于当前 checkout 可以直接确认的实现，Claude Code 把这条运行链的统一核心收敛在 `src/query.ts` 的 `query()` / `queryLoop()`。REPL、SDK、后台 main session、resume 这些入口都可以不同，但它们一旦进入执行阶段，真正决定“本轮是否继续、为什么继续、从哪里接上、何时结束”的，都是同一条本地主循环。这个 topic 的重点因此不是泛谈 agent 会多轮调用，而是解释：仓库如何把每一次继续都编码成“改写本地状态，再重新进入同一个 query loop”。

## 1. 先把不同入口统一收进同一条 loop

这个机制首先解决的不是“怎样发模型请求”，而是“不同入口启动的对话，怎样共享同一套继续、恢复、终止语义”。

`src/screens/REPL.tsx` 在准备完消息、system prompt、上下文和工具能力后，直接调用 `query()`。`src/QueryEngine.ts` 的 `submitMessage()` 也是把准备好的消息送进同一个 `query()`，只是外层多承担 transcript 持久化、usage 汇总和 SDK 封装。`src/tasks/LocalMainSessionTask.ts` 的后台 main session 也没有实现另一套循环，而是独立启动一次 `query()`，再把事件写进 sidechain transcript。

这说明仓库明确把两层职责拆开了：

- 入口层负责谁发起、初始消息是什么、结果写到哪里。
- loop 层负责 assistant 输出之后下一步怎么办。

这样做的价值很直接。如果继续逻辑散落在 REPL、SDK、后台任务各自外层，那么工具结果回灌、中断补偿、`maxTurns` 截断、compact 重试和 resume 接续就会出现多套实现。当前结构显然在避免这种分叉。

resume 也遵守这条边界。`src/utils/conversationRecovery.ts` 会先把 transcript 清洗成可再次送模的消息链，过滤 unresolved `tool_use`、孤立的 thinking-only assistant、空白 assistant，并识别会话是不是停在半轮中间；如果是中断态，还会补一条 `Continue from where you left off.` 的 meta user message。`src/utils/sessionRestore.ts` 再恢复 session id、worktree、context collapse 持久化记录、content replacement 等会话级元数据，然后重新走普通入口。也就是说，resume 恢复的不是原来的 JavaScript 执行栈，而是重建出一份足以再次进入同一条 `query loop` 的输入状态。

## 2. 主循环每轮都先重建“当前还能成立的请求”

`queryLoop()` 真正反复做的事，不是简单重复请求模型，而是每一轮都先把当前局面整理成一份还能继续送模的输入，再根据这轮产物决定是否改写状态并进入下一轮。

这一点可以直接从 `State` 看出来。它不只保存 `messages`，还保存 `toolUseContext`、`autoCompactTracking`、`maxOutputTokensRecoveryCount`、`hasAttemptedReactiveCompact`、`pendingToolUseSummary`、`stopHookActive`、`turnCount`、`transition` 等跨迭代运行态。换句话说，loop 的连续性不是寄托在模型“自己记得刚才发生了什么”，而是由本地显式状态组织出来。

每轮开始时，代码都会从 `state.messages` 重建 `messagesForQuery`，然后按固定顺序处理：

- 从 compact boundary 之后截取当前有效消息。
- 应用 tool result budget 和 content replacement。
- 执行 snip、microcompact、context collapse、autocompact。
- 把整理后的消息重新写回 `toolUseContext.messages`，作为本轮执行基面。

这里重要的不是某一个 compact 子机制，而是 loop 把“每轮开始前重新整理输入窗口”编码成固定前置步骤。这样一来，对话即使不断增长，进入模型之前仍会被重算成一份当前还能成立的请求，而不是把上一轮尾部原样接着往后堆。

## 3. assistant 输出不会直接触发下一轮，必须先被收口成闭合输入

这条 loop 能形成稳定闭环，不是因为模型会发出 `tool_use`，而是因为仓库坚持把 assistant 本轮产出先收口成稳定输入，再允许下一轮开始。

流式消费模型输出时，`queryLoop()` 同时积累三类东西：

- 本轮 assistant 真正产出的消息，进入 `assistantMessages`。
- assistant 发出的 `tool_use`，进入 `toolUseBlocks`。
- 会改变本轮去向的守门信号，例如中断、API 错误、输出截断。

源码里还显式维护了 `needsFollowUp`。这说明“本轮是否必须继续”不是被协议字段隐式决定，而是 loop 自己在本地做收口判断。只要工具调用、副作用补偿或恢复路径要求再来一次，本轮就不会直接结束。

当出现 `tool_use` 时，主循环不会立刻发起下一次模型请求，而是先进入工具执行阶段，把本轮副作用全部结算完，再统一写回下一轮状态。`src/services/tools/toolOrchestration.ts` 说明工具不是简单串行执行，并发安全工具可以分批并发，非并发安全工具必须串行。`src/services/tools/StreamingToolExecutor.ts` 又把流式工具执行组织成 `queued / executing / completed / yielded` 四种状态，允许工具尽早启动、边执行边产生进度，但结果输出仍受控。

这里真正关键的取舍是把两件事刻意分开：

- 工具内部可以异步、并发、流式推进。
- 下一轮输入在形成前必须先闭合，不能带着半完成副作用直接继续。

因此仓库对 `tool_use` / `tool_result` 的闭合性要求非常强。`src/query.ts` 的 `yieldMissingToolResultBlocks()` 会在流式失败、fallback 或用户中断时补齐缺失的 `tool_result`；`StreamingToolExecutor` 会在 sibling error、用户中断、streaming fallback 等情况下合成 synthetic result；resume 前 `conversationRecovery.ts` 还会再次过滤 unresolved `tool_use`。这些处理不像局部 UI 补丁，更像是在保护下一轮输入的语义闭合。只要消息链里残留未闭合工具调用，后续送模和 resume 都会变得不可靠。

工具阶段结束后，写回下一轮的不只是工具结果。`queryLoop()` 会把 `messagesForQuery + assistantMessages + toolResults` 显式写回 `state.messages`，并刷新 `toolUseContext`、query tracking、可用工具集合等运行态。下一轮真正继承的是两层内容：

- 可持久化、可恢复、可再次送模的消息链。
- 只保留在本地运行态里的 `toolUseContext`。

这两层一起更新，loop 才真正不断开。

## 4. continue、retry、resume 在实现上被收束成同一种状态改写协议

这篇主题最容易写散的地方，是把 continue、retry、resume 写成几套并列特性。当前仓库更接近一种统一协议：无论是正常续轮、compact 后重试、输出截断后续写、stop hook 阻塞，还是 token budget nudge，主循环都尽量把它们实现成“改写 `state`，然后 `continue` 回同一个 `while (true)`”。

正常工具续轮是最直观的例子。工具跑完后，loop 把下一轮消息设成 `messagesForQuery + assistantMessages + toolResults`，更新 `toolUseContext`，把 `transition` 标成 `next_turn`，然后重新回到循环顶部。

prompt-too-long 路径也是同一种动作。当前实现会先尝试 context collapse drain；如果还不够，再尝试 reactive compact。恢复成功后不会在某个内层分支里“接着原地往下跑”，而是把新消息数组重新写进 `state.messages`，把 `transition` 标成 `collapse_drain_retry` 或 `reactive_compact_retry`，然后重新进入下一轮。

`max_output_tokens` 的恢复方式也一样。第一次会优先提高上限重跑；如果还被截断，就补一条要求模型直接续写的 meta user message，把它和已有输出一起写回 `state.messages`，再继续。stop hook blocking error 会把阻塞错误并回消息链，设置 `stopHookActive` 和 `transition: stop_hook_blocking` 后重进循环。token budget continuation 也沿用同一种结构。

因此，`transition` 在这里并不只是调试标签，而是在记录“上一轮为什么继续”。结合 `State` 的组织方式，可以做一个受控表述的高可信推断：当前仓库显然在避免为不同恢复路径维护多套局部 retry 逻辑，而是有意把各种 continuation 收敛进同一套状态推进协议。

终止语义也被收在这条 loop 里统一给出。若 `needsFollowUp` 不成立且没有恢复路径，loop 结束；若中断发生在流式阶段或工具阶段，代码会先补齐必要的错误结果，再返回中断终态；若下一轮会超过 `maxTurns`，则先生成 `max_turns_reached` 附件再终止。也就是说，“什么时候继续”和“什么时候必须停下”都不是入口层自己决定，而是在同一条主循环里统一判定。

## 5. 这条 loop 之所以能恢复，是因为 transcript 本身就是持久化输入层

从当前 checkout 能直接确认的实现看，resume 并不是把某个中断前的运行现场冻住再解冻，而是依赖 transcript 和配套元数据重新构造 loop 的下一次起点。

`src/QueryEngine.ts` 在消费 `query()` 输出时，会持续把 assistant、user 和 compact boundary 写入 transcript。写 compact boundary 前，它还会先把 preserved segment 的 tail 刷盘，因为后续 `applyPreservedSegmentRelinks()` 需要依赖这些消息重新接回 compact 前后的链。`src/utils/sessionStorage.ts` 里的这段 relink 逻辑也直接写明：preserved messages 在 JSONL 中仍保留原始 `parentUuid`，恢复时要根据 boundary 元数据重新把 head、tail、anchor 接回正确位置。

这说明 transcript 在这里不是单纯日志，而是 loop 的持久化输入表面。compact 之后的 resume 不是“把 JSONL 重新读一遍”这么简单，而是要结合 compact boundary、preserved segment、content replacement 记录、context collapse 持久化信息，重新装配出一个可继续送模的消息序列。

这也解释了为什么 `conversationRecovery.ts` 在 resume 前先做的是消息清洗，而不是恢复工具执行器、流式游标或异步任务栈。当前仓库真正要求可恢复的，不是“原来的执行现场一字不差还在”，而是“下一次进入 `query()` 时，消息链和会话级元数据仍然足够让 loop 继续往前走”。

基于这一结构，可以做一个需要控制强度的提炼：Claude Code 在本地实现上明显更优先保证“下一轮可重建”，而不是“原执行栈可恢复”。这不是仓库明文写出的设计宣言，但 `queryLoop()` 的状态改写方式、transcript 的持久化方式，以及 resume 的恢复路径都一致支持这个判断。

## 证据边界

本文与 `research/evidence/agent-loop.md` 保持一致。可以直接确认的是：本地主循环统一收敛在 `src/query.ts` 的 `query()` / `queryLoop()`；工具续轮、compact 重试、`max_output_tokens` 恢复、stop hook 阻塞和 token budget continuation 都主要通过改写 `State` 后重新进入同一条 `while`；resume 依赖 transcript 与会话元数据重建新的 loop 起点，而不是恢复原 JavaScript 执行栈。

本文没有把以下内容写成强结论。第一，远端服务端内部是否也采用与本地 `queryLoop()` 等价的状态组织，当前 checkout 没有直接证据。第二，产品层面为什么选择 transcript-first 的恢复方式而不是更轻的运行态恢复，源码结构只能支持高可信推断，不能写成仓库已明确确认的设计理由。
