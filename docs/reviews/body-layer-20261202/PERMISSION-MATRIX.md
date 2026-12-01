# AndroBody 能力权限矩阵（源码静态盘点）

**评审日期：** 2026-12-02  
**源码基线：** `08cb4b3`（`main`），评审在 `dev` 分支。  
**状态：** 只读源码；没有在真机或模拟器上运行。表中「实测」一栏统一为 `NOT_RUN`。  
**用途：** 给 P0 只读身体影子提供逐能力的权限、审批、网关范围、前台条件、撤权与读回基线；不是产品能力声明。

## 1. 口径

- **声明**：源码中 `Capability` 的字段（`core/Contracts.kt:14-22`）与注册位置（`AppGraph.kt:237-267`）。
- **系统授权**：Android 运行时权限、特殊应用访问、系统设置授权，或应用私有存储边界。
- **本机审批**：`NativeApprovalRules`（`core/NativeApprovalRules.kt:8-28`）与全局模式 `ASK_SENSITIVE / ALLOW_READS / ALLOW_ALL`（`config/Preferences.kt:17-35`）。
- **网关**：`gatewayEligible` + `gatewayScopes` + `gatewayEpoch`（`AppGraph.kt:268-280`、`:299-309`、`gateway/LocalGateway.kt:93-124`）。
- **独立读回**：是否有第二条观察路径确认效果；「工具自报」不算独立观察。
- **实测**：本次未运行任何设备路径，全部 `NOT_RUN`。

## 2. 清单权限

来源：`android/native-app/src/main/AndroidManifest.xml:4-17`、`:20-44`。

| 权限 / 声明 | 类型 | 当前用途 | 备注 |
|---|---|---|---|
| `INTERNET` | 普通权限 | 模型 HTTP、本机网关 | 网关只绑定 `127.0.0.1`（`LocalGateway.kt:21-23`、`:49`）。 |
| `ACCESS_NETWORK_STATE` | 普通权限 | `am_network_snapshot` | 只读当前网络能力，不做扫描或抓包。 |
| `POST_NOTIFICATIONS` | 运行时权限（API 33+） | `am_notification_post` | Android 13 以下不需要；代码按 `Build.VERSION.SDK_INT >= 33` 检查（`DeviceTools.kt:48`）。 |
| `FOREGROUND_SERVICE` | 普通权限 | 网关、悬浮窗、录音前台服务 | `GatewayService`、`OverlayService`、`AudioRecordingService`。 |
| `FOREGROUND_SERVICE_SPECIAL_USE` | 普通权限 | 网关、悬浮窗 | 清单声明了 `specialUse` 与 subtype。 |
| `SYSTEM_ALERT_WINDOW` | 特殊应用访问 | 悬浮助手 | 不是运行时权限；由系统设置授予，代码用 `Settings.canDrawOverlays` 检查（`BodyScreen.kt:242`）。 |
| `RECORD_AUDIO` | 运行时权限 | 录音 | 前台服务类型 `microphone`；开始前检查（`AudioRecordingController.kt:49-50`）。 |
| `FOREGROUND_SERVICE_MICROPHONE` | 普通权限 | 录音前台服务 | Android 14+ 前台服务类型要求。 |
| `MIGRATION_EXPORT` | 自定义签名权限 | 旧包迁移导出 provider | 与身体层能力无关，列出以免遗漏。 |
| `BIND_NOTIFICATION_LISTENER_SERVICE` | 系统绑定权限 | `NoticeListener` | 服务 `exported=true`，但只有系统持有该绑定权限；用户还需在系统设置中开启通知访问（`NotificationInbox.kt:89-95`）。 |
| `uses-feature android.hardware.microphone required=false` | 特性声明 | 允许无麦克风设备安装 | 录音在缺硬件时应在运行时失败，未实测。 |
| `queries TTS_SERVICE` | 包可见性 | TTS 引擎发现 | Android 11+ 包可见性要求。 |

没有声明 `READ_EXTERNAL_STORAGE`、`WRITE_EXTERNAL_STORAGE`、`MANAGE_EXTERNAL_STORAGE`。工作区是应用私有目录；对系统文件选择器的导入/导出走 SAF，由用户在界面中选择目标（`DocumentExchange.kt:30-88`、`BodyScreen.kt:91-128`）。

## 3. 能力声明总表（19 项）

来源：`AppGraph.kt:237-267`；各工具定义行见最后一列。

