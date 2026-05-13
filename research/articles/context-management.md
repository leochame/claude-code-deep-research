# Claude Code 的 context-management：把上下文实现成一份每轮重建、跨轮续接的工作集

`context-management` 在这个仓库里要解决的，不是抽象的“长上下文优化”，而是更具体的运行时问题：同一条 agent 链会持续累积 user 消息、assistant 输出、`tool_use`、`tool_result`、附件、memory、skill 发现结果，以及 compact、resume、fork、subagent 带来的恢复材料；但模型每一轮真正看到的内容，既不能直接等于完整 transcript，也不能退化成“一段摘要加一点最新消息”。

从 `src/query.ts`、`src/utils/messages.ts`、`src/utils/attachments.ts`、`src/utils/toolResultStorage.ts` 以及 compact / resume / fork 路径能直接确认，Claude Code 的做法不是维护一份持续膨胀的静态 prompt，而是把“模型可见上下文”实现成一份每轮重新投影的工作集。完整 transcript 负责保留历史、边界、替换记录和恢复线索；真正进入某一轮推理的，是系统从 compact 边界之后切出的候选消息，再按固定顺序做预算治理、协议补全、附件注入和上下文变形后得到的当前视图。于是，这个 topic 真正要回答的问题就不是“上下文里有哪些东西”，而是“这些材料如何进入推理，如何在推理后退出或变形，并继续服务后续轮次”。

## 一、每轮不是复用完整 transcript，而是先切出 compact 边界后的候选工作集

`src/query.ts` 在每轮开始时不会直接把 `messages` 送进模型，而是先调用 `getMessagesAfterCompactBoundary(messages)`。`src/utils/messages.ts` 里这个函数会从最近一次 compact boundary 开始切片；boundary 本身仍保留在消息数组里，但注释说明它会在后续 `normalizeMessagesForAPI()` 阶段被过滤掉。

这一步先把两个对象拆开了。transcript 的职责是保留完整历史、compact 边界、替换记录和恢复线索，供 resume、fork、后续 compact 继续使用；工作集的职责则是提供“这一轮仍需直接参与推理”的那部分材料。也就是说，Claude Code 真正管理的核心对象不是一份持续追加的 prompt 文本，而是“如何从当前历史中反复重建一份还能运行的工作集”。

这也说明 compact 在整条链上的位置。compact 会改变以后各轮切片的起点，但它本身不是全部上下文管理；真正持续发生的是，系统围绕这个边界不断重建新的模型视图。

## 二、候选工作集发给模型前，要经过一条固定治理链

`src/query.ts` 里，compact 边界之后的候选消息不会直接发送，而是按顺序经过 `applyToolResultBudget()`、snip、microcompact、context collapse、autocompact，然后才进入 API 调用阶段。这个顺序本身就是实现的一部分，因为每一步都在决定哪些历史还能保留在当前工作集里，以及保留成什么形态。

第一步是 `tool_result` 预算治理。`applyToolResultBudget()` 会扫描消息，把超预算的结果正文持久化到磁盘，并把主消息链里的内容替换成 preview stub。触发条件是单个 tool_result 内容超过 `DEFAULT_MAX_RESULT_SIZE_CHARS = 50,000` 字符（可通过 GrowthBook per-tool 覆盖）。持久化路径为 `.claude/sessions/{sessionId}/tool-results/{toolUseId}.{json,txt}`，模型看到的 preview 格式为 `<persisted-output>\nOutput too large ({size}). Full output saved to: {filepath}\nPreview (first {PREVIEW_SIZE_BYTES}):\n{preview}\n...</persisted-output>`。注意：`applyToolResultBudget()` 会跳过 `maxResultSizeChars = Infinity` 的工具（如 FileRead），这类工具由自身 `maxTokens` 参数控制边界，不会被持久化。更关键的是，这个替换不是一次性的内存改写。`ContentReplacementRecord` 会把替换决策写回 transcript，后续 resume 可以通过 `reconstructContentReplacementState()` 重建同一套 replacement state。这里可以直接确认：仓库没有把 `tool_result` 当成普通历史文本，而是把它当成需要独立预算、独立持久化、独立恢复的上下文资源。模型获取持久化内容的方式是**重新执行工具**（用更精确的参数），而不是读取持久化文件。

