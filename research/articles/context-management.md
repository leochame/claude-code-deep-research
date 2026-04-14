# Claude Code 的 context-management：把上下文实现成一份可反复重建、可跨轮延续的工作集

`context-management` 在这个仓库里解决的，不是抽象的“长上下文怎么优化”，而是一个更具体的运行时问题：一条实际运行中的 agent 链路会不断积累用户消息、assistant 输出、`tool_use`、`tool_result`、附件、memory、skill 发现结果，以及 compact、resume、fork、subagent 带来的恢复材料；但模型每次真正收到的上下文，既不能直接等于整份 transcript，也不能只靠一次性的摘要去替代。

当前实现要同时满足三件事。第一，发送给 API 的消息序列必须协议合法，不能带着孤立的 thinking 片段、缺失配对的 `tool_use` / `tool_result`，也不能把普通 user message 插进错误的位置。第二，模型可见内容必须受预算控制，旧 `tool_result`、重复附件和过长历史都要被裁剪、替换或压缩。第三，这条链路必须能跨轮继续，即使经历 compact、resume、fork 或 subagent 派生，系统仍然要知道哪些内容已经进过上下文，哪些结果已经被替换成 stub，哪些恢复状态必须被显式带到下一轮。

这个仓库给出的实现方案，是把“模型可见上下文”做成一份每轮重新构建的工作集。完整 transcript 负责保存历史、恢复线索和替换记录；真正进入一轮推理的，则是系统从 compact 边界之后的消息重新切片，再依次经过预算治理、协议修复、附件与 memory 注入、压缩与恢复后得到的当前视图。本文要解释的，就是这份工作集如何被组织进推理、如何在推理中被改写、以及它如何在回合结束后继续留在运行链里。

## 一、实现起点不是“整份消息历史”，而是 compact 边界后的工作集底座

这套机制的第一层前提，是仓库把“保存全部历史”和“生成本轮可见上下文”拆成了两件事。`src/query.ts` 每轮不会直接把整份 `messages` 送给模型，而是先调用 `getMessagesAfterCompactBoundary(messages)`；`src/utils/messages.ts` 表明这个函数只保留最近 compact boundary 之后的消息，boundary 自身作为 system message 标记，后续还会在 API 归一化阶段被过滤掉。

这意味着 transcript 的职责，首先是保存完整历史和恢复痕迹，供后续 resume、fork、compact 继续利用；而工作集的职责，是只保留“这一轮仍需要直接参与推理”的内容。Claude Code 管理上下文的核心对象，因此不是一份持续追加、永不变形的 prompt，而是“如何从当前历史和运行时状态反复投影出一份合法工作集”。

从实现结构看，这也是 `context-management` 与单纯“压缩上下文”的分界线。compact、microcompact、context collapse 都会改写工作集形态，但它们只是这条管理链上的某些步骤；真正的主问题是，系统怎样持续地把各种上下文材料组织进这份工作集，再把它组织出这份工作集，并让后续轮次还能接着运行。

## 二、进入推理前，系统先对工作集底座做预算治理和协议修复

compact 边界之后的消息还不能直接发送。`src/query.ts` 里这份底座会先走一条固定的治理链，这条顺序本身就是实现方案的一部分。

第一步是治理 `tool_result` 的体积。`applyToolResultBudget()` 会扫描当前工作集，把超预算的 `tool_result` 内容持久化到磁盘并替换成 preview stub。替换决定会写成 `ContentReplacementRecord`，后续 resume 或 subagent resume 会通过 `reconstructContentReplacementState()` 把这套替换状态重建回来。这里能直接确认一个关键实现选择：仓库没有把 `tool_result` 当成普通文本历史，而是把它当成一种需要独立预算、独立持久化、独立恢复的上下文资源。

第二步是改写旧历史的呈现形态。`src/query.ts` 在真正调用模型前，依次应用 snip、microcompact、context collapse 和 autocompact。这里要区分不同层次。microcompact 的目标不是总结整段对话，而是清理部分旧 `tool_result` 的内容；compact/collapse 则会改变工作集对旧历史的保留方式。也就是说，系统处理的不是“消息太多”这么简单，而是“哪些旧内容还要原样留在模型视图里，哪些内容只保留摘要、边界或恢复线索”。

