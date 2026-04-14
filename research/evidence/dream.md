# dream 证据说明

## 研究范围

本 topic 只研究 Claude Code 当前仓库里 `dream` 的记忆整理实现：它怎样把 memory 目录、daily logs 和 session transcript 组织成一条 consolidation 链，何时触发，如何避免并发冲突，怎样通过 forked agent 执行，以及结果如何回写成持久 memory。

不讨论：

- Claude Code 全部 memory 系统的完整产品语义
- 手动 `/dream` 与 nightly dream 在当前 checkout 里未展开的全部实现细节
- 仓库外产品文档对 “dream” 的完整定义

## 直接证据

- `src/services/autoDream/autoDream.ts`
  - `initAutoDream()` 是当前 checkout 中可完整追踪的 auto-dream 调度入口。
  - `isGateOpen()` 会先短路 `KAIROS`、remote mode、auto-memory disabled、auto-dream disabled 等场景。
  - 调度过程读取 `readLastConsolidatedAt()`，按时间阈值和 session 数量门槛决定是否进入真正执行阶段。
  - 真正执行时会注册 `DreamTask`，构造 consolidation prompt，调用 `runForkedAgent()`，并使用 `createAutoMemCanUseTool(memoryRoot)` 与 `skipTranscript: true` 约束后台 worker。
  - 失败路径会调用 `rollbackConsolidationLock(priorMtime)`；完成路径会根据 `filesTouched` 追加 memory saved message。

- `src/services/autoDream/consolidationLock.ts`
  - `.consolidate-lock` 的 `mtime` 被用作 `lastConsolidatedAt`。
  - 锁文件内容记录当前持有者 PID；锁获取逻辑包含 stale reclaim、PID 存活检查和写回后二次读确认。
  - `rollbackConsolidationLock(...)` 会把 `mtime` 回滚到抢锁前；`recordConsolidation()` 明确标注为 manual `/dream` 的时间戳更新入口。

- `src/services/autoDream/consolidationPrompt.ts`
  - consolidation prompt 被组织成 orient、gather recent signal、consolidate、prune and index 这类分阶段整理指令。
  - prompt 要求优先读取 memory 与 daily logs，只允许对 transcript 做窄搜，并要求把相对时间改写成绝对日期、修正冲突、压缩索引。

- `src/memdir/memdir.ts`
  - `buildAssistantDailyLogPrompt()` 明确把 daily log 定义为 append-only 载体，并说明后续会由独立 nightly `/dream` skill 或 nightly process 蒸馏进 `MEMORY.md` 与 topic files。

- `src/memdir/paths.ts` 与 `src/memdir/memdir.ts`
  - 当前仓库把 auto-memory 组织为 memory root、`MEMORY.md`、topic files 和 assistant-mode daily logs 这套文件布局。

- `src/tasks/DreamTask/DreamTask.ts` 与相关 task UI 组件
  - `DreamTask` 维护 `sessionsReviewing`、`phase`、`turns`、`filesTouched` 等状态，并提供 kill 路径。
  - UI 展示的是后台整理的近似可观察面，而不是完整写集审计。

- `src/skills/bundled/index.ts`
  - 在 `KAIROS` 或 `KAIROS_DREAM` 条件下会注册 `dream` skill，证明手动 `/dream` 入口在当前仓库中并非纯概念描述。

## 高可信推断

- `dream` 的核心不是“一次总结提示词”，而是一条围绕 memory 文件布局、触发门槛、锁状态、forked worker 和回写规则展开的 consolidation 链。
  - 依据：触发、执行、写回、回滚和 UI 可观察性分别分布在 `autoDream.ts`、`consolidationLock.ts`、`consolidationPrompt.ts` 与 `DreamTask.ts` 中，彼此配合形成完整闭环。

- Claude Code 把“记录新信息”和“整理旧信息”拆成了两种机制。
  - 依据：daily log 被定义为 append-only；consolidation prompt 则要求修订 topic files 与 `MEMORY.md`，而不是继续追加 raw history。

- auto-dream 被刻意设计成“读广、写窄”的后台 worker。
  - 依据：可读工具范围较宽，但 `Edit` / `Write` 被限制在 auto-memory 目录，且 `skipTranscript: true` 防止后台整理污染主 transcript。

## 暂不能下结论

- 当前 checkout 不能直接展开 manual `/dream` 的完整执行链，因此不能把它写成与 auto-dream 同等细度的流程图。

- 当前 checkout 虽然能看到 nightly `/dream` 或 nightly process 的产品内提示，但不足以单独证明其完整代码路径、权限环境和调度细节。

- 当前 checkout 不能只凭接口痕迹就断言所有 `dream` 入口完全共享同一套实现；更稳妥的说法是它们至少共享同类整理目标与部分基础设施。
