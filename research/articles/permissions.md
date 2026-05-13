# Claude Code 的 permissions 不是弹窗系统，而是工具执行前的运行时决策闭环

`permissions` 这个主题在当前仓库里，真正要解释的不是“界面怎样让用户点同意”，而是“工具调用为什么不会直接执行，而要先进入一个可分流、可回写、会改变后续行为的决策层”。从实现结构看，权限机制被安在工具执行链前面：模型提出 `tool_use` 之后，请求会先经过统一的 `canUseTool` 判定，再决定是直接放行、立即拒绝，还是进入待决态，继续等待自动裁决、leader 审批、本地交互或 remote 桥接的结果。

因此，本文只回答一件事：当前仓库怎样把“权限请求 -> 决议 -> 回写 -> 后续行为变化”组织成一条闭环。它不是权限模式总览，也不是各个工具安全规则的罗列；当前 checkout 的证据只足以稳定说明统一骨架、关键分流点，以及结果如何反过来改写后续运行边界。

## 1. 系统先维护一份会话级权限边界，而不是临时审批结果

这套机制的起点是 `ToolPermissionContext`。`src/Tool.ts` 里它保存的并不只是 allow / deny / ask 规则，还包含 `mode`、额外工作目录、`isBypassPermissionsModeAvailable`、`isAutoModeAvailable`、`shouldAvoidPermissionPrompts`、`awaitAutomatedChecksBeforeDialog`、`prePlanMode`。这说明权限系统首先建模的是“当前会话允许 agent 在什么边界内调用工具”，而不是“当前这次请求要不要弹框”。

这份边界也不是静态配置。`src/types/permissions.ts` 与 `src/utils/permissions/PermissionUpdate.ts` 把权限变化建模成显式更新动作：可以增删或替换 allow / deny / ask 规则，可以切换 mode，也可以增删额外工作目录；更新目标还区分 `session`、`cliArg`、`userSettings`、`projectSettings`、`localSettings`。换句话说，权限系统维护的是一份运行中可持续改写的上下文，而不是一次次离散的确认结果。

`initializeToolPermissionContext()` 负责把磁盘规则、CLI 规则和模式能力装成初始上下文；`transitionPermissionMode()` 负责 plan / auto 等模式切换。尤其值得注意的是 auto mode 进入时会调用 `stripDangerousPermissionsForAutoMode()`，先剥离会绕过后续自动裁决的宽泛 allow 规则，退出后再恢复。源码没有直接写出设计理由，但从这个进入 / 退出结构可以高可信地提炼出：auto mode 不是简单叠加一个“自动批准”开关，而是先改写会话边界，保证后面的自动决策层仍然掌握闸门。

## 2. 工具请求先被压成统一的 `allow / deny / ask`，再谈后续审批

权限机制真正接进执行链，不是从权限组件开始，而是从工具调用前的统一判定开始。当前仓库里，执行器拿到的不是“直接运行工具”的入口，而是被 `wrappedCanUseTool` 包装过的入口；`useCanUseTool()` 再把每次请求收敛到 `hasPermissionsToUseTool()`。因此，系统先做的不是“选一个审批端”，而是先把所有工具调用压成统一语义的三态结果。

这条统一骨架在 `src/utils/permissions/permissions.ts` 里很清楚。`hasPermissionsToUseToolInner()` 的顺序不是随意的：

1. 先检查框架级 deny 规则。
2. 再检查 ask 规则。
3. 然后才把请求交给工具自己的 `checkPermissions()`。
4. 再处理几类不能被后续模式覆盖的 ask / deny。
5. 最后才看 bypass、整工具 allow，并把 `passthrough` 收口成 `ask`。

这个顺序决定了权限系统的角色。

- deny 是最前面的硬闸门，命中后请求不会继续流向后续审批。
- ask 不是 UI 指令，而是统一的“当前还不能执行，需要进一步决议”的状态编码。
- 各个工具自己的 `checkPermissions()` 只是插在统一骨架里的局部规则注入口，不是权限系统的总入口。
- `passthrough -> ask` 的最终收口意味着默认语义不是“没被拒绝就执行”，而是“没有被明确放行，就继续进入待决态”。

这一层还会反过来改变模型看见的能力边界。`src/tools.ts` 会在工具暴露给模型之前按 deny 规则过滤 built-in tools 和 MCP tools；如果命中 MCP server 级 deny，整个 server 下的工具都会从 prompt 里消失。所以权限机制影响的不只是“这次能不能执行”，还影响“下一轮模型还能不能提出这类工具调用”。

## 3. `ask` 在这个仓库里不是“弹出确认”，而是“继续进入后处理”

把请求判成 `ask` 之后，流程还没有结束。`hasPermissionsToUseTool()` 会继续对 ask 做后处理，决定它接下来是直接改写成 deny、被自动放行，还是进入审批端。

`dontAsk` 最能说明这一点。如果结果仍是 `ask`，而当前 mode 是 `dontAsk`，系统会直接把它改写成 `deny`。因此 `dontAsk` 的实现语义并不是“别显示对话框”，而是“凡是没有被预先放行的请求，一律不执行”。

auto mode 也不是一上来就越过整条权限链。现有实现会先保留那些不能被自动越过的 ask，再走 allowlist、classifier 和 denial tracking 相关逻辑；如果自动裁决失败，结果会继续被改写成 deny。再结合前面进入 auto mode 时会剥离危险 allow 规则，更稳妥的表述是：auto mode 在实现上是 ask 之后的一层自动裁决，而不是覆盖前序检查的总开关。