第三步是把 transcript 形态修成 API 可接受的协议形态。`normalizeMessagesForAPI()` 会合并连续 user turn、合并同一 `message.id` 的 assistant 流式碎片、转换 attachment，并清理不合法内容。随后 `filterOrphanedThinkingOnlyMessages()` 和 `ensureToolResultPairing()` 继续处理异常残留，例如 resume 之后可能留下的孤立 thinking-only assistant，或者失配的 `tool_use` / `tool_result`。这说明 Claude Code 的上下文管理并不假定历史始终已经是可发送状态，而是允许 transcript 为恢复和落盘服务，再在发送前统一修回协议合法的工作集。

因此，一轮推理开始前做的不是“从历史里截一段文本”，而是先拿到 compact 边界后的候选工作集，再治理过大的工具结果、改写旧历史的可见形态，并把结果修成一份能再次发给 API 的消息序列。

## 三、消息、长期上下文、附件、memory、prefetch 结果不是一起进入的，而是按层次和时机进入

`topic.md` 要求回答的重点之一，是不同材料到底从哪里来、何时进上下文，以及为什么不是一次性全部拼进 prompt。当前仓库的答案是：这些材料在实现里被分成了不同层次，而且进入时机明显不同。

最稳定的一层是长期上下文。`src/context.ts` 提供 `getSystemContext()` 和 `getUserContext()` 两类长期来源，`src/utils/api.ts` 中的 `appendSystemContext()` 把系统上下文拼进 system prompt，`prependUserContext()` 则把用户上下文包装成前置的 meta user message。这一层在每轮重建时都能重新获得，因而更接近“工作集稳定前缀”的一部分。当前 checkout 可以直接证明它们的来源和注入位置，但不足以支持更强的服务端 prompt cache 结论，因此正文只能把它写成客户端维持稳定前缀，而不能进一步断言服务端命中规则。

第二层是 transcript 自身带来的消息材料，也就是 compact boundary 之后保留下来的历史。这部分构成工作集底座，包含上一轮留下的 user / assistant 消息、已经保留在主链里的 `tool_result`、以及 compact 后重新生成的摘要和恢复消息。它们不是独立注入的“外部附件”，而是下一轮重新投影时的基础材料。

第三层是必须等工具协议闭合后才能进入的附件。`src/query.ts` 中 `getAttachmentMessages()` 的调用位置很靠后，它是在本轮工具执行之后才被消费的，而且调用时拿到的是 `messagesForQuery + assistantMessages + toolResults` 组成的当前链路快照。代码注释明确写着，不能把普通 user message 与 `tool_result` 交错发送给 API。这一点很关键，因为它说明附件虽然表现成 user 侧补充材料，但它们不能像普通输入一样随时插入，而必须等当前工具回合闭合后再补进工作集。`src/utils/attachments.ts` 还显示这批附件内部会再区分用户输入触发附件、线程级附件、主线程专属附件、delta 附件、skill listing 等来源，并保持各自顺序。

第四层是异步预取、延迟消费的上下文。`startRelevantMemoryPrefetch()` 会在轮次开始时就根据最后一条真实 user message 启动 relevant memory 搜索，但这些 memory 不会立刻写入工作集。真正注入发生在工具结果和普通附件处理之后，而且只有预取已经完成时，系统才会把它们经过 `filterDuplicateMemoryAttachments()` 去重后转成 attachment message。skill discovery 也有相同风格的处理：先准备、后注入，并通过 `suppressNextSkillListing()` 避免 resume 后无意义重复发送。

从这个时序可以比较稳妥地提炼出一个设计取舍：Claude Code 不是把“上下文材料是否重要”和“是否应该同步阻塞本轮请求”视作同一个问题。memory、skill discovery 这类材料显然属于上下文管理范围，但它们被实现成“尽早准备，能赶上本轮就进入本轮，赶不上就留给后续轮次”的延迟上下文，而不是必须先拿齐再发请求的同步前置条件。

## 四、`tool_use` 和 `tool_result` 不是普通消息，它们有一条单独的生命周期管理链

如果只看 transcript 表面，`tool_use` 和 `tool_result` 也是消息块；但从实现上看，它们并没有被当作“和普通 user/assistant 文本完全等价的历史”。尤其是 `tool_result`，它在上下文管理链里有一套单独的治理路径。

