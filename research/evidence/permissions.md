# permissions 证据说明

## 研究范围

只研究当前仓库里“工具权限如何判定、ask 如何流向用户或其他审批端、用户决定如何回流并影响后续执行”的实现机制，不展开具体某个工具内部的全部安全规则细节，也不展开组织策略或线上默认开关。

## 直接证据

- `ToolPermissionContext` 直接定义了权限系统的核心状态：`mode`、allow/deny/ask 规则、额外工作目录、`isBypassPermissionsModeAvailable`、`isAutoModeAvailable`、`shouldAvoidPermissionPrompts`、`awaitAutomatedChecksBeforeDialog`、`prePlanMode`，见 `src/Tool.ts`。
- 权限规则、规则来源、更新类型、更新目标都在类型层被显式编码，见 `src/types/permissions.ts`。
- `initializeToolPermissionContext()` 会加载磁盘规则、CLI 规则、额外目录和模式能力；`transitionPermissionMode()` 负责 plan/auto 相关上下文切换，见 `src/utils/permissions/permissionSetup.ts`。
- `stripDangerousPermissionsForAutoMode()`、`restoreDangerousPermissions()` 会在 auto mode 进入/退出时修改 in-memory allow 规则，见 `src/utils/permissions/permissionSetup.ts`。
- `hasPermissionsToUseToolInner()` 的判定顺序可直接确认：deny 规则、ask 规则、tool.checkPermissions、bypass-immune ask/deny、安全检查、bypass mode、整工具 allow、最后把 passthrough 转成 ask，见 `src/utils/permissions/permissions.ts`。
- `hasPermissionsToUseTool()` 会在 ask 结果上继续应用 `dontAsk`、`auto` 分类器、headless hook/auto-deny 等后处理，见 `src/utils/permissions/permissions.ts`。
- `useCanUseTool()` 是 ask 结果进入交互层的统一入口，它会创建 `PermissionContext`，并按环境调用 `handleCoordinatorPermission()`、`handleSwarmWorkerPermission()`、`handleInteractivePermission()`，见 `src/hooks/useCanUseTool.tsx`。
- 主线程交互权限请求会被包装成 `ToolUseConfirm` 队列项，再由 `PermissionRequest` 按工具类型渲染具体组件，见 `src/hooks/toolPermission/handlers/interactiveHandler.ts` 与 `src/components/permissions/PermissionRequest.tsx`。
- `PermissionContext` 负责统一处理 allow/reject/abort、hook 决策、permission updates 持久化，以及决策日志，见 `src/hooks/toolPermission/PermissionContext.ts`。
- `applyPermissionUpdate()` / `applyPermissionUpdates()` / `persistPermissionUpdate()` 会把用户批准时产生的规则更新写回内存和可编辑 settings，见 `src/utils/permissions/PermissionUpdate.ts`。
- tool 列表会在暴露给模型前按 deny 规则过滤 built-in 和 MCP tools，见 `src/tools.ts`。
- swarm worker 权限请求会通过 mailbox 发给 leader，见 `src/hooks/toolPermission/handlers/swarmWorkerHandler.ts`。
- remote permission request 会被桥接成本地 `ToolUseConfirm`，必要时构造 synthetic assistant message 和 tool stub，见 `src/hooks/useRemoteSession.ts`、`src/remote/RemoteSessionManager.ts`、`src/remote/remotePermissionBridge.ts`、`src/bridge/bridgePermissionCallbacks.ts`。
- async/headless agent 会通过 `shouldAvoidPermissionPrompts` 禁止进入交互式审批，见 `src/tools/AgentTool/runAgent.ts` 与 `src/utils/forkedAgent.ts`。

## 高可信推断

- 当前仓库里的权限系统应被理解为“工具调用链的运行时决策器”，而不是 UI 弹窗子系统，因为判定、分流、回写都围绕 `hasPermissionsToUseTool()` 和 `ToolPermissionContext` 展开。
- auto mode 进入时剥离危险 allow 规则，说明实现目标不是简单叠加一种新模式，而是确保分类器仍然保有最终闸门；这一点虽然源码没有写成设计说明，但从进入/退出 auto 时的上下文改写可以稳定推出。
- swarm worker 通过 leader 审批，反映的是“权限决策中心上收”而不是单纯的消息转发；这一点来自请求和回调的组织方式，而不是仓库中的直接文字说明。

## 暂不能下结论

- 不能仅凭当前 checkout 确认所有工具的 `checkPermissions()` 细节与规则匹配策略，因此正文不应把 `permissions` 写成所有 tool-specific 安全规则的完整综述。
- 不能仅凭当前仓库断言不同组织、部署形态或线上产品默认启用哪种 permission mode，也不能断言 GrowthBook gate 的真实生产策略。
- 源码没有直接写出某些设计理由，例如为什么 auto mode 必须采用当前 denial tracking 阈值、为什么 remote/bridge 端在产品层选择了当前审批交互样式，因此这些理由不能写成已被仓库明确确认的事实。
