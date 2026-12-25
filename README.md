# repos-for-sageos

> 组成 SageOS（Sanbao）的核心底层仓库能力集群 —— 仓源盘点、能力蒸馏与二次规划资料库。

本仓库汇总 `zjgulai` 账号可访问 GitHub 仓库的近期基线、六类资产能力蒸馏与二次规划结论：哪些仓库可以供给 SageOS 的 10 域 / 36 子模块 / 108 项原子能力，当前卡在哪些许可与治理门，以及还有哪些任务待完成。

## 当前状态（2026-12-25 盘点）

- 深度盘点：[docs/knowledge/sage-ecosystem-workspace-inventory-2026-12-25-stable.md](docs/knowledge/sage-ecosystem-workspace-inventory-2026-12-25-stable.md)
- 二次规划基线（2026-12-21）：138 可访问仓 → 110 纳入；110 卡 / 178 资产 / 865 能力边；覆盖 108/108 原子能力与 13/13 价值流；Top-N 只有 **10 个 CONDITIONAL 候选包，0 个可施工/已放行包**。
- 基线已过期：2026-12-25 实测，2026-12-20 基线中 6 个 included 仓已不可访问、4 个 included 仓转为私有、新增 2 个公开仓；当前可访问 133 仓（公开 81 / 私有 52）。需按同口径重算。
- 待办主线：4 组 owner 裁定 + 4 项主源未闭合/未签认；四条净室未过独立复验；10 个 CONDITIONAL 包全部未放行。原列的 3 处 SHA-256 pin 失效、plan v2 双副本分叉、终审统计与 D08-11 字段等一致性问题已于 2026-12-25 修订（见报告 §7）。完整待办见盘点报告 §4。

## 仓库内容

| 路径 | 内容 |
|---|---|
| `docs/knowledge/sage-ecosystem-workspace-inventory-2026-12-25-stable.md` | 2026-12-25 工作区深度盘点与待完成任务清单 |
| `docs/knowledge/sage-ecosystem-repo-baseline-catalog-stable.md` / `.json` | 批次 A 仓源基线：138 仓、110 纳入、许可、fork 证据 |
| `docs/knowledge/sage-ecosystem-repo-contribution-map-stable.md` | 114 仓贡献蒸馏施工单（旧口径，2026-12-16） |
| `docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md` | 二次规划 MECE 终稿（2026-12-21） |
| `docs/knowledge/sage-extraction-license-strip-decision-stable.md` | 抽取授权与剥离决策清单（2026-12-16） |
| `docs/knowledge/github-account-project-map-stable.md` | 账号 131 仓项目地图（2026-12-15 旧快照） |
| `tmp/sage-batch-c/` | 二次规划机器真源：110 卡覆盖矩阵、178 资产 Top-N、复核与终审 |
| `tmp/sage-batch-b/cards.json` | 批次 B 6 个新纳入仓的贡献卡 |
| `tmp/sage-distill-build/catalog.json` | 108 项原子能力目录 |

12 份机器真源的完整 SHA-256 清单见盘点报告 §2.2。

## 口径与边界

- 本仓库是资料与分析仓，**不是 SageOS / Sanbao 的产品源码**。
- `fit` 只是建议接入级，不是采用、实现、验收或经营结果；不宣称任何资产已接入、已验收或已上架。
- 10 个条件包全部是 CONDITIONAL；任何包进入 M2 前必须闭合二次规划 §5 的硬前置门。
- 文档按 owner 确认原样发布、未做脱敏：含本机绝对路径、生产 IP、私有仓引用等，对外传播前请评估。
- 数据时点：2026-12-20/21 基线与 2026-12-25 盘点，不能当作实时事实。

## License

MIT，见 [LICENSE](LICENSE)。
