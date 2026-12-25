---
title: zjgulai 账号 GitHub 项目统一地图（131 仓，截至 2026-12-15）
doc_type: knowledge
module: account
topic: github-account-map
status: stable
created: 2026-12-15
updated: 2026-12-25
owner: self
source: ai
---

> 2026-12-25 校订：本文为 2026-12-15 的 131 仓快照；2026-12-21 批次 A 基线（138 仓）与 2026-12-25 盘点（133 仓）已取代其数量口径，漂移见 `docs/knowledge/sage-ecosystem-workspace-inventory-2026-12-25-stable.md` §3.2。

## 1. 口径声明

- **可见仓**：131 条记录 = 公开 81 + 私有 50；私有 50 已含 `yueguz-jojo` 2 个私有（`data_vision`、`red`），即 `zjgulai` 自有 129 = 公开 81 + 私有 48
- **所有者**：`zjgulai` 129 个、`yueguz-jojo` 2 个；合计 131 条记录（原句“不同 owner 135 个”无对应证据，已删）
- **按可见性**：公开 81（含 17 个 fork，外部上游快照 16 个；第 17 个 `Sage-2.0-account-unification` 是 fork 自已下已归档上游 `lillian-maker/Sage-2.0`，父仓已 404）+ 私有 48（`zjgulai` 自有口径，已排除 `yueguz-jojo` 的 2 个私有；全口径私有 50）
- **按归档**：公开 4（`Lute_AI_Video`、`reverse_engineer_mode`、`codex_research`、`Session_Agent`）+ 私有 1（`AI_Company_Person`）= 5
- **空壳**：7 个（`brain_model_kg`、`Cursor_skills`、`bi_index_system`、`shopify_analysis`、`audit-content-agent` 仅 LICENSE；`BI_survey`、`PDF-Abstarctor` README-only）。口径差：批次 A 基线 `excluded_empty_repo` 5 个只计 `size=0` 空仓（bi_index_system、BI_survey、brain_model_kg、Cursor_skills、shopify_analysis），本表另含 `audit-content-agent`、`PDF-Abstarctor` 2 个非零 size 仓
- **体积**：公开 10.28 GiB + 私有 3.70 GiB = 13.98 GiB；top8 合计占 64.6%，单体 `orca`（纯 fork）占 23%
- **最后更新**：2026-12-15 实时 `gh api`（authenticated `zjgulai`）为准

## 2. 项目分层

### C1 Sage / Sanbao 平台与商业化层（公开，现行代际）

