# 更新日志

本文件记录 `wist-api` 的所有重要变更。格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循[语义化版本](https://semver.org/lang/zh-CN/)。

## [0.26.0] - 2026-12-28

### 变更

- 依赖 `wist-contracts` 0.25 → **0.27**（暴露面扩展事实 `wist.extfact.exposure/v3`
  与外部目标契约 `ExternalTarget` / `ExternalTargetResult` / `ExternalTargetScan`，
  以及客户外部地址快照 `wist.external_addresses/v1`、外部目标策略 `ExternalTargetPolicy`）。
  本 crate 无代码改动。

### 兼容性

- **破坏性**（0.x 次版本）：消费方需同步升级 `wist-contracts` 0.27。

## [0.25.0] - 2026-12-28

### 变更

- 依赖 `wist-contracts` 0.24 → **0.25**（暴露面扩展事实 `wist.extfact.exposure/v2`：
  逐端口灯塔侧网段与方向结论、逐灯塔 `reachability_directions[]`）。本 crate 无代码改动。

### 兼容性

- **破坏性**（0.x 次版本）：消费方需同步升级 `wist-contracts` 0.25。

## [0.24.0] - 2026-12-20

### 变更

- 依赖 `wist-contracts` 0.23 → **0.24**（Windows Sysmon 流记录 `wist.sysmon_flow/v1` 与
  `SysmonFlow` 来源 kind）。本 crate 无代码改动。

### 兼容性

- **破坏性**（0.x 次版本）：消费方需同步升级 `wist-contracts` 0.24；新增的
  `CollectionSourceKind::SysmonFlow` 对穷举 match 的下游是源码级破坏。

## [0.23.0] - 2026-12-20

### 变更

- 依赖 `wist-contracts` 0.22 → **0.23**（采集敏感度 v3 契约与结果/授权模型收尾）。
- `WorkGrant.standing` 下发的 `StandingWork` 删除 `proposal_id` 字段；
  云资产 `StandingHarvestWork` 同步删除 `proposal_id`。

### 兼容性

- **破坏性**（0.x 次版本）：消费方需同步升级 `wist-contracts` 0.23 并去掉 `proposal_id` 字段访问。

## [0.22.0] - 2026-12-19

### 变更

- 依赖 `wist-contracts` 0.21 → **0.22**（采集正交化 P1/P2 契约补强：选中来源审计、
  执行形态/目标寻址模式闭集与来源参数 schema）。
- 采集相关 wire 注释对齐 D12 术语（`harvest` 的 `assets` 与 `family` 不混同采集面闭集）。

### 兼容性

- 消费方需同步使用 `wist-contracts` 0.22；下发给 agentd 的 `WorkGrant` 线格式不变。

## [0.21.0] - 2026-12-19

### 变更

- `WorkGrant.standing` 下发时使用 `wist_contracts::work::serialize_standing_works_wire` 投影，
  裁掉网关内部字段 `grant_origin` / `spec_origin`，保持与旧 agentd 的线格式兼容；
  独立序列化（存储/导出）仍保留这两个字段。
- 依赖 `wist-contracts` 0.20 → **0.21**（采集正交化契约与闭集校验）。

### 兼容性

- 下发给 agentd 的 `WorkGrant` 线格式不变；消费方需同步使用 `wist-contracts` 0.21。

## [0.20.0] - 2026-12-18

### 新增

- 迁出通道能力上报字段（可选，缺省不报）：`self_check_capabilities` /
  `watch_flow_capabilities` / `fact_extraction_capabilities`。
- 命令种类常量：`diagnose`（自检）、`watch_flow`（限时观测）、
  `extract_fact`（事实抽取）。

### 变更

- 依赖 `wist-contracts` 0.19 → **0.20**（调查题面注册表与迁出通道契约）。

### 兼容性

- 能力字段为加性变更，旧端按缺省值解析；下游需同步使用 contracts 0.20。

## [0.19.0] - 2026-12-17

### 变更

- 依赖 `wist-contracts` 0.18 → **0.19**：采集来源 `InternalFlow` 改名 `WatchFlow`
  （`CollectionSourceKind::WatchFlow`），报文层随之抬版，避免下游同时解析到
  两份 contracts（类型互不认识）。

### 兼容性

- **破坏性**：`wist-contracts` 0.x 的次版本号视为破坏性变更；下游（网关、agentd）
  必须同时抬这两个依赖。

## [0.18.0] - 2026-12-15

### 新增

- `harvest_work` 新增 **调度状态上报**（独立端点，不改 v1 既有 `deny_unknown_fields` 报文）：
  - `REPORT_SCHEDULE_KIND`（`report_harvest_schedule`）、`ReportHarvestSchedule`、
    `HarvestAutoRun`、`HarvestScheduleAccepted`；
  - 采集器上报「上次自动轮次结果（定时 / 重试）」与「下次自动采集时间（含抖动）」，
    供网关页展示自动采集状态。

## [0.17.0] - 2026-12-13

### 变更

- 依赖 `wist-contracts` 0.17 → **0.18**：契约把办公终端三面
  （`session` / `autostart` / `device`）加进 `DISCOVERY_ASPECTS` 闭集，
  报文层随之抬版，避免下游同时解析到两份 contracts（类型互不认识）。

### 兼容性

- **破坏性**：`wist-contracts` 0.x 的次版本号视为破坏性变更；下游（网关、agentd）
  必须同时抬这两个依赖。

## [0.16.0] - 2026-11-30

### 变更

- 依赖 `wist-contracts 0.17`（新增 `WorkSpecSource.suffixes` / `LogsCapabilities.suffixes`）。
  报文形状由 contracts 定义，本包无新增端点。

## [0.15.0] - 2026-11-27

### 变更（依赖）

- 对齐 `wist-contracts 0.16.0`（新增主机流记录契约 `host_flow`：`HostFlowRecord` 与词表）。
  本仓代码无改动；对外暴露 contracts 类型，**必须与 contracts 0.16 一起用**。

## [0.14.0] - 2026-11-26

### 变更（依赖）

- 对齐 `wist-contracts 0.15.0`（新增采集来源 `HostFlow`：主机流记录）。本仓代码无改动；
  对外暴露 contracts 类型，必须与 contracts 0.15 一起用。

## [0.13.2] - 2026-11-22

### 变更（依赖）

- 对齐 `wist-contracts 0.14.0`。本仓代码无改动；对外暴露 contracts 类型，
  必须与 contracts 0.14 一起用。

## [0.13.1] - 2026-11-22

### 新增

- `AgentStatusReport.exec_capabilities: Option<ExecCapabilities>`（加性、`serde(default)`）：
  agent 上报本机**真实登记的 opcode**；`None` = 旧版本，网关按“未知”处理。
- `command_kind::ACTION_PLAN = "action_plan"`：`params` 是完整的 `ActionPlan` JSON；
  ack 只回「已入队 / 被拒」（原因码写在 `detail`）。

### 变更（依赖）

- 对齐 `wist-contracts 0.13.0`（新增 `ActionPlanStep.args`）。本仓报文定义无改动；
  `ReportActionResult.result` 直接嵌的是 contracts 的 `ActionResult`，必须与 contracts 0.13
  **一起用**，否则树里会同时出现两份 `ActionPlan`。

## [0.13.0] - 2026-11-21

### 变更（依赖）

- 对齐 `wist-contracts 0.12.0`（新增采集来源 `KeyProcessMetrics`）。本仓报文定义无改动；
  报文里直接引用 contracts 的领域类型，所以随 contracts 升 minor。
- 必须与 contracts 0.12 **一起用**，否则会同时链入两份 contracts。

## [0.12.0] - 2026-11-14

### 新增（`harvest_work`：云采集器的工作授权报文）

与 `agent` 的 work seam 同形，但**不复用**那条 seam（worker 不是被纳管的机器）：

- 身份：`HarvestEnrollmentRequest` / `HarvestEnrollmentEnvelope` / `HarvestCertificateRenewal`
  （带 `new()` 构造器）/ `HarvestCertificateRenewed`；主体由网关按 `worker_id` 填，CSR 里的
  subject/SAN 一律忽略。
- 工作授权：`PollHarvestWork` → `HarvestWorkGrant`（`standing` + `one_shot` + `sequence`）、
  `AckHarvestWork`、`ReportHarvestResult` / `HarvestResultAccepted`。
- spec：`HarvestSpec`（`credential_ref` 只是引用名，真值不进网关）、`HarvestCadence`
  （`daily` / `interval` / `on_demand`，**普通结构 + `mode` 字段**：serde 的 `deny_unknown_fields`
  对 tagged enum 不生效）、`OneShotHarvestWork` / `OneShotHarvestSpec`。

全部 `#[serde(deny_unknown_fields)]`；按 `wist-contracts` 的并存约定，只增不删，非加性变更新开 v2。

### 为什么升 minor

新增公开模块 `harvest_work`（下游能看到全新的报文面）。

## [0.11.0] - 2026-11-10

### 变更（依赖）

- 对齐 `wist-contracts 0.11.0`（采集状态改多字段正交模型）。本 crate 没有任何报文
  结构改动：采集结果仍随 `AgentLocalStandingWork.collection` 透传，字段变化由 contracts 拥有。

### 为什么升 minor

- 本 crate 的公开 API 直接重导出 contracts 类型，下游能看到 contracts 的结构变化
  （`AgentLocalCollection` 新增 `prerequisites` / `result` / `reasons`）。

## [0.10.4] - 2026-11-03

### 新增

- **`metrics_labels::rules::validate_shape`**：只判单键自身（键闭集 / 值文法 / `env` 闭集 /
  词表 / 数量），不判 `app` 依赖。写路径上的「逐键增量」用它 —— 一次 PUT 可能只改一个键，
  中间态（`role` 还在、`app` 刚被删）不成立并不代表**合并后的生效值**不成立。
  组合校验继续由 `validate_labels` 在生效值上做。

## [0.10.3] - 2026-11-03

### 变更

- **`metrics_labels::rules::ROLES` 扩到规范 §3.4 + §13 的并集**：补上
  `arbiter` / `config` / `control-plane` / `keeper` / `learner` / `mongos` / `observer` /
  `pd` / `sentinel` / `tidb` / `tikv`。此前只有 9 个基础词，网关按注册表写出的
  `role=sentinel` 会被 **agent 侧整包拒收**（表现为指标静默没有选择类 label）。
- 词表仍是**闭集**：每 app 自由扩展角色词会让 `{role=...}` 静默分裂，
  新增角色继续走「改这里 + 规范登记」。

## [0.10.2] - 2026-11-03

### 新增

- **`ReportAgentFactSummary` 增加 `service_units` / `container_names`**（`#[serde(default)]`）：
  选择类 label `app` 的**高置信度证据**（服务管理器单元名 / 容器名）。
  二者**进内容摘要**（`FactContent`，摘要版本 `fact-v4`）—— 证据变了却不改摘要，
  会让指标永远带着旧用途，且没有任何一层能发现。
- `ReportAgentFactSummary::with_evidence(...)`：与 `with_probe_paths` / `with_display` 同形，
  不往 13 个位置参数的构造函数里再加两个。

### 升级注意

- **网关与 agentd 应同批升级**：这两个字段在 `deny_unknown_fields` 的报文里，
  旧网关收到新 agentd 的摘要是 400（整包拒收）。反过来（新网关 + 旧 agentd）没问题 ——
  字段缺省为空，`app` 留空。

## [0.10.1] - 2026-11-03

### 新增

- **`refresh_what::ALL`**：全部已知刷新来源的常量表（校验 `RefreshParams` 用）。
  放在这里而不是让两侧各写一份 —— 词表漂移的表现是「网关能发、agent 判成未知来源」，
  而命令那时只会回一个 `failed`，排障要翻两边的源码。

## [0.10.0] - 2026-11-03

### 新增

- **`metrics_labels` seam（v1）**：选择类 label（`env` / `cluster` / `app` / `role` …）的下发与
  管理面报文。包含 agent 拉取请求/响应、管理面生效值视图、逐键手工覆盖请求。
  为什么单开一条 seam：`AgentStatusReport` / `WorkGrant` / `AgentUplinkGrant` 两侧都是
  `deny_unknown_fields`，给它们加字段会让旧 agentd 整份解析失败（舰队级停摆）。
- **`metrics_labels::rules`**：键闭集、值文法、`env` 闭集、`role` / `tier` 词表、
  `app` 依赖与数量上限的**可执行规则**。放在 seam crate 是为了让网关（写）与 agentd（收）
  共用同一份 —— 两处各写一份必然漂移，表现为「网关放行、agent 拒收、指标静默没 label」。
- **`status::command_kind::REFRESH`（`"refresh"`）与 `RefreshParams`**：一次刷一组知识/期望状态。
  词表 `facts` / `policies` / `work` / `metrics-labels` / `credentials` / `uplink`；
  其中 `uplink` **不进** `--all`（它直接决定“发不发、发到哪”）。

### 升级注意

- 本版只有加性变更，旧网关/旧 agentd 不受影响；新能力靠**新端点**生效，
  旧对端不会调用，新对端遇旧对端 404 后回落本地行为。
- `refresh` 的参数词表与 CLI 子命令同名（`metrics-labels` 用连字符）：运维在命令台账里读到的
  值必须能直接抄回 `--only`。

## [0.9.5] - 2026-11-01

### 新增

- **`command_outcome::ACCEPTED`（`"accepted"`）**：agent 侧的**阶段回报** —— 命令已被取走、
  正在执行，终态随后还会再来一条。
  网关收到它只记「已认领」（`claimed_at`），**不**结束投递（`acked_at` 仍为空）。
  为什么需要它：一条目录调查默认要跑两分钟，而结果 ack 只在跑完之后才回 —— 没有这个阶段，
  管理面整段扫描都只能显示「等待认领」，运维会以为命令丢了。

### 升级注意

- **gateway 必须先于 agentd**。`AgentCommandAck.outcome` 是开放字符串，旧网关不校验它，
  于是会把 `accepted` 当成终态落库：命令被提前收口、结果再也对不上号。
  新网关不认识这个词也没关系（旧 agentd 不会发）。
- 不要把 `accepted` 当作终态词使用：它不是结果，只是「正在跑」的信号。

## [0.9.4] - 2026-10-30

### 新增

- **`command_kind::INVESTIGATE`（`"investigate"`）**：一次性只读调查的命令 kind。
  `params` 是题目自己的 JSON（`topic` + 题目选项），不认识的值由 agent 回 `unsupported`；
  完整报告不走控制面 —— ack 只回结论摘要，报告本体走数据面 ` IVSREP: ` 帧。
- **`AgentStatusReport.investigation_capabilities`**（加性字段）：agentd 上报自己实现的
  调查面与是否 root（`wist_contracts::capability_report::InvestigationCapabilities`）。
  网关据此**在入队前**校验——把“这台机器不会”与“命令执行失败”分开。
  `None` = 旧 agentd 没报：网关按“未知”处理，只允许已确认支持的面。

### 升级注意

- 与同文件其它新增字段同一条规则：`AgentStatusReport` 是 `deny_unknown_fields` 的，
  **gateway 必须先于 agentd**；否则旧网关会拒收带这个字段的新报文。
- 依赖 `wist-contracts ≥ 0.9.9`（`InvestigationCapabilities` 在那里定）。

## [0.9.3] - 2026-10-26

### 新增

- **`status` seam：通用的一次性命令信封**（`AgentStatusAck.commands` +
  `AgentCommand`；`AgentStatusReport.command_acks` + `AgentCommandAck`）。
  复用了 agentd 每 3s 的状态上报回执 —— agent 没有入站监听面，这是唯一由网关**回话**的通道。
  - 报文只承载**一个开放信封**：`{ command_id, requested_at_ms, kind, params }`；
    新增一种命令只加 `command_kind` 里的一个值，**不再改报文形状**（未知 `kind` 由 agent 回
    `unsupported`，不至于让整份回执解析失败）。
  - 结果同样是开放词表：`succeeded` / `failed` / `no_uplink` / `throttled` / `stale` / `unsupported`，
    另有两个**仅网关侧**的值 `superseded`（被同 kind 的新命令覆盖）/ `expired`（超过待执行窗口）——
    它们出现在管理面查询里，agent 不会回这两个值。
  - 首个实现：`kind = "refresh_facts"`（网关发起重采 + 重报）。
  - ⚠ 升级顺序：`AgentStatusReport` 是 `deny_unknown_fields`，**gateway 必须先于 agentd**；
    否则旧网关会拒收带 `command_acks` 的新报文（与本文件其它新增字段同一条规则）。
  - 两个字段都是空集合时省略：没有命令 / 没有结果时字段不出现，旧对端不受影响。

- **`discovery_snapshot` seam**（`agent/discovery-snapshot:poll`）：`PollDiscoverySnapshot` /
  `DiscoverySnapshotGrant`，用于控制面按机器下发「原文快照（DSNAP）上送」的开关与周期。
  - 刻意新开端点，而不是给 `AgentUplinkGrant` / `DiscoveryPoliciesReturned` 加字段：那两个契约
    两侧都 `deny_unknown_fields`，加字段会让「新网关 + 旧 agentd」解析失败。独立端点两个方向
    都安全（旧 agentd 不调用；新 agentd 遇旧网关 404 后回落本机配置）。
  - 请求里可搭车 `AppliedDiscoverySnapshot`（实际生效值），让管理面看到「配置 vs 生效」。
  - 网关**没有设置**时回 `204`：Agent 继续用本机 `[discovery]`，而不是被一个空设置压掉。

## [0.9.2] - 2026-10-24

### 新增

- **`impl From<DiscoveryPoliciesReturned> for DiscoveryAspectPolicySet`**：两端之间的
  **唯一**转换，两侧都是穷尽解构 —— 以后无论哪一边加字段，编译器都会直接指到这里。
  以前调用方用 `DiscoveryAspectPolicySet::new(..)` 自己重建，而那个构造器不认识后加字段；
  `probe_paths` 就这么被丢过一次（agentd 0.9.2 修复），代价是 `path_exists:` 判定的面
  （数据库 / 容器 stdout）在真机上永远授不了权。

### 测试

- `from_set` 的用例补上 `probe_paths`：以前造表用的就是那个会把白名单置空的构造器，
  所以“网关漏拷一行”也能全绿 —— 这条链路的**两端**现在都有断言了。

## [0.9.1] - 2026-10-23

### 新增（D7 能力协商）

- **`AgentStatusReport` 增 `logs_capabilities`**（可选）：agent 报自己能承接的
  `file_inputs` / `multiline_modes` / `exporters`（类型定义在
  `wist_contracts::capability_report::LogsCapabilities`）。

  为什么不让网关按 `version` 推：版本号只能回答“新旧”，回答不了“这一版在**这个环境**里
  真能不能采”（导出器依赖的二进制可能没装）。而回滚场景里最容易出错的正是
  “新目录 + 回滚后的 agent” —— 网关必须看 agent **自己说了什么**。

  `None` = 旧 agentd 没报：网关按“未知”处理，依赖新能力（glob / 新导出器）的单元不算可采。

### 兼容性

- 只增可选字段，旧 agentd 不报仍能解析。
- ⚠ 反方向不兼容：本结构是 `deny_unknown_fields` 的，旧网关收到新字段会**整份拒收**。
  所以 D7 的发布顺序是**网关先升级**，agentd 才能开始带这个字段。

## [0.9.0] - 2026-10-18

### 新增

- **`agent/facts` 上报增加路径探测结果**：`ReportAgentFactSummary` 增加 `probed_paths` /
  `present_paths`（`serde(default)`），用 `with_probe_paths` 补齐 —— 不往已有 13 个位置参数的
  构造函数里再加两个。
- **`agent/discovery-policies:poll` 返回 `probe_paths`**：网关从采集目录的 `path_exists:` 条件推导；
  旧网关不带该字段时为空表（不探测）。

### 升级说明

- 两个新字段都带默认值，但两侧报文统一 `deny_unknown_fields`：**新 agentd → 旧网关**会因未知字段
  被拒整份上报。发布顺序：网关先、agentd 后。

## [0.8.0] - 2026-10-11

### 变更（不兼容）

- **对齐 `wist-contracts` 0.8**（后者把 agent 的本地运行配置 `agent_config` 移出、删了该模块）。
  本 crate 对外 API 未变，但它 re-export 了 `wist_contracts` 的领域类型，**消费方需同样升到
  `wist-contracts` 0.8** —— 否则依赖图里出现两版 `wist_contracts`，跨边界类型对不上。

## [0.7.0] - 2026-10-09

### 变更（不兼容）

- **对齐 `wist-contracts` 0.7**：依赖由 `0.3` 升到 `0.7`（0.4–0.7 期间 `enrollment` / `gateway` 系列 /
  `work` / `agent_uplink` 的 seam 报文陆续迁入本 crate，其余为领域 / 状态类型的位置收敛）。
  本 crate 对外 API 未变，但它 `pub use` 了 `wist_contracts` 的领域类型（如 `work::StandingWork`
  / `OneShotWork`、`enrollment::HostProfile`），**消费方需同样升到 `wist-contracts` 0.7** ——
  否则依赖图里出现两版 `wist_contracts`，跨边界类型对不上。

## [0.6.0] - 2026-10-06

### 变更（不兼容）

- **模块名统一到「seam 主题」口径**。同族此前混着两套口径，且 `gateway` 是「接收方进程」名，却装了
  4 条互不相干的 agent seam（杂物袋）。现统一为「**一个模块 = 一条 seam 路由**」的裸主题名
  （与 `api-seam-inventory.md` §7「一条 seam = 一组 `{route, req, resp}`」一致）：
  - `agent_status` → **`wist_api::status`**（`agent/status`）
  - `agent_uplink` → **`wist_api::uplink`**（`agent/uplink:poll`）
  - `gateway` 拆成 4 个：
    - `wist_api::action_plan` — `DispatchActionPlan` / `ActionPlanAck` / `ActionPlanAckBuilder` /
      `AckStatus` + `DISPATCH_ACTION_PLAN_KIND` / `ACTION_PLAN_ACK_KIND`（`agent/action-plan`）
    - `wist_api::action_result` — `ReportActionResult` / `ResultAttestation` / `ActionResultAck` +
      `REPORT_ACTION_RESULT_KIND`（`agent/action-results`）
    - `wist_api::facts` — `ReportAgentFactSummary` / `FactSummaryAccepted` / `FactSummaryAckStatus` +
      `REPORT_AGENT_FACT_SUMMARY_KIND`（`agent/facts`）
    - `wist_api::discovery_policies` — `PollDiscoveryPolicies` / `DiscoveryPoliciesReturned` +
      `POLL_DISCOVERY_POLICIES_KIND`（`agent/discovery-policies:poll`）

  改完 8 个模块口径一致：`enrollment` / `status` / `uplink` / `work` / `action_plan` /
  `action_result` / `facts` / `discovery_policies`。
  **线上 JSON 全不变**（包括 `kind` 串、`api_version`）；消费方只需改 `use` 路径。原 re-export
  别名模块 `wist_api::gateway`（含 `gateway::AgentStatusAck`）随之删除——`AgentStatusAck` 仍是
  `status` 里的唯一定义。

### 文档

- crate 定位修正为**只承载 agent 面 seam**（`gateway ↔ agentd`）：center 面 seam（`gateway/register`、
  `gateway/status` …）由 `wist-control` 按模型生成，原 `edge ↔ gateway ↔ center` 描述过宽。
  README 模块表按 seam 主题重列（一个模块一行）。

## [0.5.1] - 2026-10-06

审查后的收口与测试补齐。**非破坏**（公共路径不变）。

### 修复

- **去掉 `AgentStatusAck` 的第二份定义**：它原先在 `agent_status` 与 `gateway` **各定义一份**——
  同 crate 里两份同名报文正是本 crate 要消灭的漂移（wire 相同，任一侧改字段就变成「同名不同形」）。
  现在 `agent_status` 是唯一定义，`wist_api::gateway::AgentStatusAck` 改为 **re-export**（旧路径仍能用）。

### 新增

- **seam 契约集成测试**（`tests/wire_contract.rs`）：钉住 11 个 envelope `kind`、5 个模块的 `CURRENT`/`API_VERSION`、
  各报文的**线上字段集**与 **`deny_unknown_fields` 兼容策略**，并为每条 seam 备了**黄金样例 JSON**
  （发送端/接收端 parse 同一份，即 `api-seam-inventory.md` §6.5 的落点）；另含枚举线上名/未知变体拒收。
- 4 个模块（`agent_status` / `agent_uplink` / `gateway` / `work`）补齐与 `enrollment` 同款的
  **模块级守护测试**：`CURRENT == "v1"` + re-export 领域类型的**编译期身份断言**。

### 文档

- README 模块表补全（原先只列了 `enrollment`）；修正 `agent_uplink` 里指向已迁出报文的陈旧引用。

## [0.5.0] - 2026-10-05

### 变更

- **`gateway` / `work` / `agent_uplink` 规范成 `v1` 子模块结构**（与 `enrollment` / `agent_status`
  一致）：新增 `<mod>::v1::API_VERSION` 与 `<mod>::CURRENT`；报文路径 `<mod>::<Item>` 经
  `pub use v1::*` **保持不变**（无破坏）。

## [0.4.0] - 2026-10-05

### 新增

- **`work` seam 模块**：`PollWork` / `WorkGrant` / `AckWork` / `WorkAccepted` / `ReportWorkResult` /
  `WorkResultAccepted` + kind 常量（由 `wist-contracts::work` 迁来，**线上 JSON 不变**）；
  re-export `WorkGrant` 内嵌的 `StandingWork` / `OneShotWork`。
- **`agent_uplink` seam 模块**：`PollAgentUplink` / `AgentUplinkGrant`（由 `wist-contracts::agent_uplink`
  迁来，**线上 JSON 不变**）。「状态」类 `AgentUplinkState` 仍留 `wist-contracts`，这里 re-export。

### 说明

- 这是「报文 vs 领域」的切分：**报文**进本 crate，**领域 / 状态**（`WorkSpec*` / `WorkKind` /
  `StandingWork` / `OneShotWork` / 状态常量 / 可执行性判定 …）留在 `wist-contracts`。

## [0.3.0] - 2026-10-05

### 新增

- **`gateway` seam 模块**：agent 面其余 seam 报文整体收进本 crate —— action-plan
  （`DispatchActionPlan` / `ActionPlanAck` / `AckStatus`）、action-results（`ReportActionResult` /
  `ResultAttestation` / `ActionResultAck`）、facts（`ReportAgentFactSummary` / `FactSummaryAccepted` /
  `FactSummaryAckStatus`）、discovery-policies（`PollDiscoveryPolicies` / `DiscoveryPoliciesReturned`）
  及 kind 常量。由 `wist-contracts::gateway` 整体迁来（**线上 JSON 不变**）；re-export 引用到的
  `ActionPlan` / `ActionResult` / `FinalStatus` / `DiscoveryAspectPolicy(Set)`。

## [0.2.0] - 2026-10-05

### 新增

- **`agent_status` seam 模块**：`agent/status` 的报文收进本 crate ——
  `AgentStatusReport`（agentd 周期上报）/ `AgentStatusAck`（回执），以及
  `AgentWorkState` / `AgentWorkStateChange` / `AgentCertificateStatus` / `AgentCredentialRenewal`，
  由 `wist-contracts::gateway` 迁来（**线上 JSON 不变**）。re-export 引用到的 `HostProfile` /
  `AgentLocalWork` / `AgentUplinkState`；结构沿用版本子模块（`agent_status::v1` + `CURRENT`）。

## [0.1.2] - 2026-10-05

### 变更

- **`enrollment` 按版本分模块，为 API v1/v2 并存做结构准备**：报文移入 `enrollment::v1`，
  `enrollment::EnrollmentRequest` 等经 `pub use v1::*` **路径不变**（无破坏）。新增
  `enrollment::CURRENT`（= v1 的线上版本号）与 `enrollment::v1::API_VERSION`。
  约定见 `wist-design/.../api-seam-inventory.md` §7。

### 内部

- 补守卫测试：钉住 `EnrollmentRequest` / `EnrollmentOutcome` 的线上字段集、`CURRENT` 与报文
  `api_version` 一致、re-export 的领域类型确为 `wist-contracts` 的那几个（编译期身份断言）。

## [0.1.1] - 2026-10-05

### 变更

- 依赖 `wist-contracts` 由 `0.2` 升到 **`0.3`**（后者移出了本 crate 承接的 enrollment 报文；
  领域类型不变）。

## [0.1.0] - 2026-10-05

首个版本：把跨进程 **API seam** 的报文收进一个独立 crate，让「同一条 seam 两侧用同一份定义」。

### 新增

- crate `wist-api` 与模块 `enrollment`：`agent/enroll` 与 `agent/credentials:renew` 两条 edge seam 的报文
  - `EnrollmentRequest`（含 `api_version` / `kind` / `certificate_signing_request`）
  - `EnrollmentEnvelope` / `EnrollmentOutcome` / `EnrollmentStatus`
  - `CredentialRenewal` / `CredentialRenewed`
  - 稳定 wire kind 常量：`SUBMIT_ENROLLMENT_REQUEST_KIND` / `RENEW_AGENT_CREDENTIAL_KIND`
- re-export 报文引用的**领域类型**（`HostProfile` / `AgentIdentity` / `AgentIdentityStatus` /
  `CredentialBundle` / `InitialConfig` / `PolicyBinding`），调用方从 `wist_api::enrollment` 一处取齐。

### 说明

- 报文原定义在 `wist-contracts::enrollment`；此类**领域类型仍留在 `wist-contracts`**（两侧共同底座），
  seam 报文（请求/响应体）迁到本 crate。`wist-contracts` 下一次发版将删除这些报文副本。
- 本 crate 只承载**跨进程 wire 报文**，不承载数据面/内部对象。
