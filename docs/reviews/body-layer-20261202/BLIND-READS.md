# 四个反例盲读

**评审日期：** 2026-12-02  
**源码基线：** `08cb4b3`（`main`），评审在 `dev` 分支。  
**方法：** 只读源码与界面字符串，模拟一个只看到界面/文档、不看内部实现的评审者。每个反例回答三件事：**可以试吗、试过吗、观测到什么**。  
**状态：** 没有运行 App，没有真机截图；所有界面行为是源码静态判断。设备确认项标 `NOT_RUN`。

这四个反例来自对端 `ROADMAP.md` 的 P0 验收要求：评审者应能逐项区分「可以试」「试过」「观测到什么」，并且断线、重复收件和旧身份恢复后不出现新动作或旧许可升级。

## 反例 1：只有文档列名

### 读者看到什么

- `README.md:38` 明确列出「通用 Intent、系统语音识别、Shell/PTY、Shizuku/Root 适配、自动上下文压缩与长期记忆、通用事件触发器、直接 MCP/IPC 工具服务」仍在路线图中。
- `docs/ROADMAP.md` 的「3. 通用 Intent 与通知动作」把通用 Intent、通知动作等列为后续阶段；「8. External Tool Service 与生态集成」把 External Tool Service 列为第 8 阶段。
- 身体页的能力列表只遍历 `graph.registry.capabilities`（`BodyScreen.kt:202`），也就是 19 项已注册工具；没有「理论可能但未实现」的条目。

### 系统能回答什么

- 如果一个模型请求未注册的 `am_*` 能力，`CapabilityBroker.recordUnadvertisedToolRequest` 会记录 `tool_not_advertised`，`adapterRegistered=false`，`platformCallAttempted=false`，并把可行性标为 `NOT_IMPLEMENTED`（`CapabilityBroker.kt:37-51`）。
- `ToolTurnEngine` 对同轮未广告的 `am_*` 调用直接抛 403 `UNADVERTISED_CAPABILITY`，不会执行（`ToolTurnEngine.kt:99-105`）。
- 因此，文档列名不会让模型「以为能用」；系统在请求时会拒绝。

### 判定

| 问题 | 回答 | 说明 |
|---|---|---|
| 可以试吗？ | **不能**（对未注册能力） | 403 + `NOT_IMPLEMENTED` 事件；没有适配器。 |
| 试过吗？ | **只有请求记录** | `AGENT_REQUEST` + `NOT_IMPLEMENTED`，不是真实平台尝试。 |
| 观测到什么？ | **无** | 没有平台响应或结果证据。 |

**结论：可区分「不可用」，但不可查询「理论可能」。** 读者不会把文档列名误认为已实现；但系统也没有一个能力目录条目记录「这项能力理论上存在、当前未实现、需要什么权限/组件」。这正是路线图第 2 阶段「开放世界能力目录」与对端契约 §2 能力证据链的缺口。

**缺什么证据：** 按能力的理论可能条目、依赖、当前可行状态、未实现原因。现有 `EvidenceKind.THEORETICAL` 与 `CapabilityFeasibility.NOT_IMPLEMENTED` 只是事件标签，没有能力级档案。

## 反例 2：仅有授权

### 读者看到什么

- 用户点了「申请发布本应用通知」（`BodyScreen.kt:248`），系统弹窗授权后，界面提示「通知发布授权已取得」（`:134`）。
- 通知访问区显示「系统授权：已开启 · 监听服务：已连接」（`BodyScreen.kt:307`）。
- 麦克风区显示「麦克风：已授权」（`BodyScreen.kt:252`）。
- 能力列表显示 `am_notification_post`、`am_notifications_recent`、`am_audio_recording_start` 等条目，以及每项的审批选择（`BodyScreen.kt:202-236`）。
- 页面有一句总警告：「能力已实现不代表当前设备、系统授权或物理效果已验证。」（`BodyScreen.kt:187`）

### 系统能回答什么

- 权限状态可读：`NotificationAccess.isEnabled`（`NotificationInbox.kt:89-95`）、`checkSelfPermission(RECORD_AUDIO)`（`BodyScreen.kt:59`）、`NotificationManager.areNotificationsEnabled`（`DeviceTools.kt:51`）。
- 审批策略可读：逐项 `ASK/ALLOW/DENY` 与全局模式（`NativeApprovalRules.kt:15-27`）。
- 但系统没有「这项能力当前可行、最后一次尝试是何时、结果是什么」的聚合记录。`CapabilityFeasibility` 只出现在运行事件上（`TraceEvent.kt:17-21`），没有按能力汇总。
- 如果用户从未调用某项能力，回执列表里没有它的记录；运行台里只有授权事件（如 `post_notifications_permission_result`，`BodyScreen.kt:130-133`）。
- 界面直连动作（工作区保存/删除、录音开始/停止、SAF 导出）不经过 broker，不会出现在回执列表（`BodyScreen.kt:426-433`、`:441-445`、`:267-282`、`:358-360`）。

