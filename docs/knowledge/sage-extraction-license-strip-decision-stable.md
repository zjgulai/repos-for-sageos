---
title: Sage 生态抽取授权与剥离决策清单（可抽/需剥离/禁抽）
doc_type: knowledge
module: sage-ecosystem
topic: extraction-license-strip
status: stable
created: 2026-12-16
updated: 2026-12-25
owner: self
source: ai
---

# Sage 生态抽取授权与剥离决策清单

> 配套：[施工单](sage-ecosystem-repo-contribution-map-stable.md) 第 8 节 337 行施工对照。
> 本文回答「这 337 行里，哪些仓现在就能抽、哪些要先剥离品牌/PII、哪些要先拿授权、哪些绝不能碰」。
> 许可事实来源：gh api 的 license.spdx_id + 根目录 LICENSE 文件，2026-12-16 实测；矩阵源仓 62（不含 SAGE-CORE 自建项）。这 62 仓 = 可抽 17 + 需授权 44 + 禁抽（专有许可，`BOS`）1；另列 `red` 为矩阵外禁抽仓（不在 62 行矩阵内）。

## 0. 决策总览
- **可抽**（开放许可，许可层可直接开工）：17 仓
- **需授权**（无 LICENSE 或专有，抽取前必须 owner 逐仓授权）：44 仓
- **禁抽**（专有许可或凭据历史，任何情况下不得抽取或转公开）：2 仓（矩阵内 `BOS` 1 仓 + 矩阵外 `red` 1 仓）

> 「可抽」指**许可层面**可抽；是否还要剥离品牌/PII/mock 由 §1 剥离规则另行约束。许可门 ≠ 内容门，两道都要过。

## 1. 剥离规则（跨所有仓，抽任何一行前套用）

| 风险类 | 命中行数（矩阵非none行） | 抽取动作 |
|---|---:|---|
| 品牌专属（Momcozy/客户KPI/竞品名单/真实经营数据） | 175 | 剥离全部品牌常量/真实值，只取字段/结构/算法，值层留空 |
| PII（客户/用户/作者身份、地址） | 28 | 脱敏或整段弃用，PII 一律不进 Sage 预设 |
| 合成 fixture/演示数据 | 108 | 不得当生产证据，只抽 schema/断言/负例 |
| 历史快照/已弃用通道 | 89 | 标注快照日期，落位前先核源仓现行版 |
| vendored 第三方/无许可代码 | 102 | vendored 上游指回不搬；无许可代码只参照重写不复制字节 |

## 2. 需授权清单（高权重 13 仓，owner 逐仓打勾即可解锁）

| 仓 | 可见性 | 矩阵行 | 风险计数 | 抽取前动作（owner 决策） |
|---|---|---:|---|---|
| `paper_to_skills` | public | 12 | pii=6 · brand-specific=27 · mock-only=22 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×27；PII 脱敏/弃用 ×6；mock 降级为 schema 参照 ×22 |
| `AI-Native-Organization` | public | 30 | brand-specific=4 · stale-history=1 · mock-only=3 · license=1 · pii=2 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×4；PII 脱敏/弃用 ×2；mock 降级为 schema 参照 ×3；vendored 上游指回不搬 ×1；先核源仓现行版 ×1 |
| `Career_map` | public | 20 | mock-only=11 · brand-specific=1 · license=6 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×1；mock 降级为 schema 参照 ×11；vendored 上游指回不搬 ×6 |
| `Reddit_VOC` | private | 13 | license=1 · mock-only=2 · stale-history=3 · brand-specific=6 · pii=2 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×6；PII 脱敏/弃用 ×2；mock 降级为 schema 参照 ×2；vendored 上游指回不搬 ×1；先核源仓现行版 ×3 |
| `inverse_engineer` | public | 8 | license=11 · mock-only=4 · brand-specific=3 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×3；mock 降级为 schema 参照 ×4；vendored 上游指回不搬 ×11 |
| `SI-Agent` | private | 7 | brand-specific=9 · pii=4 · license=2 · mock-only=1 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×9；PII 脱敏/弃用 ×4；mock 降级为 schema 参照 ×1；vendored 上游指回不搬 ×2 |
| `pmo` | private | 10 | brand-specific=9 · pii=3 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×9；PII 脱敏/弃用 ×3 |
| `mas_router_method` | public | 12 | mock-only=2 · brand-specific=1 · stale-history=2 · license=1 · pii=1 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×1；PII 脱敏/弃用 ×1；mock 降级为 schema 参照 ×2；vendored 上游指回不搬 ×1；先核源仓现行版 ×2 |
| `audits` | public | 8 | license=3 · mock-only=4 · brand-specific=2 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×2；mock 降级为 schema 参照 ×4；vendored 上游指回不搬 ×3 |
| `mkt53` | private | 6 | brand-specific=10 · pii=1 · mock-only=1 · stale-history=1 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×10；PII 脱敏/弃用 ×1；mock 降级为 schema 参照 ×1；先核源仓现行版 ×1 |
| `kb` | public | 8 | license=2 · stale-history=1 · mock-only=1 · brand-specific=1 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×1；mock 降级为 schema 参照 ×1；vendored 上游指回不搬 ×2；先核源仓现行版 ×1 |
| `data_achieve` | private | 9 | license=2 · stale-history=2 · mock-only=2 · pii=1 · brand-specific=2 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×2；PII 脱敏/弃用 ×1；mock 降级为 schema 参照 ×2；vendored 上游指回不搬 ×2；先核源仓现行版 ×2 |
| `audit_brand_content` | private | 6 | license=7 · brand-specific=3 · pii=1 · stale-history=1 | 补 LICENSE 或出具书面授权（当前无许可）；剥离 brand 常量 ×3；PII 脱敏/弃用 ×1；vendored 上游指回不搬 ×7；先核源仓现行版 ×1 |