| # | 能力 | 主要作用 | `effect` | 网关开放 | 需确认 | 定义锚点 |
|---|---|---|---|---|---|---|
| 1 | `am_battery_snapshot` | 电池/充电状态 | READ_DEVICE | 是 | 否 | `body/DeviceTools.kt:21-29` |
| 2 | `am_device_info` | API、ABI、本应用 UID | READ_DEVICE | 是 | 否 | `body/DeviceTools.kt:30-34` |
| 3 | `am_network_snapshot` | 活动网络与系统验证状态 | READ_DEVICE | 是 | 否 | `body/DeviceTools.kt:35-44` |
| 4 | `am_notification_post` | 发布本应用通知 | USER_VISIBLE | 否 | 是 | `body/DeviceTools.kt:45-64` |
| 5 | `am_notifications_recent` | 读取活动/近期通知 | READ_DEVICE | 否 | 否 | `body/NotificationTools.kt:14-51` |
| 6 | `am_audio_recording_start` | 开始限时麦克风录音 | USER_VISIBLE | 否 | 是 | `body/AudioRecordingTools.kt:18-28` |
| 7 | `am_audio_recording_stop` | 停止并核对录音文件 | CONTROL | 否 | 否 | `body/AudioRecordingTools.kt:29-36` |
| 8 | `am_audio_recordings_list` | 列出录音元数据 | READ_WORKSPACE | 否 | 否 | `body/AudioRecordingTools.kt:37-48` |
| 9 | `am_audio_recording_delete` | 按 SHA-256 删除录音 | CONTROL | 否 | 是 | `body/AudioRecordingTools.kt:49-61` |
| 10 | `am_sensor_snapshot` | 1–10 秒加速度采样并写入工作区 | WRITE_WORKSPACE | 是 | 否 | `body/SensorTool.kt:22-100` |
| 11 | `am_tts_speak` | 本机 TTS 朗读 | USER_VISIBLE | 否 | 是 | `body/SpeechTool.kt:19-111` |
| 12 | `am_workspace_list` | 列出私有工作区文件 | READ_WORKSPACE | 是 | 否 | `body/Workspace.kt:93-95` |
| 13 | `am_workspace_read` | 读取工作区文本与 SHA-256 | READ_WORKSPACE | 是 | 否 | `body/Workspace.kt:96-99` |
| 14 | `am_workspace_write` | 写工作区文本；已存在需 expectedSha256 | WRITE_WORKSPACE | 否 | 是 | `body/Workspace.kt:100-105` |
| 15 | `am_workspace_delete` | 按 SHA-256 删除工作区文本 | WRITE_WORKSPACE | 否 | 是 | `body/Workspace.kt:106-112` |
| 16 | `am_runtime_trace_read` | 读取有界运行追踪 | READ_DEVICE | 否 | 是 | `AppGraph.kt:240-250` |
| 17 | `am_receipts_recent` | 读取有界回执元数据 | READ_DEVICE | 否 | 否 | `AppGraph.kt:251-253` |
| 18 | `am_gateway_status` | 读取网关状态与计数 | READ_DEVICE | 是 | 否 | `AppGraph.kt:254-258` |
| 19 | `am_gateway_set_enabled` | 请求启停本机网关 | CONTROL | 否 | 是 | `AppGraph.kt:259-265` |

补充：`OverlayService`（悬浮助手）不是工具，没有 `am_` 能力；它由 `BodyScreen` 的开关控制，需要 `SYSTEM_ALERT_WINDOW` 与前台服务（`ui/OverlayService.kt`、`BodyScreen.kt:237-249`）。

### 3.1 范围声明

本矩阵只覆盖 19 个注册的 `am_*` 工具。`BodyScreen` 的界面直连动作——工作区保存/删除（`BodyScreen.kt:426-433`、`:441-445`）、录音开始/停止（`:267-282`）、SAF 导出准备/执行（`:358-360`、`:123`）——直接调用 `Workspace`、`AudioRecordingController`、`DocumentExchange`，不经过 `CapabilityBroker`，因此不在 `ReceiptStore` 回执账本内，也不受本机逐项审批和网关 scope 约束。它们仍受 Android 权限、`expectedSha256`、读回和录音状态机约束，但「权限矩阵覆盖全部副作用」这个说法不成立。P0 必须保留这个范围声明。

## 4. 授权、条件与撤权矩阵

