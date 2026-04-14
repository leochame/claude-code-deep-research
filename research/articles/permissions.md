# Claude Code 的 permissions 是如何进入运行链并反过来约束后续行为的

这个仓库里的 `permissions` 不是附着在 UI 外层的一组确认框，而是工具调用链上的运行时决策层。一次 tool use 发起后，系统会先把它统一收敛成 `allow`、`deny` 或 `ask`；如果结果还是 `ask`，再按当前运行环境把它送到合适的审批端；审批端给出的决定和规则更新会回写到权限上下文里，直接改变下一次工具判定、工具暴露范围和当前 agent 的后续执行边界。

因此，这个 topic 真正要回答的不是“有哪些权限入口”，而是一个闭环机制是怎样成立的：权限请求如何在运行链里被统一判定，为什么 `ask` 只是待决中间态，用户或自动审批的决定如何回流，以及这套回流为什么会影响后续 agent 行为。当前 checkout 可以直接证明这条主链。更细的 tool-specific 安全规则和部分设计理由，正文只按证据边界写到可以成立的强度。

## 1. 先把权限做成一份会演化的运行时边界

权限机制的起点是 `ToolPermissionContext`，不是某个弹窗组件。`src/Tool.ts` 把它定义成会话级状态：里面同时保存当前 `mode`、allow/deny/ask 规则、额外工作目录、`isBypassPermissionsModeAvailable`、`isAutoModeAvailable`、`shouldAvoidPermissionPrompts`、`awaitAutomatedChecksBeforeDialog`、`prePlanMode`。这说明权限在实现上先被建模成“当前会话允许系统怎样用工具”的运行时边界，后面的每次判定和每次审批都会重新读取并改写它。

`src/types/permissions.ts` 和 `src/utils/permissions/PermissionUpdate.ts` 又把“边界如何变化”编码成显式更新类型。更新不是一个抽象的“批准这次调用”，而是 `addRules`、`replaceRules`、`removeRules`、`setMode`、`addDirectories`、`removeDirectories` 这些具体动作。更新目标也不是统一写死在单一位置，而是区分 `userSettings`、`projectSettings`、`localSettings`、`session`、`cliArg` 等来源。换句话说，权限系统在保存的不是一次审批结果，而是一套会被持续重写的执行边界。

`initializeToolPermissionContext()` 负责把磁盘规则、CLI 规则、额外目录和模式能力装配成初始上下文；`transitionPermissionMode()` 负责把 plan、auto 等模式切换翻译成上下文改写。auto mode 的进入和退出尤其能说明这里的设计重心。`stripDangerousPermissionsForAutoMode()` 会在进入 auto 时剥离那些会绕过 classifier 的宽泛 allow 规则，退出时再通过 `restoreDangerousPermissions()` 恢复。源码没有直接写出完整设计说明，但从这组成对的上下文改写可以高可信地提炼出一个取舍：auto mode 不是简单叠加一个“自动批准”开关，而是先重写运行时边界，确保自动审批层本身仍然保有最终闸门。

## 2. 所有工具请求都先经过同一条权限判定骨架

这套上下文真正变成结论，是通过 `src/utils/permissions/permissions.ts` 里的 `hasPermissionsToUseTool()` 和 `hasPermissionsToUseToolInner()`。它们的作用不是弹权限框，而是先把所有工具请求都压到同一条判定骨架上，让后面的审批分流有统一输入。

这条骨架的顺序在当前实现里很清楚。

第一层先看框架级 deny。只要 `getDenyRuleForTool()` 命中，请求立刻就是 `deny`。它不会再交给 mode 或工具内部逻辑翻案，所以显式禁止被放在整条链的最前面。

第二层看框架级 ask。`getAskRuleForTool()` 命中后，请求先被压成 `ask`。对 Bash 这类工具，代码允许某些 ask 在满足条件时继续下沉到工具自己的 `checkPermissions()`，说明框架层 ask 的职责是先定义“至少进入待决态”，而不是穷尽所有内容级判断。

第三层才是工具自己的 `checkPermissions()`。这一层负责命令内容、目标路径或工具特有约束。当前仓库足以证明统一骨架和这个插入点，但不足以把所有工具的细粒度安全规则整理成完整目录，所以正文只把它当作“工具局部规则的注入口”，不把它展开成另一篇文章。

