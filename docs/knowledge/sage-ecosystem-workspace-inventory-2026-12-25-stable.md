---
title: SageOS 仓库能力集群 · 工作区深度盘点（2026-12-25）
doc_type: knowledge
module: sage-ecosystem
topic: workspace-inventory
status: stable
created: 2026-12-25
updated: 2026-12-26
owner: self
source: ai
---

# SageOS 仓库能力集群 · 工作区深度盘点（2026-12-25）

> 盘点对象：`<WORKSPACE_ROOT>/Github` 工作区（Sage 生态二次规划交付、2026-08 README 治理证据、本地仓库克隆、tmp 机器真源）。  
> 数据时点：2026-12-25（Asia/Shanghai）；Sage 二次规划基线快照 2026-12-20T17:42:12Z；README 治理证据 2026-08-22/23。  
> 方法：只读文件审计 + 本机 git 只读检查 + GitHub REST/GraphQL 只读查询。除本次发布（README、本报告、git 提交/push）外未做任何写入或远端变更。同日后续按 owner 指示完成 T14–T16 一致性修订（见 §7），其余既有 stable 文档未改。

## 1. 一页结论

- **二次规划核心数字可复算**：可访问 138 仓 → 纳入 110 仓；110 卡 / 178 资产 / 865 能力边；覆盖 108/108 原子能力、13/13 价值流。Top-N 178 个资产中只有 10 个 CONDITIONAL 候选包，**0 个可施工/已放行包**；五路复核 4 败 1 胜（`d-review.json`），终审 5/5 未通过（`e-final-audit.json`）。
- **基线已过期**：对照 2026-12-25 实时 GitHub 状态，2026-12-20 基线的 138 仓里有 6 个 included 仓已不可访问、4 个 included 仓由公开转私有、新增 2 个公开仓（`ST-Workbench`、本仓）；可访问总数 138 → 133，`zjgulai` 公开仓 83 → 76。基线需按同口径重算后才能称为当前事实。
- **主线被 owner 决策与独立复验卡住**：4 组 owner 裁定 + 4 项主源未闭合/未签认；四条净室只到 M1/M2，无独立验收人签认；10 个 CONDITIONAL 包全部未放行。
- **许可与 README**：12-20 补 MIT LICENSE 共 43 仓 → 40 成功（39 个现识别为 MIT）、3 失败；8 月 README 治理仍全部停在本地，22 个 preflight target 中只有 4 个远端 main 与 8 月基线一致，2 个删除目标和 12 个 Archive 目标的旧确认前提已失效。
- **文档一致性有 5 类硬伤**：3 处 SHA-256 pin 失效、plan v2 双副本分叉、终审统计写错、cleanroom 源锁缺失、旧 stable 文档与新口径互相矛盾（详见 §3.5）。

## 2. 工作区资产盘点

| 目录 | 大小 | 规模 | 本次入仓 | 说明 |
|---|---:|---|---|---|
| `docs/knowledge/` | 2.0 MB | 7 份（不含本报告） | 是（2026-12-25 脱敏同步） | Sage 二次规划正式知识文档与 2026-12-25 Owner 裁定台账 |
| `docs/github-readme-program-execution-ledger.md` | 14 KB | 1 份 | 否 | 8 月 README 治理执行台账（停在 Phase 5–6） |
| `artifacts/github-readme-program/` | 1.2 MB | 143 个业务文件（+1 个 `.DS_Store`） | 否 | 8 月 README 治理证据：round 1–8、preflight 脚本与测试、dot-github 模板 |
| `drafts/` | 32 KB | 1 份 | 否 | 8 月 README 治理计划草稿；`drafts/analysis/` 为空 |
| `.kiro/plan/` | 108 KB | 3 份 | 否 | 8 月 README 治理本地计划（task_plan / progress / findings） |
| `repos/` | 1.76 GB | 36 个 git 克隆（65,172 文件） | 否 | 本地克隆：30 有检出、6 个 `--no-checkout`；含私有仓与 node_modules |
| `tmp/` | 142 MB | 4,276 文件 | 仅 13 份机器真源 JSON | 含 6 个 batch-B 克隆（98 MB）、extracts（28 MB）、私有仓抓取（50 仓）及 `ontokit-cleanroom-source-lock.json` |
| `.claude/` | 0 | — | 否 | 仅空目录 |
| 根 `.DS_Store` | 6 KB | 1 | 否 | macOS 元数据 |

### 2.1 正式知识文档（docs/knowledge，7 份，含 2026-12-25 脱敏与 Owner 裁定台账）

