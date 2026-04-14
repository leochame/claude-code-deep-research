# Topic
tool-protocol

## Theme
研究 Claude Code 的工具协议。

这里的主题不是列举 Claude Code 有哪些工具，也不是抽象解释 API 里有 `tool_use` / `tool_result` 两种 block，而是把 `tool-protocol` 这个标题本身解释清楚：在当前仓库里，工具调用如何进入 `query loop` 主干，如何成为继续下一轮的条件，以及工具结果怎样在执行、归一化、预算控制、压缩、持久化、恢复与失败补全之后重新进入后续上下文。

正文应重点回答下面几类问题：

- 工具调用为什么不是附属能力，而是主循环协议的一部分：assistant 实际产生 `tool_use` block 之后，代码如何据此决定这一轮还不能收束，必须进入执行层并继续下一轮。
- 主循环真正依赖的续跑信号是什么：为什么 `stop_reason === "tool_use"` 不足以构成可靠判断，代码实际如何根据流式收到的 `tool_use`、已收集的 `toolUseBlocks`、以及后续生成的 `toolResults` 组织下一轮状态。
- 一次工具调用如何从 assistant block 进入执行层：当前仓库里串行、并行、流式执行、progress、attachment、fallback、abort 分别怎样接入这条链路，哪些消息会立即回流，哪些会先留在中间执行层。
- 为什么协议完整性如此重要：当 assistant 已经发出了 `tool_use`，但工具不存在、执行报错、被中断、被拒绝、被 streaming fallback 丢弃，或者 query 自身异常退出时，系统如何补齐 synthetic `tool_result`，避免闭环断裂。
- `tool_result` 为什么不是原样回填：原始工具输出如何被转换成 Claude Code 内部可继续推理的结果消息，何时原样保留，何时替换成 preview、文件引用、错误结果或别的中介表示。
- 工具结果如何被治理并重新进入上下文：大结果何时落盘，何时触发 message-level budget，microcompact 如何按 `tool_use_id` 清理旧结果，resume / rewind / transcript 恢复时又如何重建同一批结果及其替换决策。
- 内建工具、MCP 工具和 deferred tools 如何接入同一条闭环：对 query loop 来说它们是否共享同一外层协议；如果共享，差异具体落在哪一层工具适配、结果转换、鉴权与错误封装上。
- 这套实现应如何概念化：为什么它明显呈现出一种 CodeAct-like 的“先行动、再观察结果、再继续推理”的循环式工具推理结构，但又不应被写成仓库显式实现了某个名为 CodeAct 的框架。

不要把这篇文章写成工具总览，也不要把重点滑到 MCP 概念介绍或单个工具功能细节；这篇文章的主问题始终是“Claude Code 如何通过 `tool_use -> execution -> tool_result -> next turn` 这条闭环，把工具调用纳入主循环，并在失败、压缩、恢复等边界条件下保持协议不破”。
