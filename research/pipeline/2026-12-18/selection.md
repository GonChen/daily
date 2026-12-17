# 2026-12-18 selection

## Top5 排序与准入线映射

| # | 条目 | 桶 | 准入线 | 关键数字 |
|---|---|---|---|---|
| 1 | 12/15 治理节点三连按期执行：Argon→Carbon 路由、OpenAI 微调关闸（提前+历史清空）、Azure V4-Pro-0813 无替身退役 | models-agents | 官方 changelog/弃用页/退役表实抓；上期预告的执行回执 | 3/3 按期；执行提前约 3 周 |
| 2 | DeepSeek 1214：MIT 开放权重证伪"API-only"、官宣 NVIDIA×昇腾 950DT 联训、Harness CUA 配对默认启用 | deepseek-radar | HF 仓库 API + 官方 changelog/公告一手；政策撤回后首笔模型动作 | MIT 非 gated；4 天 66,827 下载；CUA rc.3 默认启用 |
| 3 | SGLang 三天 10 条安全公告（7 critical）：pickle RCE 家族横跨 ZMQ/多进程 | community | 官方 security advisories（CVE 号+patched 版本齐全） | 7 critical / 2 high；CVSS 9.8 外部跟进 |
| 4 | 昇腾官方首披 2026 发货 >100 万卡 + 五年 10 倍目标；IDC 旁证 NVIDIA 中国 -44% | chips | 官方一手（徐直军供应伙伴大会讲话）；对上期"数十万卡"估算的直接修正 | >100 万卡；NVIDIA 中国 -44% YoY |
| 5 | vLLM #74051：MTP 单因素翻转 greedy 语义（FP8、固定 digest 对照） | community | 具名作者受控实验 + 固定 revision/digest | spec 开关即翻转；与 #72719 合取条件互补 |

## 配额核对

- **覆盖桶数：4**（models-agents、deepseek-radar、community、chips）≥3 ✓；infra-capital/china-industry/inference-systems/papers-oss 并入分类卡与深挖。
- **动态发现 ≥3** ✓：SGLang 10 条 GHSA 批量、#74051 单因素翻转、昇腾百万卡首披、1214 开放权重、NAND 转跌分化。
- **社区/非官方一手 ≥1** ✓：#74051（Top5-05）、SGLang #58514（雷达行）；SGLang GHSA 批量为官方公告载体。
- **固定雷达触发 ≤1** ✓：Top5-02 属 deepseek-radar 桶但为动态新事实（新快照+开源证伪），非例行雷达触发。

## 落选理由

- **存储周期分化（NAND 23 个月首跌、海力士排产至 2029、美光 2031+、伯恩斯坦降级）**：方向性重要但为作者报告/研报聚合口径，进芯片宽卡 + 深挖 02。
- **TRT-LLM rc7 + FlashInfer 0.7.8 正式版**：默认按条件重划的延续，V2 崩溃 known issue 未修复是关键事实，但增量幅度不及 Top5 门槛 → 算子行。
- **电信 258 亿开标、百信 38 亿昇腾 950 超节点（1024 卡/节点）**：950 首个可核对运营商合同，但候选名单为二手转述 → 宏观中文卡。
- **Nscale 董事会讨论出售 Monarch（FT 独家）**：付费墙转述层、三个匿名信源 → 宏观宽卡 + watch。
- **寒武纪千亿考核激励**：草案日期未核实（待核验项）→ 宏观中文卡并标注。
- **TierSim / MoE 互联归因 / PD Next**：方法论论文群 → 论文区。
- **Claude Code 解冻 / Codex 0.178 缺号 / pi 1.10 / Harness rc 密集**：工具卡版本行。
- **SGLang #58514 WARP_SIZE 宏 / llama.cpp #34629 工具链对照 / #34700 GB10 构建**：社区雷达行 + 深挖 03。
- **202(c) cert 期限届满未提交、明州裁决滑入 2027、ERCOT Batch Zero 出清**：监管读数 → 宏观宽卡。
- **官方栈其余安静（无新仓库、无 V5 信号、DeepInfer 未回应对标）**：负向核验 → deepseek 雷达卡。

## 深挖分配

- **deep-01**：执行核查周——三个 12/15 节点 + DeepSeek 1214"先建仓后官宣"节奏 + Azure 表核纠错（whisper/tts 实为 2027-01/02）对照表。
- **deep-02**：供给双读数——存储从普涨转向分化（NAND/DRAM/Bernstein）vs 国产供给基数上修（昇腾百万卡、电信开标、IDC 对照）。
- **deep-03**：正确性与安全面收拢——SGLang pickle RCE 家族（10 GHSA）、#74051 MTP 单因素、#72719 DCP×MTP 合取、#58514 WARP_SIZE 宏的方法论合并。

## 单一论点主线

**执行周：日历按期兑现，叙事开始反转。** 治理节点 3/3 按期执行且执行自带后果（账单已变、历史清空、无替身）；DeepSeek 政策撤回后的第一笔动作保留 MIT 开源——"收紧开源"预期反转；存储从普涨转向 NAND/DRAM 分化；投机解码正确性风险从合取条件收拢为单因素。六天窗口安静处如实收缩。