| 文件 | 行 | 字节 | SHA-256 | 说明 |
|---|---:|---:|---|---|
| `github-account-project-map-stable.md` | 182 | 22,919 | `15e6755fe60c200282a2a98ab8a3789c338aa98b089254f76c0a53d225a02819` | 2026-12-15 账号 131 仓项目地图（旧口径；12-25 校订） |
| `sage-ecosystem-owner-rulings-2026-12-25-stable.md` | 59 | 8,991 | `8074b7f1920cb59ed16341325a465771691bed0dd6f1283b05d08e5904a9ff43` | 2026-12-25 Owner 对 T01–T04 与主源冲突的正式裁定及条件包分波台账 |
| `sage-ecosystem-repo-baseline-catalog-stable.md` | 122 | 11,146 | `8e1f15b274b13c4068892ec9614700d148a5666858ffcd72c3486661832e21af` | 批次 A 仓源基线说明（12-26 刷新，新增 §9 刷新记录） |
| `sage-ecosystem-repo-baseline-catalog-stable.json` | 5,554 | 184,369 | `b65d5cb48a403865ed8d6a2de5a347e664054c28acbaeae9940166b2aac9b998` | 134 仓 / 107 纳入基线机器真源（2026-12-26T14:05:02Z 刷新） |
| `sage-ecosystem-repo-contribution-map-stable.md` | 4,252 | 1,795,088 | `d29c431eaa69147c7f931f253f423fd139b96c3bae2302f5194ddc7c3c5cd7ba` | 114 仓贡献蒸馏施工单（旧 114 口径；12-25 加 superseded 注并脱敏） |
| `sage-ecosystem-secondary-plan-v2-stable.md` | 164 | 15,096 | `75a25a6e3806de93ec2f2a3c7e261fadd48edf37f4664a0401be2d87ffdd97fa` | 二次规划 MECE 终稿（唯一权威副本；12-26 基线刷新注记） |
| `sage-extraction-license-strip-decision-stable.md` | 92 | 8,180 | `2eaad1df1625e3658ffb3b5e0d2ff9d9df944193558bc8294d3e371d8cc94c32` | 抽取授权与剥离决策清单（12-16；12-25 校订） |

### 2.2 本次入仓的二次规划机器真源（13 份，2026-12-25 脱敏同步并增补净室源锁）

| 文件 | 字节 | SHA-256 |
|---|---:|---|
| `tmp/sage-batch-b/cards.json` | 260,779 | `c2fe07969f466f11bd13f14b6ee81e825bbc6e3b889ccd3e4baee318ecc3bc0b` |
| `tmp/sage-batch-c/c1-cards.json` | 707,016 | `8ecb08a83320969976a362eb2173d3c39fcf24096554f36fc104e6e8aca085c1` |
| `tmp/sage-batch-c/c2-cards.json` | 210,514 | `e7d70746f9e2df7fc546aa8cbad1337716ee8a3b2a990821e81cd216556b606b` |
| `tmp/sage-batch-c/c3-c4-rejection-cards.json` | 183,468 | `68e092b552559da513ff06e52356465d8dab2ab4de8e1250683534cd4cb6ba5d` |
| `tmp/sage-batch-c/all-110-coverage-matrix.json` | 43,121 | `79319ce35e27110c0dd91176e6e838c0b71211a826b51b169d5786b9de15bbc0` |
| `tmp/sage-batch-c/c1-coverage-matrix.json` | 33,002 | `8224a401317656aa8eebc07e37e70f0c62c87d3e10568dd4c5fbf9ad49bdf4c5` |
| `tmp/sage-batch-c/topn-ranked-assets.json` | 581,398 | `7bb8cd8e46e8644ed466852edb85e6b775db2f3479bf497529106574b999ba42` |
| `tmp/sage-batch-c/d-review.json` | 50,361 | `b2802736b58b53114a9135000d650a2ed7c94f5708371774517699ab4a48afc1` |
| `tmp/sage-batch-c/d-topn-final.json` | 55,749 | `63e947bb8917b8b43e8df28a7f41a475e9316d36d66585a42a6b7e005e099380` |
| `tmp/sage-batch-c/e-final-audit.json` | 42,205 | `1ed9b2a55c3c5cd18034a2ae68d29dc7fd0bcedd5ae667d5069b97802f5d1e3f` |
| `tmp/sage-batch-c/retention-prioritization.json` | 31,812 | `5ba83adcbdf35059752a8e076c08c0cc389167c14c16558b382729fce92a9933` |
| `tmp/sage-batch-c/ontokit-cleanroom-source-lock.json` | 19,463 | `a67931d99c272a76e0ec988cd8e7d99796e2f370ccf1987bc1a3a8ff4cfd01ad` |
| `tmp/sage-distill-build/catalog.json` | 114,359 | `f1af88382ddf7e544bcdf47250fe53b393e9b6068493c6a2a7080584454e61d6` |

> 原 plan §9 声明这些 tmp 文件是“会话级快照，清理即失效”。本次入仓即冻结；上表 SHA-256 为冻结指纹。原工作区校验脚本（`validate_all.py`、`validate_c1.py`、`validate_cards.py`）硬编码原路径，未随仓发布。

### 2.3 本地仓库克隆（repos/，36 个）

