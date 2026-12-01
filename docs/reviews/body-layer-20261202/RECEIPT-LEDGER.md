# 回执账本：现有词表、逐工具边界与持久化缺口

**评审日期：** 2026-12-02  
**源码基线：** `08cb4b3`（`main`），评审在 `dev` 分支。  
**状态：** 源码静态评审；没有运行任何工具或设备路径。  
**用途：** 把对端 `INTERFACE-CONTRACT.md` §2 的六词回执映射到 AndroBody 现有 `Outcome`、`EvidenceKind`、`CapabilityFeasibility` 与各工具的实际完成边界；找出「派发被当成完成」「条件不足被当成失败」「证据在持久化时丢失」的位置。

## 1. 现有词汇表

### 1.1 `Outcome`（调用方看到的最终结果）

来源：`core/Contracts.kt:12`。

| 值 | 源码中的典型语义 | 产生位置 |
|---|---|---|
| `COMPLETED` | 工具在其声明的完成边界上成功；边界逐工具不同 | 各工具返回 `ToolResult.completed` 或显式 `Outcome.COMPLETED` |
| `SUBMITTED` | 已交给系统/宿主/服务，但未取得完成证据 | `DeviceTools.kt:62`（通知未读回）、`AppGraph.kt:264`（网关启停请求）、`AudioRecordingController.kt:113`（停止进行中） |
| `DENIED` | 策略拒绝、用户拒绝、审批拒绝，或平台在已标记边界拒绝 | `CapabilityBroker.kt:92`、`:104`、`:117`、`:161` |
| `UNSUPPORTED` | 没有适配器、硬件、引擎或语言 | `Contracts.kt:51`、`SensorTool.kt:32`、`:86`、`SpeechTool.kt:43`、`:48`、`:55` |
| `CANCELLED` | 只读工具的执行等待被取消 | `CapabilityBroker.kt:133-135` |
| `UNKNOWN` | 证据不足，可能有未确认副作用 | `CapabilityBroker.kt:133-142`、`:170-177`、`AudioRecordingController.kt:94-101`、`:138-147`、`:209-219` |
| `FAILED` | 执行失败，或条件不足（`NEEDS_GRANT`、`FOREGROUND_REQUIRED`、`LISTENER_NOT_CONNECTED` 等） | `CapabilityBroker.kt:143-153`、`SpeechTool.kt:104`、`AudioRecordingController.kt:171-173`、`:194-207` |

### 1.2 `EvidenceKind`（事件级证据阶段）

来源：`diagnostics/TraceEvent.kt:15-16`。

`THEORETICAL`、`STATIC_CANDIDATE`、`IMPLEMENTATION`、`PREFLIGHT`、`AGENT_REQUEST`、`ACTUAL_ATTEMPT`、`PLATFORM_RESPONSE`、`RESULT`、`RECOVERY`。

这些是**运行事件**的标签，不是某项能力的当前档案。它们能说明「这一条日志属于哪个阶段」，不能直接回答「这项能力现在能不能试、试过没有、观测到什么」。

### 1.3 `CapabilityFeasibility`（事件级可行性）

来源：`diagnostics/TraceEvent.kt:17-21`。

`NOT_ASSESSED`、`NOT_TESTED`、`IMPLEMENTED`、`AVAILABLE`、`UNAVAILABLE`、`NEEDS_PERMISSION`、`NEEDS_USER_ACTION`、`POLICY_DENIED`、`USER_DENIED`、`BLOCKER_CANDIDATE`、`BLOCKED_OBSERVED`、`SUBMITTED`、`COMPLETED`、`FAILED`、`UNKNOWN`、`NOT_IMPLEMENTED`。

词汇本身已经接近契约的「理论可能 / 当前可行 / 真实尝试 / 结果证据」，但它只出现在运行日志事件上，没有按能力聚合。

## 2. 契约六词映射

对端 `INTERFACE-CONTRACT.md` §2 的词表：`accepted / dispatched / target-accepted / observed / failed / unknown`。

