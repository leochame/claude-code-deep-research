# Claude Code 的 `dream`，本质上是一条把追加态 memory 蒸馏成持久 topic memory 的 consolidation 链

当前仓库里，`dream` 解决的不是“让 agent 定期反思”这种抽象问题，而是更具体的 memory 整理问题：Claude Code 会持续产生 daily log、topic files、`MEMORY.md` 和 session transcript 这几类信息载体，但真正会在后续 session 里反复生效的，只能是被蒸馏过的长期 memory。于是系统把“记录新信息”和“维护长期记忆”拆成两步。第一步允许新信息以追加态材料先落盘；第二步再由 `dream` 把这些零散材料合并、去重、纠错，并回写成后续还会继续被加载的 topic files 与 `MEMORY.md`。按当前 checkout 可以完整追踪的证据，这条链最清楚的实现是 auto-dream：它先判定现在是否值得整理，再用锁文件抢占唯一执行权，把整理工作交给一个受限的 forked worker，最后把修改结果通过 task 层暴露给 UI（[memdir.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/memdir/memdir.ts#L321), [paths.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/memdir/paths.ts#L237), [autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L122), [DreamTask.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/tasks/DreamTask/DreamTask.ts#L1)）。

这也是本文的证据边界。当前仓库能看到手动 `/dream` 的 skill 注册，也能看到 `recordConsolidation()` 被标注为 manual `/dream` 的时间戳写入入口；assistant mode 的 memory prompt 也明确提到 nightly `/dream` skill 或 nightly process 会做蒸馏。但 checkout 里还没有足够证据把手动 `/dream` 或 nightly dream 展开成与 auto-dream 同等细度的执行图。因此本文只把它们当作同类整理机制的旁证与边界说明；正文真正展开的，是 auto-dream 这条可闭合的 consolidation 主链（[index.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/skills/bundled/index.ts#L24), [consolidationLock.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationLock.ts#L126), [memdir.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/memdir/memdir.ts#L323)）。

## 1. `dream` 先依赖一套刻意分层的 memory 文件布局

这条 consolidation 链成立的前提不是 prompt，而是 memory 文件各自承担的角色已经被提前分开。assistant mode 的 memory prompt 明确要求 agent 把值得记住的新信息追加到按日期切分的 daily log，而不是直接把 `MEMORY.md` 当成实时可改的主索引；同一段 prompt 又说明这些日志后续会由独立的 nightly `/dream` skill 或 nightly process 蒸馏进 topic files 和 `MEMORY.md`（[memdir.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/memdir/memdir.ts#L321), [memdir.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/memdir/memdir.ts#L342), [memdir.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/memdir/memdir.ts#L348)）。

`getAutoMemDailyLogPath()` 把这套分工落实成具体目录形状：assistant mode 产生的是 `logs/YYYY/MM/YYYY-MM-DD.md` 这种按天切分、允许持续追加的日志文件；而 topic files 与 `MEMORY.md` 被描述成 dream 过程蒸馏后的输出（[paths.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/memdir/paths.ts#L237)）。`MEMORY.md` 在 prompt 里又被进一步定义成自动载入上下文的 distilled index，作用是给未来 session 提供快速定向，而不是承接当天新增事实的实时写入（[memdir.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/memdir/memdir.ts#L359)）。

所以 `dream` 的对象不是“再总结一次对话”，而是把 append-only 的近期痕迹改造成可长期复用的 memory 结构。源码没有直接写出“采集层 / 整理层”这样的设计名词，但从 daily log 的 append-only 约束和 `MEMORY.md` 的 distilled index 定位可以较稳妥地提炼出：Claude Code 故意把廉价记录与昂贵整理拆开，让主交互路径只负责采集 signal，把去重、纠错、压缩索引和删除旧事实这些高成本动作推迟到低频 consolidation。

## 2. auto-dream 不是“到点就跑”，而是多个 gate 共同决定一次 consolidation 是否值得发生

当前 checkout 中，真正可完整追踪的调度入口是 `initAutoDream()`。文件头注释先把 gate 顺序写得很清楚：先看距离上次 consolidation 过去了多久，再看 session 积累是否足够，最后才尝试拿锁，因为前两步更便宜（[autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L2)）。这说明 auto-dream 的目标不是做“固定频率总结器”，而是在成本足够低、信号足够多时才启动一次真正的整理。

第一道是 enabled gate。`isGateOpen()` 会在 `KAIROS`、remote mode、auto-memory disabled、auto-dream disabled 等场景直接短路（[autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L95)）。这意味着 auto-dream 不是一条脱离运行环境的通用后台线程，而是依赖当前产品模式和 memory 能力都开启后才成立。

第二道是 time gate。runner 会先读取 `.consolidate-lock` 的 `mtime` 作为 `lastConsolidatedAt`，再把当前时间与配置中的 `minHours` 做比较；默认门槛是 24 小时，窗口未到就直接返回（[autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L130), [autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L140), [consolidationLock.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationLock.ts#L25)）。

第三道是 scan throttle 和 session gate。源码专门解释了为什么需要 `SESSION_SCAN_INTERVAL_MS`：只要 time gate 一旦通过，在锁时间戳没有推进的情况下，后续每轮都会继续满足时间条件；如果 session 数仍然不足，而系统又每轮都去扫描 transcript 目录，就会把“等待信号积累”变成持续的无效 IO（[autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L54), [autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L143)）。真正决定是否值得整理的是 `listSessionsTouchedSince(lastAt)`：它列出自上次 consolidation 之后还被更新过的 session，调用方再排除当前 session，并要求数量至少达到 `minSessions`，默认是 5（[autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L153), [autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L163), [autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L166)）。

这里的语义也比“最近开过多少新 session”更精确。`listSessionsTouchedSince()` 依赖 transcript 文件的 `mtime`，注释明确说它关心的是“上次整理后哪些 session 又被触碰过”，而不是 `birthtime` 意义上的新建时间；同时它只扫描当前 cwd 对应的 transcript 目录，因此它被定位成 skip gate，而不是绝对精确的全局统计（[consolidationLock.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationLock.ts#L110)）。因此 auto-dream 真正在回答的问题是：距离上次整理已经够久，而且近期确实又积累了足够多需要回看的工作痕迹没有。

## 3. `.consolidate-lock` 同时承担调度时间戳和并发互斥两种职责

`dream` 的关键实现组织，不是单独放一个 scheduler 状态，再单独放一个互斥锁，而是把这两类信息叠进同一个 `.consolidate-lock` 文件。`consolidationLock.ts` 开头直接写明：锁文件的 `mtime` 就是 `lastConsolidatedAt`，正文存的是当前持有者 PID（[consolidationLock.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationLock.ts#L1)）。这使同一个文件既能回答“上次什么时候整理成功”，又能回答“现在是不是已经有人在整理”。

锁文件放在 memory dir 内也有明确原因。源码注释说明，它必须像 memory 一样按 git root 定位，并且即使 memory 路径来自 env 或 settings override，锁也仍然要落在这份 memory 空间本身可写的位置（[consolidationLock.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationLock.ts#L1)）。因此被保护的不是“整个应用里同一时刻只能有一个 dream”，而是“同一份 project-scoped memory 同一时刻只能有一个 consolidator”。

`tryAcquireConsolidationLock()` 的流程也完全围绕这两种职责展开。它会先读取旧 `mtime` 和 PID；如果锁还没过 stale 窗口，而且 PID 对应进程还活着，就直接把这次 consolidation 拒掉；如果 PID 已死，或者正文无法解析，就允许 reclaim，然后写入自己的 PID，再次读回文件确认自己没有在并发竞争中输掉（[consolidationLock.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationLock.ts#L38), [consolidationLock.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationLock.ts#L60), [consolidationLock.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationLock.ts#L74)）。这一步保证了两个性质同时成立：不会并发改写同一份 memory，也不会因为死掉的旧进程把后续 consolidation 永久堵死。

失败和 kill 路径则说明这个锁不仅是互斥器，还是时间语义的一部分。`rollbackConsolidationLock(priorMtime)` 在 fork 失败时会把 `mtime` 回退到抢锁前；若之前根本没有锁文件，则恢复成无文件状态（[consolidationLock.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationLock.ts#L86)）。`autoDream.ts` 在 fork 失败时调用它，`DreamTask.kill()` 也走同一路径（[autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L258), [DreamTask.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/tasks/DreamTask/DreamTask.ts#L136)）。如果没有这一步，一次失败尝试就会错误推进“上次成功 consolidation 的时间”，让后续本来应该立即重试的整理反而被 time gate 卡住。

## 4. 真正执行整理的不是主线程，而是一个读广写窄的 forked worker

当 gate 通过并成功拿锁后，主线程并不自己遍历 transcript 或直接改写 memory。`initAutoDream()` 的职责只是注册 `DreamTask`、准备附加上下文、构造 consolidation prompt，然后把真正的整理工作交给 `runForkedAgent()`（[autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L200), [autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L224)）。topic.md 把这一点要求写得很明确，而源码也支持这种结论：auto-dream 的 stop hook 更像调度器，真正负责 consolidation 的是一个隔离出来的 worker。

`buildConsolidationPrompt()` 把这个 worker 的职责拆成四段。第一阶段先 `ls` memory 目录、读 `MEMORY.md`、看已有 topic files，先理解当前长期 memory 已经长什么样；第二阶段把 daily logs 放在最高优先级，只在确实需要具体细节时才允许对 transcript 做窄搜，而且明确禁止整文件阅读大型 JSONL transcript；第三阶段要求把新 signal 合并进 topic files，修正相对时间，删除已被推翻的旧事实；第四阶段再把 `MEMORY.md` 收紧成受行数和体积限制的索引，而不是正文转储（[consolidationPrompt.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationPrompt.ts#L26), [consolidationPrompt.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationPrompt.ts#L33), [consolidationPrompt.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationPrompt.ts#L44), [consolidationPrompt.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationPrompt.ts#L53)）。

这意味着 `dream` 的核心不是“一句定时总结提示词”，而是一份已经把输入优先级、探索边界、修订原则和输出目标编码进去的 consolidation 任务定义。daily log 是优先读取的 append-only signal；transcript 只是用于补证据的窄搜来源；topic files 是优先修订的长期主题载体；`MEMORY.md` 则被限制为索引入口，而不是再容纳一层原始内容转储。

这种“读广写窄”的角色还被权限约束进一步固定。auto-dream 会把只读 Bash 约束放进 `extra`，同时用 `createAutoMemCanUseTool(memoryRoot)` 收敛写权限，只允许在 auto-memory 目录内编辑；再通过 `skipTranscript: true` 避免后台整理把自己的执行过程写回主 transcript（[autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L213), [autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L227), [autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L230)）。源码没有直接写出“这样做是为了把主线程和整理线程解耦”，但从隔离执行、受限写入和不污染主 transcript 这组结构可以较稳妥地提炼出：Claude Code 把 auto-dream 设计成一个受控的后台 consolidator，而不是主对话循环里的任意副作用。

## 5. consolidation 的完成标志，是长期 memory 被原位修订，而不是再多一份历史记录

`dream` 与普通总结任务最不同的地方，在于它不是追加一份回顾文本，而是直接修长期 memory。consolidation prompt 要求 worker 优先更新现有 topic files、避免 near-duplicate、把相对时间改成绝对日期、删除被新证据推翻的旧事实；随后再把 `MEMORY.md` 保持在最大行数和体积限制内，只留下指向 topic file 的一行式索引，而不是把主题正文重新搬回索引（[consolidationPrompt.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationPrompt.ts#L46), [consolidationPrompt.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationPrompt.ts#L55)）。

这和 assistant mode 的 memory prompt 是同一套分工：新增事实先进入 daily log，`MEMORY.md` 是 nightly 维护的 distilled index，不应该在主交互路径里被直接当作日志文件编辑（[memdir.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/memdir/memdir.ts#L348), [memdir.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/memdir/memdir.ts#L362)）。因此，dream 成功的真正含义不是“系统又写出了一篇总结”，而是未来还会被继续加载的 memory 结构已经被修正到更紧凑、更少冲突、更适合复用的状态。

完成路径里还有一个很能说明产品语义的细节。forked worker 结束后，系统会读取 `DreamTask` 中记录到的 `filesTouched`；只有当确实观察到 memory 文件被触碰时，才往主对话追加一条 memory saved message，而且动词被显式设置为 `Improved`（[autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L235)）。这不是机制本体，但它和 prompt 的修订要求互相印证：系统把 dream 理解成对长期 memory 的改良，而不是对原始历史的继续追加。

## 6. `DreamTask` 让后台 consolidation 可见，但它提供的是近似观察面，不是整理逻辑本身

如果没有任务层，auto-dream 在用户侧几乎是隐形的。`DreamTask.ts` 文件开头直接说明它的作用：让本来不可见的 forked agent 出现在 footer pill 和后台任务面板里，但 dream agent 本身并没有被改写，这只是复用现有 task registry 做 UI surfacing（[DreamTask.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/tasks/DreamTask/DreamTask.ts#L1)）。因此它承担的是“把后台整理暴露出来”的职责，而不是决定整理应该怎么做。

具体来说，`registerDreamTask()` 会把 `sessionsReviewing`、`priorMtime` 和 `abortController` 这些运行时信息挂到 task state 上；`makeDreamProgressWatcher()` 则监听 forked worker 的 assistant 消息，收集摘要文本、工具调用数和被 `Edit` / `Write` 工具显式点到的路径，再交给 `addDreamTurn()` 累积到 `turns` 与 `filesTouched` 中（[DreamTask.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/tasks/DreamTask/DreamTask.ts#L25), [autoDream.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/autoDream.ts#L275)）。当用户从后台任务面板 kill 这次 dream 时，`DreamTask.kill()` 还会复用 rollback 路径，把锁时间戳恢复到抢锁前（[DreamTask.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/tasks/DreamTask/DreamTask.ts#L136)）。

但这层可见性是近似的，源码甚至主动提醒不要把它当完整写集。`DreamTaskState` 注释明确写出：`filesTouched` 只覆盖在 `onMessage` 中模式匹配到的 `Edit` / `Write` tool_use，不能代表 dream agent 的全部真实写入；phase 也没有去解析 prompt 的四阶段，只是在第一次看到新写路径时从 `starting` 翻到 `updating`（[DreamTask.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/tasks/DreamTask/DreamTask.ts#L29), [DreamTask.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/tasks/DreamTask/DreamTask.ts#L20)）。所以 UI 呈现的是“这次后台整理大致在做什么”，而不是精确的执行审计。

## 7. manual `/dream`、auto-dream 与 nightly dream 看起来共享整理目标，但当前只能把 auto-dream 写成完整主链

当前仓库并不是只有 auto-dream 一处提到 `dream`。`initBundledSkills()` 会在 `KAIROS` 或 `KAIROS_DREAM` 条件下注册 `dream` skill，说明手动 `/dream` 至少不是文案幻影；`recordConsolidation()` 又被注释为 manual `/dream` 的时间戳写入口；assistant mode 的 memory prompt 也持续把 nightly `/dream` skill 或 nightly process 描述成 daily logs 的蒸馏者（[index.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/skills/bundled/index.ts#L24), [consolidationLock.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/services/autoDream/consolidationLock.ts#L126), [memdir.ts](/Users/leocham/Documents/code/research-open-source/claude-code/src/memdir/memdir.ts#L321)）。

这些证据足以支持一个受控结论：manual `/dream`、auto-dream 和 nightly dream 至少共享同类整理目标，也共享 memory 文件布局与部分基础设施。但当前 checkout 还不足以证明它们完全复用同一条执行链，更不足以展开手动 `/dream` 或 nightly process 的完整权限环境、调度位置和 UI 行为。因此更稳妥的写法不是把三者画成一张已确认的统一流程图，而是承认 auto-dream 是当前唯一能被完整追到 gate、锁、forked worker、回写和 UI surface 的实现主链，其他入口只保留为边界说明。

## 结论

在当前仓库里，`dream` 的核心不是“周期性反思”，而是一条把短期 memory 痕迹蒸馏成长期 topic memory 的 consolidation 机制。Claude Code 先通过 daily logs、topic files 与 `MEMORY.md` 的分层，把“不断记录近期 signal”和“维护可长期加载的记忆索引”拆开；再用 enabled gate、time gate、scan throttle、session gate 与 lock gate 决定这次整理是否值得发生；随后把真正的整理工作交给一个读广写窄、且不会污染主 transcript 的 forked worker；最后把结果落回 topic files 与 `MEMORY.md`，并通过 `DreamTask` 把原本后台的动作做成可观察、可中止的 UI 表面。

因此，理解 Claude Code 的 `dream`，关键不在于把它记成一句 prompt，而在于看清这条机制怎样把 memory 文件布局、触发门槛、`.consolidate-lock`、受限 worker 和索引回写规则拼成一个闭环。基于当前证据，这个闭环可以稳定地写成 auto-dream 的实现方案；manual `/dream` 与 nightly dream 则只能保守地写成共享整理目标与部分基础设施的同类入口，而不能冒写成已经完全展开的同一条实现。