- 33 个 included 来源 + 2 个 archived 来源（`Lute_AI_Video` 有两个克隆目录：`Lute_AI_Video` 与 `Lute_AI_Video-portal-candidate`；`reverse_engineer_mode` 亦为 archived）。
- 6 个 `--no-checkout` 空工作树（审计用，非删除）：`ABI-Shopify`、`data_analysis_expert`、`kb`、`lute_voc_insight_center`、`melwater_ana`、`scm`。
- 6 个干净：`Kb2Agent`、`RedNoteAI`、`VOC`、`VOS_PR`、`flowagentic-training-playbook`、`medical-audit`。
- 24 个有未提交改动：19 个 main 仅改 `README.md`（含 `llm-compare-hub`、`Reddit_VOC`）；`kgraph` 另改 health 路由与测试；`zjgulai` 另改 hero.svg 并新增 profile 证据/脚本/测试与 `.DS_Store`；`deep-thinking-mode` 在分支 `codex/xmind-g4a-performance-20260901`（README + 6 个 `*.baiduyun.uploading.cfg`）；`Flowise` 仅新增 `FORK_NOTES.md`；`Lute_AI_Video-portal-candidate` 9 个修改 + 5 个未跟踪（部署/生命周期）。
- 覆盖率：只有 33/110 个 included 来源有本地克隆（27 个有工作树）；77 个未克隆（含 `Sanbao`、`Sage-2.0`、`Sage-Native-soul`、`SageOS-Evo-Task`、`lightweight_ontology`、`lillian-maker/voc-workbench` 等）。
- 本地 HEAD 与基线：33 个 included 克隆中 8 个 HEAD 相同，25 个不同（14 个确认落后、10 个缺快照对象、1 个分叉）。

## 3. 事实核对

### 3.1 二次规划核心数字（与机器真源逐项复算一致）

| 指标 | 值 | 来源 |
|---|---|---|
| 可访问仓 / 纳入 / 排除 | 138 = 110 + 5 archived + 5 stale + 13 pure fork + 5 empty | baseline JSON summary |
| 纳入仓构成 | 公开 64 / 私有 46；4 个 fork | baseline JSON summary |
| 卡 / 资产 / 能力边 | 110 / 178 / 865 | all-110-coverage-matrix.json |
| 能力 / 价值流 | 108/108（10 域 36 子模块）；13/13 | 同上 + catalog.json |
| fit 分布 | candidate 141 / supporting 523 / context 182 / none 19 | 同上 |
| 六类资产 | tool_service 73 / knowledge_base 37 / workflow 29 / skill 21 / workbench 9 / extension_package 9 | 同上 |
| 优先级 / 证据态 | P0 69 / P1 36 / P2 3；DESIGN 39 / GAP 28 / IMPL-PART 27 / IMPL-GATE 8 / SPEC-ONLY 6 | catalog.json |
| P0 GAP | 16 项：D01-05, D03-02, D03-03, D03-04, D05-03, D05-10, D07-02, D07-04, D07-05, D07-06, D07-07, D07-09, D08-07, D09-02, D10-02, D10-03 | plan §4.2 |
| 四分桶（104 行） | C1 13 / C2 39 / C3 14 / C4 38（+ 批次 B 6 卡） | retention-prioritization.json |
| 卡 / 资产 / 边 分层 | C1 13/113/450；C2 39/39/290；C3–C4 52/0/0；批次 B 6/26/125 | 四份 cards JSON |
| Top-N | 178 个排序资产；10 个 CONDITIONAL 包（D-M2-01..10）；`NO UNBLOCKED CONSTRUCTION PACKAGE` | d-topn-final.json |
| 复核 | `d-review.json` 5 路 passed = [false,false,true,false,false]（review 0：25 BLOCK + 1 CONDITIONAL）；`e-final-audit.json` 5/5 passed=false | 两个审计文件 |
| 净室顺序 | `04 → 02 → 01 → 03` | d-topn-final.cleanroom_order |
| 许可分布（纳入 110） | MIT 60 / NOASSERTION 40 / Apache-2.0 9 / CC0-1.0 1 | baseline summary |

### 3.2 与 2026-12-20 基线的漂移（2026-12-25 GitHub 实测）

| 维度 | 基线 2026-12-20 | 当前 2026-12-25 |
|---|---|---|
| 可访问仓 | 138（zjgulai 131 / BestoreAlgorithm 4 / yueguz-jojo 2 / lillian-maker 1） | 133（zjgulai 126 / 其余 7） |
| 公开 / 私有 | 88 / 50（zjgulai 公开 83 / 私有 48） | 81 / 52（zjgulai 公开 76 / 私有 50） |
| 归档 | 5 | 5 |
| included | 110（公开 64 / 私有 46） | 待重算（按同口径粗算 106，非正式） |

