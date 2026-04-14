# Dream 的实现不是“定时总结”，而是一条受门槛、锁和写回规则约束的 memory consolidation 链

当前仓库里的 `dream`，实现重点不是“模型定期反思一下”，而是把一批短期、追加态、容易过时的记忆材料，整理成可以跨 session 复用的持久 memory。它解决的问题也不是再多产出一份摘要，而是让 Claude Code 把 assistant mode 里不断累积的 daily logs、既有 topic memory 文件和必要时的 session transcript，收束成一套更稳定的 `MEMORY.md` 索引加 topic files 结构。

从当前 checkout 能直接完整追踪的主实现，是 `src/services/autoDream/autoDream.ts` 驱动的 auto-dream 链路，配套包括 memory 目录布局、`.consolidate-lock`、consolidation prompt、forked agent 执行和 `DreamTask` 可视化。仓库里确实还能看到 manual `/dream` 和 nightly dream 的接口痕迹，但没有足够代码把它们展开成同等细度的流程，因此这篇文章会把正文主体收紧到 auto-dream 这条已可证实的 consolidation 机制；对其他入口，只在最后说明它们与这套基础设施的关系边界。

## 1. `dream` 先依赖一套“原始材料”和“蒸馏结果”分离的 memory 布局

这条机制成立的前提，不是某个 prompt，而是 memory 自身先被拆成不同层次的文件角色。`src/memdir/paths.ts` 和 `src/memdir/memdir.ts` 显示，Claude Code 的 auto-memory 目录至少包含三类关键载体：

- 顶层的 `MEMORY.md`，它是入口索引，会被自动加载进上下文；
- 顶层的 topic files，它们才承载按主题沉淀的长期记忆正文；
- assistant mode 下的 `logs/YYYY/MM/YYYY-MM-DD.md`，它们是按日期滚动的 daily logs。

这里最关键的实现取舍，是把“采集新信息”和“维护长期索引”拆开。`buildAssistantDailyLogPrompt()` 明确要求模型把新信息按时间戳追加到当天日志，不要重写、重组日志；同一个提示里还明确说，daily log 是 append-only，后续会由单独的 nightly process 蒸馏进 `MEMORY.md` 和 topic files。`getAutoMemDailyLogPath()` 的注释也写得很直接：assistant mode 并不把 `MEMORY.md` 当作实时维护的 live index，而是先把新增信息落到日志，再交给 nightly `/dream` skill 做 distill。

这决定了 `dream` 的职责边界。它不是新的采集入口，也不是“顺手写点总结”；它站在追加态材料之后，专门负责把 daily log 里的近期信号、已有 topic file 中已经漂移或被推翻的内容，以及必要时从 transcript 窄搜出的上下文，整理回一套更短、更稳、更可检索的长期记忆结构。也正因为如此，正文里谈 `dream` 时，重点不该放在“记了什么”，而应放在“系统怎样把 append-only 材料整理成 distilled memory”。

## 2. auto-dream 的触发不是定时器，而是多重 gate 串起来的低频调度

`initAutoDream()` 把真正的 dream 调度器封装在闭包里。源码开头的注释已经把 gate 顺序写明：先过 time，再看 sessions，最后才碰 lock。这个顺序本身就是实现方案的一部分，因为它说明 dream 被设计成低频后台整理，而不是每轮 stop hook 都跑一次。

第一层是 enabled gate。`isGateOpen()` 会先短路掉几个根本不该触发 consolidation 的环境：`KAIROS` 模式直接返回 false，因为注释说这时改走 disk-skill dream；remote mode 也不允许；如果 auto-memory 没开，或者 auto-dream feature 开关没开，同样直接退出。也就是说，dream 不是一个独立于 memory 系统存在的普适后台线程，它必须先建立在 auto-memory 这套持久目录已经启用的前提上。

第二层是 time gate。`readLastConsolidatedAt()` 并不读取一份单独的调度元数据，而是直接看 `.consolidate-lock` 的 `mtime`。默认配置要求距离上次 consolidation 至少过去 24 小时，GrowthBook 只负责覆盖 `minHours` 和 `minSessions` 这些调度旋钮。这样做把 dream 明确限定为“隔一段时间才值得跑一次”的整理动作，而不是按 turn 粒度维护 memory。