### 判定

| 问题 | 回答 | 说明 |
|---|---|---|
| 可以试吗？ | **权限层面是，能力层面不显示** | 用户看到「已授权」，但看不到「当前可试/不可试」的逐能力状态。 |
| 试过吗？ | **否** | 没有回执，也没有「从未尝试」标签。 |
| 观测到什么？ | **无** | 只有授权事件，不是效果观测。 |

**结论：在逐能力层面不可区分。** 一个只看界面的评审者可能把「已授权」读成「可用」，尤其当能力列表和授权提示相邻时。页面总警告能降低误读，但不能替代逐项状态。这正是对端契约 §2「能力证据链」与 P0「权限矩阵/回执视图」要求的能力级账本缺口。

**缺什么证据：** 每项能力的「当前可行（含平台权限/前台/资源）」「最后一次真实尝试」「最后结果证据」「未测/未实现原因」。可先做只读投影，不需要新权限。

## 反例 3：已派发无回执

### 读者看到什么

- 通知发布：`am_notification_post` 先 `notify`，再读 `activeNotifications`；读到则 `COMPLETED`，读不到则 `SUBMITTED`，证据写「本应用通知已提交；activeNotifications 可核对存在，不证明用户阅读」（`DeviceTools.kt:56-63`）。
- 网关启停：`am_gateway_set_enabled` 返回 `SUBMITTED`，证据写「已向宿主提交；请用 am_gateway_status 核对实际状态」（`AppGraph.kt:264`）。
- 录音停止：如果已经在 `stopping`，返回 `SUBMITTED`，证据写「停止请求正在收尾；不要再次发出录音操作」（`AudioRecordingController.kt:112-114`）。
- TTS：`speak` 被引擎接受后等待 `onDone`；如果 45 秒内没有回调，`withTimeout` 抛 `TimeoutCancellationException`（`SpeechTool.kt:57`），broker 按取消处理，回执 `UNKNOWN`（`CapabilityBroker.kt:133-142`），turn 层记 `turn_cancelled`（`NativeAgent.kt:247-252`）。
- 录音启动：服务 10 秒内没有回调，回执 `UNKNOWN`，证据写「服务收到启动请求但没有确认 MediaRecorder.start；重试前先查追踪」（`AudioRecordingController.kt:94-101`）。超时后服务仍可能回调 `onRecordingStarted`，把状态改成 `recording` 并继续占用麦克风（`:153-162`）；回执不会更新。

### 系统能回答什么

- 回执列表会显示 `SUBMITTED` 或 `UNKNOWN`，并带一句证据文本（`RecordsScreen.kt:76-97`、`ReceiptStore.kt:10-12`）。
- 运行台可以按 request/subsystem 查到阶段事件（`DiagnosticStore.kt:127-138`）。
- 恢复轮只允许 `am_receipts_recent` 与 `am_runtime_trace_read`（`NativeAgent.kt:400`），不会重放。

### 判定

| 问题 | 回答 | 说明 |
|---|---|---|
| 可以试吗？ | **是** | 能力已注册，策略可能允许。 |
| 试过吗？ | **是** | 有 `SUBMITTED` 或 `UNKNOWN` 回执，部分路径有运行事件。 |
| 观测到什么？ | **部分** | 通知可读回 `activeNotifications`；TTS 没有声学观察；录音启动只到服务回调；超时只到 `UNKNOWN`。 |

**结论：多数路径可区分「派发」与「完成」，但词表不统一。** 通知发布和网关启停在未读回时明确返回 `SUBMITTED`，没有冒充完成；这是好的。问题是：

- `SUBMITTED` 同时表示「已交给系统」「已提交宿主」「停止进行中」，读者无法只凭词判断最强可陈述内容。
- TTS 超时被 turn 层写成 `turn_cancelled`，读者可能以为是用户取消，而不是「已派发、引擎未回调」。
- 没有 caller 可见的 `accepted`，长任务在执行前没有接单确认。

**缺什么证据：** 统一的 `dispatched / target-accepted / observed` 阶段、超时原因码、每阶段的报告者与证据引用。现有 `evidence` 文本能救急，但不能机器比较。

## 反例 4：目标内容存在但写入归因不明

### 读者看到什么

场景：向 `am_workspace_write` 提交 `notes/x.md` 的内容 C。写入成功，但在回执落盘前进程结束。