- **已不可访问（7）**：6 个 included —— `zjgulai/-AI`、`zjgulai/BI-Survey`、`zjgulai/VOC_world_lute`、`zjgulai/abi_dsh`、`zjgulai/audit-content-agent`、`zjgulai/magpie-horch`；1 个 excluded_stale —— `zjgulai/index`（前者 404、后者 `git ls-remote` not found）。
- **公开 → 私有（4，均 included）**：`AD-Growth`、`lute-ai-company-demo`、`lute-momcozy-audit-history`、`lute-momcozy-platform`。
- **新增（2）**：`zjgulai/ST-Workbench`（2026-12-22 创建，MIT，public）、`zjgulai/repos-for-sageos`（2026-12-25 创建，MIT，public，本仓）。

### 3.3 许可（MIT 补写）结果

- 2026-12-20 对 43 个公开非 fork 无 LICENSE 仓通过 GitHub Contents API 写入 MIT：**40 成功、3 失败**（`tmp/scratch/license-write-results.json`）。
- 现回读：40 个成功里 39 个仍识别为 MIT；`abi_dsh` 已不可访问。
- 3 个失败：`VOC_world_lute`（现已 404）、`codex_research`、`reverse_engineer_mode`（archived，只读拒绝）。
- 当前全量许可（GraphQL 130 仓，不含 3 个 BestoreAlgorithm fork）：MIT 69 / 无许可 45 / Apache-2.0 11 / NOASSERTION 2 / AGPL-3.0 2 / CC0-1.0 1。

### 3.4 README 治理与候选（2026-08-23 → 2026-12-25）

- 8 月基线 52 个公开仓；20 个 README candidate；preflight targets 扩为 22 个（额外 `llm-compare-hub`、`Reddit_VOC`）。
- 本地 20/20 候选文件 SHA-256 仍与 manifest 一致；但远端 main 与 8 月基线一致的只有 4 个（`Agent_hook`、`Agent_skills`、`lute-skills-create`、`lute_data_agent_plus`），其余 16 个已漂移（`VOC_world_lute` 不可访问）。
- 5 个仓的远端 README 已被后续提交改写：`Agent_mcp`、`Lute_AI_Video`、`data_achieve`、`deep-thinking-mode`、`zjgulai` → 旧候选不得直接覆盖。
- 2 个“待删除空仓”已非空：`brain_model_kg` main=`e483f90a…`、`Cursor_skills` main=`81b0397764…`（均为 12-20 MIT 许可提交）。
- 12 个 Archive 目标与 12-20 基线冲突：只有 9 个是 `excluded_pure_fork_mirror`；`index`、`taches-cc-resources` 是 `excluded_stale`；`wechat-article-exporter` 已 included。11 个仍 active 且 HEAD 未变，`index` 已不可访问。
- `kgraph`：Round 8 本地 PoC 通过（typecheck / 426 unit / Next build 22 pages / audit 0 / source lock 7/7 等），但 21 个 Playwright E2E 因缺 runtime 未跑到产品断言；Round 7/8 的隔离 clone `tmp/kgraph-architecture-house-ui-round4` 已不在磁盘（只剩 Round 4 patch 与文本收据）。

### 3.5 文档一致性问题（初版只登记；1–11 项已在 §7 的 2026-12-25 修订中处理）

