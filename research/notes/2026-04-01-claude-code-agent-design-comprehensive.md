# Claude Code Agent 设计综合研究（机制向）

## 研究范围与方法
- 目标：按 `research/AGENTS.md` 的机制研究标准，从 Agent 设计角度做跨主题综合，不复述宏观总览。
- 方法：以 `src/` 稳定代码为主证据，辅以 `research/evidence/*.md` 的缺口声明。
- 覆盖机制：`agent-loop`、`tool-protocol`、`prompt-cache`、`tool-search`、`context-management`、`context-compression`、`permissions`、`subagents`。

---

## 1) Agent Loop：Claude Code 为什么不是“一次调用器”

### 要解决的问题
单次 LLM 调用无法承载工具往返、错误恢复、权限拒绝、压缩重试、用户中断与恢复续跑。

### 状态/协议/结构
- 主循环是显式 `while (true)` 的状态机，状态包含 `messages/toolUseContext/autoCompactTracking/transition` 等（`src/query.ts:241`, `src/query.ts:307`）。
- `needsFollowUp` 由流式响应中真实出现的 `tool_use` 块驱动，而不是依赖 `stop_reason`（`src/query.ts:554`, `src/query.ts:833`）。
- 每轮前统一做输入治理：`snip -> microcompact -> (contextCollapse) -> autocompact`，再进入 API 调用与工具执行。
- 每轮后统一做回灌：工具结果、附件、memory/skill prefetch、队列命令，再进入下一轮。

### 与相邻机制的咬合
- 与 tool protocol：`tool_use -> tool_result -> next turn` 是循环续跑主干。
- 与 compression：压缩在每轮 API 前触发，不是独立后台任务。
- 与 permissions：拒绝被写回 `tool_result`/系统消息，不中断推理链。

### 为什么有效
- 将“继续/终止/恢复”统一为 loop 内状态转换，避免跨模块隐式重入。
- 将恢复（fallback、PTL、max-output、中断）做成 loop 内 continue 分支，避免多套控制流。

### 证据边界
- `contextCollapse/reactiveCompact` 在当前仓库未见源码文件（仅 query 中 feature-gated require 调用），对应分支只能以调用点与注释推断，不可做实现细节断言。

---

## 2) Tool Protocol：工具调用是闭环协议，不是副作用

### 要解决的问题
工具调用若不与消息协议绑定，会出现“悬空 tool_use”“重复 tool_result”“fallback 后 ID 失配”等不可恢复状态。

### 状态/协议/结构
- 协议基元：assistant `tool_use` + user `tool_result`。
- 在异常路径补齐缺失结果：`yieldMissingToolResultBlocks`（`src/query.ts:123`）。
- 流式 fallback 时先 tombstone 旧 assistant，再 `discard()` 旧执行器，避免 orphan 结果泄漏（`src/query.ts:712`, `src/services/tools/StreamingToolExecutor.ts:69`）。
- 发送前再做 `ensureToolResultPairing` 兜底（`src/services/api/claude.ts:1300` 附近调用，函数在 `src/utils/messages.ts:5133`）。

### 与相邻机制的咬合
- 与 loop：`needsFollowUp` 仅由真实 `tool_use` 触发下一轮。
- 与 permissions：deny/reject 也产出结构化 `tool_result` 或拒绝消息回灌。
- 与 streaming executor：并发执行与顺序回放解耦，保证协议序列可回放。

### 为什么有效
- 所有分支（成功、失败、fallback、abort）都回到同一协议面，防止状态漂移。
- “先配对、后发送”的 API 边界兜底，让历史恢复更稳健。

### 证据边界
- `tool_result` 在远端 API 侧的容错行为细节（服务端）不在仓库内，本文只对客户端保证做结论。

---

## 3) Prompt Cache：请求构造约束，而非“开关优化”

### 要解决的问题
只要系统提示、工具 schema、beta/header 或消息前缀任一不稳定，缓存命中会崩塌。

### 状态/协议/结构
- 预调用阶段记录 prompt 状态快照：`recordPromptState`（`src/services/api/promptCacheBreakDetection.ts:247`）。
- 后调用阶段用 `cache_read_input_tokens` 下降检测 break，并结合 pendingChanges 归因：`checkResponseForCacheBreak`（`...:437`）。
- `addCacheBreakpoints` 统一插入 cache marker、`cache_reference`、`cache_edits`（`src/services/api/claude.ts:3063`）。
- cached microcompact 不改本地消息正文，而是通过 API 层 `cache_edits` 删除历史 tool result，同时 pin edits 保持后续请求前缀稳定（`src/services/compact/microCompact.ts:253` 起）。

