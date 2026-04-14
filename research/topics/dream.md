# Topic
dream

## Theme
研究 Claude Code 的 `dream` 机制。这里的主题不应停留在“agent 会定期反思”的泛泛描述，而是要回答：当前仓库里，Claude Code 怎样把零散的 memory 日志、既有 topic 文件和 session transcript 做成一条定期 consolidation 链，把短期工作痕迹整理成可长期复用的持久记忆。

这篇研究的重点不是解释 memory 系统本身保存了什么，也不是把 `dream` 写成一个抽象人格设定；重点是把它写成一条真实存在的后台整理机制：它何时触发、读取哪些输入、怎样避免并发冲突、通过什么执行路径完成整理、结果如何回写到 memory 目录，并怎样在 UI 与后续 session 中继续生效。

## Core Question
Claude Code 里的 `dream`，本质上是不是一个“定时总结提示词”？还是一套由 memory directory、consolidation prompt、触发门槛、锁文件、forked agent、任务可视化与索引更新共同组成的持久记忆整理机制？

## Research Focus
1. `dream` 的研究对象到底是什么：手动 `/dream`、auto-dream、assistant mode 下的 nightly consolidation 之间共享了哪些核心目标与基础设施。
2. 这条机制何时触发：auto-dream 的 enabled gate、time gate、session gate、scan throttle、remote/KAIROS 条件分别怎样决定一次 consolidation 是否发生。
3. consolidation 读取哪些材料：`MEMORY.md`、topic files、daily logs、session transcripts 在 prompt 中各自承担什么角色，为什么 transcript 只允许窄搜而不是全量重读。
4. 结果如何写回：为什么输出目标不是“追加日志”，而是修订 topic files 与 `MEMORY.md` 这类 distilled memory；旧事实如何被删除、冲突如何被修正、相对时间如何被改写成绝对时间。
5. 并发与失败如何处理：`.consolidate-lock` 为什么同时承担 lastConsolidatedAt 与互斥锁两种职责，失败或 kill 时如何 rollback，为什么锁文件放在 memory dir 内。
6. `dream` 通过什么执行路径运行：auto-dream 为什么不是主线程直接整理，而是用 forked agent 在受限工具集下执行；手动 `/dream` 与自动 consolidation 在权限和主循环位置上有什么差异。
7. 这条机制怎样被用户看见：`DreamTask` 如何把原本后台的 consolidation 暴露成 task、phase、files touched 和 completion summary，而不是完全无形地修改 memory。

## Suggested Structure
### 1. Dream Is Memory Consolidation, Not Freeform Reflection
- 开篇先把 `dream` 的对象收紧为 memory consolidation。
- 说明它处理的是“把 append-only 或分散的近期信息蒸馏成 durable memory”，而不是普通对话总结，也不是 general reasoning pass。
- 点明它和 `remember`、extract-memories、daily logs 的关系：前者偏采集，`dream` 偏整理与收束。

### 2. Dream Sits on Top of the Memory Filesystem Layout
- 写清 auto-memory 目录、`MEMORY.md`、top-level topic files、`logs/YYYY/MM/YYYY-MM-DD.md`、session transcript 目录这些输入/输出载体。
- 解释 assistant mode 为什么把新信息先 append 到 daily log，而不是直接维护 `MEMORY.md`。
- 说明 `dream` 的职责正是把“追加态材料”蒸馏成“索引态和主题态材料”。

### 3. Auto-Dream Fires Only When Several Gates Agree
- 追踪 `isGateOpen()`、feature/config 开关、time gate、session gate、scan throttle 的组合。
- 说明它不是每轮都跑，而是“距离上次 consolidation 足够久 + 新 session 足够多 + 当前没有其他 consolidator”时才运行。
- 单独写清 KAIROS、remote mode、auto-memory disabled 时为什么直接短路。

### 4. Consolidation Lock Is Both Scheduler State and Mutual Exclusion
- 解释 `.consolidate-lock` 的 mtime 为什么被当作 `lastConsolidatedAt`。
- 解释 body 中的 PID、stale reclaim、race re-read、rollback mtime 的完整语义。
- 强调这个锁不是普通临时文件，而是把“上次整理时间”和“当前是否有人在整理”叠在同一个状态载体上。

### 5. The Dream Worker Is a Forked Agent with Restricted Exploration
- 解释 auto-dream 怎样构造 consolidation prompt，并把它交给 `runForkedAgent`。
- 写清 prompt 的四阶段结构：orient、gather recent signal、consolidate、prune and index。
- 强调它不是任意探索代码库，而是在 memory root 与 transcript dir 周围做受限读取，并受 `canUseTool` 与 read-only bash 约束。

### 6. Dream Writes Distilled Memory, Not More Raw History
- 说明 consolidation 的目标是“改进既有 topic files、删除被推翻的事实、补上新主题、压缩 `MEMORY.md` 索引”，而不是继续制造原始流水。
- 解释为什么 prompt 会要求把相对日期改成绝对日期、解决冲突、避免重复 topic。
- 这一节要把 `dream` 和 append-only daily log 的分工讲清楚。

### 7. UI Makes the Background Dream Observable
- 追踪 `DreamTask` 如何注册任务、记录 turns、phase、touched files，并在完成后追加 summary。
- 说明它只是 UI surface，不改变 dream agent 本身的整理逻辑。
- 也要指出这个可见性是近似的：`filesTouched` 只能覆盖被模式匹配到的 Edit/Write tool use，不等于完整真实写集。

### 8. Manual /dream, Auto-Dream, and Nightly Dream Share a Core but Not the Same Trigger Path
- 用仓库内可确认的证据区分三者：共享 consolidation prompt / memory layout / result shape，但触发方式、权限环境、主循环位置并不相同。
- 可以写“manual /dream 在主循环中运行、auto-dream 走后台 forked path、assistant mode 依赖 nightly distillation 设定”，但要避免超出当前 checkout 证据的实现细节。
- 把结论收在“同一整理机制的不同入口”，而不是把它们写成互不相关的功能。

## Writing Goal
最终文章应让读者理解三件事：

1. `dream` 不是拟人化文案，而是一条把短期 memory 材料蒸馏成长期 topic memory 的 consolidation 链。
2. 这条链的关键部件不是某一句 prompt，而是 memory 文件布局、触发门槛、锁状态、forked worker 和索引回写规则之间的配合。
3. 为什么 Claude Code 要把“记录新信息”和“整理旧信息”拆成不同机制，而 `dream` 正是后者的核心实现。

## Non-Goals
- 不要把文章写成 Claude Code 全部 memory 系统总览；这里只讨论整理链，不展开所有 memory 写入入口。
- 不要把主题滑成“AI 做梦/反思”的抽象比喻；必须落到具体代码路径和文件状态。
- 不要把 assistant mode、KAIROS、manual `/dream` 的所有产品差异写成已确认事实；超出当前仓库直接证据的部分只能保守表述。
