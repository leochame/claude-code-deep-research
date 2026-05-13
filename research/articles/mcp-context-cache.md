# MCP 的上下文膨胀与缓存失效：Claude Code 的工程解法

这篇文章回答一个问题：MCP（Model Context Protocol）为什么会占用过多上下文窗口并导致 prompt cache 失效，而 Claude Code 是如何在协议层而非"用代码替代工具调用"的层面解决这个问题的。

## 0. 相关文章与参考

- [Anthropic: Code Execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) — Anthropic 官方工程博客，提出用代码执行替代直接工具调用来解决 MCP 上下文膨胀问题；也就是用户提到的"CodeAct + MCP"方案的实际出处
- [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic 对 agent 架构模式的官方梳理，包括 tool use 与 orchestration 层的设计原则
- [Anthropic: Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) — 官方文档对 prompt cache 机制、cache breakpoint、TTL 与失效条件的完整说明
- [Anthropic: Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol) — MCP 协议的发布公告，定义了 server-client 架构与工具暴露方式
- [Anthropic: Tool Use (Function Calling)](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) — 官方文档对 tool use 协议的说明，包括 `tool_reference` 与 `defer_loading` 等延迟装载机制
- [Cloudflare: Code Mode with MCP](https://blog.cloudflare.com/code-mode-mcp/) — Cloudflare 的类似发现，将 code execution + MCP 称为"Code Mode"，验证了同一洞察
- [CodeAct: A Code Acting Agent](https://arxiv.org/abs/2402.13463) — 提出 CodeAct 模式的论文，主张用代码执行替代结构化工具调用来减少上下文占用
- [tool-search.md](./tool-search.md) — 本项目对 Claude Code ToolSearch / Deferred Loading 协议的分析
- [prompt-cache.md](./prompt-cache.md) — 本项目对 Claude Code prompt cache 作为"稳定请求前缀"约束的分析

## 1. 问题本身：MCP 为什么会膨胀上下文、打碎缓存

MCP 的根本矛盾是：**每接入一个 MCP server，客户端就要把该 server 下所有工具的完整 schema 拼进请求前缀。** 工具数量多的 server（比如 GitHub MCP 有几十个工具），每个工具的 JSON schema 加上 description 动辄数千字符，全部 upfront 注入会直接挤占上下文窗口。

更致命的是对 prompt cache 的影响。在 Claude Code 的请求构造里，system blocks 和工具 schema 及其顺序都属于缓存前缀的组成部分（[prompt-cache.md](./prompt-cache.md) §1 已确认）。这意味着：

- **新 server 连接**会改变工具集合与顺序，前缀整体重建，缓存全部失效。
- **server 断连**同样改变工具集合，结果一样。
- **MCP instructions** 的旧实现更极端：`prompts.ts` 用 `DANGEROUS_uncachedSystemPromptSection('mcp_instructions', ...)` 处理 MCP server 的使用说明——这个函数**每轮重算**，注释直接写明"MCP servers connect/disconnect between turns"，等于每轮都主动破坏缓存前缀。

所以 MCP 的上下文问题不是"信息太多"，而是"信息不稳定"。不稳定的前缀让缓存反复失效，失效后重新发送完整前缀又进一步放大了 token 消耗。

## 2. Anthropic 官方提出的解法：Code Execution with MCP

用户提到的"CodeAct + MCP"方案，实际出处是 Anthropic 官方工程博客 [Code Execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp)（2025 年 11 月发布），而非仅来自学术论文 [CodeAct](https://arxiv.org/abs/2402.13463)。这篇文章明确指出了 MCP 上下文膨胀的两个根因：

1. **Tool definitions overload the context window**：大多数 MCP 客户端把所有工具定义 upfront 直接注入上下文，模型在处理用户请求之前必须先消耗数百个工具的 schema token。
2. **Intermediate tool results consume additional tokens**：直接工具调用模式下，每个中间结果都必须流经模型上下文。例如从 Google Drive 获取一个会议记录再写入 Salesforce，同一份文本会在上下文里出现两次。

Anthropic 提出的解法是**让 agent 通过写代码来调用 MCP server，而不是直接用结构化 tool call**。核心设计是把 MCP server 的工具呈现为代码 API：agent 探索文件系统（如 `./servers/` 目录）发现可用工具，只读取当前任务需要的定义文件，然后在代码执行环境中调用这些工具。文章给出的数据是：从 150,000 token 的全量工具定义降到 2,000 token 的按需装载——节省 98.7%。

文章还列出了 code execution with MCP 的多个优势：
- **Progressive disclosure**：模型按需读取工具定义文件，或通过 `search_tools` 搜索并按 detail level 参数选择只看名字、名字+描述还是完整 schema。
- **Context-efficient tool results**：在代码执行环境里过滤、聚合大数据，只把摘要返回模型。例如从 10,000 行表格中只筛出 5 行 pending orders。
- **More powerful control flow**：循环、条件、错误处理用代码实现，不需要在 agent loop 里反复往返模型。
- **Privacy-preserving operations**：中间数据默认留在执行环境，只有显式 log/return 的内容才进入模型上下文；还可叠加 PII tokenization。
- **State persistence and skills**：中间结果可写入文件系统，agent 可以保存可复用的代码函数。

Cloudflare 也发表了类似发现（[Code Mode with MCP](https://blog.cloudflare.com/code-mode-mcp/)），将同一模式称为"Code Mode"，进一步验证了这一洞察。

这个思路确实指向了同一个矛盾——MCP 工具全量 upfront 注入太重。但 Claude Code 并没有走"用代码替代工具调用"这条路。它走的是一条更精准的协议层解法。

## 3. Claude Code 的实际解法：不是 CodeAct，而是 Deferred Tool Loading + 前缀稳定 discipline

Claude Code 解决 MCP 上下文问题的核心机制是 **ToolSearch / Deferred Loading**——把工具暴露拆成"可发现"和"可调用"两层，把完整 schema 的注入推迟到真正需要时才发生。以下按机制逐一展开。

### 3.1 Deferred Pool：MCP 工具默认不发送 schema

`isDeferredTool()` 的规则很明确：MCP 工具默认 deferred，除非 server 显式标注 `_meta['anthropic/alwaysLoad']`。ToolSearch 自身不可 deferred（它是延迟装载链的唯一入口）。

deferred 工具在首轮请求里只以**名字**出现，不带参数 schema。名字通过 `deferred_tools_delta` attachment 渲染成 `<system-reminder>`，告诉模型"这些工具可通过 ToolSearch 获取"。这一步只解决发现入口，不解决调用授权。

这意味着：**一个有 50 个工具的 MCP server，首轮请求里只多了 50 个工具名（几十个 token），而不是 50 个完整 schema（可能数千 token）。**

详细机制见 [tool-search.md](./tool-search.md) §1。

### 3.2 ToolSearch 命中后写入 `tool_reference`，不是搜索答案

`ToolSearchTool.call()` 命中时，`mapToolResultToToolResultBlockParam()` 返回的不是解释文本，而是 `tool_result.content` 中的一组 `tool_reference` blocks。这一步是把"某些工具的 schema 已披露过"编码进消息历史，让后续请求可以消费这个发现事件。

详细机制见 [tool-search.md](./tool-search.md) §2。

### 3.3 请求侧消费 discovered state，按需缩放工具池

在 `claude.ts` 里，系统先用 `extractDiscoveredToolNames(messages)` 从 transcript 恢复 discovered set，再生成 `filteredTools`：
- 非 deferred 工具始终保留
- ToolSearchTool 始终保留
- deferred 工具只有在名字已进入 discovered set 时才纳入 API 请求

同时 `toolToAPISchema()` 还叠加 `defer_loading: true` 作为请求级 overlay，让 API 知道这些工具是延迟装载的。**ToolSearch 不是靠 prompt 文案维持的软约定，而是会直接改变请求里工具 schema 集合的协议层。**

详细机制见 [tool-search.md](./tool-search.md) §5。

### 3.4 Global Cache Strategy：非 deferred MCP 工具会阻断全局缓存

`claude.ts` 的 `needsToolBasedCacheMarker` 判断：如果存在没被 deferred 的 MCP 工具，`globalCacheStrategy` 会从 `'system_prompt'` 降级成 `'none'`。这进一步强化了 incentive——只要 MCP 工具能 deferred，就应该 deferred，否则它不只占上下文，还会阻断整个会话的全局缓存范围。

相关背景见 [prompt-cache.md](./prompt-cache.md) §2。

### 3.5 MCP Instructions Delta：替换每轮重算的缓存杀手

旧路径 `DANGEROUS_uncachedSystemPromptSection('mcp_instructions', ...)` 每轮重算 MCP server instructions，必然打碎缓存前缀。

新路径 `mcpInstructionsDelta.ts` 把 instructions 改成 **persisted delta attachment**：
- `getMcpInstructionsDelta()` 对比当前已连接 server 与本轮已宣布过的 server，只输出新增/移除的 delta。
- Instructions 在连接握手时一次性设定，之后不变，所以 diff 只按 server name 计算，不按内容。
- delta 作为 attachment 写进消息历史，不需要每轮重算 system prompt section。

启用 delta 后，`prompts.ts` 里 MCP instructions section 返回 `null`（不再放入 system prompt），instructions 完全通过 attachment 通道送达。**这把一个每轮必然打碎缓存的因素，变成了一个只在 server 连接变化时才产生增量的事件。**

### 3.6 辅助防线：截断与去重

- **输出截断**：`mcpValidation.ts` 的 `DEFAULT_MAX_MCP_OUTPUT_TOKENS = 25000`，MCP 工具结果超过 25K token 时自动截断，附带提示让模型用分页工具。
- **描述截断**：`client.ts` 的 `MAX_MCP_DESCRIPTION_LENGTH = 2048`，工具描述超过 2048 字符时截断，减少 schema 本身的体积。
- **Server 去重**：`config.ts` 的 `dedupPluginMcpServers()` / `dedupClaudeAiMcpServers()` 用内容签名（`stdio:<command>` 或 `url:<url>`）检测来自不同配置源（plugin、手动配置、claude.ai）的重复 server，避免同一 server 的工具被重复注入。

### 3.7 Compact 桥接：保证状态续存

`compact.ts` 在压缩前先用 `extractDiscoveredToolNames(messages)` 计算 discovered set，写入 compact boundary 的 `preCompactDiscoveredTools`。compact 后，`extractDiscoveredToolNames()` 统一从 transcript 和 boundary 恢复状态。这样压缩不会丢失"哪些工具已经被发现"的信息，后续请求仍然能正确构建 `filteredTools`。

详细机制见 [tool-search.md](./tool-search.md) §4。

## 4. 与 Code Execution with MCP 的关系

Claude Code 的 ToolSearch 和 Anthropic 官方博客提出的"Code Execution with MCP"解决的是同一矛盾（MCP 工具全量 upfront 注入太重），但走的是不同路径：

| | Code Execution with MCP | Claude Code ToolSearch |
|---|---|---|
| 核心思路 | 模型写代码调用 MCP server | 用延迟装载协议控制 schema 注入时机 |
| 工具形态 | 代码 API（文件系统上的 `.ts` 文件） | 结构化 tool_use 调用 |
| schema 管理 | 模型探索文件系统，按需读取定义文件 | schema 按需从 deferred pool 装载 |
| Progressive disclosure | 通过 `search_tools` + detail level 参数 | 通过 `isDeferredTool()` + `tool_reference` |
| 中间结果处理 | 在代码执行环境里过滤/聚合，不流经模型 | 输出截断（25K token）+ tool result replacement |
| 缓存影响 | 消除工具 schema 对前缀的扰动 | 把扰动限制在"只在发现新工具时才增量注入" |
| 类型安全 | 无，代码调用参数无编译时校验 | 有，typed tool_use 保留参数校验 |
| 隐私保护 | 中间数据默认留在执行环境 | 无原生支持，依赖截断与 replacement |

两者有一个关键的共同洞察：**progressive disclosure**——不应该把所有工具定义 upfront 发送，而应该让模型按需发现和装载。区别在于实现层次：Anthropic 博客的建议是把整个交互模式从 tool call 切换到 code execution；Claude Code 则在不改变 tool call 基本形态的前提下，在协议层增加状态管理（deferred → discovered → loaded），让 schema 注入变成可控的增量事件而非 upfront 全量广播。

Claude Code 的选择更保守也更精准。它保留了 typed `tool_use` 的校验可靠性——[tool-search.md](./tool-search.md) §6 已指出，没有 schema 时模型容易输出错误类型的参数，所以 discovered state 是 typed tool call 稳定成立的前置条件。同时，Claude Code 的 ToolSearch 在"progressive disclosure"这一点上与 Anthropic 博客的 `search_tools` 提案高度同构：模型先看到工具名，再通过搜索获取完整定义。只是 ToolSearch 把这条链路实现成了有状态的协议（`tool_reference` → discovered set → `filteredTools`），而不是一次性的文件读取。

## 结论

Claude Code 没有采用 CodeAct 模式，而是构建了一套围绕"稳定请求前缀"的工程约束——把 MCP 工具拆成发现/调用两层、把 instructions 从每轮重算改成 delta attachment、把输出和描述做截断、把 server 去重——这些机制共同把 MCP 对上下文和缓存的冲击，从"不可避免的 upfront 全量广播"降级成"按需增量注入"。

命中率是结果，真正被设计和维护的是请求前缀的可复用性。

## 证据边界

直接证据可以确认：

- `isDeferredTool()` 把 MCP 工具默认划入 deferred pool，首轮只发名字不发 schema。
- `ToolSearchTool.call()` 命中时写入 `tool_reference` blocks，编码 schema 披露事件。
- `extractDiscoveredToolNames()` 从 transcript 与 compact boundary 恢复 discovered state，`claude.ts` 据此生成 `filteredTools`。
- `DANGEROUS_uncachedSystemPromptSection('mcp_instructions', ...)` 的旧路径每轮重算，会打碎缓存前缀；`mcpInstructionsDelta.ts` 的新路径用 delta attachment 替代。
- `globalCacheStrategy` 在非 deferred MCP 工具存在时降级为 `'none'`。
- MCP 输出截断（25K token）、描述截断（2048 字符）、server 去重均有源码支撑。

高可信推断：

- Claude Code 的 ToolSearch 机制与 Anthropic 官方博客提出的"Code Execution with MCP"解决的是同一矛盾，但 ToolSearch 保留了 typed tool call 的类型安全优势，且在"progressive disclosure"上高度同构。
- MCP instructions delta 把缓存杀手变成增量事件，是 prompt-cache discipline 在 MCP 场景下的特化应用。

暂不能下结论：

- MCP instructions delta 在所有 provider（Bedrock、Vertex）上的行为是否完全一致。
- `deferred_tools_delta` 通知开启但 ToolSearch 实际未启用的窄缝场景在线上的触发频率与用户体感影响。
