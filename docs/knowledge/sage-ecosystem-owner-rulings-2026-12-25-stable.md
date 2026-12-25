---
title: SageOS 仓库能力集群 · 2026-12-25 Owner 裁定与条件包分波准入台账
doc_type: knowledge
module: sage-ecosystem
topic: owner-rulings-2026-12-25
status: stable
created: 2026-12-25
updated: 2026-12-25
owner: self
source: human+ai
---

# SageOS 仓库能力集群 · 2026-12-25 Owner 裁定与条件包分波准入台账

> 本文记录 Founder / Owner 于 **2026-12-25** 对工作区盘点报告（[sage-ecosystem-workspace-inventory-2026-12-25-stable.md](sage-ecosystem-workspace-inventory-2026-12-25-stable.md) §4）中 `T01–T04` 及四项主源冲突的正式裁定，并同步更新 `D-M2-01..10` 十个 `CONDITIONAL` 条件包的分波准入状态。
>
> 边界声明：本台账属于上游能力供给治理裁定记录，**不修改** `sage-ecosystem-secondary-plan-v2-stable.md` 冻结副本、不改动 D-61/D-63/D-78/D-84 宪法分母、不升 `contracts-pin.json` Pin、不宣称任何 `CONDITIONAL` 包已完成独立复验或已上架。完整 Founder 签认（含 `S-Q4` 与 6+2 工作流 Credits 定价）见跨仓治理签认件 `Sage-Native-soul/docs/governance/supply-admission-founder-signoff-2026-12-25.md`。

## 1. T01–T04 正式裁定汇总（2026-12-25）

| 议题 | 涉及资产 / 能力 | 2026-12-25 Owner 裁定 | 执行抓手与硬边界 |
|---|---|---|---|
| **T01** | `zjgulai/lightweight_ontology@92a42930`（`D-M2-01` / `D-M2-02`） | **批准净室剥离边界与串行推进**：硬剥离 47 行私有 diff、42 处内部路径与客户/品牌真实经营数值；先锁源仓指纹，再严格按 `04 → 02 → 01 → 03` 串行推进四条净室规格与 Sage 侧独立复验。 | 已生成机器源锁 [tmp/sage-batch-c/ontokit-cleanroom-source-lock.json](../../tmp/sage-batch-c/ontokit-cleanroom-source-lock.json)（15 个上游源文件 + 4 份净室草稿实算 SHA-256）；未建成的 M2 目标包及 `cleanroom-01` 缺失的 2 类变异夹具（`conflict_topic_mismatch`、`missing_crosswalk_note`）如实标 `PENDING_CLEANROOM_REBUILD`，不得提前放行。 |
| **T02** | `lillian-maker/voc-workbench`（`D-M2-07`） | **确认授权主体并硬剥离未授权词库**：确认 `zjgulai` 为 MIT 授予主体，同时补齐 Apache-2.0 SPDX/NOTICE 与 vendor 五源 SHA 追认；硬剥离未获许可的 `ai_nlp_voc` 词库，全面替换为 `DR-01～17` 合成测试夹具。 | 进入 M2 准入前须同时完成 `desktop-wb-v1` 适配、`D04-05` 卖家面脱敏门禁与独立验收人签认；未剥离词库前严禁打包进入 `.sagepack`。 |
| **T03** | 四项主源冲突（`D08-05`、`D08-06`、`D02-03`、`D08-11`） | **一锤定音收敛唯一主源**（见 §2 明细）：<br>1) `D08-05` 与 `D08-06` 收敛至云端 `Sage-2.0@b78992c`（`commerce` + `StoreRun` Outbox），`Sanbao` 本地账本仅作治理回执镜像（governance receipt mirror）；<br>2) `D02-03` 收敛至 `Sanbao`（`control_plane`）；<br>3) `D08-11` 收敛至 `CB-FC-007`（`read_only`），明令禁止写型 Admin GraphQL 映射。 | 其余并存提案降级为 `reference`，不再与主源竞争绑定；所有落点维持 `read_only` 权限上限与 `automation_slot=false`。 |
| **T04** | `zjgulai/Flowise`（`D-M2-08`） | **许可分区隔离并延后至 Wave 2+**：仅允许抽取 Apache-2.0 区域代码，硬排除 74 个商业版（enterprise）文件，且必须钉死精确 commit SHA；本包不纳入当前月底发版波次，统一延后至 **Wave 2+**。 | 保持 `read_only` 封顶与独立许可闭包复查，禁止把商业分区或未钉死分支混入任何 Wave 1 制品。 |

## 2. 四项主源冲突裁定明细（T03）

| 能力 ID | 裁定前状态 | 2026-12-25 唯一主源裁定 | 降级 / 禁止边界 |
|---|---|---|---|
| `D08-05` | 8 套预留账本并存，三路复核未收敛 | 云端 `Sage-2.0@b78992c`（`commerce` 预留/结算/释放主账本） | `Sanbao` 本地账本仅作为治理回执镜像（governance receipt mirror），不得反向充当记账真源；其余 7 套候选仅作参考 |
| `D08-06` | `StoreRun` Outbox 与 `Sanbao` append-only ledger 并存 | 云端 `Sage-2.0@b78992c`（`StoreRun` 幂等 Outbox） | `Sanbao` 本地账本仅承担治理回执镜像，不承载云端幂等投递权威态 |
| `D02-03` | `plugin_hub` / `voc-workbench` / `AI-Native-Organization` / `Sanbao` 四方并存 | `Sanbao`（`control_plane`） | `plugin_hub` 等外源候选仅作去重/重放比对参考，不再另起主源 |
| `D08-11` | `CB-FC-007`（active/runnable）与 `CB-FC-008`（planned/not_registered）分歧 | `CB-FC-007`（`read_only` 公开目录只读绑定） | 严禁映射任何写型 Admin GraphQL 接口；`CB-FC-008` 未注册态不作为本期放行依赖 |