| 仓 | 地位 | 证据 |
|---|---|---|
| `Sanbao` | **产品主仓**（Electron+内嵌Host+React，arm64 macOS 工作台，根包 `sage-agentic-os` private，出货 `packaging-sage` 的公证 DMG 0.2.9）| push 2026-12-15T13:01Z，20+ 提交：ADR 0666~0674 wave1-5，0.2.7→0.2.8→0.2.9 升版 Apple 公证，BR 52/69/70/73/75 验收。main 门禁最近 4 次 actions 全 failure（12-15），README 73/73 74/74 是本地口径[自述未证]。 |
| `Sage-2.0` | **对外官网+账务/商店**（Django + 静态站，实测 sagegogo.com / store.sagegogo.com / /downloads/Sage-0.2.6-arm64.dmg 655MB 全 200）| push 2026-12-14T10:15Z（feat/logto-connectors-g3、feat/site-download-and-login-fixes）。sagegogo.com 200、store.sagegogo.com/install/market.md 200、/downloads/Sage-0.2.6-arm64.dmg 200/655706505B（Last-Modified 12-08）。同一提交序列自记 12-11 生产统一登录 P0 不可用、Store 仍占位价不可购买。 |
| `Sage-Native-soul` | **六仓 MECE 能力审计/离线交互蓝图**（61 项已确认决策、103 术语、25 领域实体、53 专家节点，对照矩阵覆盖 Sage/ADS/Paper2Skills 等 6 仓 10 域 36 子模块 108 项）| created/pushed 均 2026-12-15，当天 4 次提交完成建仓与 Pages 上线。 |
| `SageOS-Evo-Task` | **SageOS/Sanbao 升级迭代规划**（96 统一需求 EVO-R001~R096，30 张执行票据 EVO-T01~T30，供产品/设计/研发协作）| created 与 pushed 均 2026-12-15，仅 3 次提交全部在 12-11，此后 4 天无 push。README 自述「30 票全未开始」。 |
| `sage_workflow` | **Skill 产线 / Sage Store Workflow**（251 技能市场 feed + 线上 Store 产品，实测 health 251 / API health 返回 healthy/phase 4/skills_count 251）| push 2026-12-14T06:30Z，同日 CI success。线上实测 workflow.sagegogo.com/api/health 返回 healthy。 |
| `Sanbao_Web` | **WorldPilot 旧官网**（389MB 素材包 + 102 位数字员工头像，非代码；09-18 后停）| push 2026-09-18T05:24Z，3 次提交。README 自述「WorldPilot 官网、102 位数字员工头像与 WP Logo 设计资源」。Sage-2.0 README 首行自述「独立中英文官网，承接 WorldPilot 数字员工设计素材」。无 CI、无 Pages 部署。 |
| `Sage-2.0-account-unification` | **账户统一工作副本**（与上游 `lillian-maker/Sage-2.0` identical, ahead=0/behind=0；父仓已 404）| 最後提交 2026-11-22，仓库 pushed 2026-12-09。README 及源码均未被本地改动；上游现已不可见。 |

### C2 DSH / DeepSeek Harness 基座与自研发行版

| 仓 | 地位 | 证据 |
|---|---|---|
| `dsh-desktop` | **DSH 桌面客户端（零改动上游快照）**（zjgulai fork，ahead=0/behind=933，上游 anyware-labs/dsh-desktop 仍活跃）| 纯 fork 参照物（12-15 口径）。12-21 基线按“候选自研分支”将其移出 pure fork 纳入集，但 12 条候选均无确认自研提交（见 baseline §4），该判定待复核。 |
| `abi_dsh` | **Pilot Harness 发布枢纽**（README + CHANGELOG + Releases，3 个 DMG 下载页，源码不在此）| README 里 op7418 头像/仓库引用属自述材料；08-27 init。 |
| `magpie-horch` | **DeepSeek Harness 个人发行版**（自研插件+dmg，rebrand 于 2026-08-28）| main 最后代码提交 2026-08-29；pushed_at 2026-10-07 仅来自 dependabot 分支/tag，无 11-12 活动。 |
| `lute-dsh-platform` | **DSH 对外交付平台**（monorepo：81-Skills 等 25 组卡片、MCP/API/Shopify/得到大脑 19 工具、DMG 打包流水线，交付 `DSH-Desktop-LUTE-<ver>-mac-arm64.dmg`）| 已发到 2.4.1 并有客户安装手册，9 月中旬后停更。last commit 2026-09-16。 |
| `LobsterAI` | **外上游参考实现**（Electron 本地优先桌面 AI Agent，由官方 DSH 驱动，zjgulai 零提交 fork）| pure fork，upstream 仍活跃。 |
| `audits` | **DSH 桌面插件形态医院合同审计工作台**（TS 763KB 五页工作台，内核模型、审计过程等；主进度在未合并分支）| main 仅 1 条基线提交；实质进度在 codex/personal-workspaces-20260914 分支。 |

### C3 Skill 产线（开采 → 认证 → 市场 feed）