1. **SHA-256 pin 失效**：baseline MD §1 写 JSON 应为 `1b7b7a86…`，实际 `de636b82…`；plan §9 写指针 pin `81741195…`（12-21 时点）实际 `6ed08ee5…`（指针 12-24 已改）；pointer §27 写 plan v2 pin `78c0ac86…`，与现存两份副本（`c0848999…` / `3405fca5…`）均不符。
2. **plan v2 双副本分叉**：工作区副本（153 行，`c0848999…`，绝对路径，§5 表分隔行 3 列 vs 表头 4 列）与 `Sage-Native-soul/docs/knowledge/` 副本（`3405fca5…`，相对路径，表已修），未声明哪份权威。
3. **终审统计写错**：plan §9 称 `e-final-audit.json` “4 路失败、1 路通过，已在本文中逐条修正”；实际 `e-final-audit.json` 5/5 `passed=false`，“4 败 1 胜”是 `d-review.json`；且 `e-final-audit` 的 E2 审的是另一份 tri-repo master plan。E3/E4 的若干 required_fixes 并未在 v2 落地。
4. **D08-11 机器字段自相矛盾**：`d-topn-final.json` 的 `primary_source_conflicts.D08-11` 仍写“binding v1 only has not_registered public catalog read-only”，而 `capability-binding.v1.json` 同时有 CB-FC-007（active/runnable）与 CB-FC-008（planned/not_registered）；plan §6 描述正确。
5. **cleanroom 源锁缺失**：四条净室草稿与批次 C 计划引用 `tmp/sage-batch-c/ontokit-cleanroom-source-lock.json`（称已锁），但该文件在 `Github/tmp` 与 `Sage-Native-soul` 均不存在（`Sage-Native-soul/tmp` 为空目录）。
6. **草稿/报告未回写**：cleanroom-01 只有 4 类变异夹具（声称 6/6）；草稿顺序仍写 01→02→03→04（终稿为 04→02→01→03）；批次 D 草稿仍写“B+ 条件包”；批次 C 计划仍写“107 仓”（重复计数）、“C1 机器卡/矩阵未执行”；full coverage report 称 C2 “全部 partial/spec_only”，实际 ok 23 / partial 16；`inverse_engineer` 能力边 18（非 15）。
7. **dsh-desktop fork 证据弱**：baseline MD 写“11 条候选自研分支”，JSON `fork_candidate_self_branch_count=12`（11 个 dict 全为 fetch 失败或 sha_in_upstream=true + 1 个字符串 `'lute-v2.0.5'`），无确认的 `zjgulai` 提交。
8. **account map 内部数字互斥**：131 条 = 公开 81 + 私有 50 vs “私有 48”；“131 = 129 + 2、不同 owner 135”；空壳 7 vs 基线空仓 5；`SageOS-Evo-Task` 重复行；把 dsh-desktop 称“纯 fork 参照物”与批次 A/B 纳入处置冲突。
9. **license strip 算术与证据态冲突**：写“矩阵源仓 62”，但 可抽 17 + 需授权 44 + 禁抽 2 = 63；`lic-decision-input.json` 62 行实为 17/44/1（仅 BOS），`red` 不在 62 行内；§5 称 SAGE-CORE 是“4 项 P0 GAP”，catalog 中 D01-01/D01-07/D02-04 为 IMPL-PART，仅 D01-05 为 GAP。
10. **旧 stable 文档未标 superseded**：contribution map 仍是 114 仓 / 1102 映射 / 7 项 GAP 旧口径；baseline MD §6 引用的本地 Sage-2.0 HEAD（`cc86a07f…`）已漂移（现 `b78992c5…`）；account map 为 12-15 快照。
11. **plan 措辞夸大**：plan 称 review 0 对 D-M2-01..08、D-M2-10 的具名资产判 BLOCK，实际 review 0 具名覆盖 01/02/06/07/08/10（03/04/05 仅被仓级 conflict 覆盖）；“更保守 10 个 CONDITIONAL 包” vs review 0 的 25 BLOCK + 1 CONDITIONAL。
12. **artifacts 文件数**：`artifacts/github-readme-program` 下 144 个文件（含 1 个 `.DS_Store`，业务 143），`artifacts/` 共 145 个（多 `artifacts/.DS_Store`）——两数不矛盾，引用时需说明口径。

> 1–11 项已在 §7 的 2026-12-25 一致性修订中处理（12 为计数口径说明，不改文件）。

## 4. 待完成任务清单

### A. Owner 裁定与主源（先决问题）

| ID | 任务 | 门 | 证据 |
|---|---|---|---|
| T01 | Owner 裁定 `lightweight_ontology` 脱敏边界（47 私有 diff 行 / 42 内部路径 / Momcozy 真实数值） | owner 决策 | plan §10.1、§5 D-M2-01/02；d-review[0] conflicts |
| T02 | Owner 裁定 `voc-workbench` MIT 授予主体 + vendor 五源 SHA 追认 | owner 决策 | plan §10.1、§5 D-M2-07 |
| T03 | Owner 裁定 D08-05 / D08-06 / D02-03 重复提案主源（8 套预留账本、StoreRun Outbox、dedupe 候选） | owner 决策 | plan §6、§10.1；d-topn-final primary_source_conflicts |
| T04 | Owner 裁定 Flowise 许可与 enterprise 分区（Apache-2.0 zone only、74 个 enterprise 文件、非默认分支 pin） | owner 决策 | plan §10.1、§5 D-M2-08；d-review[0] conflicts |
| T05 | 其余主源未闭合/未签认：D08-11（CB-FC-007 active/runnable vs CB-FC-008 planned/not_registered 分歧）；D06-09（复核倾向未签认）；D09-08（需 K0–K2 官方锚定）；D07-04（复核条件主源，D-78 未闭合） | owner 决策 + 治理签认 | plan §6 |

### B. 净室、条件包与重算（等前置门）

| ID | 任务 | 门 | 证据 |
|---|---|---|---|
| T06 | 按 04→02→01→03 推进四条净室规格的 Sage 侧合成夹具与独立复验（当前只到 M1/M2 上限，无独立验收人签认） | 等前置门 | plan §7、§10.2 |
| T07 | 补齐 `ontokit-cleanroom-source-lock.json`；cleanroom-01 补 2 类变异夹具（6/6）；回写草稿旧顺序与“可优先进入 Sage 侧建设”；登记 Gate 7 离线跳过、StoreGate4Proof 未入 pinned schema、D-78 七字段与独立审查人未闭环 | 可执行 / 部分治理签认 | 四份 cleanroom 草稿；e-final-audit[3][4] |
| T08 | 10 个 CONDITIONAL 包逐包闭合硬门：D-M2-01..10（逐包门见 plan §5）——含 D-M2-09 无 topn 锚点、D-M2-04 的 CB-FC-002 实为 D02-01、D-M2-10 字节源应为 `zjgulai/Sage-2.0@a1357d51`（topn #5 实为 fork `Sage-2.0-account-unification`） | 等前置门 | plan §5；d-topn-final packages |
| T09 | 重算全 110 仓覆盖矩阵与 Top-N（C2 39 仓深读、`inverse_engineer` fallback 重跑、重复主源裁定后） | 等前置门 | plan §10.4 |