第二步是 snip。`snipCompactIfNeeded()` 会在请求前扫描单个超长历史消息并截断，与持久化不同，snip 针对的是”单条消息太长”而不是”工具结果太大”。截断后的标记是 `... [truncated]`，有损但不可逆。触发条件是单条消息的 token 数超过 GrowthBook 配置的阈值。与 microcompact 的”清理旧 tool_result”不同，snip 针对的是任意类型的超长消息——包括模型生成的 long-form 输出、user 提供的大段文本、或超大的 tool_result（如果没被持久化拦截的话）。snip 是纯前端行为，不写磁盘，只在消息内容上截断并添加标记。

第三步是 microcompact。`microcompactMessages()` 在时间触发后（自上次 assistant 消息后超过 `gapThresholdMinutes`）将结果内容清成 `[Old tool result content cleared]`。microcompact 有两条路径：时间触发的 microcompact 会直接修改消息内容（mutate），将超过时间窗口的旧 tool_result 清理掉；cached microcompact（`CACHED_MICROCOMPACT` feature flag）则使用 API 的 cache_edits 机制删除旧 tool result，不修改本地消息内容。microcompact 针对的工具包括 `COMPACTABLE_TOOLS = { FILE_READ, ...SHELL_TOOLS, GREP, GLOB, WEB_SEARCH, WEB_FETCH, FILE_EDIT, FILE_WRITE }`。与 per-tool 持久化的”替换成 preview + 文件路径”不同，microcompact 是直接清空内容，原始内容已丢失，不可恢复。

第四步是 context collapse（建议翻译：上下文卷收 / 内容暂存）。`contextCollapse.applyCollapsesIfNeeded()` 在请求前生成 collapsed view，消息从主链移除但仍保留在 transcript 中。与 autocompact 的”压缩成自然语言摘要”不同，collapse 是”卷收”——消息仍然存在，只是暂时从主链移除，可恢复。context collapse 的核心机制是：模型在推理过程中通过 tool 调用或 hook 触发的内容不会进入主消息链，而是作为 staged 折叠存入 collapse store；在请求前 `applyCollapsesIfNeeded()` 把这些 staged 内容从主链移除，并用 `<collapsed id=”...”>summary</collapsed>` 的占位符替换。

折叠的提交记录（`ContextCollapseCommitEntry`）只包含元数据，不包含原始消息内容：折叠 ID、摘要内容、span 边界（`firstArchivedUuid` / `lastArchivedUuid`）。原始消息仍在 transcript 的 message 数组中，只是暂时不发给 API。

折叠支持 staged queue——当 ctx-agent spawn 触发时，折叠状态会写入 snapshot（`ContextCollapseSnapshotEntry`），下次 restore 时恢复 staged 和 armed 状态。

折叠的恢复机制：`recoverFromOverflow()` 是 413 时的第一层恢复手段。**注意**：折叠不总是节省 token——如果原始消息很短（每条就几句话），占位符本身的开销（`<collapsed id=”...”>` + 摘要内容）可能**大于**原始消息的 token 总和，导致越折叠越大。413 时先尝试展开（撤销折叠），如果展开后 token 更少则 retry；如果展开后仍 413，才进入 reactive compact（真正压缩）。`recoverFromOverflow()` 参数为 `messagesForQuery`（当前主链消息）和 `querySource`，返回 `{ messages, committed }`——恢复后的消息数组和恢复了几条消息。

第五步是 autocompact（包含 proactive 和 reactive 两种模式）。在预算压力下（token 接近限制）触发真正压缩，生成自然语言 summary 并替换掉原消息。有损压缩，是最后手段。

autocompact 有两种触发模式：

- **Proactive Autocompact（主动模式）**：在发送 API 请求之前检查 token 数，超过阈值时先执行压缩，再发送请求。流程：`检查 token → 超阈值 → 压缩 → 发送请求`。触发阈值：`effectiveContextWindow - 13,000 tokens`，其中 `effectiveContextWindow = 模型上下文窗口 - MAX_OUTPUT_TOKENS_FOR_SUMMARY(20,000)`。