工具层返回后，框架还会把若干结果固定下来，避免后续 mode 覆盖它们。工具自己返回的 `deny` 会立即生效；需要用户交互的工具 ask、内容级 ask 规则和 safety check 导致的 ask 也会保留成 bypass-immune 的待决状态。这里的关键点是：`bypassPermissions` 不是无条件跳过所有前序守门，而只能跳过那些没有被更早层固定下来的请求。

只有前面这些都没有挡住，请求才会继续进入 mode 和 allow 规则。如果当前模式允许 bypass，或者命中了整工具级 allow，结果才会变成 `allow`。最后，工具若只返回 `passthrough`，框架会统一把它收口成 `ask`。这一步很重要，因为它把默认语义固定成“没有被明确允许，就仍然是待决”，而不是“工具没拒绝就直接执行”。

权限判定并不只在执行瞬间发生。`src/tools.ts` 的 `filterToolsByDenyRules()` 会先按 deny 规则过滤 built-in tools 和 MCP tools；如果命中 MCP server 级 deny，整组能力会在暴露给模型前直接消失。所以 permissions 影响的不只是当前这次 tool use 能不能跑，也会提前改写模型下一轮还能看到什么工具。

## 3. `ask` 只是统一中间态，不等于一定会出现人工确认

`hasPermissionsToUseToolInner()` 给出 `ask` 后，`hasPermissionsToUseTool()` 还会继续处理它。这里最重要的实现含义是：`ask` 只是统一待决态，不是审批流程的终点。

最直接的例子是 `dontAsk`。当结果仍然是 `ask` 时，如果当前 mode 是 `dontAsk`，系统会直接把它改写成 `deny`。这说明 `dontAsk` 的真正语义不是“少弹几个框”，而是把所有未明确允许的调用一律 fail closed。

auto mode 也是在 ask 之后继续工作，而不是先于统一判定短路整个链条。实现会先保留那些不能自动越过的 ask，再尝试 allowlist、classifier 和 denial tracking 相关逻辑；classifier 拒绝时，ask 会进一步改写成 `deny`。结合进入 auto mode 时会剥离危险 allow 规则这一点，可以较稳妥地理解为：当前实现把 auto mode 放在 ask 之后充当自动裁决层，而不是直接覆盖前序检查的总开关。

`shouldAvoidPermissionPrompts` 定义了另一类 ask 的命运。`src/tools/AgentTool/runAgent.ts` 和 `src/utils/forkedAgent.ts` 会在 async/headless agent 场景下注入这个标记。此时 ask 仍然会先尝试 hooks 或 classifier，但如果这些自动路径没有收敛出结论，系统不会进入交互式审批，而会直接拒绝。由此可以直接确认：在当前实现里，ask 的语义是“还需要进一步裁决”，而不是“保证会出现人工确认”。

## 4. `useCanUseTool()` 把同一种 ask 分流给不同审批端

当最终结果仍然是 `ask`，调用会进入 `src/hooks/useCanUseTool.tsx`。这里不再重新做权限判断，它负责的是另一件事：把统一待决态送到合适的审批端，并保证无论多少审批来源并发参与，运行链里都只落一个最终结果。

这个 hook 先创建 `PermissionContext`。`src/hooks/toolPermission/PermissionContext.ts` 里最关键的不是日志或 UI 队列，而是 `createResolveOnce()` 和围绕它组织的 `claim()` / `resolve()` 语义。它把一次 ask 包成一个只能被成功决议一次的上下文。这样一来，本地用户点击、hook 返回、classifier 自动放行、bridge 远端确认、channel 回复等路径可以并发竞争，但不能各自把运行链推进出多个互相冲突的结论。

在这个单次决议壳之上，`useCanUseTool()` 按环境做分流。

如果 `awaitAutomatedChecksBeforeDialog` 打开，请求先走 `handleCoordinatorPermission()`。这条路径会按顺序先跑 permission hooks，再跑 classifier；只有它们都没有得出结论时，ask 才继续落到交互层。这里的重点不是“后台也能审批”，而是 coordinator worker 场景把自动裁决明确前置到了人工确认之前。