`shouldAvoidPermissionPrompts` 则说明 ask 不等于“保证有人审批”。在 async / headless agent 场景下，系统会注入这个标记，使 ask 仍可先尝试 hook 或 classifier，但如果自动路径没能收敛结果，就不会再进入交互式审批，而是直接拒绝。也就是说，在 Claude Code 当前实现里，ask 的真实含义更接近“需要进一步决策”，而不是“弹出一个等待用户确认的窗口”。

## 4. 审批层的核心职责不是再判权限，而是为同一个 `ask` 找到唯一决议端

只有 ask 经过前面的后处理仍未收敛，请求才会进入 `useCanUseTool()` 的审批分流阶段。这里最重要的实现点，不是哪个 UI 组件负责展示，而是系统怎样保证同一次请求最终只会被决议一次。

这一点由 `PermissionContext` 负责。`src/hooks/toolPermission/PermissionContext.ts` 里的 `createResolveOnce()` 提供了 `claim()` / `resolve()` 语义：谁先 claim 成功，谁就取得这次请求的最终决议权。这样一来，本地用户点击、hook 返回、classifier 自动批准、bridge 回调、swarm leader 回复即使并发竞争，也不会把同一个 tool request 推出多个互相冲突的结论。

这就是为什么审批层不能被理解成“一个弹窗队列”。它真正承担的是给统一的待决态收口。

在这个单次决议壳之上，`useCanUseTool()` 再按环境选择决议端：

- 如果 `awaitAutomatedChecksBeforeDialog` 打开，请求先走 `handleCoordinatorPermission()`，先等待 hook 和 classifier，只有仍然没有结果时才进入人工交互。
- 如果当前进程是 swarm worker，请求走 `handleSwarmWorkerPermission()`。worker 先尝试自动路径；仍需审批时，再通过 mailbox 把请求发给 leader，并等待 leader 回传结果。源码没有直接写设计理由，但从这个组织结构可以高可信地提炼出：多 agent 场景下，权限决策中心被上收到 leader，而不是分散在每个 worker 本地。
- 其余请求走 `handleInteractivePermission()`，被包装成 `ToolUseConfirm` 队列项，再接入本地用户操作、bridge 回调和 channel 回调。

这里还有一个关键细节：交互审批并不是脱离主链悬空等待。`interactiveHandler` 提供了 `recheckPermission()`，会再次调用 `hasPermissionsToUseTool()`。如果排队期间别的路径已经改写了权限上下文，这次 ask 可以直接撤销并转成 allow。换句话说，交互层只是 ask 的一个收口出口，不是脱离运行链另起的一套状态机。

remote 场景同样体现了这个复用思路。`RemoteSessionManager` 负责识别远端 `can_use_tool` 请求，`useRemoteSession()` 把它桥接成本地审批请求；如果本地没有对应工具，`remotePermissionBridge.ts` 会构造 synthetic assistant message 和最小 tool stub，让现有 `ToolUseConfirm` 流程继续工作。基于当前证据，更稳妥的结论是：remote 并没有单独再造一份权限状态机，而是复用本地 ask 分流、单次决议和结果回传通道。

## 5. 决议结果会回写权限上下文，所以这是一条闭环，而不是一次性确认

这套机制成立的关键，在于最终决议不会停留在“这次同不同意”，而会回写到后续判定继续读取的 `ToolPermissionContext`。

`PermissionContext.persistPermissions()` 会先调用 `persistPermissionUpdates()`，再用 `applyPermissionUpdates()` 改写当前 app state 里的 `toolPermissionContext`。回写内容不只包括 allow 规则，也包括 deny / ask 规则、mode 以及额外工作目录。只要某次批准附带 `PermissionUpdate[]`，它产生的就不只是“放过这一刀”，而往往是“重写后续整段会话的权限边界”。

这就把整条链闭合起来了：

1. 模型产出 `tool_use`，执行链先进入 `canUseTool`。
2. 统一权限骨架把请求压成 `allow`、`deny` 或 `ask`。
3. ask 再根据 mode、自动裁决逻辑和运行环境，流向自动收敛、leader、本地交互或 remote 桥接。
4. 最终决议及其附带的 `PermissionUpdate` 被写回当前权限上下文，并在支持的目标上持久化到 settings。
5. 被改写后的上下文会立即影响下一次 `hasPermissionsToUseTool()`，也会影响工具是否继续暴露给模型。

因此，`permissions` 在当前仓库里更准确的定义是“工具执行前的运行时决策闭环”。它把一次工具调用变成了一个先判定、再分流、再回写、再影响后续能力边界的循环，而不是在工具外面包了一层审批 UI。

## 6. 证据边界

当前 checkout 可以直接确认的是：

- 权限系统以 `ToolPermissionContext` 为核心状态，而不是一次性审批结果。
- 工具调用会先进入统一的 `canUseTool` / `hasPermissionsToUseTool()` 判定，再决定是否执行。
- `ask` 是统一待决态，之后还会被 mode、classifier、hook 和运行环境继续改写。
- 本地交互、coordinator、swarm、remote 虽然决议端不同，但复用的是同一类 ask 分流和单次决议结构。
- `PermissionUpdate` 会改写内存中的权限上下文，并在支持的目标上持久化到 settings。

当前 checkout 不能直接下结论的是：

- 不能把所有工具的 `checkPermissions()` 细节写成完整的安全规则综述；当前证据只足以稳定说明统一骨架和工具级插入点。
- 不能仅凭当前仓库断言线上或不同产品形态默认启用哪种 permission mode。
- auto mode、leader 审批、remote 交互样式各自更深的产品设计动机，源码没有直接写明，只能做受控提炼，不能写成已被仓库确认的事实。