- **Reactive Compact（反应模式）**：不做预先检查，直接发送请求；如果 API 返回 413，再触发压缩。流程：`发送请求 → API 返回 413 → 压缩 → retry`。Reactive compact **是 autocompact 的 reactive 模式，不是独立机制，而是同一机制的不同触发方式**。当 `CONTEXT_COLLAPSE` 开启时，proactive autocompact 被抑制，由 reactive compact 作为 413 的 fallback。413 错误的处理顺序：`contextCollapse.recoverFromOverflow()`（先尝试撤销折叠）→ `reactiveCompact.tryReactiveCompact()`（如果折叠无法恢复）→ surface error（都失败）。

各压缩机制的触发条件对比如下：

| 压缩层 | 触发条件 | 触发时机 | 压缩结果 | 是否可逆 |
|-------|---------|---------|---------|---------|
| per-tool 持久化 | 单个 tool_result 内容 > 50,000 字符（GrowthBook per-tool 覆盖阈值）；跳过 `maxResultSizeChars = Infinity` 工具（FileRead 由自身 `maxTokens` 控制边界） | 每轮 API 调用前 | 写磁盘到 `sessions/{sessionId}/tool-results/` + preview stub（`<persisted-output>` 格式） | 模型可重新执行工具获取（通过更精确的参数）；原始内容在持久化文件中 |
| snip | 单条消息 token 数超阈值（GrowthBook 配置） | 每轮 API 调用前 | 截断 + `... [truncated]` | 否 |
| microcompact | 自上次 assistant 消息后超过 `gapThresholdMinutes`；针对 `COMPACTABLE_TOOLS = { FILE_READ, ...SHELL_TOOLS, GREP, GLOB, WEB_SEARCH, WEB_FETCH, FILE_EDIT, FILE_WRITE }` | 每轮 API 调用前（时间触发） | 内容清空为 `[Old tool result content cleared]`；cached microcompact 使用 cache_edits 不修改本地内容 | 原始内容已丢，不可恢复 |
| context collapse（上下文卷收） | collapse store 中有待提交的折叠（staged collapses） | 每轮 API 调用前 | 消息从主链移除，用 `<collapsed id="...">summary</collapsed>` 占位符替换；原始消息仍在 transcript 中；commit 记录（`ContextCollapseCommitEntry`）持久化到 transcript | 可恢复：413 时 `recoverFromOverflow()` 展开回主链（参数：`messagesForQuery`, `querySource`；返回：`{ messages, committed }`） |
| autocompact - proactive | token 预算接近 `effectiveContextWindow - 13,000` 阈值（`effectiveContextWindow = 模型上下文窗口 - 20,000`） | API 调用前（主动检查） | 压缩成自然语言 summary，替换原消息 | 否（内容丢失） |
| autocompact - reactive | API 返回 413 prompt-too-long；CONTEXT_COLLAPSE 开启时 proactive 被抑制，reactive 作为 413 fallback | API 返回 413 后 | 同 proactive | 否（内容丢失） |

从触发条件可以看出，各层压缩的激进程度递增：无损持久化（磁盘写文件，模型可重新获取）→ 有损截断 → 内容清空 → 折叠可恢复 → 摘要不可逆。autocompact 作为最后手段，只有在前序所有层都无法缓解预算压力时才会触发。

治理链末是协议修复。`normalizeMessagesForAPI()` 会合并连续 user turn、合并同一 `message.id` 的 assistant 流式碎片、转写 attachment，并清理不该发给 API 的内容。之后 `filterOrphanedThinkingOnlyMessages()` 和 `ensureToolResultPairing()` 还会继续修复 resume 或异常路径留下的协议残留，例如孤立 thinking、缺失结果的 `tool_use`、或找不到对应 `tool_use` 的 orphaned `tool_result`。这说明 transcript 可以优先服务”记录和恢复”，而不要求自己始终天然处于”可发送”形态；真正发请求前，系统再把它修成一份协议闭合的工作集。