| 能力 | Android / 系统授权 | 前台 / 运行条件 | 本机审批 | 网关路径 | 撤权 / 失效 | 独立读回 | 实测 |
|---|---|---|---|---|---|---|---|
| `am_battery_snapshot` | 无运行时权限；读 `ACTION_BATTERY_CHANGED` 与 `BatteryManager` | 无前台要求 | 默认不询问；可被逐项 DENY | 需 `gatewayScopes` 含此项；无额外确认 | 逐项 DENY 或网关 scope 移除后下次拒绝；已在途读取无法撤回 | 只有系统读数本身，没有第二通路 | `NOT_RUN` |
| `am_device_info` | 无运行时权限；`Build`、`Process.myUid`、`packageName` | 无 | 同上 | 同上 | 同上 | 无 | `NOT_RUN` |
| `am_network_snapshot` | `ACCESS_NETWORK_STATE` | 无 | 同上 | 同上 | 同上 | 无；不证明目标端点可达 | `NOT_RUN` |
| `am_notification_post` | `POST_NOTIFICATIONS`（API 33+）且系统通知未禁用 | 无前台要求 | 需确认 | 不开放 | 撤权后下次抛 `NEEDS_GRANT`，broker 记 `FAILED`；已发布通知不会自动撤回 | `NotificationManager.activeNotifications` 读回本应用通知是否存在；不证明用户看见 | `NOT_RUN` |
| `am_notifications_recent` | 通知访问（系统设置）且 `NoticeListener` 已连接 | 无前台要求 | 不询问 | 不开放 | 撤权或断开后下次抛 `NEEDS_GRANT` / `LISTENER_NOT_CONNECTED`；收件箱保留但工具不可读 | 读取的是监听服务快照；不证明用户看过或点过 | `NOT_RUN` |
| `am_audio_recording_start` | `RECORD_AUDIO`；前台服务类型 `microphone` | `uiVisible=true`（`AudioRecordingTools.kt:26`） | 需确认 | 不开放 | 撤权后下次抛 `NEEDS_GRANT`；录音中撤权行为未测；一次性授权撤权可能杀进程 | 服务回调 `MediaRecorder.start`；文件在 stop 后才有 SHA | `NOT_RUN` |
| `am_audio_recording_stop` | 同上（服务已在运行） | 无前台要求；设计为可随时停止 | 不询问 | 不开放 | 服务不存在时返回 `UNKNOWN`（`AudioRecordingController.kt:126-135`） | 停止后文件大小、SHA-256、容器时长/采样率/声道 | `NOT_RUN` |
| `am_audio_recordings_list` | 应用私有存储 | 无 | 不询问 | 不开放 | 无系统授权可撤；存储不可读时失败 | 元数据列表；不读音频字节 | `NOT_RUN` |
| `am_audio_recording_delete` | 应用私有存储 | 无 | 需确认 | 不开放 | 录音仍活动时拒绝；SHA 不匹配时拒绝 | SHA-256 比对 + 文件存在性；元数据删除失败会单独报 `DELETE_METADATA_UNCONFIRMED` | `NOT_RUN` |
| `am_sensor_snapshot` | 加速度计；无运行时权限；硬件可能缺失 | 无前台要求；1–10 秒，最多 250 样本 | 不询问 | 需 scope；可写工作区 | 逐项 DENY/scope 移除后下次拒绝；采集中取消会注销 listener | 写文件后重新读回并核对 SHA-256；不验证物理运动真值 | `NOT_RUN` |
| `am_tts_speak` | TTS 引擎；无运行时权限；引擎可能缺语言/数据 | 无前台要求；8 秒初始化、45 秒等待 | 需确认 | 不开放 | 引擎不可用/语言缺失返回 `UNSUPPORTED`；播放中取消会 `stop()`，但已播声音不可撤回 | 引擎 `onDone`；没有声学采集，不能证明可听 | `NOT_RUN` |
| `am_workspace_list` | 应用私有存储 | 无 | 不询问 | 需 scope | 无系统授权可撤；存储错误时失败 | 枚举 + `truncated` 标志 | `NOT_RUN` |
| `am_workspace_read` | 应用私有存储 | 无 | 不询问 | 需 scope | 同上 | 返回文本、字节数、SHA-256 | `NOT_RUN` |
| `am_workspace_write` | 应用私有存储 | 无 | 需确认 | 不开放 | 已有文件必须匹配 `expectedSha256`；冲突不覆盖 | 原子写后立即读回并比较字节；不证明跨进程事务 | `NOT_RUN` |
| `am_workspace_delete` | 应用私有存储 | 无 | 需确认 | 不开放 | SHA 不匹配不删除；删除后检查文件不存在 | SHA-256 + 存在性 | `NOT_RUN` |
| `am_runtime_trace_read` | 应用自有运行元数据 | 无 | 需确认 | 不开放 | 无可撤系统授权；诊断存储只读失败时返回已有事件 | 有界事件；字段再次脱敏 | `NOT_RUN` |
| `am_receipts_recent` | 应用自有回执存储 | 无 | 不询问 | 不开放 | 无可撤系统授权；存储不可读时 `begin` 会阻止新执行（`ReceiptStore.kt:28-32`） | 有界回执；快照缺 `requestId`/`caller`（`ReceiptStore.kt:44-46`） | `NOT_RUN` |
| `am_gateway_status` | 应用自有状态 | 无 | 不询问 | 需 scope | 网关停止后仍可读最后状态 | 状态流；不证明客户端兼容测试通过 | `NOT_RUN` |
| `am_gateway_set_enabled` | 无系统运行时权限；启动前台服务 | `uiVisible=true`（`AppGraph.kt:261`） | 需确认 | 不开放 | 停止网关会取消客户端；轮换凭据会撤销所有客户端 | 返回 `SUBMITTED`，需用 `am_gateway_status` 核对 | `NOT_RUN` |

