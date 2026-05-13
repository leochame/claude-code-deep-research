# Agent Loop：Claude Code 如何把一次回复组织成可继续的状态推进链

这篇文章只回答一个问题：在当前仓库里，一次 agent 回复为什么不会在“模型流式输出完这一轮 assistant 内容”之后直接结束，而是还能接上工具执行、错误恢复、用户中断、resume 和下一轮输入，继续推进成一条本地运行链。

基于当前 checkout 能直接确认的实现，这条链的统一核心在 `src/query.ts` 的 `queryLoop()`。REPL、SDK/headless、后台 main session 都把各自入口整理成 `query()` 调用；resume 也不是恢复原来的 JavaScript 调用栈，而是把 transcript 与会话元数据清洗成新的消息状态后，再重新进入同一条 loop。所以这里的 `agent-loop` 不是泛指“模型会多轮对话”，而是一套明确的本地推进协议：先确定这一轮还能发送什么，再消费 assistant 输出，闭合工具副作用，写回下一轮状态，最后决定继续、暂停还是终止。

## 1. 先统一入口，系统才可能有统一的 continuation 语义

这套实现首先解决的不是“如何发起一次模型请求”，而是“无论谁发起，都必须走同一套续轮规则”。

`src/screens/REPL.tsx` 在准备完用户输入、system prompt、上下文和中断控制后进入 `query()`。`src/QueryEngine.ts` 的 `submitMessage()` 也把 SDK/headless 请求送进同一个入口。`src/tasks/LocalMainSessionTask.ts` 的后台 main session 同样不是另一套主循环，而是独立启动一次 `query()`，只是在外层把事件写入 sidechain transcript。

这意味着入口层负责的是初始条件，而不是续轮逻辑。谁触发、初始消息是什么、结果落到哪份 transcript，这些差异留在外层；assistant 输出之后要不要继续、工具结果怎样接回去、异常后如何重试、用户中断后怎样收口，这些 continuation 语义都收敛到 `queryLoop()` 内部处理。源码没有把这点写成设计宣言，但从实现结构可以做出强度受控的判断：作者有意避免让 REPL、SDK、后台任务各自长出一套“半相同”的 loop。

resume 也服从这个边界。`src/utils/conversationRecovery.ts` 在恢复前会先过滤 unresolved `tool_use`、orphaned thinking-only assistant、空白 assistant，并在检测到 turn 中断时补一条 `Continue from where you left off.` 的 meta user message。`src/utils/sessionRestore.ts` 再恢复 session id、worktree、context collapse 持久化记录和 content replacement 等会话级状态，然后重新进入正常 query 入口。恢复的是“下一次还能成立的输入条件”，不是某个停在半路的执行帧。

## 2. loop 的基本单位不是一次 API 调用，而是一轮可重建的 turn

`queryLoop()` 的关键组织方式，是把“连续性”落在显式状态上，而不是依赖某次请求自然延续。

`State` 里不只保存 `messages`，还保存 `toolUseContext`、`autoCompactTracking`、`maxOutputTokensRecoveryCount`、`stopHookActive`、`turnCount`、`transition` 等跨迭代字段。每次回到 `while` 顶部，代码都会从 `state.messages` 重新构造 `messagesForQuery`，然后依次经过 tool result budget、snip、microcompact、context collapse、autocompact 等整理步骤，再把结果写回 `toolUseContext.messages`。这说明 loop 里真正被延续的不是“上轮尾部那份数组”，而是“在当前约束下仍可发送的请求面”。

这一点非常重要，因为当前仓库允许消息链在轮次之间被主动改写。tool result 可能被按预算裁剪，microcompact 可能把历史压缩成更短前缀，context collapse 可能在读取时投影出更紧的视图，autocompact 还会直接产出新的 compact boundary 和 summary 消息。如果系统只是机械地把上一轮消息数组原样续上，这些整理能力会直接破坏后续送模；但现在每一轮都重新求一遍 `messagesForQuery`，所以 loop 可以在历史被重写的情况下继续成立。

因此，这套实现的连续性不是“模型记住了刚才发生的事”，而是“本地运行时在每轮开始前重建一次仍然有效的输入状态”。topic 里要求回答的“循环为什么不断开”，核心答案就在这里。