因此，进入推理之前并不是“从历史里截一段文本”，而是先从 transcript 切出 compact 边界后的候选片段，再依次治理大结果、压缩旧视图、补齐协议，最后才变成 API 真正看到的消息序列。

## 三、消息、附件、memory、prefetch 结果不是一起进来的，而是分层注入

当前 topic 要求解释消息、附件、memory、prefetch 结果、transcript 材料从哪里来、何时进入，以及为什么它们不是一起拼进 prompt。源码给出的答案是：这些材料被拆成不同层级，而且注入时机明显不同。

最稳定的一层是长期上下文。`src/context.ts` 中 `getSystemContext()` 与 `getUserContext()` 都是 memoized 来源；`src/utils/api.ts` 中 `appendSystemContext()` 会把 system context 拼进 system prompt，`prependUserContext()` 会把 user context 包成前置的 meta user message。当前 checkout 能直接确认的是，这两类上下文会在每轮重建时重新加入，形成相对稳定的前缀；至于服务端 prompt cache 的完整命中规则，证据不足，不能写成已确认事实。

第二层是 transcript 主链里仍然留在工作集中的材料，也就是 compact boundary 之后保留下来的 user / assistant 消息、仍可见的 `tool_result`，以及 compact 后重新生成的 summary、保留消息、恢复附件和 hook 结果。`src/services/compact/compact.ts` 中 `buildPostCompactMessages()` 直接表明，compact 的产物不是一段纯摘要文本，而是 `boundaryMarker + summaryMessages + messagesToKeep + attachments + hookResults` 的组合。也就是说，旧历史进入后续推理，不只是靠摘要，而是靠一份新的 post-compact 工作集。

第三层是必须等工具回合闭合后才能补进来的附件。`src/query.ts` 中 `getAttachmentMessages()` 的调用发生在工具执行完成之后，输入是 `[...messagesForQuery, ...assistantMessages, ...toolResults]` 组成的当前链路快照；代码注释明确说明，普通 user message 不能与 `tool_result` 交错发送给 API。`src/utils/attachments.ts` 还能直接确认，附件内部还会继续拆成 user input 附件、线程级附件和主线程专属附件，并保持既定顺序。这说明附件虽然表现成补充上下文，但并不能像普通用户输入一样随时插入，而必须挂在当前 tool round 之后进入工作集。

第四层是异步预取、延迟消费的上下文。`startRelevantMemoryPrefetch()` 会在 query loop 一开始就根据最后一条真实 user 消息启动 relevant memory 搜索；如果 prompt 太短、已经 surfacing 过太多 memory，或者自动 memory 没开启，它会直接跳过。真正消费发生在工具结果和普通附件处理之后，而且只有 prefetch 已完成时，系统才会把结果交给 `filterDuplicateMemoryAttachments()` 去重，再转成 attachment message 注入。skill discovery 也走类似路径：先启动 prefetch，后在工具轮结束后 collect，并通过 `suppressNextSkillListing()` 避免 resume 后重复发已存在的 skill listing。

从这条时序可以做一个受控提炼：Claude Code 没有把“这份材料重要不重要”和“这份材料是否必须同步阻塞本轮”视作同一个问题。relevant memory、skill 发现都属于上下文管理的一部分，但它们被实现成“尽早准备，赶上就注入本轮，赶不上就留给后续轮次”的延迟上下文，而不是请求前必须凑齐的同步前置条件。

## 四、`tool_use` / `tool_result` 不是普通消息，而是一条单独管理的上下文链

如果只看 transcript 表面，`tool_use` 和 `tool_result` 似乎只是消息块；但从实现结构看，它们并没有被当成与普通文本完全等价的历史，尤其 `tool_result` 在上下文管理里拥有单独的生命周期。

第一层特殊性是协议闭合。`normalizeMessagesForAPI()` 先把 transcript 规整成 API 允许的形态；`filterOrphanedThinkingOnlyMessages()` 会移除无法再和同一 `message.id` 的非 thinking 内容合并的孤立 thinking 片段；`ensureToolResultPairing()` 则双向修复问题，既会为缺失结果的 `tool_use` 插入 synthetic `tool_result`，也会清掉找不到对应 `tool_use` 的 orphaned `tool_result`，还会去重重复的 tool IDs。这里能直接得出的结论是：仓库允许 transcript 暂时处于“对恢复有用但对 API 非法”的形态，再在发送前专门修回协议闭合状态。