如果当前进程是 swarm worker，请求会走 `handleSwarmWorkerPermission()`。这条路径先尝试 classifier 自动放行；仍然需要审批时，再通过 mailbox 把请求发给 leader，并在 worker 本地注册回调等待 leader 返回。worker 自己不会独立完成最终人工审批。源码没有把这句话写成显式设计原则，但从“worker 只发请求并等 leader 回包”的结构，可以高可信地提炼出一个组织方式：多 agent 场景中的权限决策中心被上收到 leader，而不是下放到每个 worker 各自处理。

其他 ask 则进入 `handleInteractivePermission()`。这里会把请求包装成 `ToolUseConfirm` 队列项，交给 `PermissionRequest` 和具体工具组件渲染。不过对本文更关键的是这个 handler 怎样维护待决状态。它会同时监听本地用户操作、bridge 端响应、channel 回复，以及后台 hook 和 classifier 的结果，并继续依赖 `claim()` 保证先到先得。它还暴露 `recheckPermission()`，在等待过程中重新跑 `hasPermissionsToUseTool()`；如果别的地方已经把上下文改写成允许，这个 ask 会被直接撤销。也就是说，交互层里的 ask 不是冻结快照，而是仍然挂在统一判定链上的一个活动节点。

remote 场景并没有单独再造一套权限状态机。`RemoteSessionManager` 接收远端 `can_use_tool` 控制请求，`useRemoteSession()` 把它桥接成本地 `ToolUseConfirm`；如果本地没有对应 Tool，对应的 `remotePermissionBridge.ts` 会构造 synthetic assistant message 和最小 Tool stub，让现有审批壳继续工作。基于当前证据，更稳妥的表述是：remote 复用的是本地 ask 处理外壳和决策回传通道，远端负责发起请求并消费最终结果。

## 5. 权限决定会回写上下文，所以它会改变后续 agent 行为

如果这套系统只是在 ask 时展示一次确认，它仍然只是复杂一点的弹窗逻辑。当前实现真正构成闭环的部分，是审批结果会被回写到后续判定必须再次读取的那份权限上下文。

这件事统一由 `PermissionContext.persistPermissions()` 和 `src/utils/permissions/PermissionUpdate.ts` 完成。一次批准如果携带了 `PermissionUpdate[]`，系统会先用 `applyPermissionUpdates()` 改写内存中的 `ToolPermissionContext`，再在目标支持持久化时调用 `persistPermissionUpdates()` 写回 `userSettings`、`projectSettings` 或 `localSettings`。这意味着批准动作不只是“放行当前调用”，而经常等价于“重写接下来整段会话要如何判定工具权限”。

而且，回写的内容也不只是 allow 规则。当前实现允许审批结果新增、替换或删除 allow/deny/ask 规则，也允许切换 mode、增删额外工作目录。于是权限请求、用户决定和后续行为之间就形成了一个直接反馈环：

一次 tool use 先经过统一判定骨架，被压成 `allow`、`deny` 或 `ask`；`ask` 再被送到当前环境对应的审批端；审批端返回的规则更新和决定会回写进 `ToolPermissionContext`；被回写后的上下文又会立即影响下一次 `hasPermissionsToUseTool()`，以及工具暴露阶段的 deny 过滤。当前仓库里的 permissions 真正维护的不是单个弹窗，而是多轮工具调用之间持续存在、并且会在运行中被重新塑形的执行边界。

## 6. 证据边界

当前 checkout 可以直接确认的是：

- 权限核心状态被实现为持续存在的 `ToolPermissionContext`，而不是一次性弹窗参数。
- 所有工具请求都会先进入 `hasPermissionsToUseTool()` 这条统一判定骨架。
- `ask` 是统一中间态，之后还会继续被 mode、自动裁决路径和运行环境改写。
- 本地交互、coordinator、swarm、remote 虽然审批端不同，但都会被接回同一套 ask 分流和单次决议结构。
- 批准结果可以通过 `PermissionUpdate` 改写内存中的权限上下文，并在支持的目标上持久化到 settings。

当前 checkout 不能直接下结论的部分也需要收住：

- 不能把所有工具的 `checkPermissions()` 细节写成完整安全规则总表，因为当前证据只足以稳定说明统一骨架和插入位置。
- 不能仅凭当前仓库断言线上产品或不同部署形态默认启用哪种 permission mode。
- auto mode、swarm 中心上收、remote 复用本地审批壳背后的更深层产品理由，很多只能写成基于结构的高可信提炼，不能冒充成源码已经明说的事实。
