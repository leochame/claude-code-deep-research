# ToolSearch：Claude Code 如何把 deferred tool 的发现、披露、保留与后续装载组织成一条协议

`tool-search` 在当前仓库里解决的不是“如何搜索工具”，而是“如何让一批不适合首轮全量下发 schema 的工具，先被模型知道名字，再在需要时变成真正可调用的工具”。`ToolSearchTool` 的 prompt 直接把职责写成“抓取 deferred tools 的完整 schema 定义，使其可调用”，并明确说明在 fetch 之前模型只有工具名，没有参数 schema，所以还不能稳定调用 ([src/tools/ToolSearchTool/prompt.ts:27](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L27), [src/tools/ToolSearchTool/prompt.ts:40](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L40))。真正需要解释的，是 Claude Code 如何把“名字先出现、schema 后披露、发现结果写回历史、后续请求再据此改写工具池”串成一条闭环协议。

## 1. 协议的起点不是搜索，而是把工具拆成“可先声明”与“可立即调用”两层

这条机制先回答的是“哪些工具不该在首轮直接把完整 schema 塞进 prompt”。`isDeferredTool()` 把 deferred pool 的边界写得很明确：`alwaysLoad` 是最高优先级豁免；MCP 工具默认 deferred；`ToolSearch` 自己不能 deferred；部分通信入口工具也被强制首轮可见；普通内建工具只有显式设置 `shouldDefer: true` 才进入这层 ([src/tools/ToolSearchTool/prompt.ts:53](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L53), [src/tools/ToolSearchTool/prompt.ts:65](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L65), [src/tools/ToolSearchTool/prompt.ts:79](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L79), [src/tools/ToolSearchTool/prompt.ts:110](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L110))。

这里的关键不是“哪些工具属于 MCP”，而是当前实现把多类工具统一进同一套延迟装载协议。MCP 工具默认走 deferred；普通工具可以用 `shouldDefer` 接入；`alwaysLoad` 是跳出该协议的逃生口；`ToolSearch` 本身必须常驻，因为没有它就没有后续装载入口。也就是说，当前仓库并不是给 MCP 单独补了一层搜索，而是把“能力先声明、schema 后披露”抽成一条通用装载协议。