第二层特殊性是预算和持久化。`applyToolResultBudget()` / `enforceToolResultBudget()` 会把超预算结果落盘，再把主消息链里的正文换成替代 stub；`reconstructContentReplacementState()` 则确保 resume 后仍沿用同一套 replacement state。于是，更准确的说法不是“结果太大时会被截断”，而是“工具结果会进入一套跨轮持续生效的替换规则”。

第三层特殊性是后续清理。`microcompactMessages()` 专门针对旧工具结果减载；compact 后的新工作集又可能只保留 summary、保留消息和恢复附件。换句话说，`tool_result` 是当前实现里最需要持续治理的上下文对象之一，所以仓库围绕它建立了 pairing 修复、预算替换、磁盘落盘、resume 重建和 microcompact 清理整条链。

因此，更准确的结论不是“工具结果也会进上下文”，而是“Claude Code 把工具结果实现成一类需要独立协议、独立预算和独立恢复的上下文资源”。这也是整个 `context-management` 机制与普通消息拼接的关键差别。

## 五、一轮结束后延续下去的，不只是消息文本，还有解释这些文本所需的状态

`src/query.ts` 中，工具轮结束后会先把 attachment 和 prefetched memory / skill 结果追加进 `toolResults`，随后这些内容与 `messagesForQuery`、`assistantMessages` 一起组成下一轮的基础消息链。直接证据可以证明，上下文跨轮延续的第一层载体确实是消息本身：本轮进入模型视图的工作集、assistant 新输出，以及随后闭合出来的 `tool_result` 和 attachment，会一起成为下一轮重新切片的原材料。

但只保存消息还不够，因为 transcript 只记录“发生过什么”，不一定完整表达“之后该怎样解释这些内容”。当前实现至少显式延续了两类解释状态。

第一类是 `readFileState`。`filterDuplicateMemoryAttachments()` 在 relevant memory 真正注入前，会根据 `readFileState` 判断哪些文件内容已经通过 FileRead、FileWrite、FileEdit 或先前 memory surfacing 进入过上下文；新注入的 memory 也会反过来更新这份状态。它守住的不是简单字符串去重，而是“模型是否已经把这份文件内容当作上下文看过”。

第二类是 `contentReplacementState`。如果某个 `tool_result` 已被预算机制替换成 stub，那么 resume、fork、subagent 就必须继续沿用同一套 replacement map，否则后续轮次会对同一段历史作出不同解释。`reconstructContentReplacementState()`、resume 路径中的恢复逻辑，以及 subagent 上下文克隆都在维护这种连续性。

因此，更稳妥的说法是：Claude Code 延续的不是某个固定 prompt 文本，而是“消息材料 + 解释状态”的组合。只要这套组合还能被重建，工作集就能在下一轮继续成立。

## 六、compact、resume、fork、subagent 都在改写工作集形态，但必须接回同一条重建合同

把几条相邻路径放在一起看，`context-management` 的边界会更清楚。compact、resume、fork、subagent 不是各自独立的小专题，而是在不同场景下改写工作集形态的几条支路；它们共同维护的是同一条合同：工作集可以变形，但变形后仍必须回到“协议合法、预算受控、状态连续”的上下文重建链上。

compact 处理的是“旧历史如何收缩成新的起点”。`buildPostCompactMessages()` 直接说明 compact 后得到的不是单一摘要，而是新的 boundary、summary、保留消息、恢复附件和 hook 结果的组合。这意味着 compact 的真实目标不是把历史压成一段自然语言，而是重建一份新的最小可运行工作集。

