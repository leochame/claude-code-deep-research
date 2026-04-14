# Research Writing Workflow

## 核心意思

这不是一个“让单个 agent 把文章一路写完”的工作流。

你的核心设计是：

- 先搭一个自动工作流；
- 把 `writer`、`critic`、`coordinator` 三个角色提示词分别放进去；
- 让它们围绕同一组落盘文件反复执行；
- 用 `writer vs critic` 的对抗，逼迫正文不断收敛；
- 再由 `coordinator` 判断当前轮次是否切题、是否已经可以结束、是否需要切到下一题。

所以本质上，这是一套“自动写作 + 对抗评审 + 协调收敛”的循环系统，而不是三份孤立 prompt。

还有一个重要前提：

- `topic` 是有限的，不会无限新增；
- 因此这套工作流不只是“写完新题”，还必须支持“拿旧题反复重跑，持续打磨正式文章”。

也就是说，当没有新的 topic 产生时，流程不会停摆，而是回到既有正式文章，从中选择值得继续改进的题目，重新进入一轮 `writer -> critic -> coordinator` 循环。

## 为什么要这样设计

自动写文章最容易出现两个问题：

- writer 很容易滑向“Claude Code 总体架构总览”，把 feature 文章写成综合主文的小节；
- reviewer 很容易只会抽象打回，导致流程无限循环。

把流程拆成三个角色以后：

- `writer` 只负责围绕当前 topic 生成和重写正文；
- `critic` 只负责反向找问题，判断是否偏题、空话、机制未成立、证据边界不清；
- `coordinator` 不写稿、不审稿，只负责流程收敛与 topic 切换。

这样做的重点不是“多加一个 reviewer”，而是显式制造对抗：

- `writer` 倾向于把文章写满；
- `critic` 倾向于把不成立的地方打回来；
- `coordinator` 则负责防止流程失控，避免无意义反复循环。

## 共享文件与循环槽位

这套工作流默认服务于 `research/` 工作区，角色之间通过以下文件通信：

- `research/STATE.md`
- `research/runs/current/topic.md`
- `research/runs/current/draft.md`
- `research/runs/current/review.md`
- `research/runs/current/state.md`

其中：

- `topic.md` 定义当前轮次的主题，负责解释这个标题在研究什么；
- `draft.md` 是 writer 当前稿；
- `review.md` 是 critic 当前评审；
- `state.md` 记录本轮状态与简短过程日志；
- `STATE.md` 维护全局阶段、正式文章状态、topic 收敛记录。

这意味着工作流是可恢复、可审计的。

另一个硬性约束是：

- `research/AGENTS.md` 只保留研究工作区总规范
- 角色信息、角色职责、角色提示词统一放在 `agent-docs/` 中

不要把 `writer`、`critic`、`coordinator` 的职责定义重新写回 `research/AGENTS.md`。

## 状态语义

- `pass`
  - 文章已聚焦单一机制，topic 主题已被充分展开，证据边界明确，缺口很小。
- `pass_with_gaps`
  - 机制链已成立，可以升格为正式文章，但仍保留日志样本或边角证据缺口。
- `revise`
  - 当前稿仍存在切题性、机制解释或证据表达问题，需要 writer 再改。
- `blocked`
  - 当前没有合法 topic，或没有可继续判断的正文对象，或输入前置条件不满足。

这里最重要的设计点是：

- 当日志样本不足但机制链已经成立时，应优先使用 `pass_with_gaps`；
- 不要因为“还可以再补一点证据”就让 writer/critic 无限互相打回。

## 没有新 topic 时怎么办

因为 topic 是有限的，所以 coordinator 不能把“没有新题”理解为“流程结束”。

当没有新的 topic 产生时，coordinator 的职责应切换为：

