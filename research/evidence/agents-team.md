# agents-team 证据说明

## 研究范围

本 topic 只研究 Claude Code 当前仓库里 `agent team` 的本地运行时实现：team 如何创建、成员如何被 spawn、共享 task list 与 mailbox 如何组成协作协议、状态分别落在哪些载体上，以及它为什么不是 subagent 的别名。

不讨论：

- Anthropic 在产品层面的完整对外语义
- 远端服务端是否还存在额外 team 协调逻辑
- UI 呈现层的完整交互细节

## 直接证据

- `src/tools/TeamCreateTool/TeamCreateTool.ts`
  - `TeamCreateTool` 创建 team 时会生成 `leadAgentId`，写入 team config，初始化 task list，并把 leader 的 `teamContext` 写入 `AppState`。
  - team config 路径来自 `getTeamFilePath(finalTeamName)`；task list 在 `resetTaskList(sanitizeName(finalTeamName))` 后建立；leader 通过 `setLeaderTeamName(...)` 让 task list 解析到 team 名，而不是 session id。

- `src/utils/swarm/teamHelpers.ts`
  - team config 是 `~/.claude/teams/{team}/config.json` 风格的本地文件，成员信息在 `TeamFile.members` 中维护。
  - `TeamFile` 直接包含 `leadSessionId`、`hiddenPaneIds`、`teamAllowedPaths`、成员的 `backendType`、`isActive`、`mode`、`worktreePath` 等运行时元数据。
  - `setMemberActive`、`setMemberMode`、`cleanupSessionTeams`、`cleanupTeamDirectories` 证明 team 不是临时 UI 标签，而是有生命周期管理和磁盘清理逻辑的本地状态系统。

- `src/utils/tasks.ts`
  - task list 存在 `~/.claude/tasks/{taskListId}/` 下，每个 task 是单独 JSON 文件。
  - `createTask`、`claimTask`、`updateTask`、`resetTaskList` 都通过文件锁工作，说明共享任务池是跨进程可并发访问的本地协议，不是单进程内存队列。
  - `getTaskListId()` 的解析优先级把 in-process teammate、tmux teammate、leader 都收敛到同一个 team 级 task list。

- `src/utils/teammateMailbox.ts`
  - mailbox 是 `~/.claude/teams/{team}/inboxes/{agent}.json` 文件，写入和标记已读都带锁。
  - 直接定义了 `idle_notification`、`permission_request/response`、`sandbox_permission_request/response`、`shutdown_request/shutdown_approved/shutdown_rejected`、`mode_set_request`、`plan_approval_request/response` 等结构化协议消息。
  - `isStructuredProtocolMessage` 明确把这些消息视为协议消息，而不是普通聊天文本。

- `src/tools/shared/spawnMultiAgent.ts`
  - `spawnTeammate()` 是 teammate spawn 总入口。
  - pane backend 路径会为新进程拼接 `--agent-id --agent-name --team-name --agent-color --parent-session-id` 等 CLI 身份参数，并通过 mailbox 发送初始 prompt。
  - in-process 路径会创建同样的 teammate 身份，但用 `spawnInProcessTeammate()` / `startInProcessTeammate()` 在同进程内启动，不重复走 mailbox 首次投递。
  - 两条路径都会把成员写入 team config，并登记到 `AppState.teamContext.teammates`。

- `src/utils/swarm/backends/registry.ts`
  - backend 选择有固定优先级：tmux 内优先 tmux，iTerm2 + it2 用 iTerm2，无法使用 pane backend 时自动回退到 in-process。
  - 说明 teammate backend 是可替换执行载体，但 team runtime 对上暴露的是统一 teammate 模型。

- `src/utils/teammate.ts` 与 `src/utils/teammateContext.ts`
  - in-process teammate 用 `AsyncLocalStorage` 保存 `TeammateContext`。
  - process-based teammate 用 `dynamicTeamContext` 承接 CLI 注入的身份。
  - `getAgentId/getAgentName/getTeamName` 的优先级设计证明不同 backend 最终被统一到同一套 teammate identity API。

- `src/utils/swarm/reconnection.ts` 与 `src/main.tsx`
  - teammate session 启动时会从动态身份和 team config 计算初始 `AppState.teamContext`，不是靠 leader 进程内对象直接注入。

- `src/utils/swarm/teammateInit.ts`
  - process-based teammate 启动后注册 Stop hook：结束时写 leader mailbox，并把自己在 team config 中标为 idle。

- `src/utils/swarm/inProcessRunner.ts`
  - in-process teammate 维持持续运行循环：完成一轮后进入 idle，随后轮询 mailbox 和 task list。
  - 轮询逻辑优先处理 `shutdown_request`，其次优先 leader 消息，再回退到普通 peer 消息，最后自主 claim task list 中的未领取任务。
  - 这证明协作不是“leader 串行派发下一步”。

- `src/hooks/useInboxPoller.ts` 与 `src/cli/print.ts`
  - leader 会处理 mailbox 回流的 shutdown approval、plan approval、permission response 等消息，并据此更新 team file、tasks 和 `AppState`。
  - 交互式 REPL 和 print/headless 模式都需要显式轮询 leader inbox，进一步说明协议核心在文件消息流，而不是 UI 事件。

- `src/tools/AgentTool/AgentTool.tsx` 与 `src/tools/AgentTool/prompt.ts`
  - `AgentTool` 在 `teamName && name` 时走 `spawnTeammate()`，否则走 subagent 路径。
  - teammate 被禁止继续 spawn teammate；in-process teammate 也被禁止起 background subagent。
  - 这条硬分流是 team 与 subagent 的直接实现边界。

## 高可信推断

- `agent team` 更接近“本地协议系统”而不是“主线程临时维护的协作抽象”。
  - 依据：team config、task files、mailbox、permission 目录都落盘；不同进程通过这些文件共享状态；leader 退出时还有单独的 team 清理逻辑。

- leader 负责 team 生命周期与主视图，但不包办全部调度。
  - 依据：teammate 自己轮询 task list、自主 claim、直接给 peer 发 mailbox 消息、自己响应 shutdown/plan/permission 协议。

- 不同 teammate backend 共用一套身份模型与协作协议。
  - 依据：无论是 in-process 还是 pane backend，都要落到 `agentId/agentName/teamName/color/planModeRequired/parentSessionId` 这组身份字段上，并使用同样的 task list / mailbox 协议。

- team 与 subagent 的根本差异在于协作结构，而不只是是否“多开一个 agent”。
  - 依据：team 需要 team config + mailbox + shared task list；subagent 走 `runAgent` 路径，默认是 caller/worker 关系，不进入 team roster。

## 暂不能下结论

- 当前 checkout 不能直接证明这套设计最初的产品设计动机，只能从结构上反推它解决的是跨 session 协作与本地协议一致性问题。

- 当前 checkout 不能完整证明所有官方文档层面的语义承诺；本证据文档只确认源码里的本地 runtime 事实。

- 当前 checkout 能看到 `teamAllowedPaths`、`teamMemorySync` 等扩展部件，但仅凭本轮阅读不足以把它们写成 `agents-team` 正文主线中的核心机制。
