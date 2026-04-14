# context-management 证据说明

## 研究范围

本 topic 只研究当前仓库里“上下文材料怎样进入推理、在推理后如何继续留在链路里、以及 compact/resume/fork/subagent 怎样改变其形态”。不扩写 Claude Code 总体架构，也不单独展开 prompt cache、context collapse 或 session memory 的全部内部实现。

## 直接证据

- `src/query.ts`
  - 每轮从 `getMessagesAfterCompactBoundary(messages)` 开始，只取最近 compact 边界之后的消息进入模型视图。
  - 在真正调用模型前，依次应用 `applyToolResultBudget()`、snip、microcompact、context collapse、autocompact。
  - relevant memory 通过 `startRelevantMemoryPrefetch()` 提前异步启动，在工具执行和附件注入之后才按是否已完成决定是否注入。
  - tool 执行完成后才调用 `getAttachmentMessages()`，代码注释明确说明不能把普通 user message 与 tool_result 交错发送给 API。
  - 下一轮状态由 `messagesForQuery + assistantMessages + toolResults` 组成，`toolResults` 同时包含 tool_result 和 attachment。

- `src/context.ts` 与 `src/utils/api.ts`
  - `getUserContext()` / `getSystemContext()` 是 memoized 的长期上下文来源。
  - `appendSystemContext()` 把系统上下文拼到 system prompt。
  - `prependUserContext()` 把用户上下文包装成前置 meta user message。

- `src/utils/attachments.ts`
  - `getAttachments()` 把附件拆成用户输入触发附件、线程级附件、主线程专属附件，并保持先后顺序。
  - `startRelevantMemoryPrefetch()` 说明 relevant memory 是异步预取、延迟消费的。
  - `filterDuplicateMemoryAttachments()` 说明 memory 注入需要同时参考历史 attachment 和 `readFileState` 去重。
  - `getSkillListingAttachments()` / `suppressNextSkillListing()` 说明 resume 不会盲目重发已存在的 skill listing。

- `src/utils/messages.ts`
  - `normalizeMessagesForAPI()` 会把 transcript 形态规整成 API 形态：合并连续 user turn、合并同一 `message.id` 的 assistant 流式碎片、转写 attachment、清理不合法内容。
  - `filterOrphanedThinkingOnlyMessages()` 和 `ensureToolResultPairing()` 说明 resume/异常后会修复或清理不合法的 thinking/tool 协议残留。
  - `getMessagesAfterCompactBoundary()` 说明 compact 边界是模型视图切割点。

- `src/utils/toolResultStorage.ts`
  - `applyToolResultBudget()` / `enforceToolResultBudget()` 会把超预算 tool_result 持久化为磁盘文件并替换为 preview stub。
  - `ContentReplacementRecord` / `reconstructContentReplacementState()` 说明这些替换决策会被记入 transcript，并在 resume 后重建。

- `src/services/compact/compact.ts` 与 `src/services/compact/microCompact.ts`
  - `buildPostCompactMessages()` 说明 compact 后会生成边界、摘要、恢复附件和 hook 结果，而不是只保留摘要文本。
  - `microcompactMessages()` 说明 microcompact 的目标是清理特定工具的旧结果内容，而不是总结整段对话。

- `src/utils/forkedAgent.ts` 与 `src/tools/AgentTool/resumeAgent.ts`
  - `runForkedAgent()` 通过 `CacheSafeParams` 共享父线程的 cache-critical 前缀。
  - `createSubagentContext()` 默认克隆 `readFileState`、`contentReplacementState`，并隔离大部分可变回调。
  - `resumeAgent.ts` 会加载 sidechain transcript，重建 replacement state，并按 fork/非 fork 路径恢复上下文。

## 高可信推断

- Claude Code 把“模型可见上下文”实现成每轮重新投影的工作集，而不是直接使用完整 transcript。
  - 依据是 `query.ts` 每轮都会从 compact 边界后消息重新走一遍预算、压缩和注入链。

- relevant memory 与 skill discovery 被设计成“尽早准备、尽量不阻塞、能赶上本轮就注入”的延迟上下文材料。
  - 依据是预取在轮次开始时启动，收集发生在工具执行后，且没准备好就跳过当前轮。

- tool_result 被实现成需要生命周期管理的上下文资源，而不是普通历史文本。
  - 依据是它有独立的 pairing 修复、预算替换、持久化、resume 重建和 microcompact 清理链路。

- compact 的真实目标是重建一份新的最小可运行上下文，而不是把所有历史压成一段自然语言摘要。
  - 依据是 compact 后还会恢复文件附件、delta 附件和 hook 结果。

## 暂不能下结论

- 服务端 prompt cache 的完整 key 与命中规则。
  - 仓库注释多次强调“前缀一致”与 cache hit，但这是基于客户端调用约束和注释的推断，无法从当前 checkout 直接验证服务端完整行为。

- `contextCollapse` 的完整内部存储结构与摘要算法细节。
  - 当前稿件只使用 `query.ts` 中可直接看到的外部行为，没有展开其内部模块实现。

- `session memory` 生成摘要内容的内部策略与质量标准。
  - `sessionMemoryCompact.ts` 能确认它会在 compact 时替换上下文形态，但本文没有继续追读其摘要生成链的更深实现。