> 其余 31 个需授权仓矩阵行 ≤2 或纯 context/derivative，默认冻结，owner 单独点名再解锁；不阻塞上表 13 仓。完整 44 仓机器可读版：`tmp/sage-distill-build/lic-decision-input.json`。

## 3. 可抽清单（17 仓，许可放行，套 §1 剥离规则后直接开工）

| 仓 | 许可 | 矩阵行 | 备注 |
|---|---|---:|---|
| `AD-Growth` | MIT | 2 |  |
| `Agent_hook` | MIT | 2 |  |
| `GEO-Agent` | Apache-2.0 | 8 |  |
| `Jev-dsh` | MIT | 4 |  |
| `Lute_AI_Video` | MIT | 3 | 根目录 LICENSE（MIT）；仓已 archived，只读参照 |
| `Native-ai-organ` | Apache-2.0 | 3 |  |
| `PR-Agent` | Apache-2.0 | 2 |  |
| `Sage-Native-soul` | MIT | 3 |  |
| `SageOS-Evo-Task` | MIT | 1 |  |
| `Sanbao` | MIT | 29 |  |
| `Signal-Agent` | Apache-2.0 | 1 |  |
| `flowagentic-training-playbook` | MIT | 2 | 双许可：LICENSE-CODE 与 LICENSE-CONTENT 分离，代码与内容分别约束 |
| `kb-nativo` | MIT | 2 |  |
| `lute-dsh-platform` | MIT | 13 |  |
| `lute_data_agent_plus` | MIT | 3 |  |
| `ob_knodge_base_graph` | CC0-1.0 | 1 |  |
| `stock_predict` | MIT | 1 | MIT 但含 vendored 上游（ZhuLinsen/daily_stock_analysis），抽取须保留上游版权 |

## 4. 禁抽清单（不得抽取、不得转公开）

| 仓 | owner | 原因 | 处置 |
|---|---|---|---|
| `red` | yueguz-jojo | 无开放许可 + git 历史含 API token 提交 | 永不抽取/转公开；已入库 token 须轮换 |
| `BOS` | zjgulai | 专有许可（LICENSE 标注 Proprietary，禁 copy/modify/derivative） | 仅取经营工作站概念/字段名，代码本体禁搬；owner 本人授权可豁免 |

注：`red` 不在 62 仓许可矩阵行内，故不计入 17 + 44 + 1 = 62 的算术；矩阵内禁抽仅 `BOS` 1 仓。

## 5. 给开发者的开工顺序（与 §2 授权对齐）

1. **先做 SAGE-CORE 4 项 P0 覆盖缺口（旧施工单 coverage-gap 口径）**（D01-01、D01-05、D01-07、D02-04）：账号无仓提供，Sage 核心自建，零外部依赖，现在就能写。注意 `catalog.json` 的证据态里这 4 项仅 `D01-05` 为 `GAP`，其余三项为 `IMPL-PART`；两套 `GAP` 同名不同义，引用须标明口径。
2. **可抽 17 仓里权重最高**：Sanbao(29 行,MIT)、lute-dsh-platform(13,MIT)、GEO-Agent(8,Apache-2.0)——许可已放行，套 §1 剥离即开工。
3. **等 owner 授权**：§2 前 4 名 paper_to_skills / AI-Native-Organization / Career_map / Reddit_VOC（矩阵行多且带 brand/PII）。
4. 每完成一仓抽取，回填本文该仓行状态（授权/剥离/禁抽 → done）。