| 仓 | 地位 | 证据 |
|---|---|---|
| `paper_to_skills` | **Skill 产线/对外知识站**（1660 张 Skill 卡 / 25 个领域，可复跑的 build_playbook.py 编译静态「知识工作站」站点 skill.sagegogo.com；12-11 商务层全量下线退回自用知识站）| push 2026-12-12T22:37Z（merge fix/merge-readiness），线上实测 skill.sagegogo.com/build-report.json 200 且 generated_at 2026-12-13、commit 3e88200aada6、skill_pages=1660/domains=25/edges=11879。但 main 的 Build & Check 12-12 两次 failure（上次绿是 12-09），线上跑的正是与 main 已分叉的 fix 分支 → 发布链路与主干不一致。|
| `sage_workflow` | 同上 | 同上 |
| `any2skill` | **Skill 产线/内部方法资源**（两信息源跑通 17 个已发布技能；2026-12-05 重写 README 为业务价值叙事版，无对外站点）| created 2026-10-16，pushed_at 2026-12-05（size_kb=8939，约 8.7MB，非 inventory 显示的 8KB）；只有 main 一个分支，2026-11-08 之后仅 ...。 |
| `skills-library` | **DSH 技能生态治理引擎**（生命周期控制面：预算台账、盲测包、候选装配、准入/晋级、停机、重测排程 + 364 篇批次记录与 gen1/gen2 校验脚本；main 冻结 10-08，真实推进在 feat/wave4b 分支）| push 2026-12-12T15:15Z，但 main 冻结在 10-08。技能检验工作台 A–E 与静态台账（T-W4-06）、移除历史机器路径并加诚实前置守卫（T-W6-04）。无 CI 无 Pages 无部署证据。|
| `Agent_skills` | 同上 | 同上 |
| `agent-opc` | **Skill/插件研究线现行 monorepo**（atlas：4184 插件+96 能力映射、intelligence 快照、handbook：17 张经验卡+23 本手册，Apache-2.0；实测 Pages 双入口与单条 deploy.yml，公网首页与 /intelligence/ 字节已与本地逐字节核对）| push 2026-12-05T11:15Z，距今 10 天；建仓与发布全在 12-05。 |
| `Agentic-Knowledge` | **知识站/一次性产物**（Wayland Zhang《AI Agent 架构》中文书重制静态博客站；4 笔提交全在 2026-07-21，之后再未改动；在线 https://zjgulai.github.io/Agentic-Knowledge/）| created=pushed=2026-07-21，单日 4 笔提交后 5 个月无任何改动。README 声明上游 Kocoro-lab/ai-agent-book 与 CC BY-NC-SA 4.0。 |

### C4 Agent 基建与插件分发

| 仓 | 地位 | 证据 |
|---|---|---|
| `Agent_hook` / `Agent_mcp` / `plugin_hub` / `Flowise` / `flowagentic-training-playbook` / `ai-pm-library` / `adk` / `mind-agent-pi-beta` | **冻结/过时**（全部停在 2026-06~09 月；外部 marketplace 参照 fork 皆严重过时：`claude-night-market` behind=2983、`claude-plugins` behind=41、`taches` behind=7、`gtm-agents` behind=2、`draco` behind=28）| 唯二真改过上游的是 Flowise（PR #14 中文化，停 08-04/仓 push 08-11）与 `wechat-article-exporter`（私有化交付分支 ahead=7/167 文件）。影响最实在的是 `andrej-karpathy-skills`：零改动 fork，但四原则逐字进入本机 `~/.claude/CLAUDE.md`。|
| `LobsterAI` / `index` | 同上 | 同上 |

### C5 品牌 Agent 运行矩阵（私有为主）

