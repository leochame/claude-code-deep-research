# Claude Code 如何把工具调用编码成 query loop 的协议闭环

`tool-protocol` 在这个仓库里要解决的，不是“模型支不支持调工具”，而是 assistant 一旦已经产出 `tool_use`，主循环怎样把这件事升级成一项必须兑现的协议义务。对 Claude Code 来说，工具调用不是挂在推理旁边的附属能力，而是 query loop 是否继续下一轮的组成条件。只要某个 `tool_use` 已经出现，后面就必须发生执行、结果回填、消息整形，以及在失败、中断、压缩、恢复之后仍然维持合法 pairing；否则下一次请求就可能因为消息结构不合法而直接被 API 拒绝。

当前 checkout 能直接确认，Claude Code 通过一条稳定的外层骨架实现这件事：流式接收 assistant 输出时，本地先登记本轮产生了哪些 `tool_use`；执行层无论内部怎么并发、串行、流式或 fallback，最终都要吐回带 `tool_use_id` 的结果消息；这些结果再经过归一化、预算治理和压缩后进入下一轮上下文；如果任何一段链路断了，系统会主动补 synthetic `tool_result` 或移除非法残片，把协议修补回可递归的形状。这篇文章解释的就是这条 `tool_use -> execution -> tool_result -> next turn` 闭环，在当前仓库里究竟如何成立。

## 1. 主循环续跑的依据不是 `stop_reason`，而是本地登记出来的 `tool_use` 债务