> 注：`D06-09`、`D09-08`、`D07-04` 仍维持二次规划 §6 的治理签认门（其中 `D07-04` 受 T01 `lightweight_ontology` 串行净室与 D-78 独立复验约束），未在本轮跳过独立验收。

## 3. 十个 CONDITIONAL 条件包（D-M2-01..10）分波准入表

| 包 ID | 资产摘要 | 关联裁定 | 分波排期 | 当前状态 | 放行前必闭合硬门 |
|---|---|---|---|---|---|
| `D-M2-01` | `lightweight_ontology / tool_service`：OntoKit 只读 REST/CLI 语义微内核 | T01 | Wave 1 净室后置（待 04→02→01→03 闭环） | `CONDITIONAL`（未放行） | 完成 47 私有 diff / 42 内部路径 / 客户数值剥离；补齐 `cleanroom-01` 缺失 2 类变异夹具（6/6）；D-78 七字段 + 独立审查人签认；`engine_interface_version` / `Idempotency-Key` / 账务上下文对齐 |
| `D-M2-02` | `lightweight_ontology / extension_package`：Sage L2 semantic bridge exporter | T01 | Wave 1 净室后置（顺序 03，依赖 04/02/01） | `CONDITIONAL`（未放行） | 依赖 `cleanroom-04/02/01` 前置闭环；`StoreGate4Proof` 补齐与 0002 注册体对齐；D-78 独立签认 |
| `D-M2-03` | `Sanbao / tool_service`：只读确定性核算 MCP 与商业连接器契约 | T03（主源协同） | Wave 1 候选（与 6+2 MVP 协同核验） | `CONDITIONAL`（未放行） | D-63 三查、slug / `AccessPlan` 对齐、`read_only` 封顶、三权分离评审 |
| `D-M2-04` | `Sanbao / workflow`：收件信号受理三件套 | T03（主源协同） | Wave 1 候选 | `CONDITIONAL`（未放行） | 按 `CB-FC-002`（`D02-01`）形状适配、不得声称已接入、D-63 三查与独立复验 |
| `D-M2-05` | `mas_router_method / skill`：可校验化规则与口径检查器集 | — | Wave 2 | `CONDITIONAL`（未放行） | `SKILL.md` frontmatter 规范、M1 净室重写、M2 合成夹具独立复验 |
| `D-M2-06` | `mas_router_method / tool_service`：飞书群入站双通道连接器 | — | Wave 2 | `CONDITIONAL`（未放行） | 受控端点 + 超时对账语义、D-63 三查、群消息 PII 物理剥离 |
| `D-M2-07` | `voc-workbench / workbench`：VOC 工作台 | T02 | Wave 2（剥离词库后准入） | `CONDITIONAL`（未放行） | `zjgulai` MIT 授予主体已确认；补齐 Apache SPDX/NOTICE 与 vendor 五源 SHA；硬剥离 `ai_nlp_voc` 词库并替换为 `DR-01～17` 合成夹具；`desktop-wb-v1` 适配与 D04-05 复验 |
| `D-M2-08` | `Flowise / tool_service+extension_package`：allowlist/SSRF guard + evidence-receipt validators | T04 | **Wave 2+（明确延后）** | `CONDITIONAL`（未放行） | Apache-2.0 zone only、硬排除 74 个商业文件、钉死精确 commit SHA、`read_only` 封顶与独立许可审查 |
| `D-M2-09` | `plugin_hub / D02-03 dedupe`：唯一索引 + 重复采集重放比对 | T03 | Wave 2+（降级为 `Sanbao` `control_plane` 参照） | `CONDITIONAL`（未放行） | `D02-03` 主源已裁定归 `Sanbao`（`control_plane`）；若复用 `plugin_hub` 算法需先补 Top-N 具名锚点、D-63 三查与许可闭合 |
| `D-M2-10` | `Sage-2.0@b78992c / D08-05+D08-06`：StoreRun 预留/结算/释放 + 幂等 Outbox | T03 | Wave 1 核心底座（主源已收敛） | `CONDITIONAL`（未放行） | 已裁定云端 `Sage-2.0@b78992c` 为 `D08-05`/`D08-06` 唯一主源（`Sanbao` 本地账本仅作治理回执镜像）；按 MIT 上游字节源与 D-78 净室记录完成三权验收 |

## 4. 跨仓签认与关联真源指针

- **Founder 正式签认与 6+2 定价真源**：`Sage-Native-soul/docs/governance/supply-admission-founder-signoff-2026-12-25.md`（覆盖 `S-Q4` 与月底发版 6+2 工作流 Credits 正式定价裁定）。
- **OntoKit 净室机器源锁**：[tmp/sage-batch-c/ontokit-cleanroom-source-lock.json](../../tmp/sage-batch-c/ontokit-cleanroom-source-lock.json)（锁定 `lightweight_ontology@92a42930cf6096f174d995d59406771aef39e016` 15 个上游源文件与 4 份净室草稿 SHA-256）。
- **二次规划冻结终稿（未改动）**：[docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md](sage-ecosystem-secondary-plan-v2-stable.md)。
- **工作区盘点与全量 SHA-256 清单**：[docs/knowledge/sage-ecosystem-workspace-inventory-2026-12-25-stable.md](sage-ecosystem-workspace-inventory-2026-12-25-stable.md)（§2.1 / §2.2 / §6）。
