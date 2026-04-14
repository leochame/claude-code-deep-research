# 源码结构

这个文件用于维护当前 Claude Code 源码结构的观察结果。

适合记录：
- 当前目录结构
- 重要模块分布
- 入口文件与主干文件
- 某些目录负责什么
- 后续研究时反复会用到的结构性索引

这类内容放在 `notes/`，不直接当正式文章。

## Agent 机制相关主干索引

- 主循环与状态机：`src/query.ts`
- 工具协议与上下文边界：`src/Tool.ts`、`src/services/tools/toolExecution.ts`、`src/services/tools/StreamingToolExecutor.ts`
- ToolSearch 渐进披露：`src/tools/ToolSearchTool/*`、`src/services/api/claude.ts`（tool schema 过滤与 defer_loading）
- prompt cache 与 break 检测：`src/services/api/claude.ts`、`src/services/api/promptCacheBreakDetection.ts`
- 压缩链：`src/services/compact/microCompact.ts`、`src/services/compact/autoCompact.ts`、`src/services/compact/compact.ts`
- 多 Agent / fork / sidechain：`src/utils/forkedAgent.ts`、`src/tools/AgentTool/*`
- 权限三分流：`src/hooks/toolPermission/handlers/{interactive,coordinator,swarmWorker}Handler.ts`
- 运行证据日志：`request-respnose-logs/anthropic/by-request/*/{request,response}.json`