| 契约词 | 最强可陈述内容 | AndroBody 现有对应 | 证据锚点 | 差距 |
|---|---|---|---|---|
| `accepted` | 身体入口已记录意图并通过当时准入检查；仍须在派发前重查权限与截止 | `ReceiptJournal.begin` 写 `RUNNING`，但没有 caller 可见的 `accepted` 回执；`CapabilityBroker.invoke` 在 `journal.begin` 后直接进入执行 | `CapabilityBroker.kt:75-82`、`ReceiptStore.kt:28-32` | 没有 caller 可见的接单确认；长任务（传感器 10 秒、TTS 45 秒、录音启动 10 秒）在执行前没有阶段回执。 |
| `dispatched` | 适配器保有向目标交付这次调用的记录 | `SUBMITTED` 在部分工具中承担此义（通知未读回、网关启停请求、录音停止进行中） | `DeviceTools.kt:62`、`AppGraph.kt:264`、`AudioRecordingController.kt:113` | `SUBMITTED` 同时表示「已交给系统」「已提交宿主」「停止进行中」，语义不唯一；没有统一的 dispatched 状态。 |
| `target-accepted` | 目标服务/系统给出与请求相关的受理证据；完成时间和效果另记 | 逐工具存在：通知 `activeNotifications` 读回、TTS `onStart` 只写运行日志、录音 `MediaRecorder.start`、工作区写入读回 | `DeviceTools.kt:61-63`、`SpeechTool.kt:63-68`、`AudioRecordingController.kt:159-162`、`Workspace.kt:49-51` | 没有统一的 target-accepted 阶段；TTS 的 `onStart` 只进运行日志，不进回执；工作区把受理和完成合成 `COMPLETED`。 |
| `observed` | 有读回、外部传感器或经同意的人工观察；注明来源是否独立及观测谓词 | 部分工具有读回：通知发布读 `activeNotifications`、录音停止读文件 SHA、工作区写入读回、传感器写文件后读回 | `DeviceTools.kt:61-63`、`AudioRecordingController.kt:176-188`、`Workspace.kt:49-51`、`SensorTool.kt:88-98` | 读回没有统一标为 `observed`；TTS 的 `onDone` 是引擎报告，**不是**声学观察；没有「独立/非独立」字段。 |
| `failed` | 有明确失败证据，带失败阶段、错误类别和已知部分效果 | `FAILED`、`DENIED`、`UNSUPPORTED` | `CapabilityBroker.kt:143-161`、`Contracts.kt:12` | 条件不足（缺权限、缺前台、监听未连接）也记 `FAILED`；没有失败阶段/类别字段，只有自由文本。 |
| `unknown` | 证据缺失、矛盾、失联、回执丢失或超时；保留最后有证据阶段、未决问题及只读对账入口 | `UNKNOWN`；重启 `RUNNING` 读成 `UNKNOWN` | `CapabilityBroker.kt:133-142`、`:170-177`、`ReceiptStore.kt:23-24`、`AudioRecordingController.kt:94-101` | 方向正确；但 turn 层把超时和取消写成同一类 `CANCELLED`（`NativeAgent.kt:247-252`），未知原因没有结构化字段。 |

## 3. 逐工具完成边界

「完成边界」指：这个工具返回 `COMPLETED` 时，源码实际证明了什么。它不代表用户想要的效果已经发生。

