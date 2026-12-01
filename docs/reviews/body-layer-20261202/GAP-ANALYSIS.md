# 身体层模型与接口契约：AndroBody 源码差距评审

**评审日期：** 2026-12-02  
**源码基线：** `08cb4b3`（`main`），评审在 `dev` 分支。  
**对端材料：** `BODY-LAYER-MODEL.md`、`INTERFACE-CONTRACT.md`（2026-12-01 回传）。  
**状态：** 静态源码评审；未运行 Android，未执行工具，未调用真实模型。所有设备/运行时结论标 `NOT_RUN`。

## 1. 判定规则

本表只用三类判定：

| 判定 | 含义 |
|---|---|
| **已有** | 源码在契约要求的边界上实现了该保证，且有明确证据路径。 |
| **缺失** | 契约要求的保证没有统一实现；逐工具或逐路径的局部实现会在「差距/说明」中注明，但不据此判为已有。 |
| **需要新增接口** | 仅补字段或补一个工具不足以表达该保证；需要新的公共类型、接口或阶段通道。所有接口建议均为设计，未实现。 |

一个能力「在源码里存在」不等于「在当前设备可用」；一个权限「已授予」不等于「已经尝试」；一次派发「已被系统接受」不等于「业务完成」。这三条贯穿全文。

## 2. 结论摘要

AndroBody 的执行边界比契约要求的更成熟的部分集中在：

- 统一入口 `CapabilityBroker.invoke`，策略检查、审批、审批后复查、意图落盘、执行、回执落盘有明确顺序（`CapabilityBroker.kt:53-202`）。
- 意图先落盘再执行；落盘失败不执行（`CapabilityBroker.kt:75-82`）。
- 取消和未分类异常对副作用工具记 `UNKNOWN`，不自动重放（`CapabilityBroker.kt:133-142`、`:170-177`）。
- 重启把 `RUNNING` 读成 `UNKNOWN`（`ReceiptStore.kt:23-24`）。
- 恢复轮只允许读回执与运行追踪，且需用户显式解锁（`NativeAgent.kt:80-99`、`:182`、`:400`）。
- 网关按 epoch 整体撤销身份、轮换令牌、取消客户端（`AppGraph.kt:299-309`、`LocalGateway.kt:91`）。

与契约的主要差距集中在：

1. **回执不是分阶段契约。** `Outcome` 只有七个粗粒度值，没有 caller 可见的 `accepted`，也没有统一的 `dispatched / target-accepted / observed` 区分；`SUBMITTED` 被多个语义复用，`COMPLETED` 的完成边界逐工具不同（`Contracts.kt:12`）。
2. **证据在持久化时被削平。** `ReceiptStore` 只存 `id/requestId/caller/tool/status/time/evidence`，不存 `Receipt.data`（`ReceiptStore.kt:10-12`、`:33-37`）；`am_receipts_recent` 的快照又省略 `requestId` 和 `caller`（`ReceiptStore.kt:44-46`），恢复时难以把回执与请求对应。
3. **没有幂等键。** `Invocation` 没有 `idempotencyKey`（`Contracts.kt:24-31`）；`ToolTurnEngine` 只拒绝同一轮内重复的模型 call ID（`ToolTurnEngine.kt:119`），跨轮、跨会话、网关重试都没有去重。
4. **没有身体状态聚合。** 电池、网络、传感器、通知、录音、回执各自有快照或界面，但没有一个机器可读的 `body state` 统一表达器官清单、新鲜度、预算、未决动作和权限版本（`AppGraph.kt:237-267`、`BodyScreen.kt:202-331`）。
5. **没有按能力的四阶段证据账本。** `EvidenceKind` 和 `CapabilityFeasibility` 是事件级词汇（`TraceEvent.kt:15-21`），运行台可按 request/subsystem 查询（`DiagnosticStore.kt:127-138`），但没有「这项能力的理论可能/当前可行/真实尝试/结果证据」的聚合记录。
6. **能力声明不含权限、预期效果、读回谓词和预算。** `Capability` 只有名称、描述、参数 schema、effect、gatewayEligible、needsConfirmation（`Contracts.kt:14-22`）。平台权限、前台条件、读回方法都散落在各工具内部。
7. **同步工具读取路径没有逐次内容外发授权。** 通知读取返回正文、工作区读取返回文本，策略层只按「读取能力」审批；没有独立的「这次通知正文/文件内容可以发送给模型或网络」授权（`NotificationTools.kt:16-24`、`Workspace.kt:96-99`、`NativeApprovalRules.kt:15-27`）。自动通知摘要路径另有 `triggersEnabled / triggerCloudConsent / triggerPackages / routeFingerprint` 四项条件（`Preferences.kt:28-31`、`NoticeSummaryWorker.kt:30-51`、`RecordsScreen.kt:121`、`:134`、`:156-169`），但那是批量摘要的同意，不是逐工具读取授权。
8. **超时与取消共用同一路径。** TTS 的 45 秒 `withTimeout` 抛出 `CancellationException`，broker 按取消处理，turn 层日志记 `turn_cancelled`（`SpeechTool.kt:57`、`CapabilityBroker.kt:133-142`、`NativeAgent.kt:247-252`）；回执是 `UNKNOWN`，但 turn 的语义标签不够精确。