| 仓 | 地位 | 证据 |
|---|---|---|
| `AD-Agent` | **广告投放知识治理系统**（一份内容四消费面：飞书 Bot / Web 工作台 / stdio MCP 11 工具 / 远程只读 HTTP MCP 10 工具；115 张知识卡实测逐文件核对上）| push 2026-12-14T17:05Z，12-14 四条提交：批量 review→stable 翻转 96 张卡并生成 19 张待验工作单、统计数字改脚本 + .github/workflows/ci.yml 防漂移、拆分 SOURCES/REVIEW。/cards/ 实测恰好 115 个 blob；仓内 docs/sage-mcp-delivery-report.md(19865B) 记录 Sage 接入标准 C01–C26 验收。 |
| `AD-Growth` | **Momcozy 投放增长「双脑」决策引擎**（FastAPI + DuckDB，51 工具 MCP 服务；实测 aigc.sagegogo.com/mcp 与 ad.sagegogo.com/mcp 均 401 在线且鉴权开启；12-12/13/14 连续 success，生产 CI 12-13 绿 → 每日巡检真在自动执行）| push 2026-12-13T21:05Z，created 12-10。aigc.sagegogo.com/mcp 与 ad.sagegogo.com/mcp 均 401（服务在线且鉴权开启），Momcozy Daily Ad-Growth Patrol schedule 12-12/13/14 连续 success，生产 CI 12-13 绿。**本批唯一自述数字被外部端点复算通过的一个**（51 工具/6 toolsets 为 README 口径[自述未证]）。 |
| `SI-Agent` | **Momcozy 全球社媒负责人分身**（八平台采集 + 社媒工作台 + 独立内容洞察应用；PostgreSQL 写 DuckDB 读 + PRS-xxx 工单 + 额度账本）| push 2026-12-05，窗口内提交触顶（PRS-252/255/256 工单、余额落库与低余额自动停采、关 5 张 PRS 票）。 |
| `PR-Agent` | **品牌 PR 分身**（代号 Vicky v0.6.3，腾讯云四容器在跑 + crontab 时钟；周报/月报/竞品叙事提醒、海外舆情风险扫描、卡片体系、PPT、行动池、对话 Bot）| push 2026-12-10T07:08Z，窗口内 82 条提交（sentinel 日报幂等锁、更正卡同步写表、云端部署三修正、events 排序二版、_json NameError 与 token 路径修复）。七仓里唯一同时有生产容器在跑并有缺陷回写记录的品牌 agent 仓。 |
| `GE-Agent` | **AI 搜索可见度的可审计工作流**（六份契约 schema + 七切片工具；真实业务样例与生产底座仍 HOLD）| push 2026-12-05，窗口内一次大提交：V1 全量切片工具链 + 契约 schema + 工作记录与日报归档、重写 README 为业务价值向、修 19 个乱码日报 md。 |
| `Signal-Agent` | **品牌声量监测 / 竞品雷达**（Meltwater 11-09 裁决不续约直接断源，代码从未开始）| created/pushed 2026-11-08，4 条提交全部在同一天；此后 37 天无动作。README 明确「代码尚未开始」。 |
| `audit_brand_content` | **守衡 内容合规判定台**（判定→存疑→人工签核闭环；197 条业务反馈重放 + OCR 重放 + 四维读取器接线修正）| push 2026-12-15T03:39Z（全账号最新）。12-11 T-614 记录 197 条业务反馈重放结果与带 OCR 重放、四维读取器接线修正、无 OCR 读数更正；12-15 fix(api) 把 create_app 硬编码路径改为显式 kwargs。 |
| `Jev-dsh` | **已 handoff 给 audit_brand_content**（判断层实验 09-27 有 the Sage handoff 提交）| 同上。 |
| `pmo` | **ABI 品牌 & 营销域 OGSM 治理台账**（三道 Gate：事实/授权/实验，无 evidence_url 不得标已验证）| push 2026-12-05，窗口内提交：feat(push-gate) 禁止定时推送总开关默认禁一切飞书出站 + docs(readme) 新增对外汇报版根 README 与 SOP 全景图。 |
| `Radar-Agent` / `SH-Agent` / `WP-Agent` | 同上 | 同上（WP-Agent 只活 3 天 10-18~10-20；Radar-Agent 单日 4 提交后 37 天无动作；SH-Agent 是一次性脱敏镜像）。 |
| `inverse_engineer` | **GTM 知识问答 + 深度研究 Agent**（Feishu 只读连接器 + ACL epoch 快照 + pgvector + FTS 检索 + 证据 ledger + M1-B PBK 逆向闭环）| push 2026-12-05T11:12Z = 最后提交；44 条提交中 42 条作者日期在 12-05。 |
| `mas_router_method` | **品牌内容 Agent 产品**（单一底座 + Recipe 劅手 / Main 顾问；main.luteos.com 静态方法站 + GitHub Pages 已 built）| push 2026-12-05，12-05 单日 7 次提交。 |