## 5. 主体与审批模式

### 5.1 主体

| 主体 | 来源 | 当前策略 | 证据 |
|---|---|---|---|
| `Origin.NATIVE` | 本机 Native Agent | 逐项 `ASK/ALLOW/DENY` 优先；否则按全局模式 | `AppGraph.kt:272`、`NativeApprovalRules.kt:8-28` |
| `Origin.GATEWAY` | 本机网关客户端 | 必须 `gatewayEligible`、scope 含能力名、`principal.id == local-client:<gatewayEpoch>` | `AppGraph.kt:273-275`、`LocalGateway.kt:124` |
| `Origin.EVENT` | 通知触发器/事件 | 一律拒绝设备工具 | `AppGraph.kt:270` |
| `Origin.USER` | 界面直接调用 | 策略放行；当前仅电池探测使用 | `BodyScreen.kt:192-193`、`AppGraph.kt:268-280` |

**注意：** `Origin.USER` 绕过逐项 DENY 和网关 scope。当前唯一调用点是只读电池探测；如果未来把更多界面按钮接到 `Origin.USER`，需要重新评审它是否应受逐项策略约束。

### 5.2 本机审批模式

来源：`config/Preferences.kt:17-35`、`core/NativeApprovalRules.kt:15-27`、`BodyScreen.kt:155-185`。

| 模式 | 询问条件 | 只读能力 | 逐项 DENY |
|---|---|---|---|
| `ASK_SENSITIVE`（默认） | `capability.needsConfirmation == true` | 多数只读不询问；但 `am_runtime_trace_read` 是 `READ_DEVICE` 且 `needsConfirmation=true`，仍会询问 | 仍然拒绝 |
| `ALLOW_READS` | `needsConfirmation && effect !in READ_DEVICE/READ_WORKSPACE` | `READ_DEVICE`/`READ_WORKSPACE` 不询问 | 仍然拒绝 |
| `ALLOW_ALL` | 不询问 | 不询问 | 仍然拒绝 |

来源：`NativeApprovalRules.kt:15-27`。逐项 `ASK/ALLOW/DENY` 覆盖全局模式；`ALLOW_ALL` 会清除逐项 `ASK` 例外，但保留逐项 `ALLOW/DENY`（`BodyScreen.kt:169-174`）。`am_runtime_trace_read` 的 `needsConfirmation=true` 见 `AppGraph.kt:244`。

### 5.3 网关路径

- 开放条件：`gatewayEligible=true`、scope 含能力名、`principal.id` 的 epoch 与当前一致（`AppGraph.kt:273-275`）。
- 当前所有 `gatewayEligible=true` 的能力都不需要确认（`needsConfirmation=false`），因此网关请求不会弹本机审批；scope 与 epoch 是唯一的本机侧门。
- 网关只绑定 `127.0.0.1`，使用单一客户端令牌（`LocalGateway.kt:47`、`:109`）；没有逐客户端身份。
- 网关能力中，`am_sensor_snapshot` 会写工作区、`am_workspace_read/list` 会返回私有文本；scope 授予这些能力时，等于允许网关客户端读取对应内容。P0 应在权限矩阵中显式标出这一点。