第三层是 scan throttle。源码里有一个固定的 `SESSION_SCAN_INTERVAL_MS = 10 * 60 * 1000`。它解决的问题很具体：如果时间门槛已经满足，但 session 数量仍然不够，那么每次 stop hook 都去重扫 transcript 目录会很浪费，所以系统先在本地闭包里记住上次扫描时间，十分钟内不重复扫。这个节流并不改变 dream 何时“有资格”触发，而是在 session gate 前面再加一层便宜的反抖。

第四层是 session gate。`listSessionsTouchedSince(lastAt)` 会列出当前项目 transcript 目录里 `mtime` 晚于 `lastAt` 的 session，再由调用方显式排除当前 session，因为当前会话的 transcript 总会是新的。这里用的是 touched since，而不是 created since，注释还专门解释了原因：某些文件系统上 `birthtime` 不可靠。这说明 dream 关心的不是“新建了多少 session”，而是“上次整理之后，有多少历史会话出现了值得重新纳入 consolidation 的活动痕迹”。

只有这些 gate 都通过，系统才会进入真正的执行阶段。换句话说，auto-dream 的触发条件不是一个简单 cron，而是“环境允许 + 离上次整理够久 + 最近累计了足够多的 session 信号 + 当前没有被节流掉”的组合判断。这样组织的结果，是 `dream` 更像一条按价值触发的后台 consolidation 链，而不是一个每轮自动总结器。

## 3. `.consolidate-lock` 被故意做成“调度时间戳”和“互斥锁”共用一个状态载体

`src/services/autoDream/consolidationLock.ts` 暴露了这套机制里最关键的编码方式：同一个 `.consolidate-lock` 文件同时承载两层状态。

- 它的 `mtime` 代表 `lastConsolidatedAt`；
- 它的文件内容记录当前持有者 PID。

这不是普通临时锁文件的用法。系统这样设计，意味着调度器只需一次 `stat` 就能拿到“距离上次成功整理过了多久”；而当真正准备执行时，再读取 body 就能判断是否已有活跃 consolidator 在跑。相比把“调度元数据”和“并发锁”拆成两个文件，这种做法减少了状态面，也把“何时该跑”和“现在能不能跑”压在同一个 memory-local 载体上。

获取锁的过程也明显不是“写进去就算赢”。实现会先尝试读取旧 `mtime` 和旧 PID。如果锁最近刚更新过，且 PID 对应的进程还活着，就直接认为当前已有 dream worker 在跑，返回 `null`。如果 PID 已死、body 无法解析，或者锁已经超过 `HOLDER_STALE_MS`，系统才允许回收。写入自己的 PID 后，还会立刻读回文件再次确认：如果读回来的 PID 不是当前进程，说明发生了并发竞争，自己是输家，必须退出。

这个二次读确认非常关键，因为它说明 dream 的并发控制并不是依赖原子 rename 或专门锁 API，而是在普通文件系统语义上通过“最后写入者获胜，再读确认自己是否获胜”实现互斥。对于一个只需要低频单 worker 的后台整理任务，这种实现很轻，但足够表达竞争结果。

失败路径同样围绕这个文件展开。`rollbackConsolidationLock(priorMtime)` 会在 forked agent 失败或用户 kill 任务时，把锁文件的 `mtime` 回退到抢锁前的时间；如果之前根本没有锁文件，就直接删除它。这个回滚语义很重要，因为它防止一次失败的 consolidation 被误记成“刚刚成功整理过”，否则 time gate 会被假性关闭 24 小时。`DreamTask.kill()` 也显式复用了同一回滚逻辑，这说明“用户取消”和“执行失败”在调度语义上被视作同类未完成整理。

锁文件为什么要放在 memory dir 内，源码注释也给了直接理由：memory 路径可能来自用户设置或环境变量 override，它的父目录不一定天然可写；而锁如果放在 memory dir 内，就天然和 memory 数据共享同一项目粒度、同一 git-root 键空间和同一可写性前提。这也进一步说明，`.consolidate-lock` 不是一个全局后台守护进程的锁，而是某个项目 memory 空间里的局部整理状态。

## 4. dream 真正的执行体是受限 forked agent，而不是主线程里的硬编码整理器