### C6 VOC / 舆情 / 洞察

| 仓 | 地位 | 证据 |
|---|---|---|
| `ai-nlp-voc` | **VOC 打标引擎**（v7.6 字典 + NPS/SPU-VSI + BI 仪表盘；实测 2173 passed）| push 2026-12-14T13:58Z，窗口内连续提交：字典/ release 口径推到 v7.6、新增 v7.6 运行身份门禁、capabilities 注册表与能力图引用计数同步。342MiB，created 05-30。[自述未证]。 |
| `Reddit_VOC` | **转私后真实产品**（+197 commit，带工单号 T-00x/T-01x、漂移清单、prod-vs-main 13 个漂移文件、12-04 owner directive 把推送收为仅测试群）| 同上。 |
| `VOC` / `VOC_world_lute` / `lute_voc_insight_center` / `VOS_PR` | 四个公开报告站，全部冻结，属已死子线| 同上。 |
| `melwater_ana` | **Meltwater 导出→Excel→决策站**（06-17 弃用）| 同上。 |
| `voc_trustpilot_scrapy` / `Insight_hub` | 同上 | 同上。 |
| `business-insight-hub` | **母婴概念产品叙事站**（README 自述非真实业务系统）| 同上。 |

### C7 采集与数据底座

| 仓 | 地位 | 证据 |
|---|---|---|
| `data_achieve` | **通用采集治理平台**（转私 1009 commit，窗口内 main 仅 4 条，并行 10+ feature 分支）| 同上。 |
| `data_analysis_expert` / `scm` | **同一份数据两次公开**（最大 blob 7970816B governance_workbench.sqlite 互为副本；scm 另有 77 个 tmp 产物）| 同上。 |
| `brand-agent-data-lake` | **数据湖**（508MiB，已冻结 05-25，能力拆给 data_achieve + AD-Agent）| 同上。 |
| `lute-momcozy-audit` / `-history` | 同上 | 同上。 |
| `wechat-article-exporter` / `hot-article-csrf-r2-builder` | 同上 | 同上。 |

### C8 BI 看板与一次性专题

| 仓 | 地位 | 证据 |
|---|---|---|
| `mkt53` | **Momcozy 市场洞察工作台**（转私后 +20 commit 全是依赖漏洞修补，registry 未 seed 真实业务快照）| 同上。 |
| `sgcs` / `report01` | 同上 | 同上。 |
| `ABI-Shopify` | **必须翻状态**（12-09 仍在 push 真实内容：运营 SOP + 经营快照 + 项目日报 + Basic Auth 上线）| 同上。 |

### C9 组织设计与门面

| 仓 | 地位 | 证据 |
|---|---|---|
| `AI-Native-Organization` / `Native-ai-organ` / `Career_map` | **AI 原生组织第二代**（实测 Pages workflow 绿、zjgulai.github.io 200，四 SHA 交叉存在 → 配对关系被证实）| 同上。 |
| `BOS` | **品牌经营 AI 工作站**（12-14 一天 70MiB：132 项在制 delta 落地、Source A 快照、Registry 重钉、Migration 128/129、审核 Packet v2，有 GitHub Pages 可交互演示）| 同上。 |
| `llm-compare-hub` | 同上 | 同上。 |
| `medical-audit` | **账号内唯一与母婴无关的垂直**（医院医保合规审计平台，但来历无解释）| 同上。 |

### C10 知识库/图谱/语料

| 仓 | 地位 | 证据 |
|---|---|---|
| `kb` / `Kb2Agent` / `kgraph` | 同上 | 同上。 |
| `Knowledge-root` / `ob_knodge_base_graph` / `sage-asset` / `kb-nativo` | 同上 | 同上。 |

### C11 内容生产