但 deferred tool 又不能完全从首轮上下文里消失，否则模型连“有这项能力”都不知道。当前实现有两条名字暴露路径。旧路径是在消息前 prepend 一个 `<available-deferred-tools>` 块；新路径是 `deferred_tools_delta` attachment，它会被转成 `<system-reminder>`，告诉模型哪些 deferred tools 现在可以通过 ToolSearch 获取 ([src/services/api/claude.ts:1327](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1327), [src/utils/attachments.ts:1455](/Users/leocham/Documents/code/claude-code/src/utils/attachments.ts#L1455), [src/utils/messages.ts:4180](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L4180))。这一步只暴露名字，不暴露完整 schema，因此它提供的是“发现入口”，不是“直接调用资格”。

## 2. ToolSearch 返回的不是任务答案，而是“把工具 schema 装入后续上下文”的协议事件

`ToolSearchTool.call()` 支持两种入口：`select:<tool_name>` 用于按名字精确装载，关键词搜索用于在 deferred pool 中找候选 ([src/tools/ToolSearchTool/ToolSearchTool.ts:328](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L328), [src/tools/ToolSearchTool/ToolSearchTool.ts:398](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L398))。这一步容易被误写成“搜索逻辑”，但它真正重要的是结果的形状，而不是排序算法。

命中时，`mapToolResultToToolResultBlockParam()` 返回的不是自然语言说明，而是 `tool_result.content` 里的 `tool_reference` blocks；无命中时才退回文本，并可附带 pending MCP server，提示稍后重试可能出现新的 deferred tools ([src/tools/ToolSearchTool/ToolSearchTool.ts:425](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L425), [src/tools/ToolSearchTool/ToolSearchTool.ts:440](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L440))。因此 ToolSearch 的直接产物不是“告诉模型答案”，而是“往会话里写入一个 schema 引用事件”。

`select:` 路径还刻意允许“选择一个已经存在于完整工具集合里的名字”，即便它不在当前 deferred set，也会把这次选择视为 harmless no-op，而不是报错 ([src/tools/ToolSearchTool/ToolSearchTool.ts:351](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L351))。这说明 ToolSearch 的重点不是提供一次性的查询体验，而是稳定地产生一条历史痕迹，让后续轮次能够据此推导“这个工具已经被披露过 schema”。

## 3. discovered state 不单独存储，而是从 transcript 里派生并在 compact 边界续存

协议的状态中枢是 `extractDiscoveredToolNames()`。它不会去读一张独立的“已加载工具表”，而是直接扫描消息历史：用户消息里的 `tool_result.content[]` 只要包含 `tool_reference.tool_name`，该工具就进入 discovered set；如果遇到 compact boundary，还会一并读回 `compactMetadata.preCompactDiscoveredTools` ([src/utils/toolSearch.ts:525](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L525), [src/utils/toolSearch.ts:545](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L545), [src/utils/toolSearch.ts:554](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L554))。

这说明 Claude Code 没有把 discovered state 设计成另一套独立持久化状态，而是把它设计成 transcript 的派生状态。基于当前实现，可以高可信地提炼出三个后果。第一，后续轮次恢复已发现工具不依赖另一个状态仓。第二，resume 时只要能重放已有 transcript，就能重建 discovered set。第三，compact 会吃掉原始 `tool_reference` 块，所以系统必须额外把 discovered 快照塞进 compact boundary，才能让这套状态跨摘要继续成立。

`compact.ts` 正面实现了这个补位。自动 compact 和手动 compact 都会先对压缩前消息调用 `extractDiscoveredToolNames()`，再把结果写进 `preCompactDiscoveredTools`，因为摘要正文本身不会保留原始 `tool_reference` 块 ([src/services/compact/compact.ts:598](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L598), [src/services/compact/compact.ts:602](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L602), [src/services/compact/compact.ts:1021](/Users/leocham/Documents/code/claude-code/src/services/compact/compact.ts#L1021))。所以 compact 在这条机制里不是普通摘要流程，而是 discovered state 的续存节点。

## 4. 后续请求不会“理解一下历史就算了”，而是显式消费 discovered state 来改写真实工具池

ToolSearch 之所以是一条协议，而不是一段提示词，关键在于后续 API 请求会主动消费 discovered state。`claude.ts` 在构造请求时先调用 `isToolSearchEnabled()` 决定这套机制是否启用，再预计算 deferred tool 名单；如果协议开启，就用 `extractDiscoveredToolNames(messages)` 重建 discovered set，然后只把三类工具放进 `filteredTools`：非 deferred 工具、`ToolSearchTool` 本身、以及已经进入 discovered set 的 deferred 工具 ([src/utils/toolSearch.ts:270](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L270), [src/services/api/claude.ts:1120](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1120), [src/services/api/claude.ts:1154](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1154))。

这一步是整条机制的闭环。未被发现的 deferred tools 仍存在于本地 `tools` 集合里，也可能继续以名字被模型看到，但它们不会作为完整 schema 真正发往 API。只有先通过 ToolSearch 写入 `tool_reference`，进入 discovered set，后续请求才会把它们升级到 `filteredTools` 里。这也是为什么 topic 必须围绕“能力发现 -> schema 披露 -> discovered state 保留 -> 后续工具池装载”来写，而不能退回“搜索功能介绍”。

实现上还有一个非常关键的拆分：`toolToAPISchema()` 在生成单个工具 schema 时仍然拿到完整 `tools` 列表，所以 `ToolSearchTool` 的 prompt 能列出全部 deferred tools 名称；但真正被转换并发往 API 的却是 `filteredTools` ([src/services/api/claude.ts:1231](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1231), [src/utils/api.ts:211](/Users/leocham/Documents/code/claude-code/src/utils/api.ts#L211))。这正是“名字先声明、schema 后披露”在实现里的编码位置。模型可以先知道有哪些能力，但只有 discovered set 里的那部分能力，才真正拥有完整调用 schema。

协议还会把这种分层写进请求形状。`toolToAPISchema()` 支持叠加 `defer_loading: true`，而 `claude.ts` 会在 ToolSearch 开启时对将被延迟装载的工具加上这个 overlay ([src/utils/api.ts:223](/Users/leocham/Documents/code/claude-code/src/utils/api.ts#L223), [src/services/api/claude.ts:1202](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1202), [src/services/api/claude.ts:1236](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1236))。因此 ToolSearch 不是只靠提示词约定的软约束，而是同时改变了消息历史和工具 schema 外形。

## 5. 门禁、失败恢复与历史清洗，都是为了保证这条协议能在跨轮和变更场景下继续成立

这条协议不是无条件开启。`getToolSearchMode()` 决定当前是 `tst`、`tst-auto` 还是 `standard`；`isToolSearchEnabledOptimistic()` 负责决定 ToolSearch 是否值得被提前放进基础工具集；`isToolSearchEnabled()` 才在具体请求上综合模型是否支持 `tool_reference`、`ToolSearchTool` 是否仍在工具池里，以及 `tst-auto` 是否达到阈值，给出最终启用判定 ([src/utils/toolSearch.ts:154](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L154), [src/utils/toolSearch.ts:270](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L270), [src/utils/toolSearch.ts:385](/Users/leocham/Documents/code/claude-code/src/utils/toolSearch.ts#L385), [src/tools.ts:247](/Users/leocham/Documents/code/claude-code/src/tools.ts#L247))。换句话说，ToolSearch 不是“只要有 deferred tools 就一定开”，而是“只有请求形状、模型能力和装载入口都能支撑这条协议时才开”。

失败恢复也围绕 discovered state 收口。`buildSchemaNotSentHint()` 会在 deferred tool 因为 schema 没被送进 API 而触发参数校验失败时，补上一段明确提示：这个工具还不在 discovered-tool set 里，应先执行 `ToolSearch select:<tool>` 再重试 ([src/services/tools/toolExecution.ts:572](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L572))。这说明 discovered state 不是附带优化，而是 typed 参数能否被稳定生成的前置条件之一。

历史清洗则负责处理协议条件变化后的残留痕迹。工具下线时，会从用户消息里的 `tool_result` 中移除指向不可用工具的 `tool_reference`；当前请求不再启用 ToolSearch 时，会去掉 `tool_reference` 和 assistant 侧 `caller` 字段，避免不支持该 beta 形状的请求直接报错；如果 `tool_reference` 同条消息上还混入文本 sibling，系统会把这些文本迁走，以避免服务端展开函数定义后形成异常 turn pattern ([src/utils/messages.ts:1536](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L1536), [src/utils/messages.ts:1673](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L1673), [src/utils/messages.ts:1734](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L1734), [src/utils/messages.ts:1910](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L1910))。这类代码进一步说明客户端把 `tool_reference` 当成会改变后续工具池的协议对象，而不是普通说明文本。

## 证据边界

基于当前 checkout，可以直接确认的是：Claude Code 已把 ToolSearch 实现成一条 deferred tool 的发现与延迟装载协议。它先划出 deferred pool，再把工具名作为发现入口暴露给模型；需要时通过 ToolSearch 返回 `tool_reference`；随后从 transcript 与 compact boundary 中恢复 discovered state；最后按 discovered state 重新裁剪后续请求真正发给 API 的工具池。

需要控制表述强度的地方也很明确。当前仓库能够直接证明客户端围绕 `tool_reference` 组织了发现、状态恢复和 schema 过滤，但没有附带真实线上 transcript 或跨 provider 的原始 API 响应，因此正文不能进一步断言所有 provider 上 `tool_reference` 的展开细节完全一致。另一个边界是 `deferred_tools_delta` 的启用条件只镜像了 ToolSearch 门禁的同步部分，`tst-auto` 低于阈值时会存在一条已知窄缝：提醒文本可能出现，但真实 ToolSearch 请求未必开启 ([src/utils/attachments.ts:1458](/Users/leocham/Documents/code/claude-code/src/utils/attachments.ts#L1458))。基于当前证据，只能确认这条边界存在，不能推断其线上触发频率。