当 gate 和 lock 都通过后，`autoDream.ts` 并没有直接在 TypeScript 里遍历文件、合并内容、回写索引，而是构造 consolidation prompt，再调用 `runForkedAgent()`。这说明 Claude Code 没有把 dream 实现成固定规则驱动的文档合并器，而是把它建模成一个受限的子代理任务。

`buildConsolidationPrompt()` 把这项任务压成四个阶段，而且每个阶段都对应明确的输入范围和写回目标。

第一阶段是 orient。子代理先 `ls` memory 目录、读取 `MEMORY.md`、略读现有 topic files，并在 assistant-mode 布局下查看 `logs/` 或 `sessions/` 子目录。这个阶段的重点不是发现“所有新内容”，而是先理解当前 memory 已经长成什么样，避免后面写出重复主题或破坏现有索引结构。

第二阶段是 gather recent signal。prompt 明确给出优先级：先看 daily logs，再看“已有 memory 是否已经漂移”，最后才允许做 transcript search，而且还给了非常具体的 grep 模式，要求只围绕窄关键词搜 JSONL，不要整份重读 transcript。这里的实现取舍很清楚：transcript 是辅助证据源，不是 dream 的主输入面。它只用来补足某个已经怀疑重要、但在日志或 memory 里不够完整的上下文。

第三阶段是 consolidate。真正的目标不是新建一堆临时总结，而是更新 memory root 顶层的 topic files，把新信号并入已有主题、把相对日期改成绝对日期，并在发现旧事实被推翻时直接修正文档源头。也就是说，dream 不满足于“记下现在的说法”，它被要求主动消解时间漂移和事实冲突。

第四阶段是 prune and index。prompt 再次强调 `MEMORY.md` 是 index，不是内容 dump，并要求它同时保持在行数和体积上限内。系统甚至给出了一行索引的推荐长度和超长时的处理方式：细节下沉回 topic file，索引只保留 hook。于是 `dream` 的输出不是“多一层汇总材料”，而是把已有长期记忆进一步压缩、除重、纠错。

从这四阶段可以看出，dream 的核心不是“模型自己想想最近发生了什么”，而是“系统给出一套明确的 consolidation 作业顺序，让子代理围绕 memory 目录做一次受约束的蒸馏和收口”。

## 5. 这个子代理被限制成“读广、写窄”，避免后台整理越界

既然 dream 是交给 forked agent 执行，真正关键的就不是“它能不能自由行动”，而是“它被允许在哪些边界内行动”。`autoDream.ts` 里这部分约束做得很明确。

一层约束来自 prompt 里的额外说明：这次运行的 bash 只能做只读命令，比如 `ls`、`find`、`grep`、`cat`、`stat`、`wc`、`head`、`tail`；任何写文件、重定向或修改状态的 shell 行为都会被拒绝。也就是说，即便子代理会用 bash，它也被引导成一个只读取证工具，而不是自由脚本执行器。

另一层更硬的约束来自 `createAutoMemCanUseTool(memoryRoot)`。根据证据文档和调用方式，可以确认 auto-dream 允许的工具边界大致是：

- `Read`、`Grep`、`Glob` 这类只读工具可以广泛使用；
- `Bash` 只允许只读行为；
- `Edit` 和 `Write` 只允许落在 auto-memory 目录内部。

这形成了一个很有意图的权限模型：dream 可以为整理 memory 去广泛读取外围上下文，但真正的写入面必须收缩到 memory root。也就是说，后台 consolidation 可以“读广”，却只能“写窄”。它被允许跨 daily logs、memory files、代码库和 transcript 建立判断，但不被允许顺手修改项目源码或别的工作目录内容。

`skipTranscript: true` 也体现了同样的边界意识。dream 会读取过去的 transcript 来帮助 consolidation，但不会把自己这次后台整理过程再写回主 transcript。`autoDream.ts` 对这点的注释写得很清楚：manual `/dream` 在主循环里运行，权限语义与 auto-dream 不同；而 auto-dream 这条后台 fork 不应该污染主时间线。于是 dream 成了一条“消费 transcript，但不反向制造新的主线噪声”的后台链路。

## 6. `DreamTask` 只把后台整理变成可观察任务面，不负责实现整理本身

如果没有 `DreamTask`，这条 consolidation 链对于用户几乎是不可见的。`autoDream.ts` 会在真正起跑时调用 `registerDreamTask()`，并把 forked agent 的消息交给 `makeDreamProgressWatcher()`。这套逻辑没有改变 dream 的整理规则，它做的事只是把后台 worker 投射到统一任务 UI 上。