### 5.4 事件摘要路径（非工具）

`Origin.EVENT` 的通知摘要不是 `am_*` 工具：`NoticeSummaryWorker` 使用 `triggersEnabled`、`triggerCloudConsent`、`triggerPackages`、`routeFingerprint` 四项条件，并在每次网络轮次前复查（`NoticeSummaryWorker.kt:30-51`）；`Origin.EVENT` 在 broker 策略中被一律拒绝设备工具（`AppGraph.kt:270`）。它有自己的来源白名单和批量外发同意，但不能替代同步工具读取的逐次外发授权（见 GAP-ANALYSIS C11）。

## 6. 撤权与失效路径

| 路径 | 触发 | 新请求 | 在途动作 | 证据 |
|---|---|---|---|---|
| 本机逐项 DENY | 用户在身体页改权限 | 下次 `invoke` 返回 `DENIED` | 不会主动停止；长任务继续 | `NativeApprovalRules.kt:9-13`、`CapabilityBroker.kt:85-93` |
| 网关 scope 移除 | 网关页取消共享 | 下次请求拒绝 | `cancelClients()` 取消当前客户端 | `AppGraph.kt:305-309` |
| 网关 epoch 轮换 | 轮换凭据 | 所有旧客户端身份失效 | 停止网关、`approvals.denyAll()` | `AppGraph.kt:299-304` |
| Android 运行时权限撤销 | 系统设置 | 下次工具调用抛 `NEEDS_GRANT` | 取决于系统；录音一次性授权可能杀进程，`NOT_RUN` | `DeviceTools.kt:48-51`、`AudioRecordingController.kt:49-50` |
| 通知访问撤销 | 系统设置 | 下次读取抛 `NEEDS_GRANT` | 监听断开、WorkManager 取消；收件箱保留 | `NotificationTools.kt:26-29`、`NoticeListener.kt:30-40` |
| 切后台 | 用户离开应用 | 录音开始、网关启停会拒绝 | 已在运行的录音前台服务继续；`NOT_RUN` | `AudioRecordingTools.kt:26`、`AppGraph.kt:261` |
| 设置加载失败 | 本机偏好读取失败 | NATIVE/GATEWAY 请求被拒绝 | 不执行工具 | `AppGraph.kt:271` |
| 回执存储不可读 | 加密存储损坏 | `begin` 失败，不执行 | 保留原文件，不覆盖 | `ReceiptStore.kt:28-32` |

## 7. 「授权 ≠ 可用 ≠ 尝试 ≠ 观测」

以四项能力为例：

| 能力 | 已授权？ | 当前可用？ | 真实尝试？ | 观测到什么？ | 当前系统能否逐项回答 |
|---|---|---|---|---|---|
| `am_notification_post` | 用户授予 `POST_NOTIFICATIONS` | 还需系统通知未禁用；API 33 以下不同 | 只有调用后才有回执 | `activeNotifications` 读回是否存在；不证明用户看见 | 部分：权限/回执可查，能力级「从未尝试」不可查 |
| `am_notifications_recent` | 用户开启通知访问 | 还需监听连接 | 只有调用后才有回执 | 返回收件箱行；不证明用户看过 | 部分：界面显示授权/连接，无每能力「可用/未试」状态 |
| `am_audio_recording_start` | 用户授予 `RECORD_AUDIO` | 还需前台可见、麦克风可用 | 只有调用后才有服务回调 | `MediaRecorder.start`；文件在 stop 后核对 | 部分：录音状态机可查，无统一能力账本 |
| `am_sensor_snapshot` | 无运行时权限 | 还需设备有加速度计 | 只有调用后才有采样文件 | 文件 SHA-256；不验证物理运动 | 部分：运行日志有 `UNAVAILABLE`/`COMPLETED`，无能力级聚合 |

## 8. NOT_RUN

- 所有真机/模拟器权限弹窗、一次性授权、撤权杀进程：`NOT_RUN`。
- Android 13/14/15 的通知、前台服务、麦克风行为差异：`NOT_RUN`。
- 各厂商 ROM 的后台限制、通知监听连接、`activeNotifications` 延迟：`NOT_RUN`。
- TTS 引擎、音频路由、听感：`NOT_RUN`。
- 网关客户端的真实兼容测试：`NOT_RUN`。
- 悬浮窗授权与前台服务：`NOT_RUN`。
