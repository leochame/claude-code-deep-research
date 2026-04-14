# Topic
prompt-cache

## Theme
研究 Claude Code 的 prompt cache，但重点不是把它写成“缓存优化功能介绍”，而是解释它为什么在当前仓库里更像一套请求构造约束。文章需要说明：缓存前缀由哪些系统提示、工具定义、消息形态与缓存标记组成；代码怎样显式维持这种前缀稳定；cache break 如何被检测、归因与记录；以及 compact、fork、resume、sidechain transcript 等机制怎样在减轻上下文负担的同时避免打碎缓存前缀。

## Core Claim
这篇研究的中心判断应当是：Claude Code 里的 prompt cache 不是“性能附属品”，而是围绕“稳定请求前缀”组织起来的一组工程约束。命中率只是结果，真正被设计和维护的是请求前缀的可复用性。

## Research Questions
1. Claude Code 在代码里把哪些内容视为缓存前缀的组成部分，它们怎样进入请求构造？
2. 为什么“前缀稳定”必须被显式追求，而不能依赖自然稳定？
3. cache break 如何被检测、归因、记录，而不是只停留在 hit / miss 统计？
4. tool result、消息规范化、tool schema 变化、header 或 beta 切换，分别会怎样破坏或维持缓存前缀？
5. micro-compact 为什么引入 `cache_edits`、`cache_reference`、pinned edits；它维护的到底是什么缓存友好形态？
6. fork、subagent、resume、sidechain transcript 写回，怎样复用父前缀而不是重新制造一条不稳定链？

## Article Structure
### 1. 先把“缓存前缀”定义清楚
- 不要把 prompt cache 抽象成 API 黑盒能力；要落到客户端可见的请求构造材料。
- 说明前缀并不只等于 system prompt，也包括工具 schema、cache marker、tool_result 位置、cache_reference、cache_edits，以及 API 发送前的消息规范化结果。
- 强调研究对象不是“缓存有没有开”，而是“什么样的请求形态可以稳定复用”。

### 2. 请求构造层如何显式追求前缀稳定
- 解释 `recordPromptState` 为什么要在调用前记录 system、tools、model、betas、effort、extra body params 等状态，而不是事后猜测。
- 解释 `addCacheBreakpoints` 如何统一插入 cache marker、`cache_reference`、`cache_edits`，以及 marker 位置为什么是一个构造策略而不是实现细节。
- 说明这里的设计目标不是“尽量多缓存”，而是“让后续请求尽可能复用同一个前缀边界”。

### 3. cache break 不是 miss，而是“变化 + 下降 + 归因”
- 说明检测分成前后两阶段：调用前记录潜在变更，调用后再根据 `cache_read_input_tokens` 的下降确认 break。
- 说明归因并不只看 system prompt 是否变化，还会看 tools、cache_control、global cache strategy、betas、effort、extra body、TTL 时间窗等因素。
- 说明日志、analytics 事件、diff 文件共同组成“break 被发现和被追踪”的机制，而不只是控制台提示。

### 4. tool result 与消息规范化怎样影响缓存前缀
- 重点放在 API 发送前的消息线缆形态，而不是 UI rendering 本身。
- 解释 `normalizeMessagesForAPI`、tool_result 分组、tool pairing 修复、tool result replacement / reconstruction 为什么都会改变或保护请求前缀。
- 说明大体积 tool result 的处理重点不是“压缩显示”，而是“避免历史结果在后续请求里持续抖动前缀”。

### 5. micro-compact 为什么不是单纯删消息
- 说明 cached microcompact 不直接改本地消息正文，而是通过 `cache_edits` 删除历史 tool result，同时把 edits 固定在原位置重发。
- 解释这不是单纯减少 token，而是在维护“本地 transcript 可恢复”与“服务端缓存前缀可继续复用”之间的兼容形态。
- 对比 time-based microcompact，说明何时可以直接改消息，何时必须维护缓存友好前缀。

### 6. fork、resume 与 sidechain 为什么也属于 prompt-cache 话题
- 解释 fork path 为什么保留父 assistant 内容、统一 placeholder tool_result，并只让最后的子任务指令发生最小差异。
- 解释 resume fork 为什么优先复用父已渲染的 system prompt，而不是重新生成一个“语义相同但字节不同”的 prompt。
- 解释 sidechain transcript、content replacement 重建、agent transcript 独立持久化，如何让子 agent 恢复时继续沿用原前缀约束，而不是污染主链或打碎缓存键。

## Writing Guidance
- 把 prompt cache 写成“请求构造 discipline”，不要写成“缓存命中调优 checklist”。
- 多用“前缀稳定性”解释 seemingly unrelated 的实现：microcompact、fork placeholder、resume reconstruction、header latch。
- 术语上优先使用“消息规范化”或“API 发送前形态”，不要把重点写成 UI rendering。
- 可以明确区分“客户端可观测的缓存键因素”和“服务端不可见的真实 cache key 公式”，避免过度断言。
- 写作顺序上优先从“缓存前缀是什么”进入，再讲“如何维持稳定”，最后讲“如何检测 break 与处理例外路径”，避免一开始就陷入零散实现细节。

## Non-Goals
- 不要把文章写成 Anthropic prompt caching API 的通用介绍。
- 不要把重点滑到 context compression 全景；这里只讨论那些直接服务于缓存前缀稳定的压缩路径。
- 不要把 fork / subagent 展开成能力对比总览；这里只关心它们如何共享或破坏缓存前缀。
- 不要把“命中 / 未命中”当成结论本身，而忽略 break 的检测链、归因链与记录链。