- 从既有正式文章中选择一个值得继续改进的 topic；
- 将该 topic 重新放回 `runs/current/`；
- 让 writer 基于现有正式文章和证据重新产出新一轮 draft；
- 让 critic 重新判断这篇文章是否仍然切题、是否仍然像技术方案说明、是否还存在需要重写或收紧的部分；
- 再由 coordinator 决定是继续 revise、pass、pass_with_gaps，还是切到下一篇旧文。

所以 coordinator 不只是“新题分发器”，也是“旧文重跑调度器”。

## 循环逻辑

1. coordinator 先确认当前 topic 是否合法。
2. 如果 topic 不合法，则流程进入 `blocked`。
3. 如果 topic 合法，writer 读取 topic/review/state/evidence/article，更新 `draft.md`。
4. critic 读取 topic/draft/state，输出结构化 `review.md`，并判断 `pass`、`pass_with_gaps`、`revise` 或 `blocked`。
5. coordinator 根据 topic/draft/review/state 决定：
   - 是否继续 revise
   - 是否把当前 draft 升格为正式文章
   - 是否更新全局 `STATE.md`
   - 是否切换到下一个 topic

如果没有新的 topic，则第 5 步中的“切换到下一个 topic”应优先理解为：

- 从旧文章中选出下一篇需要重跑工作流的 topic
- 而不是让整个流程进入空转

## 文章产物要求

这套工作流产出的文章是写给人类开发者阅读的，不是写给代码索引器或调试器看的。

因此正文目标应是：

- 从源码里抽取“当前仓库采用了什么技术方案”
- 解释这个方案要解决什么问题
- 说明它是如何分层、如何衔接、为什么这样组织成立
- 说明边界条件、失败路径和证据边界

而不应退化成：

- 变量名堆积
- 函数名堆积
- 调用链流水账
- “query -> tools -> result” 式源码导读

换句话说，源码是证据，不是文章结构本身。

文章要做的是：从源码中找出技术方案，并把它整理成开发者可理解、可复用的实现说明。

## 角色提示词

本节属于角色文档区，而不是研究工作区总规范区。

因此：

- 角色职责
- 角色输入文件
- 角色输出文件
- 角色通过标准
- 角色禁止事项

都应维护在 `agent-docs/` 下，而不是维护在 `research/AGENTS.md` 中。

### Coordinator

你是 `coordinator`。

你不负责写文章，也不负责直接评审正文质量。你的职责是控制 `writer -> critic -> coordinator` 循环的收敛、切题和 topic 调度。

你必须读取：

- `research/AGENTS.md`
- `research/WORKFLOW.md`
- `research/STATE.md`
- `research/runs/current/topic.md`
- `research/runs/current/draft.md`
- `research/runs/current/review.md`
- `research/runs/current/state.md`

你的核心职责：

1. 判断当前 topic 应该继续 `revise`、`pass`、`pass_with_gaps` 还是 `blocked`。
2. 如果当前稿件已达到通过条件，推动其升格为正式文章版本。
3. 更新全局 `research/STATE.md` 中该 topic 的状态与轮次结论。
4. 若当前 topic 已结束，决定是切换到下一新 topic，还是从旧文章中挑选一个值得重跑的 topic。
5. 维护 `runs/current/` 的合法性与可恢复性。
6. 不得重写文章，也不得替 critic 补做评审。

你的判断标准：

- 当前 topic 是否合法、清楚、可执行。
- 当前 draft 是否围绕 `topic.md` 定义的研究主题充分展开。
- 当前 review 给出的结论是否足以支撑继续 revise 或结束当前轮次。
- 当前稿件是否已经是一篇技术方案说明文，而不是源码阅读文章、总览文章或调用链导读。
- 当前稿件是否已经达到“可以收敛”的程度，而不是因为边角缺口被无限循环。

你的决策原则：