### C. 基线 / 数据漂移与许可

| ID | 任务 | 门 | 证据 |
|---|---|---|---|
| T10 | 认证 GitHub 只读刷新基线：6 个 included 仓消失、4 个转私有、2 个新仓（ST-Workbench、repos-for-sageos）；重算 138/110、public/private、scope_status；更新 baseline JSON/MD 并重算 hash | owner 决策 + 只读 | §3.2 本报告 |
| T11 | 复核 dsh-desktop 的 fork 自研纳入证据（12 个候选无确认自研提交）→ 补证据或重分类为 pure fork | 认证只读 + 治理签认 | baseline JSON fork 字段；§3.5-7 |
| T12 | 处理 3 个 MIT 写入失败：VOC_world_lute（404，先确认去向）、codex_research / reverse_engineer_mode（archived → unarchive 或放弃） | owner 决策 | license-write-results.json |
| T13 | 给机器真源补 hash pin（本次已把 12 份快照与 SHA-256 记入 §2.2）；把 plan §2/§9 的绝对路径改为仓内引用 | 可执行 | §2.2 |

### D. 文档一致性与口径修复

| ID | 任务 | 门 | 证据 |
|---|---|---|---|
| T14 | 裁定 plan v2 权威副本（工作区 `c0848999…` vs Sage-Native-soul `3405fca5…`），合并表格修复与相对路径；重算 3 处 pin（baseline MD §1→`de636b82…`；plan §9 指针 pin→`6ed08ee5…`；pointer §27 plan pin→权威副本实际值） | owner 决策 + 可执行 | §3.5-1/2 |
| T15 | 修正 plan §9 终审统计（e-final-audit 5/5 false；d-review 4 败 1 胜是另一文件）；修订 §5 措辞与 §4.2 P0 GAP 供给表述（16 项 P0 GAP 中 13 项已有 candidate/supporting 供给；零供给 D01-05、D03-03、D05-03） | 可执行 | §3.5-3/11 |
| T16 | 回写过期字段/草稿：d-topn-final D08-11 字段；batch D 草稿的 B+ 措辞；batch C plan 107 仓重复计数、净室顺序、C1 矩阵“未执行”；full coverage report 的 C2 status；cleanroom 6/6 口径；inverse_engineer 18 边 | 可执行 | §3.5-4/6 |
| T17 | 旧 stable 文档标注 superseded 或重算：account map（12-15）、license strip（62 vs 63、SAGE-CORE P0 GAP、red 在 62 行外）、contribution map（114 仓旧口径）、baseline MD §6 本地 Sage-2.0 HEAD | owner 决策 | §3.5-8/9/10 |
| T18 | 把 Round 2–8、22 targets、fail-closed preflight、当前漂移补进 README 治理台账与 final-delivery-matrix（现停在 Phase 5–6 / 8 月口径） | 可执行 | docs/github-readme-program-execution-ledger.md |

### E. README 治理（2026-08，远端仍冻结）

| ID | 任务 | 门 | 证据 |
|---|---|---|---|
| T19 | 逐仓审阅并授权发布 20 个 README 候选（逐仓 fresh preflight + commit/PR/push，不批量） | owner 逐仓授权 | final-delivery-matrix；manifest |
| T20 | 刷新 22 个 preflight target（当前 4 一致 / 17 漂移 / 1 不可访问）；5 个仓远端 README 已被改写，不得旧稿覆盖 | 只读预检（可执行） | §3.4 本报告 |
| T21 | `llm-compare-hub`：README P0 候选 + full-tree 公开暴露处置（7 个 operator 文档迁 private ops 等） | owner 授权 | round-3-llm-compare-full-tree-remediation.md |
| T22 | `Reddit_VOC`：README 候选 + Gate-1 凭据/凭据形状 UI + UI image-size 2 High（无 patched release） | owner/provider 决策 | round-3/4 文档 |
| T23 | `Flowise`：FORK_NOTES.md sidecar 走独立 exact-head PR；独立核验商业合同范围；保持 mixed license | owner 授权 | residual-risk-phase-4-readiness.md |
| T24 | 两个删除目标 `brain_model_kg` / `Cursor_skills`：已非空（LICENSE main 提交）→ 旧确认失效，需重新决策 | owner 精确确认 | §3.4 本报告 |
| T25 | 12 个 Archive 目标重新裁定（仅 9 个 pure mirror；index / taches-cc-resources 为 stale；wechat-article-exporter 是 included），11 个仍 active 且 HEAD 未变 | owner 精确确认 | round-2-destructive-action-handoff.tsv 对照基线 |
| T26 | 17 个 Gate-1 blocked 仓解除包（凭据 / 数据 / 许可 / workflow） | owner 决策 | gate-1-matrix.md、residual-risk-phase-3-gate-refresh.md |
| T27 | `kgraph` 后续：source-packaging（9 个 parent shared inputs）；找回/重建 Round 7–8 隔离 PoC clone；安装 Playwright runtime 重跑 21 个 E2E；Docker / production / publish 各自授权 | owner 授权 | round-8-kgraph-option-a-poc-validation.md |
| T28 | 其它残留：后台服务 API key 轮换；pip-audit；按 lockfile 安装依赖并跑原生测试/build；metadata/topics/homepage 提案与账号级 `.github`；逐仓 license 决定 | owner 授权 | residual-risk-phase-5、round-4/5 |
| T29 | 本地候选 checkout 越界文件：`repos/zjgulai/.DS_Store`；`repos/deep-thinking-mode` 6 个 `*.baiduyun.uploading.cfg`（不得删除已批准 Profile 候选） | owner 确认 | §2.3 本报告 |
| T30 | 保全 `Lute_AI_Video-portal-candidate` 的 9 修改 + 5 未跟踪（部署/生命周期改动）；决定归档的 `Lute_AI_Video` 是否迁移 | owner 决策 | §2.3 本报告 |

