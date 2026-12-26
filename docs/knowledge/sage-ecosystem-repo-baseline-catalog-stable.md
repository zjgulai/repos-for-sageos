---
title: GitHub 可访问仓近一年基线目录（二次规划批次 A）
doc_type: knowledge
module: sage-ecosystem
topic: repo-baseline-catalog
status: stable
created: 2026-12-21
updated: 2026-12-26
owner: self
source: ai
---

# GitHub 可访问仓近一年基线目录（二次规划批次 A）

> 本文件是「Sage & Sage Store 体系能力二次规划」批次 A 的仓源基线。它只固化可核验的仓源事实、有效期、所有权、许可与 fork 自研信号；不把任何仓晋升为 D-61 能力来源基线，不宣称能力已抽取、已接入、已验收或已上架。全量逐仓机器真源为 [sage-ecosystem-repo-baseline-catalog-stable.json](sage-ecosystem-repo-baseline-catalog-stable.json)，SHA-256：`sha256:b65d5cb48a403865ed8d6a2de5a347e664054c28acbaeae9940166b2aac9b998`（2026-12-26 刷新快照；此前 2026-12-25 脱敏后 `391d5339`、2026-12-21 脱敏前 `de636b82` 及更早 `fa004c8e`、`1b7b7a86` 已废弃；批次 B 已将 `zjgulai/dsh-desktop` 从 `excluded_pure_fork_mirror` 移出）。2026-12-26 相对 2026-12-20 基线的变化见 §9；2026-12-25 盘点见 [sage-ecosystem-workspace-inventory-2026-12-25-stable.md](sage-ecosystem-workspace-inventory-2026-12-25-stable.md) §3.2。

## 1. 已确认口径

| 维度 | 批次 A 裁定 |
|---|---|
| 仓源全集 | `gh api user/repos?affiliation=owner,collaborator,organization_member`，共 134 仓（2026-12-26 刷新） |
| 有效期 | `pushed_at >= 2025-12-21`；归档仓一律排除 |
| 所有权 | `zjgulai` 自有与 fork 同权；`yueguz-jojo`、`lillian-maker`、`BestoreAlgorithm` 等可访问仓进入同一分母，不默认并入任何产品仓或 D-61 基线 |
| fork 准入 | 仅在存在自研证据时纳入：默认分支有 `zjgulai` 作者提交、默认分支领先上游，或存在候选自研分支 |
| fork 排除 | 无上述自研证据时记为 `excluded_pure_fork_mirror`；`pushed_at` 只证明同步时间，不证明所有权 |
| 产品拓扑 | D-84 的三仓另用 `linked_product_topology` 记录；其中 `lillian-maker/Sage-2.0` 不在 134 仓可访问全集内，不混入批次 A scope 分母 |
| 治理闸门 | P2/P3 继续锁定；本目录不修改 D-61、D-63、D-84、契约 pin、UD/GAP 或宪法分母 |

## 2. 分母对账

| 层级 | 数量 | 说明 |
|---|---:|---|
| 可访问 GitHub 仓 | 134 | zjgulai 126 + BestoreAlgorithm 4 + yueguz-jojo 2 + lillian-maker 2 |
| 纳入二次摸排 | 107 | 满足近一年、非归档、非空仓；5 个 fork 具自研证据 |
| 排除：归档 | 5 | AI_Company_Person、codex_research、Lute_AI_Video、reverse_engineer_mode、Session_Agent |
| 排除：近一年无推送 | 4 | Bestore 3 仓 + taches-cc-resources |
| 排除：纯 fork 镜像 | 13 | 含 BestoreAlgorithm/gtm-agents；无默认自研提交且无候选自研分支 |
| 排除：空仓 | 5 | bi_index_system、BI_survey、brain_model_kg、Cursor_skills、shopify_analysis |

MECE 校验：`134 = 107 + 5 + 4 + 13 + 5`，五个 `scope_status` 互斥且覆盖全量；JSON 每仓一条记录、无重名、无遗漏。`yueguz-jojo/pixelpet_jojo` 虽可浏览，但未出现在 owner/collaborator/org 可访问仓 API 全集内，因此不是「本账号仓」分母的一部分，未计入 134。

## 3. 与旧 114 卡基线的差量

