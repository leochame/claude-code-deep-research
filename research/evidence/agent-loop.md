# agent-loop 证据说明

## 研究范围

只研究当前仓库里一次 agent 回复如何被组织成可继续、可中断、可终止、可恢复的循环机制。

重点覆盖：

- 本地主循环从哪些入口进入 `query()`
- 一轮 assistant 输出如何转入工具执行，再回灌下一轮输入
- 中断、compact、max-output-tokens、stop hook 等路径如何改变 loop 推进
- resume 如何基于 transcript 重建下一次 loop 起点

不展开为独立主题的内容：

- 单个工具协议细节
- compact/context management 的完整内部策略
- 远端服务端 loop 的内部实现

## 直接证据

- `src/query.ts`
  - `query()` 只是包装器，真实主循环在 `queryLoop()`
  - `State` 持有 `messages`、`toolUseContext`、压缩跟踪、恢复计数、`transition` 等跨迭代状态
  - 每轮都重建 `messagesForQuery`，依次经过 tool result budget、snip、microcompact、context collapse、autocompact
  - 流式消费模型输出时收集 `assistantMessages`、识别 `toolUseBlocks`、根据 `needsFollowUp` 决定结束还是继续
  - 工具执行后显式把 `messagesForQuery + assistantMessages + toolResults` 写回下一轮 `state.messages`
  - prompt-too-long、reactive compact、max-output-tokens、stop hook、token budget 等恢复路径都通过改写 `state` 后 `continue` 回主循环
  - 中断时会补齐缺失的 `tool_result` 或合成错误结果，避免遗留未闭合 `tool_use`

- `src/QueryEngine.ts`
  - SDK/headless 路径通过 `submitMessage()` 调用 `query()`
  - `query()` 的输出被持续写入 transcript，并用于汇总 usage、stop_reason 和最终 result
  - compact boundary 写入前会先 flush 保留段尾部，说明 transcript 结构会影响后续 resume

- `src/screens/REPL.tsx`
  - 交互 REPL 在准备完 messages、system prompt、user/system context 后直接调用 `query()`

- `src/tasks/LocalMainSessionTask.ts`
  - 后台 main session 不是另一套 loop，而是独立启动同一个 `query()`，并把消息写入 sidechain transcript

- `src/services/tools/toolOrchestration.ts`
  - 工具按并发安全性分批，只读型可并发，非并发安全工具串行执行

- `src/services/tools/StreamingToolExecutor.ts`
  - 流式工具执行维护 `queued/executing/completed/yielded` 状态
  - 工具可提前执行，但结果通过受控顺序吐出
  - sibling error、用户中断、streaming fallback 都会生成 synthetic tool result

- `src/utils/conversationRecovery.ts`
  - resume 前会过滤 unresolved `tool_use`、orphaned thinking-only assistant、空白 assistant
  - 会检测 turn interruption；若中断发生在 turn 中，会补一条 “Continue from where you left off.” meta user message

- `src/utils/sessionRestore.ts`
  - resume 会恢复 session id/worktree、context-collapse 持久化记录、agent 设定、content replacement 等
  - 恢复后重新回到正常 query 入口，而不是恢复原 JS 执行栈

- `src/utils/sessionStorage.ts`
  - `recordContentReplacement()` 说明 tool result 替换记录会被单独持久化
  - `applyPreservedSegmentRelinks()` 说明 compact 后 resume 需要根据 preserved segment 元数据重接 transcript 链

## 高可信推断

- 当前仓库把 agent loop 的统一核心放在 `query()`，是为了让 REPL、SDK、后台任务共享同一套继续/恢复/终止语义，而把各入口差异留在外层包装中处理。
- transcript 在这里不是单纯日志，而是下一次 loop 和 resume 的结构化输入来源；否则不会需要 compact relink、content replacement 恢复和 unresolved tool use 清理。
- 恢复路径统一通过“改写 `state` 再继续 while 循环”实现，说明作者有意把多种 retry/continuation 收敛进同一主线，而不是分散成多处局部重试逻辑。

## 暂不能下结论

- 远端 CCR/remote 服务端内部是否也使用与本地 `queryLoop()` 等价的状态组织，当前 checkout 不能直接确认。
- 某些设计取舍背后的产品级动机，例如为什么优先 transcript 可恢复性而不是更轻量的运行态，源码结构能支持高可信推断，但没有直接的显式设计说明。