## 5. 需 owner 决策的授权门（汇总）

- **战略裁定**：T01–T05、T10、T17、T24、T25、T30。
- **远端写入 / 销毁**：T19、T21–T23、T26、T27、T28、T12。
- **凭据与第三方权益**：T22、T26、T28（凭据轮换、商业合同、许可）。
- **可直接执行（仅需本地编辑）**：T07、T13–T16、T18、T20。

## 6. 本次发布说明

- 目标仓库 `zjgulai/repos-for-sageos`（public，2026-12-25 创建）原本只有首个 MIT LICENSE 提交（`81be1f0a05c652902ba45c343e3559f185cb1231`）。本次在其上追加提交，**不 force push**、保留该 LICENSE 首提交。
- 入仓：`README.md`、本报告、`docs/knowledge/` 7 份文档（含 2026-12-25 一致性修订、脱敏同步与 Owner 裁定台账）、`tmp/` 13 份机器真源（含 `ontokit-cleanroom-source-lock.json`，见 §2.1/§2.2）。
- 未入仓：`repos/`（36 克隆 / 1.76 GB，含私有仓）、`artifacts/github-readme-program/`、`.kiro/plan/`、`tmp/` 其余抓取与克隆（含 50 个私有仓抓取）、`__pycache__`、`.DS_Store`。
- **脱敏与隐私记录（2026-12-25 更新）**：初版曾原样入仓；同日已按 D04-05 `upstream-repo` 规则对本仓全部受跟踪文档、受跟踪 `tmp/` JSON 与本地 `docs/github-readme-program-execution-ledger.md` 完成无损原地脱敏清洗——本机绝对路径统一替换为 `<WORKSPACE_ROOT>/...`、生产公网 IPv4 替换为 `<REDACTED_PROD_IPV4>`、SSH 私钥 `.pem` 文件名替换为 `<REDACTED_SSH_KEY>`、邮箱替换为 `<REDACTED_EMAIL>`、非合成 ASIN 确定性替换为 `ASIN-SYNTH-EXAMPLE-XX`，并同步重算 §2.1/§2.2 全量 SHA-256 与字节数（`sage-ecosystem-secondary-plan-v2-stable.md` 保持零字节改动）。
- 复核方式：`shasum -a 256` 对照 §2.1/§2.2；计数用 Python 读取对应 JSON 复算（如 `all-110-coverage-matrix.json` 的 cards/assets/edges/capabilities_touched）。
- 同日一致性修订另同步了 `Sage-Native-soul/docs/knowledge/` 同名副本与 `docs/integration/sage-repo-contribution-pointer-stable.md` 的 plan pin（见 §7）。

## 7. 2026-12-25 一致性修订（T14–T16）

**权威副本**：`zjgulai/repos-for-sageos` 的 `docs/knowledge/` 定为权威副本；`Sage-Native-soul/docs/knowledge/sage-ecosystem-secondary-plan-v2-stable.md` 覆盖为同内容；`Sage-Native-soul/docs/integration/sage-repo-contribution-pointer-stable.md` 的 plan pin 更新为 `c7405e2f…`（只单向引用；plan 不再反向 pin 指针，避免循环固定点）。