## 3. assistant 输出不能直接续轮，必须先在本地闭合成完整消息链

在 Claude Code 的实现里，一轮 assistant 输出不是流完就结束；它必须先被本地系统判定为“已经闭合”，才有资格进入下一轮。

`queryLoop()` 流式消费模型输出时，会同时维护三组对象：`assistantMessages` 保存这一轮实际产出的 assistant 消息，`toolUseBlocks` 收集本轮出现的工具调用块，`needsFollowUp` 记录本轮结束后是否必须继续。代码里明确写了 `stop_reason === 'tool_use'` 并不可靠，所以 loop 不把“模型说自己停在 tool_use”当作唯一判断条件，而是在流式过程中以是否真的收到 `tool_use` block 来设置 `needsFollowUp`。换句话说，是否续轮由本地结构判定，不由模型返回字段单独决定。

出现工具调用后，系统也不会立刻再发一次模型请求，而是先进入工具阶段。这里有两层分工。`src/services/tools/toolOrchestration.ts` 按并发安全性分批：只读且并发安全的工具可以并发，非并发安全工具要串行。`src/services/tools/StreamingToolExecutor.ts` 则把执行过程维护成 `queued / executing / completed / yielded` 四种状态，让工具可以提早开跑，但结果只有在顺序允许时才能真正吐回 loop。

这套组织方式区分了两个经常被混在一起的问题：工具能否提前执行，和工具结果何时有资格进入下一轮输入。前者服务吞吐和交互体验，后者服务消息链闭合。也正因为如此，当前仓库对 `tool_use` / `tool_result` 配对极其敏感。`src/query.ts` 的 `yieldMissingToolResultBlocks()` 会在模型回退、运行时错误或用户中断时补 synthetic `tool_result`；`StreamingToolExecutor` 在 sibling error、user interrupt、streaming fallback 时也会制造 synthetic error result；resume 前的 `conversationRecovery.ts` 还会再次清理 unresolved `tool_use`。这些路径共同表明：未闭合的工具调用不是展示层小问题，而是会破坏下一轮送模和恢复重建的结构性错误。

工具阶段结束后，代码才把 `messagesForQuery + assistantMessages + toolResults` 写回新的 `state.messages`，并把 `transition` 记为 `next_turn`。所以被续下去的不是“模型刚才说了什么”，而是一条已经补齐副作用、可再次送模、也可写入 transcript 的完整消息链。

## 4. 正常续轮、恢复重试和守门阻塞在实现里被压成同一种推进协议

这篇 topic 真正值得拆出来讲的，不是 `queryLoop()` 里分支很多，而是这些分支大多遵守同一种推进方式：改写 `State`，记录当前为什么不能直接结束，然后 `continue` 回 `while` 顶部。

正常工具续轮是这样做的。prompt-too-long 恢复也是这样做的：先尝试通过 context collapse drain 已暂存的压缩，如果成功，就把新的消息集放回 `state.messages`，把 `transition` 设成 `collapse_drain_retry` 后重进 loop；如果还不够，再尝试 reactive compact，成功后用 compact 后的消息重建 state，并以 `reactive_compact_retry` 继续下一轮。

`max_output_tokens` 路径同样服从这条主线。第一次命中时，代码会先尝试把上限提高到更大的值直接重试；如果仍然不够，就往消息链追加一条“直接续写，不要道歉，不要 recap”的 meta user message，增加恢复计数，并以 `max_output_tokens_recovery` 再跑一轮。stop hook 产生 blocking errors 时，系统把这些错误消息并进状态，把 `stopHookActive` 打开，再用 `stop_hook_blocking` 回到循环顶部。token budget 判断应该继续时，也不是在局部递归里偷偷再打一轮，而是显式追加 continuation nudge message，再把 `transition` 记成 `token_budget_continuation`。

这说明当前仓库并没有把“正常 continuation”“错误后恢复”“守门器阻塞后的重试”分裂成几套互不相干的控制流。它们的公共实现模型就是：当前这轮没法直接完成，但已经知道下一轮该拿什么消息、带什么标记重新进入 loop，那么就把这些条件写进 `State`，统一回到顶部重新求一轮 `messagesForQuery`。源码没有直接解释为什么这样设计，但从结构上可以提炼出一个高可信判断：作者在主动把 continuation 语义收敛成单一状态推进协议，避免 retry 逻辑散成多处局部特判。