## 3. 三分类差距表

### 3.1 消息与身体状态

| # | 契约要求 | 判定 | 现有证据 | 差距 / 说明 |
|---|---|---|---|---|
| A1 | **sensor event / 采集事件**：事件标识、器官与通道、应用身份范围、序号或采集窗口、采集时间及钟域、接收时间、值与单位或受限引用、授权依据、质量、缺测原因 | **缺失**（有采集批次，无事件契约） | `SensorTool.kt:22-25` 定义 `am_sensor_snapshot`；`:34-81` 注册监听并按窗口收样本；`:88-98` 写工作区文件并读回 SHA-256；`:100` 上限 250 样本。样本含 `elapsedRealtimeNanos`、`values`、`accuracy`；记录含 `unit=m/s²`、`sensorName`、`requestedSeconds`、`observedAtEpochMs`。 | 这是一次有界批采集，不是可独立关联的事件流。缺事件 ID、器官/通道标识、授权依据、质量汇总、缺测原因、钟域标签。`elapsedRealtimeNanos` 与 `observedAtEpochMs` 混在同一记录中，未说明哪个是单调时钟、哪个是墙钟。 |
| A2 | **observation / 观测**：观测标识、原事件或外部读回引用、方法和版本、观测区间、观测谓词、结果、置信依据、误差或 `unknown`、关联动作 | **缺失**（逐工具返回 `data` + 自由文本 `evidence`） | `Contracts.kt:33-46` 的 `Receipt` 有 `data` 与 `evidence`；`Contracts.kt:48-53` 的 `ToolResult` 同形。各工具把读数放进 `data`，把边界写进 `evidence`。 | 没有统一的观测谓词、结果、置信/误差字段；`evidence` 是自然语言，不能机器比较。`Receipt.data` 在持久化时被丢弃（见 A5/B4）。 |
| A3 | **body state / 身体状态**：器官清单版本、各能力当前条件、最近可用观测及新鲜度、前后台、资源预算、权限版本、未决动作、状态截止时间 | **需要新增接口** | `AppGraph.kt:237-267` 注册 19 项工具；`BodyScreen.kt:202-331` 在界面上拼接能力、通知、录音、工作区状态；`ReceiptStore` 提供回执列表；`DiagnosticStore` 提供运行事件。 | 没有单一聚合对象，也没有器官清单版本、新鲜度截止、预算、权限版本、未决动作列表。界面能让人「看到一些状态」，但上层或 Agent 不能读取一份身体状态消息。 |
| A4 | **action intent / 动作意图**：请求身份、稳定幂等键、调用方及授权版本、目标身体/器官、动作、参数摘要与版本、预期效果及读回方法、截止时间、预算、允许中止阶段、可补偿范围 | **需要新增接口** | `Contracts.kt:24-31` 的 `Invocation` 有 `requestId`、`callId`、`principal`、`capability`、`arguments`、随机 `id`。`CapabilityBroker.kt:75-82` 在执行前落盘意图。 | 缺 `idempotencyKey`、`authorizationVersion`、`target/organ`、`expectedEffect`、`readback`、`deadline`、`budget`、`abortStages`、`compensation`。参数只以 `JSONObject` 存在，未持久化为摘要或版本。 |
| A5 | **receipt / 回执**：请求身份和意图版本、分阶段事件、报告者、时间、证据类型和引用、覆盖的效果、已知失败或未知原因、下一步允许的核对动作 | **缺失**（结构不足） | `Contracts.kt:33-46` 的 `Receipt` 有 `invocationId`、`requestId`、`capability`、`outcome`、`observedAt`、`data`、`evidence`。`ReceiptStore.kt:10-12` 持久化 `id/requestId/caller/tool/status/time/evidence`；`:33-37` 写回执；`:44-46` 给 Agent 的快照只含 `id/capability/status/observedAt/evidence`。 | 没有 `reporter`、阶段列表、证据类型、覆盖效果、结构化未知原因、读回引用。持久化丢弃 `data`；Agent 快照丢弃 `requestId` 和 `caller`。 |
| A6 | **契约版本**：每种消息带契约版本 | **缺失** | `Contracts.kt` 全文没有版本字段；`Receipt.toJson()`（`:42-46`）也没有。 | 无法在同一存储中区分不同契约版本的记录。P0 可只在文档层定义版本策略，P1 再落到类型。 |
| A7 | **时钟与新鲜度**：本机间隔用单调时钟；跨设备保留墙钟、时钟来源及误差；来源不能给出可信时点时写 `unknown` | **缺失**（逐字段部分存在） | 电池 `DeviceTools.kt:26-28` 含 `observedAtEpochMs`；网络 `:41-43` 不含时间；设备信息 `:31-33` 不含时间；传感器 `SensorTool.kt:47-48` 用 `elapsedRealtimeNanos`，记录又含 `observedAtEpochMs`；回执 `Contracts.kt:38` 用 `observedAt`（毫秒）；运行事件 `TraceEvent.kt:23-26` 同时有 `atMillis` 与 `elapsedMicros`。 | 没有统一的 `clockSource`、误差范围或 `expiresAt`；不同工具的时间字段不一致。跨设备时钟对齐尚未涉及（P2）。 |