`DreamTask` 里暴露的状态非常有限：`sessionsReviewing` 告诉用户这次准备回看多少个 session；`phase` 只有 `starting` 和 `updating` 两档，而且切换条件也很克制，不是解析 prompt 的四阶段，而是第一次观察到 `Edit` 或 `Write` 时才从 `starting` 翻到 `updating`；`turns` 只保留最近若干个 assistant 文本回合，并把 tool uses 折叠成计数。

`filesTouched` 的做法尤其能说明这一层的定位。`makeDreamProgressWatcher()` 只在 assistant 消息中模式匹配 `FileEdit` 和 `FileWrite` 的 `file_path`，把这些路径收集出来，再由 `addDreamTurn()` 去重后挂到任务状态里。`DreamTask.ts` 自己也在注释里承认这是不完整反映：它抓不到 bash 间接写入，也不等于完整真实写集。所以这里的设计目标不是审计，而是给用户一个“至少这些 memory 文件被动过”的近似可视面。

完成路径和失败路径也都围绕这个“观察层”展开。成功时，如果 `filesTouched` 非空，主会话只会收到一条 memory saved message，`verb` 还被改成了 `Improved`，表示这是对既有记忆的整理而不是新增保存。失败时走 `failDreamTask()`，用户 kill 时则由 `DreamTask.kill()` 触发 `abortController` 和锁回滚。也就是说，UI 这一层负责的是让后台 consolidation 可见、可停、可给出简短结果，而不是参与 memory 的具体合并策略。

## 7. 当前最稳的结论：`dream` 是一套共享 consolidation 基础设施，auto-dream 是其中唯一可完整追踪的入口

如果只依据当前 checkout，可以比较稳地说，`dream` 已经不是一个抽象产品名词，而是一套真实存在的 consolidation 基础设施。这个结论的核心证据不是单个 prompt，而是下面这些组件已经在仓库里接上了闭环：

- memory 目录先被拆成 `MEMORY.md`、topic files 和 assistant-mode daily logs；
- auto-dream 通过 enabled gate、time gate、scan throttle、session gate 与 lock gate 决定何时值得跑；
- `.consolidate-lock` 同时承担上次整理时间戳和互斥锁；
- consolidation 由 forked agent 在受限工具集下执行；
- 结果只允许写回 memory root，并通过 `DreamTask` 提供近似可观察性。

这套闭环足以支持一个明确结论：Claude Code 把“记录新信息”和“整理旧信息”拆成了两个不同机制，而 `dream` 就是后者的核心实现。前者以 append-only 的 daily log 采集近期信号，后者再低频地把这些信号蒸馏回长期 memory。

至于 manual `/dream` 和 nightly dream，当前仓库只能给出保守结论。可以直接确认的证据包括：`src/skills/bundled/index.ts` 会在 `KAIROS` 或 `KAIROS_DREAM` 条件下注册 `dream` skill；`buildAssistantDailyLogPrompt()` 与 `getAutoMemDailyLogPath()` 都把 nightly `/dream` 或 nightly process 写进了日常 memory 流程描述；`recordConsolidation()` 的注释明确说自己用于 manual `/dream` 的时间戳记录。但当前 checkout 没有把 manual `/dream` 的完整执行文件展示出来，因此更稳妥的说法是：这些入口至少共享同类整理目标和部分基础设施，而不能在没有更多代码证据时，把它们写成完全同构的流程。

## 结论

所以，Claude Code 的 `dream` 不应被理解成“定时总结提示词”，而应被理解成一条 memory consolidation 链。它先依赖 append-only daily log 与 distilled memory 分层，再通过低频 gate 决定何时值得整理，用 `.consolidate-lock` 把调度时间和互斥控制压在同一个状态面上，最后把整理动作交给受限 forked agent，在只允许写回 memory root 的前提下修订 topic files 和 `MEMORY.md`。

当前仓库里最完整、最可验证的实现主体是 auto-dream，因此这篇文章把结论强度控制在这里：`dream` 已经被实现成一套真实的持久记忆整理机制，而不是人格化的“做梦”比喻；但 manual `/dream` 和 nightly 入口的完整细节，在本 checkout 下仍应保持保守表述，不应超出证据把它们写得过满。