| 能力 | 典型最终结果 | 源码声称的完成边界 | 独立读回 | 不能声称 |
|---|---|---|---|---|
| `am_battery_snapshot` | `COMPLETED`；缺字段用 `null` | 读取 `ACTION_BATTERY_CHANGED` 与 `BatteryManager` 的当前值 | 只有系统读数本身 | 历史趋势、耗电归因、电池健康、内感觉 |
| `am_device_info` | `COMPLETED` | 读取 `Build`、ABI、本进程 UID、包名 | 无 | Root/ADB 身份、硬件序列号、其他应用身份 |
| `am_network_snapshot` | `COMPLETED` | 读取当前活动网络传输与系统验证状态 | 无 | 目标端点可达、对端处理完成、带宽 |
| `am_notification_post` | `COMPLETED`（读回存在）或 `SUBMITTED`（未读回） | 系统接受 `notify`；`activeNotifications` 能读回本应用通知 | `activeNotifications` | 用户看见、阅读、点击或理解 |
| `am_notifications_recent` | `COMPLETED`，带 `retainedCount/returnedCount` | 监听服务已连接，返回收件箱行 | 监听服务快照 | 用户看过；授权前已撤下的通知；未来通知 |
| `am_audio_recording_start` | `COMPLETED`（服务回调）或 `UNKNOWN`（启动超时） | `MediaRecorder.start` 返回；前台服务持有录音 | 服务回调 | 已捕获目标声音；文件已完成 |
| `am_audio_recording_stop` | `COMPLETED`（文件核对）、`SUBMITTED`（已在停止）、`UNKNOWN`（服务缺失/超时）、`FAILED`（停止失败） | 文件已发布、字节数与 SHA-256 读回、容器可解析 | 文件 SHA-256 + 容器元数据 | 音频内容正确、听感可接受、已安全擦除 |
| `am_audio_recordings_list` | `COMPLETED` | 返回录音元数据列表 | 元数据本身 | 音频字节、转写文本 |
| `am_audio_recording_delete` | `COMPLETED`；元数据删除失败时 `FAILED`（`DELETE_METADATA_UNCONFIRMED`） | SHA-256 匹配后删除文件；元数据删除后检查不存在 | SHA-256 + 存在性 | 安全擦除、备份中已消失 |
| `am_sensor_snapshot` | `COMPLETED`；无样本 `UNSUPPORTED` | 1–10 秒加速度样本写入工作区，读回 SHA-256 | 文件读回 | 物理运动真值、校准、设备姿态 |
| `am_tts_speak` | `COMPLETED`（`onDone`）、`FAILED`（`onError`）、`UNSUPPORTED`（无引擎/语言）、`UNKNOWN`（超时/取消） | 引擎报告该 utterance 处理完成 | 引擎回调 | 物理可听、听者听清、音频路由 |
| `am_workspace_list` | `COMPLETED` | 枚举最多 100 项，带 `truncated` | 文件系统 | 100 项以外的完整清单 |
| `am_workspace_read` | `COMPLETED` | 返回文本、字节数、SHA-256 | 文件字节 | 内容真实、来源可信、未被外部修改 |
| `am_workspace_write` | `COMPLETED` | 原子写后立即读回并比较字节；已有文件需 `expectedSha256` | 立即读回 + SHA-256 | 跨进程事务、其他写入者未覆盖、未来版本 |
| `am_workspace_delete` | `COMPLETED` | SHA-256 匹配后删除；删除后检查不存在 | SHA-256 + 存在性 | 安全擦除、备份中已消失 |
| `am_runtime_trace_read` | `COMPLETED` | 返回有界、脱敏的运行事件 | 事件日志 | 完整系统日志、其他应用日志、未记录的事件 |
| `am_receipts_recent` | `COMPLETED` | 返回有界回执元数据 | 回执存储 | 完整历史；快照缺 `requestId`/`caller`，难以按请求对账 |
| `am_gateway_status` | `COMPLETED` | 返回网关状态与计数 | 状态流 | 客户端兼容测试通过、上游模型可用 |
| `am_gateway_set_enabled` | `SUBMITTED` | 已向宿主提交启停请求 | 需另调 `am_gateway_status` | 网关已经启动/停止；端口已经绑定/释放 |

## 4. 持久化层次：证据在哪一层被削平

| 层 | 保存内容 | 丢失内容 | 证据锚点 |
|---|---|---|---|
| 内存 `Receipt` | `invocationId`、`requestId`、`capability`、`outcome`、`observedAt`、`data`、`evidence` | 无（执行返回给调用方） | `Contracts.kt:33-46` |
| `ReceiptStore` 持久化行 | `id`、`requestId`、`caller`、`tool`、`status`、`time`、`evidence`（截断 512） | **`Receipt.data` 全部字段**；参数；阶段列表；证据引用 | `ReceiptStore.kt:10-12`、`:33-37` |
| `am_receipts_recent` 快照 | `id`、`capability`、`status`、`observedAtEpochMs`、`evidence` | **`requestId`、`caller`**；`data`；阶段 | `ReceiptStore.kt:44-46` |
| `DiagnosticStore` 运行事件 | `traceId`、`requestId`、`origin`、`sequence`、`atMillis`、`elapsedMicros`、`stage`、`fields`（脱敏）、`evidenceKind`、`feasibility`、`processRunId` | 正文、密钥、通知正文、音频、文件内容；超出 6 个 1 MiB 文件的旧事件 | `DiagnosticStore.kt:55-69`、`:127-138`、`:178-190` |
| `NativeSessionStore` 检查点 | `schema`、`running`、`mayHaveDeviceEffects`、`unresolvedRequestId`、`protocol`、`history`、`contextBudget`、`entries` | 最后事件序号、回执 ID 列表、证据引用、读回条件、权限/器官版本、在途动作列表、到期预算 | `NativeAgent.kt:383-397`、`NativeSessionStore.kt:20-29` |

**关键后果：**