### 3.2 能力声明、证据链与回执词表

| # | 契约要求 | 判定 | 现有证据 | 差距 / 说明 |
|---|---|---|---|---|
| B1 | **能力证据链**：理论可能、当前可行、真实尝试、结果证据；每一阶段单独记录，不自动填满下一阶段 | **缺失**（事件级词汇已有，能力级账本缺失） | `TraceEvent.kt:15-21` 定义 `EvidenceKind`（THEORETICAL、STATIC_CANDIDATE、IMPLEMENTATION、PREFLIGHT、AGENT_REQUEST、ACTUAL_ATTEMPT、PLATFORM_RESPONSE、RESULT、RECOVERY）与 `CapabilityFeasibility`（含 NOT_ASSESSED、NOT_TESTED、AVAILABLE、NEEDS_PERMISSION、BLOCKED_OBSERVED 等）。`CapabilityBroker.kt:25-32`、`:61-63`、`:70-73`、`:121-124`、`:194-200` 记录事件级证据。`DiagnosticStore.kt:127-138` 可按 request/subsystem 查询。 | 这些是**事件**的属性，不是**能力**的当前档案。没有按能力聚合「最后一次已知可行性、最后一次真实尝试、最后结果证据、未测项」。`am_runtime_trace_read` 只能按 request/subsystem 读，不能按 capability 读。 |
| B2 | **当前可行**：同一身份、设备范围、适配器、此时权限、资源及目标条件 | **缺失** | `CapabilityBroker.kt:20-34` 的 `visibleTo` 只按 `PermissionPolicy.denial` 和 `gatewayEligible` 过滤；`AppGraph.kt:268-280` 的策略只检查本机偏好、网关 epoch、网关 scope、EVENT 禁用；Android 权限、前台条件、监听连接、传感器/TTS 引擎都在各工具内部检查（`DeviceTools.kt:48-51`、`NotificationTools.kt:26-29`、`AudioRecordingController.kt:49-50`）。`BodyScreen.kt:202` 列出的是 `registry.capabilities`，不是当前可行集合。 | 结果是：模型可能被广告一项当前必然因 `NEEDS_GRANT` 失败的工具；界面列表也不区分「已注册」「当前可用」「曾尝试」「观测成功」。这与路线图第 2 阶段的目标直接相关，但当前未实现。 |
| B3 | **同一动作的回执词表**：`accepted / dispatched / target-accepted / observed / failed / unknown`，并允许跳过无法观测的中间状态且注明缺口 | **需要新增接口** | `Contracts.kt:12` 的 `Outcome` 只有 `COMPLETED / SUBMITTED / DENIED / UNSUPPORTED / CANCELLED / UNKNOWN / FAILED`。`DeviceTools.kt:62-63` 用 `COMPLETED`（读回通知存在）或 `SUBMITTED`（未读回）；`AppGraph.kt:264` 用 `SUBMITTED` 表示已向宿主提交；`AudioRecordingController.kt:113-114` 用 `SUBMITTED` 表示停止正在收尾；`SpeechTool.kt:104-106` 用 `COMPLETED` 表示引擎报告 `onDone`；`AudioRecordingController.kt:159-162` 用 `COMPLETED` 表示 `MediaRecorder.start` 返回。 | `SUBMITTED` 至少覆盖「已交给系统」「已提交宿主」「停止进行中」三种语义；`COMPLETED` 的完成边界逐工具不同。没有 caller 可见的 `accepted`，也没有统一的 `target-accepted` 与 `observed` 区分。这正是契约 `INTERFACE-CONTRACT.md` §2 要求的词表。 |
| B4 | **业务结果与预期效果判定**：工具自报业务结果可和任一阶段并列；预期效果取「满足/不满足/部分满足/unknown」，逐条关联证据 | **缺失** | `ToolResult`/`Receipt` 只有 `outcome + data + evidence`（`Contracts.kt:33-53`）。`Receipt.data` 不持久化（`ReceiptStore.kt:33-37`）。 | 没有独立的业务结果字段，也没有预期效果判定。对「通知已发布」与「用户看见」、「TTS 引擎完成」与「人听到」、「文件字节存在」与「本次写入归因」无法在类型层并列表述。 |
| B5 | **能力声明**：器官/通道、权限、预期效果、读回方法、幂等、预算、版本 | **需要新增接口** | `Contracts.kt:14-22` 的 `Capability` 只有 `name/title/description/parameters/effect/gatewayEligible/needsConfirmation`。权限、前台、读回、预算都在工具实现里。 | 适配器作者无法在声明处完整说明「这项能力需要什么、预期什么、怎么读回、失败在哪一步」。broker 也无法据此统一检查。 |
| B6 | **开放世界能力目录**：理论可能的能力项可被查询、保留为未实现/未测状态 | **缺失** | `Contracts.kt:88-96` 的 `ToolRegistry` 只登记已实现工具；`CapabilityBroker.kt:37-51` 对未登记 `am_*` 请求记录 `NOT_IMPLEMENTED`（只记录，不抛错）；`ToolTurnEngine.kt:99-105` 抛 403 `UNADVERTISED_CAPABILITY` 并拒绝执行；`README.md:38` 把通用 Intent、Shell/PTY、MCP/IPC 等列为未实现。 | 系统不会把「理论可能」误报为可用，这一点是好的；但没有可查询的能力目录条目，也没有「理论可能/当前不可行/未实现」的持久记录。路线图第 2 阶段仍未实现。 |