- 工作区写入先做 `AtomicFile` 发布，然后立即 `target.readBytes()` 比较字节；一致才返回 `COMPLETED`，证据写「原子文件发布后独立读回；非跨进程事务」（`Workspace.kt:35-52`、`:100-105`）。
- 如果进程在 `journal.finish` 前结束，`ReceiptStore` 里留下 `RUNNING`；下次启动把它读成 `UNKNOWN`，证据「上次进程结束前未取得最终回执」（`ReceiptStore.kt:23-24`）。
- 恢复轮可以读 `am_receipts_recent` 与 `am_runtime_trace_read`（`NativeAgent.kt:400`），但 `am_receipts_recent` 的快照不含 `requestId`（`ReceiptStore.kt:44-46`）。
- 用户或模型可以再调 `am_workspace_read` 读 `notes/x.md`，看到内容 C 和当前 SHA-256（`Workspace.kt:21-27`、`:96-99`）。

### 系统能回答什么

- 「文件现在存在，内容是 C，SHA-256 是 H」——可以。
- 「内容 C 是本次请求写入的」——**不能**，因为：
  - `ReceiptStore` 不持久化 `Receipt.data`，也没有保存本次写入的预期内容/哈希（`ReceiptStore.kt:33-37`）。
  - `NativeSessionStore` 检查点只记 `mayHaveDeviceEffects` 与 `unresolvedRequestId`，不记预期效果或读回谓词（`NativeAgent.kt:383-397`）。
  - 即使内容相同，也可能是另一个写入者写的；源码只保证「写入后立即读回一致」，不保证跨进程归因。
- `DocumentExchange` 是一个更强的对照：它把 `WAITING/WRITING` 阶段持久化，重启后显示「上次导出结果未知，请到所选位置核对；不会重写」；导出后读回比较，不一致则 `UNKNOWN`（`DocumentExchange.kt:25-28`、`:42-75`）。这证明项目里已有「先记意图、再写、再读回、失败保持 unknown」的模式，但还没有推广到 `am_workspace_write` 这类工具。

### 判定

| 问题 | 回答 | 说明 |
|---|---|---|
| 可以试吗？ | **是** | 工作区写入可用（策略允许时）。 |
| 试过吗？ | **是** | 有 `COMPLETED` 或 `UNKNOWN` 回执。 |
| 观测到什么？ | **目标内容存在，但归因 unknown** | 能读文件与哈希；不能证明是本次写入。 |

**结论：保守地保持 unknown，但没有自动对账。** 这符合对端契约「目标内容存在 ≠ 本次动作效果」的要求；系统没有把「文件存在」冒充「写入归因」。缺口是检查点没有预期效果/读回谓词，恢复只能靠人或多步只读查询；而 `am_receipts_recent` 又缺 `requestId`，增加了对账成本。

**缺什么证据：** 持久化的预期效果（内容哈希或谓词）、读回条件、证据引用，以及可按 requestId 查询的回执视图。

## 汇总：三个问题 × 四个反例

| 反例 | 可以试？ | 试过？ | 观测到什么？ | 盲读判定 |
|---|---|---|---|---|
| 仅文档列名 | 不能（未注册能力被 403） | 只有请求记录，`NOT_IMPLEMENTED` | 无 | **可区分「不可用」；不可查「理论可能」** |
| 仅有授权 | 权限层面是；能力层面不显示 | 否 | 无 | **不可区分（能力级）** |
| 已派发无回执 | 是 | 是 | 部分：`SUBMITTED`/`UNKNOWN`，个别有读回 | **部分可区分；词表不统一** |
| 目标内容存在但归因不明 | 是 | 是 | 文件存在 + 哈希；归因 unknown | **部分可区分；保守但无自动对账** |

## 盲读的操作建议（P0 只读验收）

1. **不运行 App 也能做的静态检查：**
   - 打开 `BodyScreen` 的「助手工具权限」段，确认它显示的是注册能力，不是「当前可行」集合。
   - 打开 `RecordsScreen` 的「回执」页，确认每条只有 `status + evidence`，没有阶段列表或 `data`。
   - 对照 `README` 的「尚未实现」列表与 `ToolRegistry`，确认未实现能力不会出现在能力列表。
   - 对照 `ReceiptStore.snapshot()` 与 `am_receipts_recent` 的字段，确认 `requestId` 缺失。
2. **需要真机才能确认的项（全部 `NOT_RUN`）：**
   - 通知发布后 `activeNotifications` 是否立即读回；不同厂商的延迟。
   - TTS `onDone` 与实际可听效果。
   - 录音启动/停止回调时序；撤权是否杀进程。
   - 进程被杀后 `RUNNING` 回执的实际恢复路径。
3. **P0 验收判据：** 评审者应能对上述四项分别回答「可以试/试过/观测到什么」，并指出缺哪一项证据。若只能回答「界面显示成功」，则 P0 未通过。