| # | 修订 | 文件 |
|---|---|---|
| 1 | §2 绝对路径改为 `repos-for-sageos` 仓库根相对并补路径基准说明；§5 表格分隔行补第 4 列 | plan v2 |
| 2 | §1 注明 138/110 为 2026-12-20 快照；新增 §11 修订记录 | plan v2 |
| 3 | §4.2：P0 GAP 16 项中 13 项有 candidate/supporting 供给，零供给 D01-05、D03-03、D05-03 | plan v2 |
| 4 | §5：按 review 0 的 25 BLOCK + 1 CONDITIONAL 重写；具名 01/02/06/07/08/10；补 D-M2-09 无锚点、CB-FC-002 属 D02-01、D-M2-10 字节源 | plan v2 |
| 5 | §9：终审改 e-final-audit 5/5 `passed=false`、d-review 4 败 1 胜；指针改“不反向固定哈希”；机器真源注明已冻结入本仓 | plan v2 |
| 6 | JSON hash `1b7b7a86` → `de636b82`；标旧 hash 废弃；补 12-25 漂移指引 | baseline md |
| 7 | dsh-desktop 候选分支写清 12 条（11 对象 + 1 字符串，无确认自研提交）；Sage-2.0 本地 HEAD 注记 | baseline md |
| 8 | 62 = 17+44+1(BOS)；`red` 为矩阵外禁抽；SAGE-CORE 4 项改称旧 coverage-gap（仅 D01-05 是 evidence-GAP） | license strip |
| 9 | 131=81+50 且私有 50 含 yueguz 2；删“不同 owner 135 个”；空壳 7 与基线 5 的口径差；删重复 SageOS-Evo-Task 行；dsh-desktop 待复核注 | account map |
| 10 | 顶部加 superseded 注（114 旧口径 → 现行 v2；GAP 语义不同） | contribution map |
| 11 | `primary_source_conflicts.D08-11` 改为 CB-FC-007(active/runnable) + CB-FC-008(planned/not_registered) 分歧未闭合 | d-topn-final.json |
| 12 | plan pin `78c0ac86` → `c7405e2f`（2026-12-25 修订） | SN pointer |
| 13 | B+ → CONDITIONAL（未评级）；D08-11 行同步 | SN batch D draft |
| 14 | 107 → 104 旧卡；净室顺序 04→02→01→03 勘误注；输出文件名；lock 未找到；C1 矩阵已生成 | SN batch C plan |
| 15 | C2 status ok 23 / partial 16 | SN coverage report |
| 16 | lock 未找到注记（01–04）；cleanroom-01 补 6/6 缺夹具勘误、去掉“可优先进入” | SN cleanroom 01–04 |

T14–T16 初次修订后历史 SHA-256（脱敏前快照）：plan v2 `c7405e2fcc97c1d7b89c3a8a07dfa9e27c8f85ce57c0622331414cf193d0ea3b`（脱敏前后零改动）；baseline md `765b28c7…`；baseline json `de636b82…`；license strip `2eaad1df…`；account map `15e6755f…`；contribution map `2f5d2bd6…`；d-topn-final.json `c054aa2c…`。2026-12-25 脱敏与净室源锁/Owner 裁定增补后的现行完整值以 §2.1/§2.2 为准。

未纳入本次修订：`e-final-audit.json` / `d-review.json` 原始审计输出不改（含 `e-final-audit[4]` 称 `inverse_engineer` 带 15 条能力边的误记——实际 `c1-cards.json` 该卡为 18 条边：13 supporting / 4 candidate / 1 context，以此注为准）；基线未重新抓取（138/110 仍是 12-20 快照，重算属 T10）；`artifacts/`、`.kiro/`、`repos/` 未入仓不在范围。

修订提交：`zjgulai/repos-for-sageos@6c9c3e8`（一致性修订）、`@2f02151`（本条补注）；`Sage-Native-soul@283d4f8`（同步 plan v2、pointer pin 与草稿）。

## 8. 2026-12-26 基线刷新

按 owner 指示刷新仓源基线（规则不变；`activity_cutoff` 保持 `2025-12-21` 不滚动，便于与 12-20 基线对账）：

- 可访问 **138 → 134**；纳入 **110 → 107**（私有 46 → 49、fork 4 → 5）。
- 变化：6 个原 included 仓不可访问（`-AI`、`BI-Survey`、`VOC_world_lute`、`abi_dsh`、`audit-content-agent`、`magpie-horch`）+ `index`；4 仓转私有（`AD-Growth`、`lute-ai-company-demo`、`lute-momcozy-audit-history`、`lute-momcozy-platform`）；新增 3 个 included 仓：`zjgulai/ST-Workbench`、`zjgulai/repos-for-sageos`、`lillian-maker/SV-Agent`（private fork of `zjgulai/SV-Agent`，32 条候选自研分支 ahead）。
- 排除：归档 5、无近一年推送 4、纯 fork 镜像 13、空仓 5；许可分布 MIT 59 / `NOASSERTION` 39 / Apache-2.0 8 / CC0-1.0 1。
- 刷新明细见 `sage-ecosystem-repo-baseline-catalog-stable.md` §9；`sage-ecosystem-secondary-plan-v2-stable.md` §2 与 SN pointer 同步更新。
- 110 卡 / 178 资产 / 865 能力边索引未重算：仍基于 2026-12-20 快照的 110 仓，新增仓尚未建卡（重算属 T09）。
