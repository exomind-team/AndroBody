# 身体层只读评审（2026-12-02）

**状态：** 源码静态评审。未运行 Android，未连接真机或模拟器，未执行任何工具，未调用真实模型；所有运行时观察项标 `NOT_RUN`。

**评审对象（对端回传）：** `G:\ai_manage\output\relay\inbox\ANDROBODY-BODY-LAYER-20261201-return-20261201T2325\extracted\RETURN\` 中的 `BODY-LAYER-MODEL.md` 与 `INTERFACE-CONTRACT.md`。交接中介运行线报告 11/11 manifest 已验证；本次只读 `extracted/RETURN` 内容，未重新验包。

**本地基线：** AndroBody `0.6.9` 候选源码快照，提交 `08cb4b3`（`main`）。本次评审在 `dev` 分支进行，未合并回 `main`。

**方法：**

1. 逐条读取对端 `BODY-LAYER-MODEL.md`、`INTERFACE-CONTRACT.md`、`ANDROBODY-MAPPING.md`、`ROADMAP.md`、`RESEARCH.md`、`DECISION-LOG.md`、`PENDING-VERIFICATION.md`、`QUESTIONS.md`。
2. 对照本仓库 `android/native-app/src/main/java/org/exomind/androbody/nativeapp/` 下的执行链、适配器、存储、诊断与界面源码。
3. 每条判断带 `file:line` 锚点；区分「已有 / 缺失 / 需要新增接口」；不把权限授予、工具派发或系统受理当作业务完成。
4. 未跑项一律标 `NOT_RUN`；静态源码判断不升级为设备可用性结论。

**边界：**

- 本评审不声称任何 Android 能力已在真机可用，也不声称对端架构已被验证。
- 不实现 P0，不新增工具、权限、依赖或采样。
- 不复制第三方代码；不发送凭据、用户数据、通知正文、音频或文件内容。
- ACA 的 `s`、`ΔG`、`T` 只作为设计参照；本仓库没有实现感觉层或认知层，评审不把工程字段冒充理论量。
- **覆盖范围：** 19 个注册的 `am_*` 工具与现有回执界面。`BodyScreen` 的工作区保存/删除、录音按钮、SAF 导出等界面直连动作不经过 `CapabilityBroker`，不在回执账本内；评审在权限矩阵中单列声明，不把它们算作已覆盖。

## 文件

| 文件 | 内容 |
|---|---|
| [GAP-ANALYSIS.md](GAP-ANALYSIS.md) | 对端模型与契约逐条对照 AndroBody 源码的三分类差距表；含需要新增接口的设计建议（未实现）。 |
| [PERMISSION-MATRIX.md](PERMISSION-MATRIX.md) | 19 项已注册能力的权限、审批、网关范围、前台条件、撤权与读回矩阵。 |
| [RECEIPT-LEDGER.md](RECEIPT-LEDGER.md) | 现有 `Outcome`/`EvidenceKind`/`CapabilityFeasibility` 到契约六词的映射、逐工具完成边界、持久化缺口与未知路径。 |
| [BLIND-READS.md](BLIND-READS.md) | 四个反例盲读：仅文档列名、仅有授权、已派发无回执、目标内容存在但归因不明。 |
| [DECISION-LOG.md](DECISION-LOG.md) | P0 文档级并入 0.6 的决定、范围、验收、回滚、第一失败信号与重开条件。 |
| [PEER-CONFIRM-20261202.md](PEER-CONFIRM-20261202.md) | 对端四项答复：阶段回执不要求逐阶段推送、P0 只交文档、四个反例判据被接受、验包分工确认；含接口判断净变化。 |
| [REPOSITION-CANDIDATES.md](REPOSITION-CANDIDATES.md) | 六个定位范式、B 范式试点、声明式与 JavaScript 规则并行且不可偏废、最小身体 API、ACA 映射与路线。 |

## 一句话结论

AndroBody 已经具备一条较强的执行边界：能力策略、审批、审批后复查、先落盘意图再执行、回执持久化、取消/未知不自动重放。缺的是把这些行为收束成身体层接口：统一的分阶段回执、可声明的预期效果与读回谓词、幂等键、身体状态聚合、按能力的四阶段证据账本，以及结构化的证据引用。P0 可以先做只读账本，不需要新增运行时能力。

## 与既有文档的关系

- 本评审不取代 [可检查委托合同](../../architecture/INSPECTABLE_DELEGATION.md)；后者已经表达「派发不等于完成、未知不重放、取消不撤销副作用」等结果语言。本评审补的是**逐能力、逐回执阶段、逐权限来源**的差距。
- 路线图的「开放世界能力目录与可行性检查」仍是目标，不在本 P0 内实现；本评审只记录当前注册表是封闭世界，以及对端契约要求的能力级账本尚未存在。
- 对端的 `BODY-LAYER-MODEL.md` 把身体层定义为受身份、授权和资源约束的观测与动作接口；本评审接受这个工程边界，不评价 ACA 理论本身。
