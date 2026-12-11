# 2026-12-12 infra-capital 桶侦察报告

窗口 2026-10-26 → 12-12，重点 12/09–12/12。anysearch 主通道 13 次（batch_search 8、extract 5），内置搜索 0 次；另 2 次只读 curl 直连 mn.gov 被 Radware 反爬拦截，用搜索摘要与 CUB/官方页旁证并注明。

## 候选

**候选 1｜DC Circuit 12/04 拒绝重审 Campbell 案，DOE 202(c)"退役冻结令"进入司法终局前夜，但 DOE 同期连发 5 道新令**
- 日期：法院动作 2026-12-04；报道 12-08；DOE 新令 11-13 / 11-17 / 11-20 / 11-30 / 12-11
- 来源类型：官方（DOE 2026 订单页，更新至 12-11）+ 作者报告（Utility Dive）+ 法院意见原文（cadc.uscourts.gov PDF）
- 数字与条件：D.C. Circuit 9 月中旬判决 DOE 越权、撤销强制 J.H. Campbell（密歇根，1,420MW 燃煤）延寿运行的 202(c) 令；12-04 驳回 DOE 全院复审（en banc）请求；DOE 有 90 天（可短暂延展）向最高法院申请复审。现存 202(c) 退役冻结令覆盖 7 座电厂 11 台机组（6 燃煤）。窗口内 DOE 新令：202-26-51 Campbell 续令（11-13，至 2027-02-12）；202-26-25B Wagner U4/PJM-Talen（11-17，至 12-31）；202-26-52 Eddystone U3&4/PJM-Constellation（11-20，至 2027-02-18）；202-26-53 OUC Stanton U1（11-30，至 2027-02-28）；202-26-54 Centralia U2（12-11 签发，生效 12-12 至 2027-03-11，落在最近 72 小时）。
- 影响：行政令与司法撤销并行——"结果"已出（撤销）但执行争议未决（DOE 按 90 天节奏续令），若走 SCOTUS 将决定 202(c) 能否作为数据中心时代常态化容量工具。
- URL：https://www.utilitydive.com/news/dc-circuit-appeals-doe-campbell-coal-plant/876665/ ；https://www.energy.gov/ceser/2026-doe-202c-orders ；https://media.cadc.uscourts.gov/opinions/docs/2026/09/25-1159-2192454.pdf
- 新事实：10/12 第 5 令之后窗口内新增 5 令全部列出；12/04 全院复审被驳、90 天 SCOTUS 窗口开启。

**候选 2｜明州 PUC：10/22 听证后至 12/12 无 ESA 裁决（本期该项安静），但 CUB 10/19 提交"不合规"认定，费率（tariff）裁决压至年底**
- 日期：CUB 分析 2026-10-19；检索截止 12-12 未发现裁决
- 来源类型：intervenor 官方文件（CUB Minnesota）+ PUC 官网状态页
- 数字与条件：Pine Island（Xcel）780MW、Hermantown（Minnesota Power）500MW；Xcel 案卷 E-002/M-26-170；Hermantown ESA 3/26 递交：15 年期、配套 300MW 风电+400MW 储能、Google 付 $5M 能源影响基金、MP 测算既有客户 15 年受益 $6–8 亿。Xcel 称净受益 $1.1bn，AG 办公室测算净成本约 $1bn。CUB 10/19 递交分析："两份 ESA 按 216B.1622 标准不合规"；Xcel 的 very-large-customer tariff 已获批，Minnesota Power / Otter Tail / Dakota Electric 三家 tariff 预计年底前裁决。PUC 官网仍列两份 ESA 为"reviewing"。
- 影响：本窗口从"程序"到"结果"的临门一脚未发生；年底 tariff 三连裁是下一个定点结果。
- URL：https://cubminnesota.org/latest-mn-data-centers-pine-island-hermantown ；https://mn.gov/puc/activities/v-l-e-c/data-centers/index.jsp
- 新事实：CUB 10/19 独立认定不合规；Hermantown 侧受益测算与条款细节；"至 12/12 仍无裁决"的空档确认。

**候选 3｜数据中心债券利差首获系统可核验数据：项目债 3 个月中位走阔 118bp，CoreWeave 至 17.5% 收益率；CleanSpark 个券二级报价无可核验来源**
- 日期：2026-12-02（Reuters/LSEG 分析）、12-04（Morningstar DBRS）、12-07（BIS）；SocGen 卖贷 11 月末–12 月初
- 来源类型：作者报告（Reuters/LSEG，110 只 2029–2033 到期债券）+ 机构（BIS、DBRS）
- 数字与条件：项目债利差 3 个月中位 +118bp（大型云厂 +18bp、芯片商 +30bp）；Oracle +178bp；CoreWeave 4 只无担保债 +557bp、收益率约 17.5%；Galaxy Helios +290bp；Black Pearl Compute +61bp；S&P 将 Edged Compute BB+→BB（芝加哥项目推迟至 2028）。全年 AI 发债 >$500bn，hyperscaler $279bn（2025 全年 2.5 倍以上）；Goldman 预测 2027 hyperscaler 发债 $420bn；DBRS 预测 2027 $220–300bn。SocGen 折价出售数据中心贷款、ING 收缩敞口。CleanSpark $2.276bn 7.875%/98.5 票据：无公开二级报价可核验；官方新闻稿显示定价 9/18、交割 9/25、8-K 10/1–2 备案（2031-10-01 到期）——上期"10/9 交割"表述与 SEC 文件时序不符，以 8-K 为准。
- 影响：FT 10/15"抛售"叙事变成有分位数的可复算数据集，分层（项目债/新云 vs 现金流巨头）清晰。
- URL：https://www.channelnewsasia.com/business/analysisai-debt-selloff-exposes-growing-divide-in-financing-its-growth-6598471 ；https://www.morningstar.com/markets/morningstar-dbrs-strong-demand-keeps-hyperscalers-buildout-mode
- 新事实：逐发行人利差数字与评级动作（Edged 降级、SocGen 折价卖贷）；CleanSpark 交割日期校正提示（9/25 而非 10/9）。

