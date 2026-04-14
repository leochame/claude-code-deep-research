# Research State

## 说明
这个文件只记录正式文章的元数据状态，不再记录 writer / critic / coordinator 的过程性结论。

过程状态只放在 `research/runs/current/`：
- 当前 topic：`context-compression`
- 当前轮状态：`pending`（`context-management` 已收敛并升格为正式版本；当前槽位已切换到旧文重跑 `context-compression`，等待 writer 基于正式 topic 重新起稿）
- 当前 owner：`writer`

## 正式文章元数据

### `agent-loop`
- article: `research/articles/agent-loop.md`
- evidence: `research/evidence/agent-loop.md`
- rewrite_count: `7`
- completed: `yes`
- final_status: `通过`
- last_completed_at: `2026-04-15`
- active_rewrite: `no`
- last_round_decision: `pass`

### `tool-protocol`
- article: `research/articles/tool-protocol.md`
- evidence: `research/evidence/tool-protocol.md`
- rewrite_count: `6`
- completed: `yes`
- final_status: `通过`
- last_completed_at: `2026-04-14`
- active_rewrite: `no`
- last_round_decision: `pass`

### `prompt-cache`
- article: `research/articles/prompt-cache.md`
- evidence: `research/evidence/prompt-cache.md`
- rewrite_count: `6`
- completed: `yes`
- final_status: `通过`
- last_completed_at: `2026-04-06`
- active_rewrite: `no`
- last_round_decision: `pass`

### `tool-search`
- article: `research/articles/tool-search.md`
- evidence: `research/evidence/tool-search.md`
- rewrite_count: `6`
- completed: `yes`
- final_status: `通过`
- last_completed_at: `2026-04-06`
- active_rewrite: `no`
- last_round_decision: `pass`

### `context-management`
- article: `research/articles/context-management.md`
- evidence: `research/evidence/context-management.md`
- rewrite_count: `7`
- completed: `yes`
- final_status: `通过`
- last_completed_at: `2026-04-15`
- active_rewrite: `no`
- last_round_decision: `pass`

### `context-compression`
- article: `research/articles/context-compression.md`
- evidence: `research/evidence/context-compression.md`
- rewrite_count: `6`
- completed: `yes`
- final_status: `通过`
- last_completed_at: `2026-04-06`
- active_rewrite: `yes`
- last_round_decision: `pass`

### `permissions`
- article: `research/articles/permissions.md`
- evidence: `research/evidence/permissions.md`
- rewrite_count: `7`
- completed: `yes`
- final_status: `通过`
- last_completed_at: `2026-04-15`
- active_rewrite: `no`
- last_round_decision: `pass`

### `subagents`
- article: `research/articles/subagents.md`
- evidence: `research/evidence/subagents.md`
- rewrite_count: `7`
- completed: `yes`
- final_status: `通过`
- last_completed_at: `2026-04-14`
- active_rewrite: `no`
- last_round_decision: `pass`

### `agents-team`
- article: `research/articles/agents-team.md`
- evidence: `research/evidence/agents-team.md`
- rewrite_count: `7`
- completed: `yes`
- final_status: `通过`
- last_completed_at: `2026-04-14`
- active_rewrite: `no`
- last_round_decision: `pass`

### `dream`
- article: `research/articles/dream.md`
- evidence: `research/evidence/dream.md`
- rewrite_count: `2`
- completed: `yes`
- final_status: `通过`
- last_completed_at: `2026-04-14`
- active_rewrite: `no`
- last_round_decision: `pass`

## 字段定义
- `rewrite_count`：该正式文章被收敛并覆盖正式版本的次数。
- `completed`：该 topic 是否已经产出正式文章并完成至少一次收敛。
- `final_status`：当前正式文章的全局评审结果；初始化后可写为 `未评审`，评审完成后只允许为 `通过` 或 `不通过`。
- `last_completed_at`：最近一次完成正式收敛的日期；未完成时记为 `-`。
- `active_rewrite`：该 topic 当前是否正在 `research/runs/current/` 中继续重跑。
- `last_round_decision`：最近一次 coordinator 对该 topic 的轮次结论；仅在已完成收敛后记录。