### 3.3 授权、去重、撤销与恢复

| # | 契约要求 | 判定 | 现有证据 | 差距 / 说明 |
|---|---|---|---|---|
| C1 | **四项同时有效**：应用身份、平台当前许可或特殊访问、用户对用途/数据/目标/时长的委托、适配器与资源条件 | **缺失**（分散在策略与各工具内部） | `AppGraph.kt:268-280` 检查 `Origin`、本机偏好、网关 epoch、网关 scope；`DeviceTools.kt:48-51` 检查 `POST_NOTIFICATIONS` 与通知开关；`NotificationTools.kt:26-29` 检查通知访问与监听连接；`AudioRecordingController.kt:49-50` 检查 `RECORD_AUDIO`；`AudioRecordingTools.kt:26` 检查前台可见。 | 四项没有统一声明和统一检查点。一个工具可以忘记检查平台权限或前台条件；broker 也不会在广告能力时知道它当前缺哪一项。`NEEDS_GRANT` 等条件最终还被 broker 记成 `FAILED`（见 D2）。 |
| C2 | **派发之前再次核对**：接单后发生撤权、切后台、目标变化或预算耗尽，记停止原因 | **缺失**（仅审批后策略复查） | `CapabilityBroker.kt:75-82` 先 `journal.begin`；`:85-93` 首次策略检查；`:96-104` 审批；`:110-118` 审批后再次 `policy.denial`；`:120-129` 才进入 `tool.execute`。`AppGraph.kt:268-280` 的策略不含 `uiVisible`、目标或预算。 | 审批后复查策略、先落盘再执行是已有子路径；但契约要求的切后台、目标变化、预算耗尽没有统一复查，平台权限与前台条件仍由各工具自行检查（`AudioRecordingTools.kt:26`、`AppGraph.kt:261`）。不能判为完整的「已有」。 |
| C3 | **授权撤销后阻止新的采集/派发；在途动作继续按原请求对账** | **缺失**（有部分路径） | 本机逐项 DENY 在下一次 `invoke` 生效（`NativeApprovalRules.kt:9-13`、`CapabilityBroker.kt:85-93`）；网关移除 scope 会 `cancelClients()`（`AppGraph.kt:305-309`）；网关 epoch 轮换会停止网关、轮换令牌、`approvals.denyAll()`（`AppGraph.kt:299-304`）；通知监听断开时取消 WorkManager（`NoticeListener.kt:30-40`）。 | 没有监听 Android 权限变化的观察者；长时传感器采集、录音、TTS 在途时撤权会发生什么，取决于系统是否杀进程或工具是否在下一次调用时才发现。代码没有「撤权时点、最后可知阶段、待查结果」的统一记录。该行为标 `NOT_RUN`，需真机验证。 |
| C4 | **同一意图一个动作**：同一幂等键、目标及相同参数版本的重复提交只返回既有记录；同键异参记冲突；跨设备接管只能读进度 | **需要新增接口** | `Contracts.kt:24-31` 没有幂等键；`ToolTurnEngine.kt:119` 只拒绝同一轮内重复的模型 call ID；`:124-129` 每次调用生成新的 `Invocation`，`invocation.id` 随机。`Workspace` 的 `expectedSha256`（`Workspace.kt:35-52`、`:53-63`）和录音删除的 `expectedSha256`（`AudioRecordingTools.kt:49-61`）是乐观并发前置条件，不是请求去重。 | 模型换一个 call ID 重试、网关客户端重发同一 HTTP 请求、进程重启后用户再点一次，都会生成新的 invocation。幂等键不能证明目标支持去重；同样，当前也没有「同键同参返回既有记录」的能力。 |
| C5 | **检查点最少携带**：最后事件序号、请求与阶段、仅可访问的证据引用、读回条件、最后权限及器官版本、在途动作、到期预算 | **缺失**（部分字段已有） | `NativeAgent.kt:383-397` 持久化 `schema/running/mayHaveDeviceEffects/unresolvedRequestId/protocol/history/contextBudget/entries`；`NativeSessionStore.kt:20-29` 的 `NativeSessionSnapshot` 含 `wasRunning/interrupted/unresolvedRequestId`。`ReceiptStore` 的 `RUNNING` 行含 `id/requestId/caller/tool/time`。 | 缺最后事件序号、回执 ID 列表、证据引用、读回条件、权限/器官版本、在途动作列表、到期预算。恢复时只能看到「可能有效果」和「未决请求 ID」，不能直接知道该读回哪个对象、用什么谓词。 |
| C6 | **未知结果不自动重放**：恢复只读对账；未决效果不自动重放；取消、撤销未来授权与补偿分别处理 | **已有** | `NativeAgent.kt:80-99` 的恢复轮只允许 `am_receipts_recent` 与 `am_runtime_trace_read`（`:400`）；`:108` 阻止待核对会话直接发送普通任务；`:182` 施加 `RECOVERY_TOOL_NAMES`；`:86-99` 需用户 `acknowledgeRecovery` 才解锁。`ReceiptStore.kt:23-24` 把重启后的 `RUNNING` 读成 `UNKNOWN`。`ToolTurnEngine.kt:119` 拒绝同轮重复 call ID。 | 这是当前实现最接近契约的部分。缺口在于恢复工具本身的信息量：`am_receipts_recent` 的快照不含 `requestId`（`ReceiptStore.kt:44-46`），使「按原请求对账」变弱；`am_runtime_trace_read` 可以按 requestId 查，但需要用户或模型已知 requestId。 |
| C7 | **取消与超时分开**：超时只结束本次等待；除非证据证明未派发，否则不能重分类为「从未执行」 | **缺失**（共用 `CancellationException` 路径） | `SpeechTool.kt:57` 用 `withTimeout(45_000)`；超时抛 `TimeoutCancellationException`。`CapabilityBroker.kt:133-142` 捕获 `CancellationException`，副作用工具记 `UNKNOWN`，然后重新抛出。`NativeAgent.kt:247-252` 记 `turn_cancelled` 并调用 `failTurn`。 | 回执是 `UNKNOWN`（安全），但 turn 层把超时和用户取消写成同一类 `CANCELLED`；没有独立的 `TIMEOUT` 阶段或原因码。对「已派发但未收到引擎完成」的 TTS，用户看到的文案可能只是「已取消」。 |
| C8 | **审批超时**：无回答不等于拒绝；未派发则保持未执行 | **缺失**（并列为 `DENIED`） | `ApprovalQueue.kt:15-27` 的 `approve` 在 60 秒后返回 `false`；`CapabilityBroker.kt:100-104` 返回 `Outcome.DENIED`，证据「本次操作未获确认」。 | 没有「审批过期/未回答」的独立结果。由于没有派发，安全性没有问题；但回执词表把「用户拒绝」和「无人回答」合并，削弱了后续审计与提醒。 |
| C9 | **主体模型**：调用方、执行应用身份、OS 能力、用户委托分开记录 | **缺失**（主体枚举已有，执行应用身份未单列） | `Contracts.kt:9` 的 `Origin` 有 NATIVE/GATEWAY/EVENT/USER；`Principal(id, origin)`。`AppGraph.kt:270` 对 EVENT 全拒绝；`:272` 本机按偏好；`:273-275` 网关按 epoch/scope；`:276` 其余放行（包括 USER）。`BodyScreen.kt:192-193` 用 `Principal("native:user", Origin.USER)` 直接调用电池探测。 | `Origin.USER` 绕过逐项 DENY 和网关 scope；当前只用于只读电池探测。没有「发起方」与「执行应用身份」的分离字段；没有授权版本。P0 应把这条写成明确设计问题，而不是默默接受。 |
| C10 | **网关调用方身份**：每个客户端可识别、可单独撤销 | **缺失**（单一共享令牌/单一 principal） | `LocalGateway.kt:47` 取 `credentials.token()`；`:109` 比较同一个 token；`:124` 所有客户端共用 `Principal("local-client:${gatewayEpoch}", GATEWAY)`。`Preferences.kt:143-155` 只有一个 gateway token。`AppGraph.kt:299-304` 轮换 epoch 会撤销**所有**客户端。 | 没有逐客户端身份、逐客户端 scope 或逐客户端撤销。对于「一个本机客户端」的当前定位可能足够，但与契约的「调用方身份范围」不完全一致。P0 记录为身份模型缺口，P2 再决定是否引入多客户端。 |
| C11 | **内容外发授权**：读取通知/文件与发送给模型或网络分别判定 | **缺失**（同步工具路径没有逐次外发同意；事件摘要路径已有批量同意） | `NotificationTools.kt:16-24` 的 `am_notifications_recent` 返回标题和正文，`needsConfirmation=false`，`gatewayEligible=false`；`Workspace.kt:96-99` 的读取返回文本，`READ_WORKSPACE`；`NativeApprovalRules.kt:15-27` 在 `ASK_SENSITIVE` 下只对 `needsConfirmation` 询问，`ALLOW_READS` 还会自动允许只读。自动通知摘要路径另有 `triggersEnabled`、`triggerCloudConsent`、`triggerPackages`、`routeFingerprint`（`Preferences.kt:28-31`、`NoticeSummaryWorker.kt:30-51`、`RecordsScreen.kt:121`、`:134`、`:156-169`）。 | 工具一旦被模型调用，内容就进入模型上下文。同步工具路径依赖用户对模型配置的整体信任和工具描述，没有逐次「通知正文/文件内容可外发」授权。事件摘要路径的批量同意不能替代逐工具读取授权；两者应分别记录。对端契约 §3.1 要求分别判定读取、发布、录音、导出；本条应作为 P0 的明确缺口，P1 再决定授权入口。 |
| C12 | **所有副作用都进入回执账本**：界面直连动作与工具调用使用同一证据路径 | **缺失**（界面直连绕过 broker） | `BodyScreen.kt:426-433` 保存工作区文件、`:441-445` 删除文件、`:267-282` 录音开始/停止、`:358-360` 导出准备、`:123` 导出执行；这些调用 `graph.workspace` / `graph.audioRecording` / `graph.documents`，不经过 `CapabilityBroker.invoke`，因此没有 `ReceiptStore` 回执、审批或策略复查。 | 这些动作仍受 Android 权限、`expectedSha256`、读回和录音状态机约束；但回执账本只覆盖 19 个 `am_*` 工具。P0 的权限矩阵与回执账本必须声明这个范围，否则读者会以为所有副作用都被审计。 |