### 与相邻机制的咬合
- 与 microcompact：删除重内容但保持缓存前缀可复用。
- 与 tool-search：`defer_loading` 工具被排除出 cache-break hash，避免“发现新工具”造成伪 break（`src/services/api/claude.ts:1461` 附近）。
- 与 loop：fallback/tombstone/backfill 都避免修改会进入缓存键的原始消息对象。

### 为什么有效
- 检测不是拍脑袋：先记录“本轮哪些 cache-key 相关因素变了”，再用 token drop 验证是否真的 break。
- 通过 header latch 与 marker 位置策略，减少中途模式切换导致的键抖动。

### 证据边界
- 服务器 cache key 的完整公式不可见；当前结论基于客户端可观测字段和注释。

---

## 4) ToolSearch：渐进式能力披露协议

### 要解决的问题
全量暴露 MCP/deferred tools 会放大上下文与 schema 负担，并增加错误选用概率。

### 状态/协议/结构
- 运行时判断是否启用：模式 + 模型支持 + 阈值 + ToolSearchTool 可用性（`src/utils/toolSearch.ts:385`）。
- 请求构造仅注入“已发现 deferred tools”：`extractDiscoveredToolNames(messages)` 决定 filter（`src/services/api/claude.ts:1158`, `src/utils/toolSearch.ts:545`）。
- ToolSearchTool 返回 `tool_reference`，由历史扫描形成 discovered set。
- 若模型直接调了未下发 schema 的 deferred tool，执行侧追加 `schema-not-sent` 提示，引导 `select:<tool>` 纠偏（`src/services/tools/toolExecution.ts:578`）。

### 与相邻机制的咬合
- 与 compact：compact boundary 携带 `preCompactDiscoveredTools`，避免压缩后丢失发现集。
- 与 prompt cache：defer_loading 与 discovered set 的变化被专门处理，降低误报与抖动。

### 为什么有效
- 把“可调用”拆成两阶段：名字可见 -> schema 解锁。
- 执行侧二次校验把模型错误转化为可恢复动作，而不是静态失败。

### 证据边界
- 真实 `tool_reference/select` 往返日志在 evidence 中仍标注不足，当前以代码路径为主。

---

## 5) Context Management：为“下一轮可推理”管理上下文

### 要解决的问题
长期会话中，信息注入若只靠持久化会引发噪声爆炸；需要“何时进、进什么、进到哪”。

### 状态/协议/结构
- 输入基线来自 compact boundary 后视图（`getMessagesAfterCompactBoundary`）。
- 每轮末统一注入附件：`getAttachmentMessages(...)`（`src/query.ts:1580`, `src/utils/attachments.ts:2937`）。
- memory 采用异步 prefetch：`startRelevantMemoryPrefetch` 在轮初启动，轮末“就绪则消费、未就绪则跳过本轮”（`src/utils/attachments.ts:2361`, `src/query.ts:1600+`）。
- sessionStorage 分流主链与 sidechain，且 content replacement 按 agentId 分文件持久化（`src/utils/sessionStorage.ts:1202` 附近）。

### 与相邻机制的咬合
- 与 loop：attachments/prefetch 作为每轮统一后处理，不干扰 API 主调用。
- 与 subagents：主链与侧链 transcript 分离，resume 时按 agent transcript 回放。

### 为什么有效
- 通过“预取 + 非阻塞消费”把高延迟检索藏在主循环背后。
- 通过链路分流保持主线程上下文可控，同时允许 sidechain 独立恢复。

### 证据边界
- evidence 已声明 memory/skill prefetch 的真实运行样本不足；机制链成立但线上分布未知。

---

## 6) Context Compression：分层压缩与分级恢复

### 要解决的问题
单一 compact 策略无法同时满足“上下文预算、恢复成功率、信息粒度、缓存稳定性”。