| 仓 | 地位 | 证据 |
|---|---|---|
| `Lute_AI_Video` / `reverse_engineer_mode` | 已 archived（实测 API 证实，三档中少数被完全证实）| 同上。 |
| `SV-Agent` | 私有唯一活版（10-20 建仓，763MiB；12-05 提交在往 git 塞媒体与 tgz：outputs/ 2770 路径、单 blob 64MB mp4、同一 12.7MB 视频在 dist 重复一份，无 LFS）| 同上。 |
| `Pic_change_scence` | 同上 | 同上。 |

### C12 外部快照与工具尝鲜

| 仓 | 地位 | 证据 |
|---|---|---|
| `orca` / `firecrawl` / `MiroFish` / `index` / `Context-Engineering-for-Multi-Agent-Systems` / `Longport_Downloader` / `RedNoteAI` / `-` / `-AI` / `SmartShelf-Auditor-AI` / `Card_inverse_design` / `PDF-Abstarctor` / `PromptMasterAI` / `MBB-PPT` / `AlphaInsight` / `ValueInvestment` / `stock_predict` / `brain_model_kg` / `Cursor_skills` | 偏外部快照、AI Studio PoC、空壳| 同上。 |

## 3. 代际谱系（阶段 + 窗口 + 代表仓 + 终止原因）

| 阶段 | 窗口 | 终止原因 |
|---|---|---|
| **S0 工具尝鲜/投研起手** | 2025-12-08 → 2026-01-18 | 同批建仓、同批停更，README 同源 553B 模板；除 PromptMasterAI(14 commit) 外无一进入生产。 |
| **S1 BI 看板与专题交付** | 2026-01-04 → 04-11 | 交付即冻结；4 个仓从未落地（0 commit / README-only），BI_survey 与 BI-Survey 相隔 13 分钟重复建。 |
| **S2 数字员工/公司叙事冲刺** | 2026-05-16 → 06-04 | 同一周集体停笔；508MB 的 brand-agent-data-lake 是这一层的物理终点：静态数据矩阵无法演进，能力被拆给 data_achieve(06-12) 与后期 AD-Agent。 |
| **S3 平台化尝试：采集/知识/技能/视频四线并进** | 2026-06-11 → 08-22 | **广度换不来纵深**：全部停在 07~09 月；Lute_AI_Video 与 reverse_engineer_mode 被打 archived；Meltwater 通道 06-17 弃用。 |
| **S4 DSH 桌面发行期** | 2026-08-27 → 09-18 | 在别人的 harness 上做发行版被判定为不可持续：magpie-horch 代码停 08-29，lute-dsh-platform 停 09-16，基座最终退化为 Sanbao 仓里的 vendor/dsh-desktop.pin。 |
| **S5 方法论固化与技能治理** | 2026-09-25 → 10-28 | 研究层合并退役：codex_research 与 Session_Agent 双双 archived 并以 subtree/迁移方式并入 agent-opc(12-05)；WP/SH/Radar 单日或短命。 |
| **S6 对外上线 + 私有生产化** | 2026-11-08 → **至今** | 未结束（截至 2026-12-15）。本代特征：对外出现真实签名 DMG 与多个 live 域名、私有侧改用工单与门禁做治理、公开侧开始有纪律地给旧仓打 archived（但仅覆盖 5/131）。风险面：客户业务数据与盗版语料的公开残留尚未清完。 |

## 4. 必须先处理的（按严重度）

1. **`lute-momcozy-audit-history`（公开）** — 客户真实 KPI 与取证原始数据在 GitHub Pages 无鉴权可读。实测 `/data/momcozy-real-kpis.json`(3,941B)、`/data/forensics-raw.json`(24,222B)、`/reports/00-Executive-Summary.md` 三个 URL 全 200，而 README 自称这些由 nginx 返回 403。**建议今天就处理**。