**候选 4｜Google–Constellation 890MW PPA 监管路径揭晓：审批在 NRC（12 项增容申请 Q4 2026 起），融资端先行——DOE 10/27 至多 $5B 有条件贷款**
- 日期：2026-10-27
- 来源类型：官方（energy.gov）+ 行业一手（ANS、POWER）
- 数字与条件：DOE 向 Constellation 提供最高 $5bn 有条件贷款承诺，覆盖 8 座电厂 15 台机组增容；附条件未满足前不放款。FERC/州层面对该 PPA 无审批关卡（PJM 竞争性市场），真正闸门是 NRC：Constellation 计划 2026Q4–2030 递交 12 项增容申请（5 EPU + 7 MUR），PSEG 计划 2027Q2 为 Salem 递交 stretch uprate；截至 12/12 未见首份 NRC 增容申请获批/递交确证。背景：10/5 DOE 已给 Vistra 至多 $4.2bn 有条件承诺（433MW，全部包销给 Meta）。
- 影响：$4.3bn PPA 的"结果化"路径 = NRC 逐台审批（首台 2028 在线），DOE 贷款先行出清融资不确定性。
- URL：https://www.energy.gov/articles/energy-department-announces-5-billion-loan-boost-nuclear-power-and-help-lower-costs ；https://www.ans.org/news/2026-10-27/article-8523/constellation-to-get-up-to-5b-doe-loan-for-planned-uprates/
- 新事实：审批闸门是 NRC 增容申请（12 项已列时间表）而非 FERC/州；10/27 $5bn 有条件贷款是交易后首笔融资。

**候选 5｜Nscale 12/10 停工 Anthropic 专属 Monarch 校区（西弗吉尼亚）：$45bn 合同卡在融资交割**
- 日期：2026-12-10（Reuters，最近 72 小时）
- 来源类型：作者报告（Reuters）
- 数字与条件：Nscale（Nvidia 支持）宣布对 Monarch Compute Campus"分阶段有序缩减施工"，理由"全额融资尚未锁定、市场条件拖长进程"；campus 计划投资 >$69bn，是 $45bn Anthropic 算力合同载体；复工预期 2027Q1 融资关闭后。同期：12/9 撤销 $1.65bn 收购 Anyscale；IPO 推迟；Nvidia 延迟发布的 10-Q 警示新云客户"融资约束、施工延误、电力短缺"，披露截至 10/25 对选定新云伙伴承诺 $32bn；Bloomberg 报道 Blue Owl 搁置 Stack Infrastructure 亚太出售（含债务最高 $25bn）。CoreWeave、Nebius、Iren 盘前跌 2.4–3%，Aker 跌 5%。
- 影响：本窗口最新（12/10）"合同已签、执行断裂"样本；验证候选 3 的利差分层正向实物开工反向传导。
- URL：https://www.worldenergynews.com/news/nvidia-backed-nscale-halts-work-anthropic-data-780420
- 新事实：全新事件——超大型数据中心因融资未交割主动停工的首个案例。

**候选 6｜Q3 财报季 capex 定格：Amazon 维持 2026 约 $220bn；四大厂 Q3 合计 $202bn、TTM $615bn、在手未开工租约 $1.02tn**
- 日期：Amazon 官方 2026-10-29；汇总 11-27；债务盘点 12-03
- 来源类型：官方（Amazon IR）+ 作者报告（investi、StockTitan）
- 数字与条件：Amazon Q3 原文"继续预期 2026 现金 capex 约 $220bn"；四大厂 Q3 合计 $202bn、TTM $615bn、未开工租约 $1.02tn；Amazon/Alphabet/Meta/Microsoft/Oracle 债务合计 $550.6bn（七季度前 $231.9bn）；Alphabet 2026 数据中心+算力 capex 被引述至多 $205bn（二级来源）。
- 影响：财报季未出现 capex 紧缩指引，收缩只发生在债市定价层与执行层。
- URL：https://ir.aboutamazon.com/news-release/news-release-details/2026/Amazon-com-Announces-Third-Quarter-Results/ ；https://www.stocktitan.net/articles/big-tech-debt-2026-ai-spending-passes-cash-flow
- 新事实："capex 不收缩"与"债务七季度翻倍至 $550.6bn"首次被放在同一时点盘点。

## 必查项核对

1. 明州 PUC ESA：未裁决（安静，空档自 10/23 起）。
2. DOE 202(c)：5 道新令 + 12/04 司法节点。
3. CleanSpark：个券二级无可核验数据；交割日期校正为 9/25（8-K）。
4. Google–Constellation：审批在 NRC、融资先行（$5bn 贷款 10/27）。
5. 新增：Nscale 停工（12/10）、Core Scientific $1.125bn 桥贷（11/23，SOFR+350bp，Morgan Stanley）。
