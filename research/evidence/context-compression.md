# context-compression 证据说明

## 研究范围

只研究当前仓库里“上下文压缩如何被触发、如何改写会话、压缩后如何继续运行”的实现机制，不展开 session memory 内容模板本身，也不展开 context-collapse 的完整策略。

## 直接证据

- 自动压缩的阈值、守门条件、session memory 优先级、传统 compact 回退、连续失败熔断，见 `src/services/compact/autoCompact.ts`。
- 手动 `/compact` 先试 session memory，再退回传统 compact；压缩前先跑 microcompact，见 `src/commands/compact/compact.ts`。
- 传统完整压缩与局部压缩都产出统一 `CompactionResult`，并通过 `buildPostCompactMessages()` 组装为 `boundary + summary + kept messages + attachments + hooks`，见 `src/services/compact/compact.ts`。
- `compact_boundary` 会记录触发来源、压缩前 token、用户上下文、摘要消息数，并可标注 `preservedSegment` 用于修补保留段链路，见 `src/utils/messages.ts` 与 `src/services/compact/compact.ts`。
- 局部 summarize 支持 `from` 与 `up_to` 两个方向，并在 summary message 上记录 `summarizeMetadata`，见 `src/services/compact/compact.ts` 与 `src/components/MessageSelector.tsx`。
- `CompactSummary`、`CompactBoundaryMessage`、`sdkMessageAdapter` 表明压缩结果会被显式渲染成会话事件，而不是完全隐藏，见 `src/components/CompactSummary.tsx`、`src/components/messages/CompactBoundaryMessage.tsx`、`src/remote/sdkMessageAdapter.ts`。
- session memory compaction 会等待抽取完成、读取 session memory 文件、按 `lastSummarizedMessageId` 和最小保留配额计算 `messagesToKeep`，失败时返回 `null` 交给上层回退，见 `src/services/compact/sessionMemoryCompact.ts`。
- session memory 平时通过 post-sampling hook 异步抽取，成功后会在安全条件下更新 `lastSummarizedMessageId`，见 `src/services/SessionMemory/sessionMemory.ts` 与 `src/services/SessionMemory/sessionMemoryUtils.ts`。
- session memory 内容插入 compact summary 前会做 section 级截断，见 `src/services/SessionMemory/prompts.ts`。
- 远端连接对 compaction 期间的 `4001 session not found` 做暂态重连容错，见 `src/remote/SessionsWebSocket.ts`。

## 高可信推断

- `context-compression` 在当前仓库里应被理解为统一的“会话再表示层”，而不是仅指 `/compact` 命令，因为自动压缩、session-memory 压缩和消息选择器局部 summarize 最终都收敛到相同的边界/摘要/保留段结构。
- session memory 的设计目标应是把摘要生成前移到平时后台维护，以降低真正接近上下文上限时的延迟和不确定性；这一点源码没有直接写成设计宣言，但从“优先尝试 session memory compaction，失败再退回传统 compact”的顺序可以稳定推出。
- 压缩后的附件回灌不是展示优化，而是恢复机制的一部分，因为文件、计划、技能、工具声明都被单独重新注入，而不是完全依赖自然语言摘要携带。

## 暂不能下结论

- `microcompact` 对每类工具结果的最终替换形态和缓存联动细节，在当前未继续展开 `cachedMicrocompact` 等相关文件前，不能完整下结论。
- 传统 compact 调用的模型侧摘要质量控制、`formatCompactSummary()` 的完整裁剪行为，以及服务端 compaction API 的内部实现，当前 checkout 不能直接确认。
- GrowthBook 开关在生产环境中的真实启用比例和默认开关策略，当前仓库只展示调用点，不能据此断言实际线上行为。