终止条件也因此被收在同一处裁决。若 streaming 结束后 `needsFollowUp` 不成立，而且也没有进入 prompt-too-long、max-output-tokens、stop hook、token budget 等继续路径，本轮才会返回完成态。若用户在工具执行中中断，系统先补必要的 synthetic result 或中断消息，再返回中断终态；若下一轮超出 `maxTurns`，则附带 `max_turns_reached` 后终止。继续、暂停、恢复失败和正常结束，都是同一条 loop 自己做的决定。

## 5. resume 之所以能成立，是因为 transcript 在这里不是日志，而是下一轮输入层

如果 transcript 只是历史记录，很难解释当前仓库为什么会专门处理 compact boundary、preserved segment relink、content replacement 恢复，以及 unresolved `tool_use` 清理。更符合当前实现结构的理解是：transcript 在这里承担的是“可持久化的下一轮输入层”，日志只是它的副产品。

`src/QueryEngine.ts` 在消费 `query()` 输出时会持续把 assistant、user、attachment 和 compact boundary 写入 transcript；写 compact boundary 前还要先 flush preserved segment 尾部，说明 transcript 的链式结构本身会影响后续恢复。`src/utils/sessionStorage.ts` 里的 `recordContentReplacement()` 负责把 tool result 替换信息单独落盘，`applyPreservedSegmentRelinks()` 则在 compact 后把 preserved segment 重新拼回链上，避免恢复时出现链断裂或 orphan 分支。

resume 路径与这个判断完全一致。`conversationRecovery.ts` 负责把 transcript 清洗成一组 API 仍然接受、消息链仍然闭合、必要时还会自动补 continuation meta message 的消息；`sessionRestore.ts` 负责恢复继续 query 所需的会话级上下文；恢复完成后再回到统一的 `query()` 入口。基于这些直接证据，可以做一个强度受控的结论：Claude Code 的本地 agent loop 明显优先保证“下一轮可重建”，而不是“把旧执行现场原样续跑”。这是高可信推断，不是源码显式写出的设计理由。

## 6. 把这套实现提炼成方案，它真正守住的是四条约束

如果把 `agent-loop` 提炼成可复用的技术方案，核心不是写一个 `while (true)`，而是同时守住四条约束。

第一，所有入口都要汇入同一条 loop，否则 continuation 语义会在 REPL、SDK、后台任务之间分叉。

第二，每轮开始前都要重新构造当前仍成立的请求面，而不是默认上一轮尾部天然还能继续，所以 compact、collapse、tool result 裁剪这些能力会以内嵌整理步骤出现在 loop 开场。

第三，assistant 这一轮的副作用必须先闭合，尤其是 `tool_use` 要有可对应的 `tool_result`；否则下一轮输入和 resume 恢复都会断链。

第四，恢复不能依赖进程内执行栈，而要依赖可持久化的消息链和会话元数据重建新的 loop 起点。

当前仓库里的 `agent-loop`，本质上就是靠这四条约束，把“一次回复”落实成一条可继续、可中断、可终止、可恢复的本地状态推进链。

## 证据边界

本文与 `research/evidence/agent-loop.md` 保持一致。可以直接确认的是：本地主循环统一收敛在 `src/query.ts` 的 `queryLoop()`；REPL、SDK/headless、后台 main session 都通过外层包装进入这条 loop；每轮都会从 `state.messages` 重建 `messagesForQuery`；assistant 输出与工具结果需要先闭合成完整消息链后才能进入下一轮；prompt-too-long、`max_output_tokens`、stop hook、token budget 等继续路径主要都通过改写 `State` 后重新回到同一个 `while`；resume 依赖 transcript 与会话元数据重建下一次 loop 的输入，而不是恢复原 JavaScript 执行栈。

本文没有把以下内容写成强结论。第一，远端服务端内部是否也采用与本地 `queryLoop()` 等价的状态组织，当前 checkout 没有直接证据。第二，为什么产品层面最终选择 transcript-first 的恢复方式而不是更轻量的运行态恢复，源码结构支持高可信推断，但没有直接设计说明。