第一层特殊性体现在协议补全。`normalizeMessagesForAPI()` 和 `ensureToolResultPairing()` 都会显式处理 `tool_use` / `tool_result` 配对问题，说明仓库允许 transcript 内部暂时出现不完全适合 API 的形态，再在发请求前把这些块修回合法顺序。resume 相关路径里的 `filterOrphanedThinkingOnlyMessages()` 也属于同一类工作，它们服务的不是消息展示，而是保证模型再次接手时看到的是一份协议闭合的工作集。

第二层特殊性体现在预算控制和结果替换。`applyToolResultBudget()` / `enforceToolResultBudget()` 会把过大的结果内容落盘，再在主消息链里换成 preview stub。这里的关键点不只是“结果太大要压缩”，而是系统保留了“原结果在磁盘上、当前上下文里放的是替身、未来 resume 时要恢复同一解释”的完整链条。`ContentReplacementRecord` 和 `reconstructContentReplacementState()` 直接证明，Claude Code 把结果替换视为一种需要写进 transcript 元数据、跨轮恢复的正式状态，而不是一次性字符串截断。

第三层特殊性体现在后续清理。`microcompactMessages()` 专门针对部分旧工具结果做轻量清理，而不是对整段对话做统一摘要。这个细节很重要，因为它说明旧 `tool_result` 在仓库里是“重点治理对象”，其内容会随着预算和链路阶段变化被原样保留、替换成 stub、微压缩，或者在 compact 后以别的形态留在新工作集中。

因此，更准确的说法不是“工具结果也会进入上下文”，而是“工具结果进入的是一条受协议、预算、持久化和恢复共同管理的特殊上下文链”。这是 `context-management` 里与普通消息最不同的一段实现。

## 五、一轮结束后，系统保留下来的不只是消息文本，还包括解释这些消息所需的状态

在 `src/query.ts` 中，一轮结束后的下一轮输入会被回写成 `messagesForQuery + assistantMessages + toolResults`。这说明上下文跨轮延续的第一层载体，确实还是消息链本身。本轮进入模型视图的工作集、assistant 新生成的输出、以及后续闭合出来的 `tool_result` 与 attachment，会一起成为下一轮再次切片和重建的原材料。

但消息链本身还不够，因为 transcript 记录的是“发生过什么”，不总能完整表达“后续该如何解释这些内容”。当前实现至少把两类解释状态显式带过轮次。

第一类是 `readFileState`。`filterDuplicateMemoryAttachments()` 在注入 relevant memory 前，会参考这份状态判断哪些文件内容已经通过 FileRead、FileWrite、FileEdit 或 earlier memory surfacing 进入过上下文；新注入的 memory 又会更新这份状态。它守住的不是“文本是否曾出现在 transcript 里”，而是“模型是否已经把这份文件内容作为上下文看过”。因此，memory 去重能跨多轮持续生效，不依赖简单的字符串重复检测。

第二类是 `contentReplacementState`。一旦某个 `tool_result` 被预算机制替换成 stub，resume 或派生线程就必须继承同样的 replacement map，否则下一轮无法和原会话保持同一套结果解释。`reconstructContentReplacementState()`、resume 路径里的重建逻辑，以及 subagent 默认克隆 replacement state，都说明连续性要求的不是“把原文重新塞回窗口”，而是“后续轮次继续沿用原会话已经做出的结果替换决策”。

从这里可以提炼出 Claude Code 对“上下文延续”的真实定义：延续的不是某个固定 prompt 文本，而是“消息材料 + 解释这些材料所需状态”的组合。只要这套组合还在，工作集就可以在不同轮次、不同分支、不同压缩阶段被重新投影出来。

## 六、compact、resume、fork、subagent 改变的是工作集形态，但都必须接回同一条上下文合同

把几个相邻机制放在一起看，会更容易理解 `context-management` 的边界。compact、resume、fork、subagent 不是若干分散功能，而是在不同场景下改写工作集形态的几条支路；它们的共同要求，是改写之后仍然要能回到同一条标准的上下文重建链。

compact 处理的是“历史怎样缩成新的起点”。`buildPostCompactMessages()` 的产物并不只是摘要文本，而是 compact boundary、摘要、保留消息、恢复附件和 hook 结果的组合。这说明 compact 的真实输出是一份新的 post-compact 工作集。它不是把旧历史简单压成一段说明文字，而是重新制造一个后续轮次还能继续切片、还能继续接附件和预算治理的新起点。

