# 2026-12-18 dedup 基线

## 本期窗口

- **扫描窗口：2026-12-13 → 2026-12-18（六天）**。12-14、12-16 两次排程未触发（机器关机期），本期补跑；重点最近 72 小时（12/15–12/18），空档期候选注明日期。正常节奏期，事件密度中低，dedup 从严：同实体只以"新进展/新对照/执行核查回执"姿态进入。

## 已覆盖实体与上次出现日期（2026-12-12 期，不得原样重述）

| 实体 | 上次口径 | 本期处理 |
|---|---|---|
| SGLang v1.0.0 | PD +59% GB300、投机跨请求修复、Rust router、独立 wheel | 只报 1.0 后新 release/新事实 |
| vLLM v0.34.0 / v0.35.0 | extensible KV（TPOT +6–18%）、MRV2 唯一、block 64、ROCm FP8 KV、GLM-5.3-Flash +27% | 只报 v0.35 后新 release/新事实 |
| OpenAI 治理 | 12/11 GPT-5/o3 摘除、11/30 Evals 关停、12/15 微调关闸预告 | 必查：12/15 微调关闸是否执行；新通知 |
| Gemini Argon | 12/1 双倍价执行、12/15 本体弃用→Carbon 自动路由预告 | 必查：12/15 路由是否执行 |
| NVIDIA FY27Q3 | $115.8B、GM 74.8%、Q4 指引 71–72% | 只报新读数（1 月财报前一般安静） |
| SK 海力士/三星/TrendForce | Q3 财报、LTA 锁价、2027 曲线、2028 下跌 flag | 只报 12 月新读数 |
| TSMC | 11 月月报在轨 | 12 月月报（1/10 前不发）→ 安静 |
| TRT-LLM 1.3.0/rc6 | KV V2 known issues、Kimi K3 投机掉精度 | 只报新 rc/正式版 |
| FlashInfer 0.7.7 / FA4 beta43 / FlashMLA 昇腾线 | 12/09-12/11 批次 | 安静期不重述 |
| PyTorch 2.15 / llama.cpp AMD 面板 | 10-28/11-26 | 安静 |
| vLLM #66699 | 维护者结案、周 KVV CI、#73477 | 必查：周 KVV 首批报告/子票进展 |
| SGLang 对标 DeepInfer | LMSYS 博客、点位差 <1% | 必查：DeepInfer/DeepSeek 官方是否回应 |
| 950DT 生产兑现 | DeepSeek 155T tokens/日、MiniMax M4、数十万卡上限 | 只报新客户/新数字 |
| Moore Threads 20k 卡 / 超节点集采 / CANN 量化 / BIS 远程新规 | 12/6-12/12 批次 | 只报后续（解禁后股价、集采开标结果、BIS 细则原文） |
| 债券利差 / Nscale 停工 / capex | +118bp、17.5%、$202bn、Monarch 停工 | 必查：Nscale 融资/复工新消息；新利差数据 |
| 202(c) / NRC / 明州 | Campbell 90 天 SCOTUS 窗口、Centralia U2 12/11、NRC 12 项增容、明州年底 tariff 三连裁 | 必查：新 202(c) 令、明州裁决、NRC 首份申请 |
| DeepSeek 政策撤回 / V4.2/V5 传闻 / 全家桶 API / V4.1-Pro 缺席 | 12/3-4 撤回、12/6-8 传闻、11/13 API、第 ~94 天 | 只报实质新动作（新仓库、新快照、GA、官方回应） |
| dsh-superagent / Harness 0.3.0-alpha.1 / pi 1.9.1 / Codex 0.177.1 / Claude Code stable 冻结 18 天 | 12/10-12/12 | 必查：stable 冻结是否解除、Harness 0.3.0 进展、Codex/Claude Code 新版 |
| Fable/Mythos 5.2 / Qwen4-35B-A3B / GLM-5 | 11/9（日期存疑）/12/4/10/18 | 只报新发布 |
| 论文五篇 | Cadence/proximity/KVBytePack/SamePath/PressureCache | 不重述，只报复现/反驳 |
| vLLM 12-08 八条 GHSA / llama.cpp #33761 | 预算旁路、gqa_ratio≥2 | 只报修复/新公告 |

## 计划事件执行核查（dedup 指定必查）

1. **Gemini Argon→Carbon 12/15 自动路由**是否按日执行。
2. **OpenAI 12/15 微调关闸**（停收新 self-serve 任务）是否执行。
3. **Azure 12/15 DeepSeek-V4-Pro-0813 与 whisper/tts 到期**是否执行。
4. **vLLM #66699 周 KVV CI 首批报告**与 #73477 子票进展。
5. **Claude Code stable 冻结**（11/24 起）是否解除；Codex/Claude Code/pi/Harness 最新版本。
6. **Nscale Monarch** 融资/复工任何新消息；年末新利差/发行数据。
7. **明州 tariff 三连裁**与 202(c) 新令；NRC 首份增容申请。
8. **vLLM/SGLang/TRT-LLM/FlashInfer 年末新 release**（v0.36、1.0.1、1.4.0 正式、0.7.8 正式）。

## 处理规则

- 空档期（12/13–12/14）候选注明日期；重点 12/15–12/18。
- 年末冻结期常态安静：安静桶明确收缩，不凑数。
- 传闻单源不采信；性能数字带硬件/拓扑/协议条件。