### 3.4 频控、留存、降级

| # | 契约要求 | 判定 | 现有证据 | 差距 / 说明 |
|---|---|---|---|---|
| D1 | **预算**：允许的运行环境、采样/传输预算、网络要求、截止时间、用户可见状态 | **缺失**（硬编码上限，非请求字段） | 录音默认 1800 秒、最大 3600 秒（`AudioRecordingController.kt:221-229`）；传感器 1–10 秒（`SensorTool.kt:24-25`）、250 样本（`:100`）；工作区 256 KiB（`Workspace.kt:79`）；通知收件箱 100 条、Agent 50 条（`NotificationInbox.kt:82-83`）；回执 200 条（`ReceiptStore.kt:47`）；运行日志 6 个 1 MiB 文件、内存 1200 条（`DiagnosticStore.kt:178-190`）；网关并发 2（`LocalGateway.kt:36`）。 | 这些是适配器级常量，不是 action intent 的预算字段。没有「本次允许的采样率/时长/电量代价/网络条件/截止时间」的表达，也没有在预算耗尽时统一降级。 |
| D2 | **条件不足与执行失败分开**：权限不足、没有样本、目标明确失败、结果不明分别记录 | **缺失**（回执层混用 `FAILED`） | `CapabilityBroker.kt:143-153` 把所有 `BodyFailure` 记成 `Outcome.FAILED`，仅把 `NEEDS_GRANT` 在运行日志里映射为 `NEEDS_PERMISSION`；`FOREGROUND_REQUIRED`（`AudioRecordingTools.kt:26`、`AppGraph.kt:261`）与 `LISTENER_NOT_CONNECTED`（`NotificationTools.kt:29`）也都走 `FAILED`。`UNSUPPORTED` 用于缺硬件/TTS 引擎（`SensorTool.kt:32`、`SpeechTool.kt:43-48`）。 | 「权限不足」「需要前台」「监听未连接」是条件不足，不是执行失败；把它们记成 `FAILED` 会削弱审计和用户提示。这是回执词表最直接的缺口之一。 |
| D3 | **留存与最小化**：默认只回元数据和受控引用，普通日志不携正文；到期停止采集并按约处理留存 | **缺失**（最小化/加密已有，时间到期与留存处置缺失） | `ReceiptStore.kt:10-12` 只存审计元数据；`RuntimeEventLogger.kt:69-82` 过滤敏感键并截断；`DiagnosticStore.kt:127-138` 的 Agent 投影再次过滤敏感字段；通知正文在加密收件箱（`NotificationInbox.kt:23-87`）；录音文件在应用私有目录，工具只回元数据和路径（`AudioRecordingTools.kt:37-48`）；`EncryptedStore.kt:17-64` 用 Android Keystore AES-GCM。但通知与录音只有计数上限（`NotificationInbox.kt:45`、`:65`、`:82`；`AudioRecordingStore.kt:180`、`:276`），没有时间到期或到期清理；录音的自动停止是单次采集上限（`AudioRecordingService.kt:129-132`），不是留存期限。 | 最小化、加密和日志脱敏是当前强项；契约要求的「保留期限、到期停止采集、按约处理留存物」没有实现。P0 应把「已有最小化」与「缺失到期/处置」分开记录，不能整条判为已有。 |
| D4 | **降级与空样本**：到上限或失去条件时降频/暂停并记原因与空窗；空窗、权限拒绝、没有事件分别记录，不能替代数值零 | **缺失**（逐工具不一致） | 传感器零样本返回 `UNSUPPORTED`「可能缺硬件或当前执行条件不允许。没有生成伪零值」（`SensorTool.kt:82-87`）；通知读取零行返回 `COMPLETED`，带 `retainedCount/returnedCount`（`NotificationTools.kt:36-50`）；电池缺失字段用 `null`，但 `charging` 是布尔值（`DeviceTools.kt:26-28`）；网络无活动网络时 `active=false`、transports 空（`DeviceTools.kt:41-43`）。 | 「没有样本」「没有事件」「没有权限」「没有硬件」在不同工具里有不同表达；`Outcome.COMPLETED` 可能被读成「确实没有通知」。需要统一的 `no_sample / unknown` 原因，而不是让每个工具自由选择。 |
| D5 | **队列与多设备**：队列上限、按器官并发上限、动作归属身体、积压时优先合并可替代状态 | **缺失**（单设备；网关有并发上限） | `LocalGateway.kt:36` 用 `Semaphore(2)`，超限返回 503 BUSY；`AudioRecordingController` 有单录音状态机（`:53-54`）；没有跨设备。 | 单设备内没有按器官的并发上限或动作归属字段；跨设备身体是 P2，当前明确未实现。网关的 503 BUSY 是已有降级路径。 |