### 状态/协议/结构
- 可见链路：`snip -> microcompact -> autocompact`（`src/query.ts` 主循环；实现在 `src/services/compact/*.ts`）。
- microcompact：优先处理高体积 tool results；cached 模式通过 cache_edits 删除历史负担（`src/services/compact/microCompact.ts:253`）。
- autocompact：阈值触发 + 连续失败熔断 + session memory 优先（`src/services/compact/autoCompact.ts:241`）。
- 失败恢复：对 prompt-too-long 与 max-output 做分支恢复与重试（`src/query.ts:1062` 后续分支）。

### 与相邻机制的咬合
- 与 prompt cache：压缩顺序与 cache-safe 设计绑定，减少“压缩即 miss”。
- 与 loop：恢复分支是 loop transition，而不是异常散落。

### 为什么有效
- 分层策略把“轻量去噪”和“重型总结”拆开，可按代价逐级升级。
- 熔断避免不可恢复会话反复触发高成本 compact 调用。

### 证据边界
- `contextCollapse/reactiveCompact` 源码在当前仓库缺失，仅可确认 query 中存在调用与恢复挂点，无法展开其内部算法。

---

## 7) Permissions：权限是推理反馈的一部分

### 要解决的问题
权限若只做外部弹窗，会切断模型推理链；拒绝后模型无法理解“为什么失败、如何继续”。

### 状态/协议/结构
- 核心竞态收敛：`createResolveOnce` 统一 claim/resolve，防止 hook/用户/远端并发重复决议（`src/hooks/toolPermission/PermissionContext.ts:75`）。
- 三路径：
  - interactive（本地 UI + bridge/channel 竞态）（`.../interactiveHandler.ts:57`）
  - coordinator（先自动检查，再落交互）（`.../coordinatorHandler.ts:26`）
  - swarm worker（转发 leader 批准）（`.../swarmWorkerHandler.ts:40`）
- 拒绝/中断通过 `cancelAndAbort` 生成可回灌消息（主线程与 subagent 语义分化）。

### 与相邻机制的咬合
- 与 tool protocol：deny/reject 进入 `tool_result` 语义，不是“静默失败”。
- 与 loop：权限决议失败后仍在同一循环中继续恢复或收敛。

### 为什么有效
- 权限状态在协议内可见，模型可基于拒绝原因调整计划。
- resolve-once 让多源并发决议变成线性结果。

### 证据边界
- evidence 标注 swarm/coordinator 端到端日志不足；实现清晰但线上行为分布待补。

---

## 8) Subagents：多 Agent 复用同一内核

### 要解决的问题
如果每个子 Agent 都是独立引擎，会引入协议不一致、恢复困难、缓存不可共享。

### 状态/协议/结构
- 子 Agent 复用同一 `query()` 内核，差异通过 `createSubagentContext` 注入（`src/utils/forkedAgent.ts:345`）。
- 默认隔离：readFileState、abort、UI callback、permission prompt 行为等；必要时显式共享（`shareSetAppState/shareAbortController`）。
- sidechain transcript：`recordSidechainTranscript` + `getAgentTranscript` 独立持久化与恢复（`src/utils/sessionStorage.ts:1451`, `:4190`）。
- fork path 通过保留父上下文与占位 tool_result，追求缓存前缀一致（`src/tools/AgentTool/forkSubagent.ts`）。

### 与相邻机制的咬合
- 与 prompt cache：fork 场景强调 cache-safe 参数与字节稳定前缀。
- 与 permissions：子 Agent 默认避免直接弹权限，必要时上浮到主线程/leader。

### 为什么有效
- “同内核 + 可配置上下文边界”降低心智负担，避免多套状态机漂移。
- sidechain 存储使 resume 能回到对应 agent 轨迹，而不是污染主会话链。

### 证据边界
- evidence 已标注 teammate/sidechain 恢复真实样本不足；目前以代码与注释链条为主。

---

## 关键设计结论（跨机制）
- Claude Code 的 Agent 设计核心不是“调用模型 + 调工具”，而是把不确定性交给协议化状态机处理。
- `query loop` 是统一编排层；`tool protocol/permissions/compression/cache/search/subagent` 都是其可组合子机制。
- 设计优先级明显是“可恢复性与前缀稳定性”，其次才是单次吞吐或局部优化。

## 当前证据缺口（与 evidence 一致）
- ToolSearch 真正 `tool_reference/select` 端到端样本。
- contextCollapse/reactiveCompact 在当前仓库缺失源码文件，仅见调用位点。
- swarm/coordinator 权限往返、subagent 恢复、cache break 真实归因样本仍不足。
