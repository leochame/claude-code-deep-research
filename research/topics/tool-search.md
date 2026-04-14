# Topic
tool-search

## Theme
研究 Claude Code 的 ToolSearch。

这里的主题不是把 ToolSearch 写成一个“搜索功能介绍”，而是把 `tool-search` 这个标题本身解释清楚：在当前仓库里，ToolSearch 实际上是一层“能力发现与延迟装载协议”，负责让 deferred tools 先以名称被声明、再按需披露 schema、并把已发现结果写回会话历史，从而改变后续轮次真正暴露给模型的工具池。

正文应重点回答下面几类问题：

- ToolSearch 为什么不是普通搜索，而是 deferred tool 的发现、披露与装载协议层：它返回的不是最终任务答案，而是可供后续调用的工具 schema 引用与能力暴露结果。
- discovered state 是如何形成的：哪些 deferred tools 会先只以名称出现，ToolSearchTool 返回的 `tool_reference` 如何进入消息历史，并被扫描为“已发现工具集合”。
- discovered state 如何跨轮保留：它怎样通过消息历史延续，compact 时如何写入 `compactMetadata.preCompactDiscoveredTools`，以及 resume/后续轮次如何从已有 transcript 中恢复，而不是重新做一遍发现。
- ToolSearch 结果如何影响后续工具池：后续 API 请求如何只把已发现的 deferred tools 真正加入 `filteredTools` / tool schemas，而不是把 ToolSearch 仅仅当作一段解释文本。
- ToolSearch 与 MCP 工具、内建工具、`shouldDefer` 工具、`alwaysLoad` 工具及 deferred tool pool 的关系分别是什么：哪些工具总是 deferred，哪些可以跳过延迟装载，哪些能力必须首轮直出。

不要把这篇文章写成泛泛的“如何搜索工具”教程，也不要把重点滑到 MCP 总体介绍或普通工具列表枚举；这篇文章的主问题始终是“Claude Code 如何把工具发现、schema 披露、历史保留与后续装载组织成一条协议链”。 