### 3.5 ACA 映射与理论边界

| # | 契约要求 | 判定 | 现有证据 | 差距 / 说明 |
|---|---|---|---|---|
| E1 | `s`、`ΔG`、认知层 `T` 只作设计映射，标 `inference`，不冒充理论原话 | **已有**（文档边界；上层 ACA 映射不属于身体层） | 本仓库没有感觉层/认知层实现；`BODY-LAYER-MODEL.md` 与 `RESEARCH.md` 已把符号映射标为推断。运行日志里的 `feasibility`、`evidenceKind` 不是 `ΔG` 或 `T`；`README.md:15` 与 `ARCHITECTURE.md:15-31` 把 AndroBody 定义为能力层。 | 身体层没有宣称感觉/认知/效价，边界成立。`s/ΔG/T` 的上层映射是另一项研究，不应算作身体层缺失；若未来要做，另立研究评审。 |
| E2 | **身体 ≠ 心智**：身体层不宣称感觉、认知、效价 | **已有**（文档边界） | `README.md:15` 把 AndroBody 定义为「Android 原生 Agent 与能力层」；`README.md:34` 区分权限开关与实际调用；`ARCHITECTURE.md:15-31` 描述能力、回执、持久化与规划边界，没有宣称感觉/认知。 | 文档边界清楚。缺口是能力目录还没有把「身体层能力」与「上层感觉/认知研究」分开标注；P0 的差距表可以作为这个标注的起点。 |
| E3 | 与 ESP32 硬件身体的共性/差异 | **缺失**（文档有对照，代码无跨设备） | `ANDROBODY-MAPPING.md` 有逐项对照；本仓库没有跨设备、时钟对齐、身体图式或电机控制代码。 | 跨设备身体是 P2；当前不应承诺。P0 只记录「手机与 ESP32 共用请求—观测—证据语义，分别保留权限与电源模型」。 |