1. 进程重启后，回执行只剩一句 `evidence` 文本；`data` 里的 `artifactPath`、`sha256`、`activeObserved`、`notificationId` 等结构化证据丢失。
2. `am_receipts_recent` 是恢复轮允许的两个工具之一（`NativeAgent.kt:400`），但它的快照没有 `requestId`，恢复模型无法把回执与 `unresolvedRequestId` 直接对应；只能改用 `am_runtime_trace_read` 按 requestId 查，而该工具需要知道 requestId。
3. 检查点没有「预期效果/读回谓词」，所以恢复只能做人工或模型侧的只读核对，不能自动判断「目标内容是否满足本次意图」。

## 5. 未知路径

| 触发 | 只读工具 | 副作用工具 | 证据锚点 | 备注 |
|---|---|---|---|---|
| 协程取消 | `CANCELLED` | `UNKNOWN` | `CapabilityBroker.kt:133-142` | 副作用工具即使尚未执行也记 `UNKNOWN`，偏保守。 |
| `BodyFailure("NEEDS_GRANT")` | `FAILED` | `FAILED` | `CapabilityBroker.kt:143-153` | 运行日志的 `feasibility` 记为 `NEEDS_PERMISSION`，但回执状态是 `FAILED`。 |
| `BodyFailure("FOREGROUND_REQUIRED")` | `FAILED` | `FAILED` | `AudioRecordingTools.kt:26`、`AppGraph.kt:261` | 条件不足被记为执行失败。 |
| `BodyFailure("LISTENER_NOT_CONNECTED")` | `FAILED` | `FAILED` | `NotificationTools.kt:29` | 系统已授权但监听未连接，不是执行失败。 |
| `PlatformCallDenied` | `DENIED` | `DENIED` | `CapabilityBroker.kt:154-161` | 标记了平台调用边界，来源较明确。 |
| 未标记的 `SecurityException` | `FAILED` | `UNKNOWN` | `CapabilityBroker.kt:162-169` | 证据说「拒绝来源未核实」，保守。 |
| 未分类异常 | `FAILED` | `UNKNOWN` | `CapabilityBroker.kt:170-177` | 证据说「可能存在未确认效果，请核查而非重放」。 |
| `journal.begin` 失败 | 不执行 | 不执行 | `CapabilityBroker.kt:75-82` | 正确：无法持久化意图就不执行。 |
| `journal.finish` 失败 | 抛出 | 抛出 | `CapabilityBroker.kt:183-193` | `RUNNING` 行保留，重启读成 `UNKNOWN`。 |
| 审批 60 秒无回答 | `DENIED` | `DENIED` | `ApprovalQueue.kt:15-27`、`CapabilityBroker.kt:100-104` | 未派发，安全；但「无人回答」被写成「拒绝」。 |
| TTS 45 秒超时 | `UNKNOWN`（副作用） | `UNKNOWN` | `SpeechTool.kt:57`、`CapabilityBroker.kt:133-142` | turn 层同时记 `turn_cancelled`（`NativeAgent.kt:247-252`）。 |
| 录音启动 10 秒超时 | `UNKNOWN` | `UNKNOWN` | `AudioRecordingController.kt:94-101`、`:153-162` | 超时只移除等待者；服务可能稍后回调 `onRecordingStarted`，把状态改成 `recording` 并继续占用麦克风。回执仍是 `UNKNOWN`。重试前必须检查 `audioRecording.state` 与录音文件。 |
| 录音停止 15 秒超时 | `UNKNOWN` | `UNKNOWN` | `AudioRecordingController.kt:138-147`、`:176-188` | 服务可能稍后完成并发布文件；回执仍是 `UNKNOWN`，需核对最终文件。 |
| 进程在录音中退出 | `interrupted` 元数据 | `interrupted` 元数据 | `AudioRecordingStore.kt:69-80` | 文件标 `interrupted`，保留部分文件 SHA-256。 |

## 6. 发现清单

按对 P0 验收的影响排序。所有发现均为源码静态判断；没有一条声称设备行为。

