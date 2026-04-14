# tool-search

## 研究范围

本文只研究 Claude Code 里 ToolSearch 这条机制链如何实现：deferred tool 如何先以名称出现、何时通过 ToolSearch 返回 `tool_reference`、discovered state 如何从消息历史形成并跨轮保留，以及它如何改变后续请求真正暴露给模型的工具池。

## 直接证据

1. `ToolSearchTool` 的 prompt 直接把职责写成“抓取 deferred tools 的完整 schema 定义，使其可调用”，并说明在工具被 fetch 之前只有名字，没有参数 schema ([src/tools/ToolSearchTool/prompt.ts:27](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L27), [src/tools/ToolSearchTool/prompt.ts:44](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L44))。
2. `isDeferredTool()` 明确规定 deferred pool 的形成方式：`alwaysLoad` 优先豁免，MCP 工具默认 deferred，`ToolSearch` 自身不可 deferred，普通工具只有 `shouldDefer: true` 才 deferred ([src/tools/ToolSearchTool/prompt.ts:53](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L53))。
3. `getToolSearchMode()`、`isToolSearchEnabledOptimistic()`、`isToolSearchEnabled()` 共同决定 ToolSearch 是否启用，条件包含环境开关、代理兼容性、模型是否支持 `tool_reference`、`ToolSearchTool` 是否可用，以及 `tst-auto` 下的阈值判断 ([src/utils/toolSearch.ts:154](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L154), [src/utils/toolSearch.ts:270](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L270), [src/utils/toolSearch.ts:385](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L385))。
4. `ToolSearchTool.call()` 支持 `select:` 和关键词搜索；命中时 `mapToolResultToToolResultBlockParam()` 返回的是 `tool_result.content` 里的 `tool_reference` blocks，而不是自然语言答案；无命中时可返回 pending MCP servers ([src/tools/ToolSearchTool/ToolSearchTool.ts:328](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L328), [src/tools/ToolSearchTool/ToolSearchTool.ts:363](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L363), [src/tools/ToolSearchTool/ToolSearchTool.ts:440](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L440))。
5. `extractDiscoveredToolNames()` 会扫描 user message 中 `tool_result.content[]` 里的 `tool_reference.tool_name`，构造 discovered set；同一函数也会读取 compact boundary 的 `compactMetadata.preCompactDiscoveredTools` ([src/utils/toolSearch.ts:525](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L525), [src/utils/toolSearch.ts:545](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L545))。
6. `claude.ts` 在 `useToolSearch` 为真时，用 `extractDiscoveredToolNames(messages)` 重算 `filteredTools`，只把非 deferred 工具、`ToolSearchTool` 和已 discovered 的 deferred 工具发送给 API ([src/services/api/claude.ts:1120](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1120), [src/services/api/claude.ts:1154](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1154))。
7. `toolToAPISchema()` 支持在逐请求阶段叠加 `defer_loading: true`；`claude.ts` 调它时把 `willDefer(tool)` 作为 overlay 传入 ([src/utils/api.ts:119](/Users/leocham/Documents/code/claude-code/src/utils/api.ts#L119), [src/utils/api.ts:211](/Users/leocham/Documents/code/claude-code/src/utils/api.ts#L211), [src/services/api/claude.ts:1231](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1231))。
8. deferred tool 名单对模型的暴露有两条实现路径：旧路径是 `<available-deferred-tools>` prepend；新路径是 `deferred_tools_delta` attachment 渲染成 `<system-reminder>` ([src/tools/ToolSearchTool/prompt.ts:31](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L31), [src/services/api/claude.ts:1327](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1327), [src/utils/attachments.ts:1455](/Users/leocham/Documents/code/claude-code/src/utils/attachments.ts#L1455), [src/utils/messages.ts:4180](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L4180))。
9. compact 会把 discovered set 快照写入 `preCompactDiscoveredTools`，自动 compact 和手动 compact 两条路径都这样做 ([src/services/compact/compact.ts:598](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L598), [src/services/compact/compact.ts:1021](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L1021))。
10. 消息层有专门的 ToolSearch 兼容处理：工具下线时去掉无效 `tool_reference`；ToolSearch 关闭时去掉 `tool_reference` 与 `caller`；若 `tool_reference` 消息带 text sibling，会把 sibling 挪走以避免异常模式污染生成 ([src/utils/messages.ts:1536](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L1536), [src/utils/messages.ts:1673](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L1673), [src/utils/messages.ts:1910](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L1910))。
11. 执行侧的 `buildSchemaNotSentHint()` 会在 deferred tool 未进入 discovered set 时提示先执行 `ToolSearch select:<tool>` 再重试，说明 discovered state 直接影响调用正确性 ([src/services/tools/toolExecution.ts:572](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L572))。

## 高可信推断

1. ToolSearch 的本体不是搜索结果排序，而是“按需把 deferred tool schema 暴露进后续 prompt”的协议层。这个推断来自三点同时成立：`ToolSearchTool` 返回 `tool_reference` 而非最终答案；`extractDiscoveredToolNames()` 会从历史恢复 discovered set；`claude.ts` 会据此缩放 `filteredTools`。
2. discovered state 选择落在 transcript 而非单独存储，意味着这套机制被设计成可随会话历史重放、可经 compact 快照延续、可在 resume 后恢复。这是从状态只来源于消息扫描和 compact boundary 快照这一结构推出来的。
3. “名字先可见、schema 后披露”是该协议最关键的组织方式。因为 `claude.ts` 仍把完整 `tools` 传给 `toolToAPISchema()`，但只把 `filteredTools` 真正发给 API，这更像故意拆开“发现入口”和“可调用集合”，而不是简单隐藏工具。

## 暂不能下结论

1. 当前仓库没有直接附带一段真实 transcript 或线上的 API 原始响应，能逐项证明服务端把 `tool_reference` 展开成怎样的完整 `<functions>` 块。相关说法目前主要来自 prompt 文案、工具实现注释和消息处理注释。
2. 不能仅凭当前 checkout 判断所有 provider 上 `tool_reference` 展开后的细节是否完全一致。代码里只有门禁、beta header 与兼容清洗逻辑，没有提供跨 provider 的端到端样本。
3. `deferred_tools_delta` 在 `tst-auto` 低于阈值时与真实 ToolSearch 开关存在一处源码已知的窄缝；能确认这是已知边角情况，但不能只靠当前代码断言线上触发频率或用户体感影响。
