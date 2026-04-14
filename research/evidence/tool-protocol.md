# Evidence

## 研究范围

本 topic 只研究 Claude Code 如何把 `tool_use -> execution -> tool_result -> next turn` 做成 query loop 的协议闭环。

本轮关注的证据点是：

- query loop 依赖什么状态决定“本轮不能结束，必须进入执行层”
- 工具结果如何从执行层重新变成下一轮 user 侧观察输入
- 哪些失败路径会主动补 synthetic `tool_result`
- 结果预算治理、持久化、microcompact、resume 如何只裁内容而不打断 pairing
- built-in、MCP、deferred tools 在这条外层闭环上共享到什么程度

## 直接证据

1. `stop_reason === 'tool_use'` 不是 query loop 的可靠续跑信号，代码直接写了 “unreliable”；真正被本地累积的状态是 `toolUseBlocks` 与 `needsFollowUp`，它们在流式收到 assistant `tool_use` block 时立即更新。
   - [`src/query.ts:554`](/Users/leocham/Documents/code/claude-code/src/query.ts#L554)
   - [`src/query.ts:557`](/Users/leocham/Documents/code/claude-code/src/query.ts#L557)
   - [`src/query.ts:833`](/Users/leocham/Documents/code/claude-code/src/query.ts#L833)

2. 执行完成后，query loop 会把执行更新经 `normalizeMessagesForAPI([update.message])` 规范化，只把其中 user 消息累计进 `toolResults`，并在下一轮递归时把 `messagesForQuery + assistantMessages + toolResults` 一起带入。
   - [`src/query.ts:1395`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1395)
   - [`src/query.ts:1716`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1716)

3. progress 与真正回灌给模型的结果消息不是同一类对象。执行层把 progress 作为单独更新立即 yield；`normalizeMessagesForAPI` 在 API 整形阶段会过滤 progress。
   - [`src/services/tools/toolExecution.ts:489`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L489)
   - [`src/services/tools/StreamingToolExecutor.ts:365`](/Users/leocham/Documents/code/claude-code/src/services/tools/StreamingToolExecutor.ts#L365)
   - [`src/utils/messages.ts:2047`](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L2047)

4. query loop 明确要求工具结果先补齐，再追加其他观察输入；代码注释直接写着 API 会在 `tool_result` 与常规 user message 交错时报错。attachments、task notifications、memory prefetch、skill discovery 都是在工具执行之后统一追加到 `toolResults`。
   - [`src/query.ts:1536`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1536)
   - [`src/query.ts:1580`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1580)
   - [`src/query.ts:1611`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1611)
   - [`src/query.ts:1626`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1626)

5. synthetic `tool_result` 有多层兜底：
   - 未知工具时，`runToolUse()` 和 `StreamingToolExecutor.addTool()` 都会立即返回 error `tool_result`
   - 输入校验失败、值校验失败、已 abort、执行异常时，`toolExecution.ts` 都返回带 `tool_use_id` 的 error `tool_result`
   - query fallback / streaming fallback / 中断路径会清空旧 attempt 状态并补结果
   - API 前 `ensureToolResultPairing()` 会补缺失结果、剔除孤儿结果、去重重复结果，并在必要时补占位 user message 维持 role alternation
   - [`src/services/tools/toolExecution.ts:368`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L368)
   - [`src/services/tools/toolExecution.ts:438`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L438)
   - [`src/services/tools/toolExecution.ts:618`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L618)
   - [`src/services/tools/StreamingToolExecutor.ts:68`](/Users/leocham/Documents/code/claude-code/src/services/tools/StreamingToolExecutor.ts#L68)
   - [`src/services/tools/StreamingToolExecutor.ts:143`](/Users/leocham/Documents/code/claude-code/src/services/tools/StreamingToolExecutor.ts#L143)
   - [`src/query.ts:117`](/Users/leocham/Documents/code/claude-code/src/query.ts#L117)
   - [`src/query.ts:892`](/Users/leocham/Documents/code/claude-code/src/query.ts#L892)
   - [`src/utils/messages.ts:5133`](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L5133)
   - [`src/services/api/claude.ts:1300`](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1300)

6. `tool_result` 回灌前存在三类内容治理，且都按 `tool_use_id` 保留结果消息的骨架：
   - 执行后 `processToolResultBlock()` 可把过大结果持久化并换成 preview / 引用形式
   - query 前 `applyToolResultBudget()` 执行 message-level budget，并通过 `recordContentReplacement()` 记录 replacement
   - microcompact 要么在 API 层按 `tool_use_id` 发 cache edits，要么把旧 `tool_result.content` 直接改成 `[Old tool result content cleared]`
   - [`src/utils/toolResultStorage.ts:315`](/Users/leocham/Documents/code/claude-code/src/utils/toolResultStorage.ts#L315)
   - [`src/query.ts:372`](/Users/leocham/Documents/code/claude-code/src/query.ts#L372)
   - [`src/utils/toolResultStorage.ts:924`](/Users/leocham/Documents/code/claude-code/src/utils/toolResultStorage.ts#L924)
   - [`src/utils/sessionStorage.ts:1494`](/Users/leocham/Documents/code/claude-code/src/utils/sessionStorage.ts#L1494)
   - [`src/services/compact/microCompact.ts:298`](/Users/leocham/Documents/code/claude-code/src/services/compact/microCompact.ts#L298)
   - [`src/services/compact/microCompact.ts:472`](/Users/leocham/Documents/code/claude-code/src/services/compact/microCompact.ts#L472)

7. resume 恢复的是已有 replacement 决策，而不是简单忽略它们。`reconstructContentReplacementState()` 用 transcript 中的 replacement records 重建 `replacements` 和 `seenIds`；`sessionRestore.ts` 还会在 fork-session 情况下补写这些 records。
   - [`src/utils/toolResultStorage.ts:944`](/Users/leocham/Documents/code/claude-code/src/utils/toolResultStorage.ts#L944)
   - [`src/utils/sessionRestore.ts:448`](/Users/leocham/Documents/code/claude-code/src/utils/sessionRestore.ts#L448)

8. built-in 与 MCP tools 在 query loop 外层共享同一工具池和同一执行出口。`assembleToolPool()` 负责合池；`runToolUse()` 从当前可见工具池里统一查找并执行工具。
   - [`src/tools.ts:345`](/Users/leocham/Documents/code/claude-code/src/tools.ts#L345)
   - [`src/services/tools/toolExecution.ts:297`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L297)

9. deferred tools 的直接证据主要落在 schema 暴露层，而不是外层闭环分叉：
   - `isDeferredTool()` 把 MCP tools 和 `shouldDefer: true` 工具归入 deferred 集合
   - `claude.ts` 在 `useToolSearch` 时只把已发现的 deferred tools 放进 `filteredTools`
   - `buildSchemaNotSentHint()` 说明 deferred tool 常见失败场景是 schema 未发送给 API
   - [`src/tools/ToolSearchTool/prompt.ts:62`](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L62)
   - [`src/services/api/claude.ts:1152`](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1152)
   - [`src/services/tools/toolExecution.ts:573`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L573)

## 高可信推断

1. Claude Code 的工具协议明显呈现出一种“assistant 先产生命令，执行层返回观察，再进入下一轮推理”的循环式结构。这个判断来自 query loop 的阶段组织和对 `tool_result` 的强制闭环要求，而不是仓库显式声明了某个框架名。

2. 对 deferred tools 来说，当前 checkout 更像是在“工具 schema 何时进入模型可见工具池”这一层做延迟装载，而不是在 query loop 外层另起一条 `tool_use -> tool_result` 闭环。这个推断的依据是：执行阶段仍落到同一个 `runToolUse()` 出口，而直接证据主要都集中在 `filteredTools` 与 tool search 发现逻辑上。

## 暂不能下结论

1. 不能把服务端 cache-edit 的内部命中与恢复语义写成已确认事实。当前 checkout 能看到的是客户端如何登记、重发和 pin `cache_edits`，但看不到服务端内部实现。

2. 不能在本 topic 内把 deferred tools 的跨轮发现、披露、compact 保留、恢复链路完整写成已确认机制。相关证据分散在 tool-search 主题，当前只够支持“外层闭环未见独立分叉、直接差异主要落在 schema 暴露层”。

3. 不能把所有 remote / teleport / CCR 恢复场景下的完整 assistant/tool_result 重建行为写成完全覆盖。当前能确认的是 API 前 pairing 修补与若干 resume 守门逻辑，而不是所有远端场景的端到端行为都已在本轮验证。