resume 处理的是“落盘 transcript 如何重新变成可运行工作集”。`src/tools/AgentTool/resumeAgent.ts` 中，恢复路径会先对 transcript 执行 `filterUnresolvedToolUses()`、`filterOrphanedThinkingOnlyMessages()`、`filterWhitespaceOnlyAssistantMessages()`，再根据 sidechain 里的 content replacement records 重建 replacement state，然后才把它们作为 `promptMessages` 继续交给 `runAgent()`。这说明 resume 不是把旧消息数组原样读回内存继续跑，而是先把消息和解释状态一起修回“还能继续推理”的形态。

fork 和 subagent 处理的是“新分支如何继承父链已经成立的上下文解释”。`src/utils/forkedAgent.ts` 中 `runForkedAgent()` 会把父线程给出的 `forkContextMessages` 和新 prompt 一起作为初始消息，并通过 `createSubagentContext()` 克隆隔离后的上下文对象。结合证据文档中可直接确认的 `readFileState`、`contentReplacementState` 默认被克隆，以及 `CacheSafeParams` 被用来维持 cache-critical 前缀，可以较稳妥地写成：fork / subagent 不是从零开始组织一份 prompt，而是显式继承父链已经成立的上下文切片和解释状态。至于服务端 prompt cache 的完整命中规则，当前证据仍不足。

microcompact 则位于普通轮次治理和大规模 compact 之间。它不会像 compact 那样重写 compact boundary 和 summary，但会在请求前主动清掉一部分旧工具结果的载荷，以减轻当前工作集负担。这进一步说明，Claude Code 允许上下文以不同粒度变形，而不是把“压缩上下文”限定为一次大动作。

因此，这几条路径虽然入口不同，最终都服务同一个目标：让上下文材料能够被重新组织进推理，在必要时被替换或压缩，并在后续轮次继续保持解释一致。

## 结论

综合当前仓库里的直接证据，Claude Code 的 `context-management` 本质上不是“尽量把所有会话信息塞进 prompt”，而是把模型可见上下文实现成一份每轮可重建的工作集。

这份工作集先从 compact boundary 之后的 transcript 切出，再依次经过 `tool_result` 预算治理、工作集变形和协议修复。长期 system/user context 作为稳定前缀加入；附件必须在工具回合闭合后补进；relevant memory 与 skill discovery 则走“先预取、后消费、尽量不阻塞”的延迟链路。`tool_use` / `tool_result` 不是普通历史，而是一条受 pairing 修复、结果替换、磁盘落盘、microcompact 清理和 resume 重建共同管理的特殊上下文链。

一轮结束后，系统延续的也不是单纯的消息数组，而是“消息材料 + 解释状态”的组合。compact 负责把旧历史重写成新的起点，resume 负责把落盘历史修回可运行工作集，fork / subagent 负责让新分支继承父链已经成立的上下文切片和解释规则。由此形成的不是一份静态 prompt，而是一条可持续重建、可持续压缩、可持续恢复的上下文管理链。

## 证据边界

本文的直接证据主要来自 `src/query.ts` 中工作集切片、`tool_result` 预算治理、snip / microcompact / context collapse / autocompact 顺序、附件与 relevant memory 的消费时机、以及下一轮状态回写；`src/context.ts` 与 `src/utils/api.ts` 中长期 system/user context 的来源和注入方式；`src/utils/attachments.ts` 中附件分层、relevant memory 预取、memory 去重与 skill listing 抑制；`src/utils/messages.ts` 中 compact boundary 切片、API 归一化、thinking 清理和 tool pairing 修复；`src/utils/toolResultStorage.ts` 中结果替换记录、落盘和恢复；以及 `src/services/compact/compact.ts`、`src/services/compact/microCompact.ts`、`src/tools/AgentTool/resumeAgent.ts`、`src/utils/forkedAgent.ts` 中 compact、microcompact、resume、fork/subagent 对工作集形态的改写方式。

需要控制表述强度的地方有三类。第一，服务端 prompt cache 的完整 key 与命中规则，当前 checkout 只能直接证明客户端会尽量维持稳定前缀，不能把更具体的服务端行为写成已确认事实。第二，`contextCollapse` 的内部存储结构和摘要算法细节，本文只依据 `query.ts` 中可见的外部行为描述其作用。第三，session memory 的内部摘要策略与质量标准，当前证据足以确认它会改变工作集形态，但不足以继续展开更深实现。