| # | 发现 | 影响 | 证据 | P0 建议 |
|---|---|---|---|---|
| F1 | `am_receipts_recent` 快照省略 `requestId` 与 `caller` | 恢复轮无法按请求对账；与 `unresolvedRequestId` 脱节。UI 的「依据」详情仍可看到 `caller/requestId/invocationId`（`RecordsScreen.kt:91`），缺口在 Agent 工具快照 | `ReceiptStore.kt:44-46`、`NativeAgent.kt:400` | 在评审中列为恢复路径缺口；P1 若改，先加只读字段，不改变执行。 |
| F2 | `ReceiptStore` 不持久化 `Receipt.data` | 重启后丢失 artifactPath、SHA-256、activeObserved、notificationId 等结构化证据 | `ReceiptStore.kt:33-37` | P0 记录「证据引用未持久化」；P1 设计允许列表投影。 |
| F3 | `NEEDS_GRANT`、`FOREGROUND_REQUIRED`、`LISTENER_NOT_CONNECTED` 都记 `FAILED` | 权限不足/条件不足与执行失败混用，削弱审计与用户提示 | `CapabilityBroker.kt:143-153`、`DeviceTools.kt:48-51`、`AudioRecordingTools.kt:26`、`NotificationTools.kt:29` | P0 在回执账本中标为词表缺口；P1 引入结构化 denial。 |
| F4 | `SUBMITTED` 语义不唯一 | 「已交给系统」「已提交宿主」「停止进行中」共用一词 | `DeviceTools.kt:62`、`AppGraph.kt:264`、`AudioRecordingController.kt:113` | P0 记录三处用法；P1 再拆分阶段。 |
| F5 | `COMPLETED` 完成边界逐工具不同 | 同一个词可能表示系统读数、引擎回调、文件发布、MediaRecorder.start | `SpeechTool.kt:104-106`、`AudioRecordingController.kt:159-162`、`SensorTool.kt:97-98`、`Workspace.kt:35-52` | P0 的逐工具表就是边界说明；不要求统一改词。 |
| F6 | 超时与取消共用 `CancellationException` 路径 | TTS 超时在 turn 层显示为 `turn_cancelled`，不是独立超时 | `SpeechTool.kt:57`、`CapabilityBroker.kt:133-142`、`NativeAgent.kt:247-252` | P0 记录；P1 增加超时原因码。 |
| F7 | 审批超时并列为 `DENIED` | 「无人回答」与「用户拒绝」不可区分 | `ApprovalQueue.kt:15-27`、`CapabilityBroker.kt:100-104` | P0 记录；P1 增加 `APPROVAL_EXPIRED`。 |
| F8 | 没有 caller 可见的 `accepted` | 长任务在执行前没有接单确认；只能看到最终结果 | `CapabilityBroker.kt:75-82`、`ReceiptStore.kt:28-32` | P0 记录；P1 若做阶段回执，先加只读阶段事件。 |
| F9 | 没有幂等键 | 跨轮/跨会话/网关重试会生成新 invocation；可能重复通知、重复朗读、重复写 | `Contracts.kt:24-31`、`ToolTurnEngine.kt:119`、`:124-129` | P0 列为 P1 前置设计；不在 P0 实现。 |
| F10 | 取消时副作用工具一律 `UNKNOWN`，未使用 `toolExecutionStarted` 区分「尚未执行」 | 偏保守；无法给出「已知未执行」的结论 | `CapabilityBroker.kt:83`、`:133-142` | P0 记录为保守默认；P1 再评估是否可在证据充分时标「未执行」。 |
| F11 | 空样本表达不一致 | 传感器零样本 `UNSUPPORTED`；通知零行 `COMPLETED` | `SensorTool.kt:82-87`、`NotificationTools.kt:36-50` | P0 记录；P1 统一 `no_sample/unknown` 原因。 |
| F12 | 回执持久化状态是字符串，没有版本/校验 | 旧记录与新词表可能混用 | `ReceiptStore.kt:22-24`、`:40-41` | P0 记录契约版本缺口；P1 加版本字段。 |
| F13 | 录音启动/停止超时后的迟到回调 | 回执 `UNKNOWN`，但服务可能继续录音或稍后完成；重试可能产生第二个录音或漏掉已完成的文件 | `AudioRecordingController.kt:90-104`、`:136-150`、`:153-162`、`:176-188`；`AudioRecordingService.kt:124-132` | P0 在未知路径表与盲读中明确「超时不能证明未录音/未完成」；P1 若加重试，必须先只读核对状态与文件。 |

## 7. NOT_RUN

- 任何真机回执样例、系统回调时序、`activeNotifications` 延迟：`NOT_RUN`。
- TTS `onDone` 与实际可听效果：`NOT_RUN`。
- 录音文件容器解析在不同厂商/编码器上的表现：`NOT_RUN`。
- 进程被杀、断电、存储满、Keystore 失效时的回执持久化：`NOT_RUN`。
- 网关客户端重试、并发、超时：`NOT_RUN`。