`src/query.ts` 明确写着 `stop_reason === 'tool_use'` 是 unreliable。真正驱动 query loop 继续的，不是服务端返回了什么停止原因，而是流式消费 assistant 输出时，本地是否已经收到任何 `tool_use` block。代码在流式循环里把这些 block 立即收进 `toolUseBlocks`，并把 `needsFollowUp` 设成 true；只要这个状态成立，当前轮就不能在 assistant 输出后直接结束，而必须进入工具执行阶段 ([`src/query.ts:554`](/Users/leocham/Documents/code/claude-code/src/query.ts#L554), [`src/query.ts:557`](/Users/leocham/Documents/code/claude-code/src/query.ts#L557), [`src/query.ts:833`](/Users/leocham/Documents/code/claude-code/src/query.ts#L833))。

这个设计的关键，在于它把“是否还欠着工具调用”变成了本地状态机问题，而不是依赖服务端某个单独字段是否可靠。assistant 只要说出了 `tool_use`，Claude Code 记录下来的就不再是“模型似乎想调用工具”，而是“这一轮已经生成了一批必须有后继结果的调用”。后面执行成功、执行失败、用户打断，甚至模型 fallback，都只是决定系统最后补回来的是正常结果还是错误结果，不会改变这批调用已经进入协议债务的事实。

这也解释了 fallback 为什么不是简单重试。无论是 streaming fallback 还是 model fallback，代码都会清空旧 attempt 内已经积累的 `assistantMessages`、`toolResults`、`toolUseBlocks` 和 `needsFollowUp`，并丢弃旧的 `StreamingToolExecutor`，避免上一轮尝试里产生的 `tool_use_id` 和结果残留到新尝试里，形成孤儿结果或重复 pairing ([`src/query.ts:635`](/Users/leocham/Documents/code/claude-code/src/query.ts#L635), [`src/query.ts:726`](/Users/leocham/Documents/code/claude-code/src/query.ts#L726), [`src/query.ts:892`](/Users/leocham/Documents/code/claude-code/src/query.ts#L892))。因此 Claude Code 真正维护的是“当前 attempt 内的工具协议必须自洽”，而不是无条件继承任意失败尝试里产生过的调用痕迹。

## 2. 执行层可以多态，但对 query loop 只能暴露同一种结果协议

进入执行阶段后，Claude Code 允许内部实现有明显分层。非流式路径会在 assistant 输出完成后批量执行 `toolUseBlocks`；流式路径则更早创建 `StreamingToolExecutor`，让新到达的 `tool_use` 在 assistant 还没说完时就开始进入执行队列 ([`src/query.ts:564`](/Users/leocham/Documents/code/claude-code/src/query.ts#L564), [`src/query.ts:1369`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1369))。`StreamingToolExecutor` 再根据工具的 `isConcurrencySafe` 决定是否并发执行，并在某些并行 Bash 失败时通过 sibling abort 中止同批相关工具，防止一组隐含依赖继续跑下去 ([`src/services/tools/StreamingToolExecutor.ts:33`](/Users/leocham/Documents/code/claude-code/src/services/tools/StreamingToolExecutor.ts#L33), [`src/services/tools/StreamingToolExecutor.ts:107`](/Users/leocham/Documents/code/claude-code/src/services/tools/StreamingToolExecutor.ts#L107), [`src/services/tools/StreamingToolExecutor.ts:287`](/Users/leocham/Documents/code/claude-code/src/services/tools/StreamingToolExecutor.ts#L287))。

但这些差异都被压在执行适配层里。对外统一的执行出口仍然是 `runToolUse()`：它先从当前可见工具池里找工具，兼容旧 alias，然后处理 abort、输入校验、值校验、权限检查、MCP 元信息和异常封装，最后向 query loop 返回的必须是带 `tool_use_id` 的消息更新 ([`src/services/tools/toolExecution.ts:333`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L333), [`src/services/tools/toolExecution.ts:402`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L402), [`src/services/tools/toolExecution.ts:438`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L438))。这意味着 query loop 并不需要理解具体是哪类工具在运行，它只需要消费满足协议形状的结果消息。

内建工具和 MCP 工具在这层外部协议上共享同一条闭环。直接证据是工具先通过 `assembleToolPool()` 合池，再由 `runToolUse()` 从当前可见工具集中统一查找并执行 ([`src/tools.ts:345`](/Users/leocham/Documents/code/claude-code/src/tools.ts#L345), [`src/services/tools/toolExecution.ts:297`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L297))。deferred tools 在本 topic 下也更像是“schema 什么时候暴露给模型”的问题，而不是 query loop 外层另起一条协议：`claude.ts` 会在启用 tool search 时仅保留已发现的 deferred tools，而 `buildSchemaNotSentHint()` 则把某些参数校验失败解释成“这个工具的 schema 还没进入 prompt，所以模型把类型化参数生错了” ([`src/services/api/claude.ts:1152`](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1152), [`src/services/tools/toolExecution.ts:573`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L573), [`src/tools/ToolSearchTool/prompt.ts:62`](/Users/leocham/Documents/code/claude-code/src/tools/ToolSearchTool/prompt.ts#L62))。基于当前证据，最多只能稳妥写到这里；更完整的 deferred tool 跨轮发现与恢复链路仍属于本 topic 的证据边界之外。

## 3. 执行期事件不会原样回流，只有被整形成 user 侧观察的结果才能进入下一轮

Claude Code 没有把“执行层里发生的所有消息”直接当成下一轮 prompt 的一部分。`streamedCheckPermissionsAndCallTool()` 会把 progress 和最终结果塞进同一条异步流，`StreamingToolExecutor` 也会把 progress 单独存在 `pendingProgress`，这样 UI 和 transcript 可以尽快看到工具进度 ([`src/services/tools/toolExecution.ts:489`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L489), [`src/services/tools/StreamingToolExecutor.ts:365`](/Users/leocham/Documents/code/claude-code/src/services/tools/StreamingToolExecutor.ts#L365))。但是 query loop 在接这些更新时，并不是不加区分地全量累积，而是先经过 `normalizeMessagesForAPI([update.message])`，只把仍然被规范化成 user 消息的内容累计进 `toolResults` ([`src/query.ts:1395`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1395))。

`normalizeMessagesForAPI()` 在这个阶段会过滤 progress，因此执行期“本地可观察事件”和“模型下一轮真正可见的观察输入”不是同一回事 ([`src/utils/messages.ts:2047`](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L2047))。这一步非常关键，因为它在执行层和 query loop 之间插入了一层协议膜：执行器内部可以产生进度、局部状态、UI 事件，甚至 attachment，但真正递归进入下一轮的，只能是整理后的 user 侧观察消息。

等这一轮工具执行结束时，下一轮递归拿到的状态是 `messagesForQuery + assistantMessages + toolResults`，而不是“assistant 输出加所有执行日志” ([`src/query.ts:1716`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1716))。因此 `tool_result` 在 Claude Code 里并不是工具实现层的副产品，而是执行层被允许穿过协议膜、重新返回主循环的那一种标准观察对象。

## 4. `tool_result` 必须先闭合 assistant 的行动请求，其他观察输入只能排在后面

Claude Code 不只是要求工具执行后要有结果消息，它还要求这些结果消息在顺序上先闭合 assistant 的行动请求，然后别的观察才能追加进来。`src/query.ts` 在工具执行完成后，才开始注入 attachment、task notification、memory prefetch 和 skill discovery；而且源码直接注明，如果把 `tool_result` 和普通 user message 交错，API 会报错 ([`src/query.ts:1536`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1536), [`src/query.ts:1580`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1580), [`src/query.ts:1611`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1611), [`src/query.ts:1626`](/Users/leocham/Documents/code/claude-code/src/query.ts#L1626))。

这说明对 Claude Code 而言，`tool_result` 不是普通补充信息，而是 assistant 这轮行动请求的第一批后继消息。attachment、记忆预取和 skill discovery 确实也会进入下一轮上下文，但它们不是闭合 `tool_use` 的协议对象；它们只是排在闭环之后的额外观察。把这个顺序约束前置到 query loop 内部，有两个结果。

第一，主循环在准备下一轮时不需要重新猜哪些 user 消息是工具配对、哪些只是补充上下文，因为 toolResults 在进入递归前已经被排成了合法顺序。第二，Claude Code 把“保持 assistant 行动和观察结果之间的邻接关系”做成了 query loop 的内部约束，而不是等 API 报错后再被动修补。

## 5. 协议完整性高于执行成败，所以几乎每条失败路径都会补 synthetic `tool_result`

Claude Code 最值得注意的地方，不是成功执行时怎么回结果，而是它把绝大多数失败场景都改写成了“仍然产出合法的 `tool_result`”。第一层兜底出现在工具查找入口：`runToolUse()` 找不到工具时直接返回 error `tool_result`，`StreamingToolExecutor.addTool()` 遇到未知工具也会立刻合成同类结果，而不是把错误留在执行器外层 ([`src/services/tools/toolExecution.ts:368`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L368), [`src/services/tools/StreamingToolExecutor.ts:68`](/Users/leocham/Documents/code/claude-code/src/services/tools/StreamingToolExecutor.ts#L68))。

第二层兜底出现在真正执行前。`checkPermissionsAndCallTool()` 先做 Zod 输入校验，再做工具自己的值校验；无论是类型错、值非法，还是 deferred schema 未发送导致的本地 parser 拒绝，返回形状都仍然是带 `tool_use_id` 的 error `tool_result` ([`src/services/tools/toolExecution.ts:573`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L573), [`src/services/tools/toolExecution.ts:618`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L618))。如果 query 在调用前就已经 abort，`runToolUse()` 也会生成对应的停止结果；真正执行过程中抛出的异常，则在 catch 里统一封装成错误结果 ([`src/services/tools/toolExecution.ts:405`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L405), [`src/services/tools/toolExecution.ts:438`](/Users/leocham/Documents/code/claude-code/src/services/tools/toolExecution.ts#L438))。

第三层兜底落在流式并发边界。`StreamingToolExecutor` 不只是等待 generator 正常结束；它会持续检查当前工具是否因为 sibling error、用户中断或 streaming fallback 而失去继续执行资格。一旦失去资格，就为尚未完成的调用合成 synthetic error result，而不是让这些调用在消息层静默蒸发 ([`src/services/tools/StreamingToolExecutor.ts:139`](/Users/leocham/Documents/code/claude-code/src/services/tools/StreamingToolExecutor.ts#L139), [`src/services/tools/StreamingToolExecutor.ts:143`](/Users/leocham/Documents/code/claude-code/src/services/tools/StreamingToolExecutor.ts#L143))。这里反映出的策略很清楚：取消、拒绝和 fallback 在协议层面都不是“没有结果”，而是“结果是一个错误型观察”。

第四层兜底发生在真正发 API 之前。`ensureToolResultPairing()` 会扫描消息序列，为缺少结果的 `tool_use` 补 synthetic placeholder，移除没有前驱 assistant 的孤儿 `tool_result`，处理重复 ID，并在必要时补一个占位 user message 维持合法的 role alternation ([`src/utils/messages.ts:5133`](/Users/leocham/Documents/code/claude-code/src/utils/messages.ts#L5133))。`claude.ts` 在 API 前统一调用它，说明即便执行链路前面已经尽量守住闭环，恢复、压缩或历史残缺仍可能把消息结构搞坏，所以最终提交前还要做一次协议修补 ([`src/services/api/claude.ts:1300`](/Users/leocham/Documents/code/claude-code/src/services/api/claude.ts#L1300))。

把这几层放在一起看，Claude Code 真正守护的不是“工具最好别报错”，而是“assistant 既然说出了 `tool_use`，主循环就必须还能找到与之配对的后继结果消息”。执行成功只是其中一种闭合方式，错误结果、拒绝结果和占位结果也是闭合方式。

## 6. 结果内容可以被替换和清理，但 `tool_use_id` 这根协议骨架必须一直保留

一旦 `tool_result` 被当成 query loop 的协议对象，它就不能只存在于工具刚跑完的瞬间。Claude Code 还要让它穿过大结果落盘、message-level budget、microcompact 和 resume，因此系统把“这条结果是否还存在”和“它的内容以什么形式存在”拆成了两件事。

第一层治理发生在单个工具结果刚产生时。`maybePersistLargeToolResult()` 会先处理空结果和超大结果：空结果会被替换成一段最小文本，避免 prompt 尾部出现空 `tool_result` 触发模型异常停机；超大结果则被持久化到磁盘，再把消息内容替换成 preview 加引用形式 ([`src/utils/toolResultStorage.ts:280`](/Users/leocham/Documents/code/claude-code/src/utils/toolResultStorage.ts#L280), [`src/utils/toolResultStorage.ts:315`](/Users/leocham/Documents/code/claude-code/src/utils/toolResultStorage.ts#L315))。这里被替换的是内容载荷，不是 `tool_use_id` 对应的结果身份。

第二层治理发生在 query 发起前。`applyToolResultBudget()` 会对历史消息里的工具结果执行 aggregate budget，并把新的 replacement decision 记进 transcript；后续轮次再遇到同一个 `tool_use_id` 时，会复用之前已经冻结的替换结果，而不是重新决定一次 ([`src/query.ts:372`](/Users/leocham/Documents/code/claude-code/src/query.ts#L372), [`src/utils/toolResultStorage.ts:924`](/Users/leocham/Documents/code/claude-code/src/utils/toolResultStorage.ts#L924), [`src/utils/sessionStorage.ts:1494`](/Users/leocham/Documents/code/claude-code/src/utils/sessionStorage.ts#L1494))。这意味着预算治理压缩的是内容表示，不是结果是否仍然属于对那次 `tool_use` 的合法回应。

第三层治理发生在更旧的历史结果上。cached microcompact 会按 `tool_use_id` 收集可删结果，生成发给 API 的 `cache_edits`；time-based microcompact 则直接把本地 `tool_result.content` 改成 `[Old tool result content cleared]` ([`src/services/compact/microCompact.ts:298`](/Users/leocham/Documents/code/claude-code/src/services/compact/microCompact.ts#L298), [`src/services/compact/microCompact.ts:472`](/Users/leocham/Documents/code/claude-code/src/services/compact/microCompact.ts#L472))。实现手段不同，但两条路径都把 `tool_use_id` 当成稳定锚点，只裁内容，不裁 pairing。

恢复逻辑延续的也是这个原则。`reconstructContentReplacementState()` 会从 transcript 里的 replacement records 重建 `replacements` 和 `seenIds`，保证 resume 后继续沿用先前对同一批 `tool_use_id` 做过的替换决策；`sessionRestore.ts` 还会在 fork-session 场景补写这些 replacement 记录，避免恢复时把原本已替换过的结果重新当成未处理原文 ([`src/utils/toolResultStorage.ts:944`](/Users/leocham/Documents/code/claude-code/src/utils/toolResultStorage.ts#L944), [`src/utils/sessionRestore.ts:448`](/Users/leocham/Documents/code/claude-code/src/utils/sessionRestore.ts#L448))。因此 Claude Code 允许 `tool_result` 的内容在多轮中不断变形，但不允许这条结果失去“它对应哪次 `tool_use`”这个协议身份。

## 7. 应怎样概念化这套实现，以及当前证据边界在哪里

基于当前仓库能直接确认的结构，可以把 Claude Code 的工具协议理解成一种“assistant 先提出行动，系统执行并返回观察，再带着观察进入下一轮推理”的循环式工具推理闭环。这个概括来自 query loop 的状态组织、对 `tool_result` pairing 的硬性要求，以及对失败路径的系统性修补；它说明工具调用在这里已经是主循环协议的一部分，而不是单纯的扩展能力。

但表述强度也需要控制。当前 checkout 没有显式声明某个名为 CodeAct 的框架，因此这里只能说它呈现出明显的 CodeAct-like 结构，不能写成仓库明确实现了某个被命名的框架。对 deferred tools 也是同样的边界：直接证据足以支持“它们在外层闭环上没有出现独立分叉，差异主要落在 schema 暴露层”，但还不足以把跨轮发现、compact 保留和恢复行为写成已被完全验证的机制。

所以，`tool-protocol` 在这个仓库里最准确的理解是：Claude Code 用 `tool_use_id` 把 assistant 的行动请求、执行层返回的观察、消息归一化、错误补全、结果治理和恢复逻辑钉成了一条连续的协议骨架。工具可以失败，结果可以替换，旧内容可以被清掉，历史可以被恢复，但只要这条骨架还在，query loop 就能继续工作；一旦骨架断掉，工具调用就不再是可递归的主循环协议，而只剩下一段会把下一次请求拖垮的残缺历史。