resume 处理的是“磁盘 transcript 怎样重新变成合法工作集”。`resumeAgent.ts` 会在恢复 sidechain transcript 后，先过滤 unresolved tool uses、孤立 thinking-only assistant 和无效空白消息，再重建 replacement state。也就是说，resume 不是把旧消息数组原样读回来继续跑，而是先把它修回协议合法、状态完整的工作集，再交给后续轮次。

fork 和 subagent 处理的是“新分支怎样继承父链已经成立的上下文解释”。`createSubagentContext()` 默认克隆 `readFileState` 和 `contentReplacementState`，同时隔离大部分可变回调；`runForkedAgent()` 则通过 `CacheSafeParams` 显式共享父线程的 cache-critical 前缀。当前 checkout 可以直接证明的是，它们会继承这类上下文状态并复用稳定前缀，以便子线程从父线程已经成立的工作集继续推进。至于服务端缓存究竟如何命中，现有证据仍不足以再往前推。

microcompact 则介于“旧历史治理”和“重新起点生成”之间。它不会像 compact 那样生成新的边界和摘要，但会在 API 调用前主动清掉一部分旧工具结果内容，降低当前工作集的负担。它说明 Claude Code 对上下文形态的改写不是只有“大压缩”一种模式，而是允许在不重写整段历史的前提下，对某些特别占预算的结果做局部瘦身。

因此，这几条路径虽然形式不同，实际都在维护同一份合同：工作集可以变形，但变形之后仍然要重新满足协议合法、预算受控、跨轮连续，而且后续轮次依旧能沿着相同的重建顺序继续运行。

## 七、从当前实现可以收紧出的方案结论

综合直接证据，Claude Code 的 `context-management` 不是“把所有与会话相关的东西尽量塞进 prompt”，而是把上下文实现成一份可重复构造的运行时工作集。

这份工作集的底座来自 compact boundary 之后的 transcript；进入模型前，它要经过 `tool_result` 预算治理、旧历史形态改写和协议修复。长期 system/user context 作为稳定前缀先被挂上，附件必须在工具协议闭合后按顺序补进，relevant memory 与 skill discovery 则走“先异步准备、后按时机注入”的延迟链路。`tool_use` / `tool_result` 不是普通历史文本，而是受配对修复、结果替换、磁盘落盘、microcompact 清理和 resume 重建共同管理的特殊上下文对象。

一轮结束后，系统也不是只把消息数组简单追加回去，而是把“消息材料”和“解释这些材料的状态”一起延续。compact 负责生成新的最小起点，resume 负责把落盘历史修回合法工作集，fork/subagent 负责在新分支里继承父链已经建立的解释规则。由此形成的，不是一份静态 prompt，而是一条可持续重建、可持续压缩、可持续恢复的上下文管理链。

## 证据边界

本文的直接证据主要来自 `src/query.ts` 中工作集切片、`tool_result` 预算治理、snip/microcompact/context collapse/autocompact 顺序、附件和 relevant memory 的消费时机、以及下一轮状态回写；`src/context.ts` 与 `src/utils/api.ts` 中长期上下文的来源与注入位置；`src/utils/attachments.ts` 中 relevant memory 预取、附件分层、memory 去重和 skill listing 抑制；`src/utils/messages.ts` 中 compact boundary 切片、API 归一化、thinking 清理和 `tool_use` / `tool_result` 配对修复；`src/utils/toolResultStorage.ts` 中结果替换记录、落盘和恢复；以及 `src/services/compact/compact.ts`、`src/services/compact/microCompact.ts`、`src/tools/AgentTool/resumeAgent.ts`、`src/utils/forkedAgent.ts` 中 compact、microcompact、resume、fork/subagent 对工作集形态的改写方式。

需要控制表述强度的地方有三类。第一，服务端 prompt cache 的完整 key 和命中规则，当前 checkout 只能直接证明客户端在 fork/subagent 路径中显式维持 cache-critical 前缀，不能把更具体的服务端行为写成已确认事实。第二，`contextCollapse` 的内部存储结构和摘要算法细节，本文只依据 `query.ts` 中它在治理链里的位置描述其外部作用。第三，session memory 的摘要生成策略与质量标准，现有证据足以确认它会改变工作集形态，但不足以支持更细的内部机制解释。