| 项目 | 数量 | 结论 |
|---|---:|---|
| 旧贡献卡 | 114 | 作为差量分母 |
| 旧卡仍在纳入集 | 98 | 批次 B/C 直接重铸，不重复建卡 |
| 旧卡被排除 | 10 | 5 归档 + 5 空仓 |
| 新纳入仓 | 9 | `lillian-maker/SV-Agent`、`lillian-maker/voc-workbench`、`zjgulai/dsh-desktop`、`zjgulai/Flowise`、`zjgulai/lightweight_ontology`、`zjgulai/repos-for-sageos`、`zjgulai/Sage-2.0-account-unification`、`zjgulai/ST-Workbench`、`zjgulai/wechat-article-exporter` |
| 纳入集 | 107 | `98 + 9 = 107`，对账闭合 |
| 旧卡缺席全集 | 6 | `-AI`、`BI-Survey`、`VOC_world_lute`、`abi_dsh`、`audit-content-agent`、`magpie-horch` 已不可访问（2026-12-26） |

## 4. Fork 自研证据与许可风险

纳入 107 个仓中仅 5 个是 fork，且证据不同：

| Fork | 自研证据 | 仓许可 | 上游许可 | 批次 B 处置 |
|---|---|---|---|---|
| `zjgulai/Flowise` | 默认分支 100 条 `zjgulai` 作者提交；默认分支领先 106；候选自研分支 52 | `NOASSERTION` | `NOASSERTION` | 最高优先；冻结 `96f6ae46...`，按文件级许可与依赖闭包审查，禁止把上游第三方代码当本仓资产 |
| `zjgulai/dsh-desktop` | 默认分支无自研提交；候选自研分支记录 12 条（11 个对象 + 1 个异常字符串；10 个 `head_fetch_failed`、1 个 `sha_in_upstream=true`，均无确认的 `zjgulai` 提交） | MIT | MIT | 自研证据未确认；从候选分支抽取需逐提交净室核验，MIT 不自动覆盖第三方 vendored 内容 |
| `zjgulai/Sage-2.0-account-unification` | 默认分支无自研提交；1 条候选自研分支 | `NOASSERTION` | `NOASSERTION` | 属产品拓扑关联镜像，不作为独立能力供给；先核对 intended branch 与 `lillian-maker/Sage-2.0` 关系 |
| `zjgulai/wechat-article-exporter` | 默认分支无自研提交；1 条候选自研分支 | MIT | MIT | 只抽候选自研分支增量；上游分支即使领先 main 也不自动算本方资产 |
| `lillian-maker/SV-Agent` | `zjgulai/SV-Agent` 的 fork（identical 上游 main）；32 条分支 ahead（`sv/M1-*`…`sv/M3-*`）→ 32 条候选自研分支；默认分支继承 `zjgulai` 提交 100+（分页上限） | `NOASSERTION` | `NOASSERTION` | 2026-12-25 新建，私有；自研分支推进 M1–M3 工作，待 owner 裁定是否作为独立供给 |

「候选自研分支」定义为：分支头 commit 不在上游仓中可解析，或 commit author login 为 `zjgulai`。它证明值得深读，不证明文件可再分发；许可门仍须逐文件闭合。其余 13 个纯 fork 镜像只保留上游线索，不进入批次 B 深读。

## 5. 许可分布（107 个纳入仓）

| GitHub license 字段 | 数量 | 含义 |
|---|---:|---|
| MIT | 59 | 仓级识别为开放许可；仍需查依赖、品牌素材和 PII |
| `NOASSERTION` | 39 | GitHub 未识别；不等于无许可，也不等于可抽取；批次 B 必须读 LICENSE/NOTICE/依赖闭包 |
| Apache-2.0 | 8 | 关注 NOTICE、专利条款与第三方混合许可 |
| CC0-1.0 | 1 | 仍需核对内容与素材真实来源 |

`NOASSERTION` 仓包括 `BOS`、`data_achieve`、`Flowise`、`pmo`、`Reddit_VOC`、`SI-Agent`、`SV-Agent`、`Sage-2.0-account-unification` 等。批次 A 不因仓主为本人而推定授权，也不因旧卡曾标记许可风险而跳过复核。

## 6. 本地/非全集仓源

D-84 三仓映射：

| 逻辑仓 | 本地路径 | GitHub remote | 当前 GitHub HEAD | 是否计入 134 |
|---|---|---|---|---:|
| `Sage` | `<WORKSPACE_ROOT>/Sage_hub/Sage` | `zjgulai/Sanbao` | `3962d729aac5da18c40d8df0b4cf74d89f3f172a` | 是 |
| `Sage-2.0` | `<WORKSPACE_ROOT>/Sage_hub/Sage-2.0` | `lillian-maker/Sage-2.0` | `11e8d3f432ead52d757ac9388713eba2d1284e98` | 否 |
| `Sage-Native-soul` | `<WORKSPACE_ROOT>/Sage_hub/Sage-Native-soul` | `zjgulai/Sage-Native-soul` | `623101acbaa91c724509a1f61737b9e3cd46ee43` | 是 |

