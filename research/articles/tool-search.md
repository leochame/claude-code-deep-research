# ToolSearch：Claude Code 如何把 deferred tool 的发现、披露、续存与装载组织成一条协议

`tool-search` 在当前仓库里解决的不是“如何搜索工具”，而是“如何让一批不适合首轮全量下发 schema 的工具，先以名字进入模型视野，再在需要时把其中一部分升级成真正可调用的工具”。`ToolSearchTool` 的 prompt 直接把职责写成“抓取 deferred tools 的完整 schema 定义，使其可调用”，并强调在 fetch 之前模型只知道名字，不知道参数 schema，所以工具还不能被可靠调用 ([src/tools/ToolSearchTool/prompt.ts:27](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/prompt.ts#L27), [src/tools/ToolSearchTool/prompt.ts:44](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/prompt.ts#L44))。因此，ToolSearch 的实现核心不是返回一段搜索说明，而是维护一条有状态的协议链：先声明 deferred pool，再把命中结果写成 `tool_reference`，再从 transcript 恢复 discovered state，最后用这份状态改写后续请求真实暴露给模型的工具池。

这条链背后的硬约束是：知道某个工具存在，不等于已经拿到了它的调用资格。只有当 ToolSearch 把该工具写进会话历史中的 `tool_reference`，后续请求才会把它当成已披露 schema 的工具继续发送。后面的 compact 桥接、消息清洗和执行侧失败提示，都是在保护这条约束不被破坏。

## 1. 协议起点不是搜索，而是把工具拆成“先声明名字”和“真正可调用”两层

ToolSearch 的起点是 deferred pool 的划分。`isDeferredTool()` 把规则写得很明确：`alwaysLoad` 是最高优先级的豁免，MCP 工具默认 deferred，`ToolSearch` 自身不能 deferred，一些必须首轮立即可见的通信类工具也会被排除，而普通内建工具只有显式 `shouldDefer: true` 才会进入 deferred pool ([src/tools/ToolSearchTool/prompt.ts:53](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/prompt.ts#L53), [src/tools/ToolSearchTool/prompt.ts:65](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/prompt.ts#L65), [src/tools/ToolSearchTool/prompt.ts:70](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/prompt.ts#L70), [src/tools/ToolSearchTool/prompt.ts:107](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/prompt.ts#L107))。

这一步真正重要的不是分类名单本身，而是它把能力暴露拆成了两层。

- 第一层是“可发现”：模型先知道有哪些 deferred tools 存在。
- 第二层是“可调用”：只有 schema 真正进入后续请求，这个工具才算进入可调用集合。

这也是为什么 `ToolSearch` 自身必须首轮可见。它不是某个工具目录页，而是整条延迟装载链的唯一入口。如果它也被 defer，模型就没有办法从“只知道名字”走到“拿到 schema”。

为保证第一层仍然存在，系统会先把 deferred tool 名单作为名字提示发给模型，但不直接发参数结构。旧路径是在 prompt 前 prepend `<available-deferred-tools>`；新路径是构造 `deferred_tools_delta` attachment，再渲染成 `<system-reminder>`，告诉模型这些工具“可通过 ToolSearch 获取” ([src/tools/ToolSearchTool/prompt.ts:31](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/prompt.ts#L31), [src/utils/attachments.ts:1455](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/attachments.ts#L1455), [src/utils/messages.ts:4180](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/messages.ts#L4180))。这一步的产物只有名字，没有 schema，所以它解决的是发现入口，而不是调用授权。

## 2. ToolSearch 命中后写入的不是搜索答案，而是一条“schema 已披露”的事件

`ToolSearchTool.call()` 支持两种入口。`select:<tool>` 走精确装载路径，可多选；普通关键词查询则在 deferred pool 中检索候选工具 ([src/tools/ToolSearchTool/ToolSearchTool.ts:357](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L357), [src/tools/ToolSearchTool/ToolSearchTool.ts:399](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L399))。如果只看输入形式，它像普通搜索；但机制角色取决于输出形状。

`mapToolResultToToolResultBlockParam()` 在命中时返回的不是解释文本，而是 `tool_result.content` 中的一组 `tool_reference` blocks；无命中时才退回文本，并在 MCP server 仍处于 pending 时附带连接中的 server 名称 ([src/tools/ToolSearchTool/ToolSearchTool.ts:429](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L429), [src/tools/ToolSearchTool/ToolSearchTool.ts:440](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L440))。这说明 ToolSearch 的主要输出不是“给模型一个答案”，而是把“某些工具的 schema 已经披露过”这件事编码进消息历史。

`select:` 路径里还有一个值得注意的实现取舍：如果请求的名字已经不在 deferred set 中，但仍存在于完整工具集合里，系统仍会返回它，而不是报错，因为这只是 harmless no-op，可以减少模型为同一个工具反复重试 ([src/tools/ToolSearchTool/ToolSearchTool.ts:343](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L343), [src/tools/ToolSearchTool/ToolSearchTool.ts:349](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L349))。这个选择进一步表明：ToolSearch 关心的不是搜索交互本身，而是稳定地产生可被后续轮次消费的“发现事件”。

## 3. discovered state 不单独存储，而是从 transcript 重新派生

后续请求不会直接消费“上一次 ToolSearch 返回了什么”，真正被读取的是 discovered state。`extractDiscoveredToolNames()` 会扫描消息历史中的 user message：如果在 `tool_result.content[]` 里发现 `tool_reference.tool_name`，就把对应工具加入 discovered set；如果遇到 compact boundary，还会把 `compactMetadata.preCompactDiscoveredTools` 一并并入 ([src/utils/toolSearch.ts:525](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/toolSearch.ts#L525), [src/utils/toolSearch.ts:545](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/toolSearch.ts#L545))。

这说明 Claude Code 没有单独维护一张“已装载 deferred tool 列表”，而是把这份状态设计成 transcript 的派生结果。基于当前实现，可以做三点强度受控的提炼。

第一，resume 或下一轮请求不需要额外读取独立状态仓；只要相关消息还在，就能从历史重建 discovered set。

第二，ToolSearch 之所以把结果写成 user-side `tool_result`，不是为了展示搜索内容，而是为了让这条状态可以随 transcript 一起重放。

第三，一旦历史里的 `tool_reference` 被 compact 吞掉，状态来源就会中断，所以 compact 必须显式补桥。

## 4. compact 的角色不是摘要，而是 discovered state 的桥接器

`compact.ts` 在自动 compact 和手动 compact 两条路径中，都会先用 `extractDiscoveredToolNames(messages)` 计算压缩前的 discovered set，再把结果写入 compact boundary 的 `preCompactDiscoveredTools` ([src/services/compact/compact.ts:598](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/compact/compact.ts#L598), [src/services/compact/compact.ts:1021](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/compact/compact.ts#L1021))。源码注释写得很直接：summary 不会保留 `tool_reference` blocks，所以 post-compact 的 schema 过滤必须依赖这份快照继续工作 ([src/services/compact/compact.ts:598](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/compact/compact.ts#L598))。

因此 compact 在这条机制里不是普通的历史压缩，而是协议续存点。

- compact 前，状态来源是消息中的 `tool_reference`。
- compact 后，状态来源变成 boundary 上的 `preCompactDiscoveredTools`。
- 两边仍由同一个 `extractDiscoveredToolNames()` 统一恢复。

这种组织方式很关键，因为它避免了“正常轮次靠消息扫描、compact 后改走另一套状态读取逻辑”的分叉。实现上并没有为 compact 后另建一套恢复机制，而是把 compact boundary 也做成 transcript 的一部分，让后续轮次继续通过同一个扫描器恢复 discovered state。

## 5. 请求侧真正消费 discovered state，并据此缩放后续工具池

协议闭环发生在请求构造阶段。`getToolSearchMode()`、`isToolSearchEnabledOptimistic()` 和 `isToolSearchEnabled()` 共同决定本轮是否真的启用 ToolSearch；门禁条件包括环境开关、provider 和模型兼容性、模型是否支持 `tool_reference`、`ToolSearchTool` 是否仍在当前工具集中，以及 `tst-auto` 下 deferred tool 体积是否超过阈值 ([src/utils/toolSearch.ts:154](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/toolSearch.ts#L154), [src/utils/toolSearch.ts:270](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/toolSearch.ts#L270), [src/utils/toolSearch.ts:385](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/toolSearch.ts#L385), [src/utils/toolSearch.ts:709](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/toolSearch.ts#L709))。只有这道门通过，后面的动态装载链才成立。

在 [claude.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/api/claude.ts#L1120) 中，系统先计算 deferred tool 名单；如果 ToolSearch 开启，再用 `extractDiscoveredToolNames(messages)` 恢复 discovered set，然后重新生成真正要发给 API 的 `filteredTools` ([src/services/api/claude.ts:1120](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/api/claude.ts#L1120), [src/services/api/claude.ts:1154](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/api/claude.ts#L1154))。过滤规则很清楚：

- 非 deferred 工具始终保留。
- `ToolSearchTool` 始终保留，因为它是继续发现新工具的入口。
- deferred 工具只有在名字已经进入 discovered set 时，才会被纳入本轮 API 请求。

这就是 ToolSearch 之所以不是普通搜索功能的决定性实现证据。未被发现的 deferred tools 并没有从本地完整工具集合里消失，它们仍然存在，也仍可能以名字形式被模型知道；但只要没有先经过 ToolSearch 返回 `tool_reference`，它们就不会作为完整 schema 进入后续工具池。

实现里还把“发现入口”和“调用资格”拆成了两套不同的输入。`toolToAPISchema()` 生成 schema 时仍然拿到完整 `tools` 列表，因此 ToolSearch 的描述侧仍然可以枚举全部 deferred tools；但真正被转换并发给 API 的，只是 `filteredTools`。同一阶段，`toolToAPISchema()` 还支持叠加 `defer_loading: true`，而 `claude.ts` 会把 `willDefer(tool)` 作为请求级 overlay 传进去 ([src/utils/api.ts:119](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/api.ts#L119), [src/utils/api.ts:211](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/api.ts#L211), [src/services/api/claude.ts:1231](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/api/claude.ts#L1231))。从这个结构看，ToolSearch 不是靠 prompt 文案维持的软约定，而是会直接改变请求里工具 schema 集合的协议层。

## 6. 失败提示与消息清洗负责守住协议成立条件

如果模型直接调用某个 deferred tool，但该工具还没进入 discovered set，执行侧不会把它当成普通参数错误。`buildSchemaNotSentHint()` 会重新扫描消息历史；如果发现该工具不在 discovered set，就追加一段明确提示，要求模型先执行 `ToolSearch select:<tool>` 再重试，因为没有 schema 时，typed 参数很容易被模型输出成字符串并在客户端校验阶段失败 ([src/services/tools/toolExecution.ts:572](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/tools/toolExecution.ts#L572))。这说明 discovered state 不是附带优化，而是 typed tool call 能否稳定成立的前置条件之一。

消息层也有成套的兼容清洗逻辑来保护这条协议。

- 工具下线时，`stripUnavailableToolReferencesFromUserMessage()` 会移除指向失效工具的 `tool_reference`，避免 API 因历史引用了已不存在工具而报错 ([src/utils/messages.ts:1536](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/messages.ts#L1536))。
- ToolSearch 关闭时，`stripToolReferenceBlocksFromUserMessage()` 会去掉 `tool_reference`，避免把当前模型不支持或本轮未启用的协议字段继续送给 API ([src/utils/messages.ts:1673](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/messages.ts#L1673))。
- 同一组兼容逻辑还会移除 `caller` 或重排 `tool_reference` sibling 文本，避免历史中的协议残留在新的 turn pattern 下变成非法输入或异常上下文 ([src/utils/messages.ts:1910](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/messages.ts#L1910))。

这些保护代码共同说明，客户端没有把 `tool_reference` 视为普通展示文本，而是视为会改变后续工具池与消息合法性的协议对象。工具可用性、模型能力或 beta 条件一旦变化，历史里的这些对象就必须被同步修正，否则后续请求会在协议边界上失效。

## 证据边界

基于当前 checkout，可以直接确认的是：Claude Code 已把 ToolSearch 实现成一条 deferred tool 的发现、schema 披露、状态续存与按需装载协议。它先划出 deferred pool，再把工具名作为发现入口暴露给模型；命中时通过 `tool_reference` 把“schema 已披露”写回消息历史；后续轮次再从 transcript 与 compact boundary 恢复 discovered set，并据此决定哪些 deferred tools 真正进入 API 请求。

需要控制表述强度的地方也很明确。当前仓库能直接证明客户端围绕 `tool_reference` 组织了发现、状态恢复、compact 续存、消息清洗和 schema 过滤，但没有附带真实线上 transcript 或原始 API 响应，因此不能进一步断言服务端在所有 provider 上都以完全相同的方式展开 `tool_reference`。`ToolSearchTool` 的注释还明确提示 Bedrock 和 Vertex 可能尚不支持 client-side `tool_reference` expansion ([src/tools/ToolSearchTool/ToolSearchTool.ts:429](/Users/leocham/Documents/code/research-open-source/claude-code/src/tools/ToolSearchTool/ToolSearchTool.ts#L429))。另一个边界是 `deferred_tools_delta` 只镜像了 ToolSearch 门禁里的同步部分，所以在 `tst-auto` 低于阈值时，提醒文本可能出现而真实 ToolSearch 请求未必开启；基于当前代码，只能确认这条窄缝存在，不能推断其线上触发频率或用户体感影响 ([src/utils/attachments.ts:1460](/Users/leocham/Documents/code/research-open-source/claude-code/src/utils/attachments.ts#L1460))。这些边界应与 [tool-search evidence](/Users/leocham/Documents/code/research-open-source/claude-code/research/evidence/tool-search.md) 保持一致。