2. **版权三处** — `Agentic-Knowledge` 最新提交 message 原文就是「去除原作者版权信息」，而 README 同时声明上游与 CC BY-NC-SA 4.0；`any2skill` 的 `sources/` 1,117 个 blob 含整本书正文；`deep-thinking-mode` 转私时重写了历史并把 42 部 z-library 原件入库（单 blob 82MB PDF，文件名内嵌 z-library/1lib 下载源标记）。转私不等于风险消除，公开侧那份 42M 静态站还在 Pages 上。

3. **客户交付物明文公开** — `Insight_hub`(424 路径整包竞争情报 + 98 份原始采集，两小时一次性推送)、`inverse_engineer`(根目录 871KB 全渠道营销拆解 HTML + 1.66MB 架构图，README 却写「仅托管、未授予再分发或商用权利」)、**`ABI-Shopify`**(113 篇 SOP 入公开 git，Basic Auth 只挡站点不挡克隆)、`scm`+`data_analysis_expert`(治理库 sqlite + owner 签核 CSV，且重复暴露两遍)、`Career_map`(28,611 blob 内部评审口径，无 LICENSE)。

4. **凭据** — `yueguz-jojo/red` 的两条 07-10 提交自证 API token 曾进 git 历史：**必须轮换**（删文件不删历史），该仓永不得公开。

5. **密钥核验范围不足** — 本轮正则只扫了 36 个本地公开快照的工作区（命中 0），且 GitHub code search 已被证明漏检（对已知存在的字符串返回 0）。要下「无泄露」结论得对全部 81 个公开仓跑 gitleaks/trufflehog 历史扫描。

6. **治理动作只做过一次** — 5 个 archived vs 约 70 个 push 早于 2026-09-01 的停滞仓；5 个空壳未清；`-`/`-AI`/`PDF-Abstarctor`/`ob_knodge_base_graph` 等命名直接违反 CLAUDE.md 第 10/11 节；CI 声明与现实不符四处（`Sanbao` main gate 连续 failure 却引 73/73 本地口径、`paper_to_skills` 线上跑的是与 main 分叉的 fix 分支、`sanbao_ui` Pages 旧快照、`AD-Growth` 配 Pages 无产物 404、`lute-momcozy-audit-history` 的 homepage 元数据指向 zjgulai.github.io/lute-momcozy-audit（实测 404））。

## 5. 被推翻的判断（留档）

- 第 1 轮「零个仓近 100 天有提交」→ 只对本地 clone 成立
- 第 2 轮 merge 断言「全账号 81 个不同仓 / 公开侧 1.73GB」→ 错，实测 131 个 / 公开 10.28 GiB，私有 3786 MiB = 3.70 GiB（单位误读）
- `ABI-Shopify`、`kb` 判停滞 → 12-09、12-05 仍有真实提交；`medical-audit`/`llm-compare-hub`/`Flowise`/`plugin_hub`/`mkt53`/`lute-momcozy-audit` 的「活跃/维护中」一律改判停滞
- `SV-Agent` push 档案写 12-14 → 实测 12-05；`lute-momcozy-audit` 标 active → 实测最后 commit 07-31
- 第 2 轮 JSON 第 51 条 Insight_hub_note_placeholder 不是仓
- 本轮档案给的 vendor/dsh-desktop/deepseek-harness 入口实测不存在（只有 vendor/dsh-desktop.pin 单文件）

## 6. 证据边界

三轮共 36 个 agent、1,390+ 次只读工具调用。所有 HTTP 探测、gh api 数据为 agent 实测。以下规模数字**只有 README 自述、无二次证据**，引用时须标 [自述未证]：Sanbao 53 专家/202 技能、AD-Growth 51 工具、AI-Native-Organization 151 描述符/50 岗位、agent-opc 4,184 插件、ai-nlp-voc 2173 passed、sage-asset 402 题（与仓内 1171 目录、766/766 提交互相矛盾）等。实测复算通过的只有：paper_to_skills 1660/25/11879、sage_workflow 251、AD-Agent 115 张卡（tree 逐文件计数）、any2skill 17 技能、以及全部仓数/体积/日期/fork/archived 元数据。