## 4. 需要新增的接口（设计建议，未实现）

以下是为满足契约而**可能需要**的接口形状，仅供 P0 评审与 P1 设计参考。它们不是当前代码，也不代表已获采纳。每项都标注了它解决的差距编号。

| 建议 | 最小形状 | 解决的差距 | 备注 |
|---|---|---|---|
| `BodyCapabilityDeclaration` | 在现有 `Capability` 上增加 `organ/channel`、`declaredPermissions`、`effectBoundary`、`expectedEffect`、`readback`、`idempotency`、`budget`、`contractVersion` | A3、B2、B5、C1、D1 | 声明只描述适配器意图；实际权限仍须在调用时检查。 |
| `BodyActionIntent` | 在 `Invocation` 上增加 `idempotencyKey`、`authorizationVersion`、`target`、`expectedEffect`、`readback`、`deadline`、`budget`、`abortStages`、`compensation` | A4、C4、C5 | 幂等键不能证明目标支持去重；重复提交只返回既有记录，同键异参记冲突。 |
| `ReceiptStage` + `StageSink` | 工具可在执行中发出 `accepted / dispatched / target-accepted / observed / failed / unknown`，每条带 `reporter`、`at`、`evidenceKind`、`evidenceRef`、`coveredEffect`、`unknownReason` | A5、B3、B4、C7、C8 | 现有 `BodyTool.execute` 只返回一个 `ToolResult`（`Contracts.kt:71-74`），无法表达阶段；需要新的执行句柄或回调。 |
| `BodyStateSnapshot` | 器官清单版本、各能力当前条件、最近观测及 `expiresAt`、前后台、预算、权限版本、未决动作、状态截止时间 | A3、A7、B2 | 可以是只读 provider，不必是工具；先做文档/界面投影，P2 再做持续状态。 |
| `CapabilityLedger` | 每项能力的理论可能、当前可行、真实尝试、结果证据，带来源与时点；可按能力查询 | B1、B2、B6 | 现有 `EvidenceKind`/`CapabilityFeasibility` 可作为事件输入；需要聚合与查询，不是新日志系统。 |
| `StructuredDenial` | `code / subject / permission / authorizationVersion / stage / retryable / safeDetail` | C1、D2、C8 | 把 `NEEDS_GRANT`、`FOREGROUND_REQUIRED`、`LISTENER_NOT_CONNECTED`、`POLICY_DENIED`、`USER_DENIED`、审批过期分开。 |
| `ReceiptJournal.stage()` + 持久化投影 | 在 `begin/finish` 之外增加阶段追加；持久化允许列表内的 `data` 字段、`requestId`、`caller`、`evidenceRef` | A5、B4、C6 | 当前 `ReceiptStore` 只存文本证据；`am_receipts_recent` 快照还缺 `requestId`。 |
| `ContentEgressPolicy` | 读取授权与模型/网络外发授权分开；每项能力声明 `egress` 类型与最小范围 | C11 | 不改变现有系统权限；只增加「这次内容是否可以离开本机」的独立判定。 |
| `ClockRef` | `observedAt`、`clockSource`、`uncertainty`、`expiresAt` | A7 | 本机单调时钟与墙钟分开；跨设备时保留误差。 |