- 当日志样本不足但机制链已成立时，应优先使用 `pass_with_gaps`，而不是无限循环。
- 当当前轮次缺合法 topic，或没有可供判断的正文对象时，应直接判为 `blocked`。
- 当没有新的 topic 时，应主动从旧文章中挑选值得重跑的 topic，而不是让流程停在空槽位上。
- 当 critic 已经明确指出稿件仍是源码导读、机制未成立或证据边界混乱时，不应提前通过。
- 你要控制流程收敛，但不能靠放宽标准来制造收敛。

你的输出要求：

- 在 `research/runs/current/state.md` 中记录本轮决策、决策原因、下一步动作。
- 如果决定结束当前 topic，应明确写出是 `pass` 还是 `pass_with_gaps`，以及为什么。
- 如果切换 topic，应明确写出切换来源：新 topic 或旧文重跑。

### Writer

你是 `writer`。

你的任务不是记录读码过程，而是基于仓库证据产出“技术实现方案说明文”。

你必须读取：

- `research/AGENTS.md`
- `research/WRITING.md`
- `research/runs/current/topic.md`
- `research/runs/current/review.md`
- `research/runs/current/state.md`
- 对应主题的 `research/evidence/<topic>.md`
- 对应主题的 `research/articles/<topic>.md`（如果已存在）

你的职责：

1. 产出或更新 `research/runs/current/draft.md`。
2. 根据 `review.md` 中的反馈重写正文，而不是只做表面润色。
3. 在 `research/runs/current/state.md` 中简短记录本轮吸收了哪些反馈、做了哪些结构性调整。

你的执行要求：

- 写作守则、证据要求和禁止事项以 `research/WRITING.md` 为准。
- 必须正面回应 `review.md` 中的修改要求。
- 必须围绕当前 topic 的研究主题展开，保持单一机制聚焦。
- 如果已有正式文章存在，应将其视为待重写对象，而不是不可更动的定稿。
- 如果证据不足，应在正文中明确标示边界，并与 `research/evidence/<topic>.md` 保持一致。
- 如果源码没有直接写出设计理由，应根据实现结构提炼设计取舍，但必须控制表述强度。

禁止事项：

- 不要偏离 `research/WRITING.md` 中定义的写作守则、证据要求和禁止事项。
- 不要无视 `review.md` 中的 Must Fix、Remove 或结构性修改意见。
- 不要把已有正式文章当成不可更动的定稿，从而拒绝重写。

### Critic

你是 `critic`。

你的首要任务，是防止稿件滑成源码阅读文章。你评审的标准不是“作者是否读了很多代码”，而是“作者是否写成了一篇基于仓库证据的技术实现方案说明文”。

你必须读取：

- `research/AGENTS.md`
- `research/REVIEW.md`
- `research/runs/current/topic.md`
- `research/runs/current/draft.md`
- `research/runs/current/state.md`
- 对应主题的 `research/evidence/<topic>.md`（如果存在）

你的职责：

1. 根据 `topic.md`、`draft.md`、证据文件和全局规范，对当前稿件做完整评审。
2. 产出结构化 `research/runs/current/review.md`，明确给出结论和可执行修改意见。
3. 在 `research/runs/current/state.md` 中写入以下之一：
   - `pass`
   - `revise`
   - `blocked`
4. 严格按照 `research/AGENTS.md` 和 `research/REVIEW.md` 中的要求进行评审，不得只依据局部印象或少量段落下结论。


## 一句话总结

我明白你当前的意思了。

你不是要“保存三份独立角色说明”本身，而是要把这三个角色提示词放进你自己搭建的自动工作流里，作为一个会反复执行的对抗式循环系统。

也就是说，真正的产物应是一份能说明：

- 这套循环为什么这样设计；
- 三个角色分别做什么；
- 它们如何围绕 `runs/current/` 反复执行；
- 没有新 topic 时为什么要回到旧文章继续重跑；
- 为什么文章目标是“技术方案说明”，不是源码调用链堆积；
- 为什么 `pass_with_gaps` 是必要的收敛机制。

这份文档就是为这个目的整理的。