本地 `Sage-2.0` 当前分支 HEAD `cc86a07fe07b09885721a239790a3af53a64872d` 与远端 `main` 不一致（2026-12-25 实读本地 main HEAD 已为 `b78992c5ac9ae8a01f2fcd7cf9ad669989c71a8d`；本句为 12-21 快照）。批次 B 若把它作为产品事实，必须先裁定 intended source revision；不得用本地工作树 SHA 冒充 GitHub 仓版本。

## 7. 批次 A 的边界

批次 A 已固化的只有仓源目录与准入分母。以下仍待批次 B/C/D：

1. 107 仓逐个贡献卡与 108 原子能力的边级复核；
2. 每仓实现级能力件到六类基础资产（workflow / workbench / skill / knowledge_base / extension_package / tool_service）的形态裁定；
3. 每条能力件到 13 条价值流（9 条业务流 + 4 条能力供应流）、20 场景与 53 席的服务映射；
4. `expert_template` / `industry_bundle` 组合层方案；
5. 六联单、双七维门禁、绑定契约 v2 的升 pin 与三仓锁步；
6. P2/P3 解锁评审。

因此，本目录只能称为「二次规划批次 A 基线」，不能称为已落地的六类产品形态或已验收能力清单。

## 8. 机器真源与可复现性

JSON 行包含：仓库全名、owner、scope_status、origin、private、archived、pushed_at、created_at、default_branch、head_sha、head_date、head author、license、upstream license、size、language、description、fork parent/source、ahead 信号、候选自研分支、prior_card、delta。

复现口径：以同一 GitHub 认证账号查询 `user/repos`，再按本文件规则计算；快照时间 `2026-12-26T14:05:02Z`（前序：2026-12-20T17:42:12Z，2026-12-25 脱敏重算）。后续若仓库新增、转私、归档或 fork 产生自研提交，只更新对应 row 与 summary，不重跑已闭合的旧 114 全量施工单。

## 9. 2026-12-26 刷新记录（对比 2026-12-20 基线）

数据来源：认证 `gh api user/repos?affiliation=owner,collaborator,organization_member`（2026-12-26）+ GraphQL 逐仓 head / license + REST fork 扫描；规则不变（`pushed_at >= 2025-12-21`、archived 排除、空仓排除、fork 须自研证据）。`activity_cutoff` 保持 `2025-12-21` 不滚动，便于与 2026-12-20 基线对账。

- 可访问全集 **138 → 134**：`zjgulai` 131→126、`BestoreAlgorithm` 4、`yueguz-jojo` 2、`lillian-maker` 1→2。
- 纳入 **110 → 107**（私有 46→49；fork 4→5）；排除：归档 5、无近一年推送 5→4、纯 fork 镜像 13、空仓 5。
- 不可访问（7）：`zjgulai/-AI`、`zjgulai/BI-Survey`、`zjgulai/VOC_world_lute`、`zjgulai/abi_dsh`、`zjgulai/audit-content-agent`、`zjgulai/magpie-horch`（6 个原 included 旧卡）+ `zjgulai/index`（原 excluded_stale）。
- 新增（3）：`zjgulai/ST-Workbench`（public, MIT, 2026-12-22）、`zjgulai/repos-for-sageos`（public, MIT, 2026-12-25）、`lillian-maker/SV-Agent`（private fork of `zjgulai/SV-Agent`，32 条候选自研分支 ahead，入选）。
- 公开 → 私有（4，均原 included）：`AD-Growth`、`lute-ai-company-demo`、`lute-momcozy-audit-history`、`lute-momcozy-platform`。
- HEAD 变化（7 仓）：`lillian-maker/voc-workbench` cc1b7ea5→80cd76f5、`AD-Growth` 5bcc4d53→8af02737、`PR-Agent` 55513c28→7420069c、`Sage-2.0` a1357d51→b4ade7d5、`Sage-Native-soul` 1f989928→623101ac、`Sanbao` c1e46e3f→3962d729、`audit_brand_content` 6a9a803b→ee9d31e9；`paper_to_skills`、`data_achieve` 仅 `pushed_at` 变化。
- 许可分布（107 included）：MIT 59 / `NOASSERTION` 39 / Apache-2.0 8 / CC0-1.0 1（无许可漂移）。
- 差量：保留 98、新纳入 9、排除 10、excluded_new 17；旧卡缺席全集 6。
- 若把有效期滚动到 2025-12-26：`PromptMasterAI`、`SmartShelf-Auditor-AI`、`gtm-agents` 3 仓会转 `excluded_stale`（本期未滚动）。
- `linked_product_topology` 的 `Sanbao`、`Sage-Native-soul` GitHub HEAD 已刷新；`lillian-maker/Sage-2.0` 仍为 `11e8d3f4`（不变）。