**接口设计注意：**

- 这些接口只有在 P1 获得用户明确授权后才进入实现。P0 不新增工具、不新增权限、不启动持续采集。
- `BodyStateSnapshot` 与 `CapabilityLedger` 可以先作为只读投影，数据来自现有 `ReceiptStore`、`DiagnosticStore`、`Preferences`、`NotificationInbox`、`AudioRecordingStore`；不需要新的传感器或系统权限。
- `ReceiptStage` 不应把「工具自报完成」升格为 `observed`；`observed` 必须有独立读回或经同意的人工观察。
- `ContentEgressPolicy` 不是「跳过授权」的开关；它是把已有的读取授权与外发授权分开，符合对端契约 §3.1 和本项目「普通日志不携正文」的既有边界。

## 5. P0 明确不做

- 不实现上述任何接口；不改 `Contracts.kt`、`CapabilityBroker.kt`、`ReceiptStore.kt` 或任何 Kotlin 文件。
- 不新增工具、不新增系统权限、不申请通知/麦克风/悬浮窗权限。
- 不启动持续采样、前台服务或跨设备发现。
- 不把对端契约直接采纳为产品承诺；本评审只记录差距与建议，采纳与否由用户决定。
- 不把静态源码判断写成「真机可用」或「系统阻止」。所有设备行为标 `NOT_RUN`。

## 6. NOT_RUN

| 项目 | 状态 | 说明 |
|---|---|---|
| Android instrumentation / 真机测试 | `NOT_RUN` | 未连接设备，未运行 `androidTest`。 |
| 真实模型调用与计费 | `NOT_RUN` | 未配置或调用真实模型。 |
| 通知读取、通知发布、录音、TTS 的实际设备行为 | `NOT_RUN` | 只读源码；权限、厂商差异、音频路由、听感均未验证。 |
| ARM64 runtime / 双身份构建 | `NOT_RUN` | 未运行 Gradle 或安装 APK。 |
| 前台服务在后台限制、省电模式、撤权后的行为 | `NOT_RUN` | 需要真机与系统版本组合。 |
| 跨设备时钟对齐、身体图式、ESP32 联调 | `NOT_RUN` | 当前代码没有跨设备实现。 |
| 用户对通知正文/文件内容外发的独立同意 | `NOT_RUN` | 代码中没有该授权入口；需产品决策。 |
