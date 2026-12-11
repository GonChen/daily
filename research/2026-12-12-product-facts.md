# 2026-12-12 research ledger

## 采集、去重与流水线

按 2026-10-26 → 2026-12-12 四十八天窗口采集（10-27 至 12-11 共 23 次排程未触发，本期合刊补跑；重点 12/09–12/12，空档期候选均注明日期）。八桶并行侦察由 ZCode 子代理分批（3+3+2）完成；主通道 anysearch 全程可用，全部 8 桶内置 WebSearch/WebFetch 使用 0 次（个别反爬页面按预案只读 curl/搜索摘要旁证并在桶文件注明：mn.gov PUC、Reddit old.reddit、arXiv /list/ 页、知乎 1 次 extract 失败），非降级、无限速。选题见 [selection](pipeline/2026-12-12/selection.md)；深挖底稿 [deep-01](pipeline/2026-12-12/deep-01.md)、[deep-02](pipeline/2026-12-12/deep-02.md)、[deep-03](pipeline/2026-12-12/deep-03.md)。

与 dedup 表核对：DeepInfer 开源叙事、vLLM v0.32.0、SGLang v0.5.22、9 CVE、TSMC Q3 法说、三星预备数、CleanSpark 交割、核电 PPA 本身、明州 AG 递交本身均未原样重述。**计划事件执行核查（dedup 指定必查 8 项）全部完成**：① SK 海力士 10/28 财报已发（HBM4 放量+LTA）；② 三星正式财报 10/29（与预备逐位一致）；③ 950DT 12 月初生产级供货（DeepSeek/MiniMax 运营数据，无华为官方发布）；④ Gemini Argon 12/1 涨价已执行（且 12/15 本体弃用）；⑤ Azure 11/19 o 系 7 模型已执行、12/9 为 Mistral 系；⑥ V4.1-Pro 仍未上架（第 ~94 天）、Harness 0.3.0-alpha 开线、pi 1.9.1；⑦ #60252 已于 11/4 合入 main 随 v0.34.0 发布；⑧ TSMC 11 月月报在轨、NVIDIA FY27Q3 11/18 发布。上期遗留复核：#63455 AWQ（无维护者结论新进展）、九 CVE dashboard（11–12 月无公开更新）、DeepInfer 第三方独立复测（仍缺位，但 SGLang 官方博客对标已闭环）。

## 口径修正

- **CleanSpark 交割日期**（10/25 期写"10/9 交割"）：SEC 文件时序为定价 9/18、交割 9/25、完成 8-K 10/1–2 备案——以 8-K 为准；个券二级无公开报价可核验。
- **智谱"GLM-5.4/5.5 万亿参数暗示"**（10/25 期，报道级）：实际落点为 GLM-5 于 10/18 正式发布，744B 总参/40B 激活（未到万亿），无 5.4/5.5 命名。

## 入选事实（Top 5）

- **推理双栈边界重划：SGLang v1.0.0（12/04）+ vLLM v0.34.0（11/16）/v0.35.0（12/08）｜官方 release：**SGLang 首个 1.0：V4.1-Flash PD 分离 on GB300 agentic 多轮单卡吞吐至多 +59%（作者报告）、4×B300 长 shared prefix TTFT −36~49%；修复投机解码接近 context length 时写入其他请求槽位（#52926/53185/53339）；sgl-router 0.1.0（Rust）原生 PD 路由；FA3/FlashMLA 拆独立 wheel。vLLM：v0.34.0 extensible KV cache 转默认（H200 容量 433k→672k，代价 TPOT +6–18% 官方标价，可退回）、Model Runner V2 成为唯一 runner、block size 16→64；v0.35.0 GLM-5.3-Flash latency_specialized GB300 默认（E2E +27.0%）、FP8 KV 首次进 ROCm（MI355X 容量 +12.5%/吞吐至多 +7.6%）、PD all2all 新默认（Qwen3.5 397B NVFP4 +10.5%）；Breaking：Mamba1 移除、TorchAO v0.37 移除预告。[v1.0.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0)、[v0.34.0](https://github.com/vllm-project/vllm/releases/tag/v0.34.0)、[v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)
- **治理日历集中执行：OpenAI 12/11 GPT-5/o3 整代摘除 + Gemini Argon 12/1 涨价、12/15 本体弃用｜官方实抓：**OpenAI 弃用页：12/11 关停 gpt-5/-mini/-nano/-pro 与 o3/o3-pro（通知期整 6 个月），替换 gpt-6.2-sol/6.1-terra/6-luna；11/30 已关停 Evals API（官方替代指向第三方 Promptfoo）与 Agent Builder；12/15 起停收新 self-serve 微调任务（截止提前）。Gemini 定价页：Argon $2/$10 → $4/$20 双倍如期执行；Effective December 15, 2026 起 gemini-4-argon 自动路由 gemini-4-carbon（各档费率不变，Carbon 以 $2/$10 介绍价起步）。Azure 侧 11/19 o 系 7 模型已执行、11/30 claude-sonnet-4-5 下架、12/15 DeepSeek-V4-Pro-0813 Preview 到期。[deprecations](https://developers.openai.com/api/docs/deprecations)、[pricing](https://ai.google.dev/gemini-api/docs/pricing)
- **NVIDIA FY2027Q3：Rubin 进损益表，存储成本开始吃毛利｜11/18 SEC 8-K：**营收 $115.8B（+103% YoY）超指引中点 7.2%；数据中心 $107.6B（+110%）；官方归因 initial Rubin ramp 的 GAAP GM 74.8%；Q4 指引 $130.0B±3%、GM 71.0–72.0%（再降约 3pt）、不含任何中国 DC compute 收入；云服务与 DC 租赁承诺 $102B（上季 $74B）。存储涨价向 GPU 厂 COGS 的传导第一次出现在官方指引。[NVIDIA IR](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/)
- **vLLM #66699 翻案：AMD 供应商归因被推翻，矛头改指调度批组成层；周 KVV CI 落地｜11-10 → 12-11｜社区一手+维护者复现：**AndreasKaratzas 8×MI355X 全量 Kimi Vendor Verifier 逐项溯源后结论 "no AMD-specific accuracy gap"（11-24）；根因钉到调度批组成依赖——#67789（TurboQuant prefill fast path 跳过条件含 cached KV）与 #65734（CUDA-graph padding 行参与 per-tensor FP8 scale）；label-free 调度 fuzzer invfuzz.py 盲测抓两例无误报；12-08 维护者结案 "not a ROCm specific problem"，12-10 重开为 vendor-neutral 主票+子票并落地每周 KVV 准确率 CI；GSM8K 被公开认定不再代表质量退化。[issue](https://github.com/vllm-project/vllm/issues/66699)
- **SGLang 官方对标 DeepInfer：官方基准追平 + 补齐三件套｜10/24｜官方团队博客（同硬件复测）：**用 DeepInfer 自家基准同硬件复测——prefill 4×GB300/4×B300 最高 1.04×、decode 64×GB300 步时长缩短 1.1–7.4%、其余点位差 <1%；Mega 系组件（MegaAttention/MegaMoE/MegaGate/Mega-mHC）、DSpark、SWA bounded replay 已进 SGLang main，并补齐 DeepInfer 自认不含的 KV cache（Linker→3FS/Mooncake）、PD 分离（Mooncake/NIXL/MORI）与副本负载均衡——上期"参考实现上场，答案开始收敛"的对标环节完成闭环。[LMSYS blog](https://lmsys.org/blog/2026-10-24-dsv41-deepinfer/)

## 分类雷达与落选

- TRT-LLM v1.3.0 正式版（11-20：Rubin 预览、KV Manager V2 默认、NVFP4 KV、SM10x 新增 cascade attention）+ v1.4.0rc6（12-09：known issues 自曝 V2 chunked prefill 容量溢出崩溃、Kimi K3 投机掉精度；Python 3.12）→ 算子行 + 深挖 01。
- FlashInfer 0.7.7（12-10：batch-invariant 扩展到 FP8/NVFP4 KV、CUDA graph serving、sparse MLA）+ FA4 beta43（12-09：MXFP8 PV FP32 normalizer、SM107 调度）+ FlashMLA 昇腾线（11-26 fused kernel/head128）→ 算子行。
- PyTorch 2.15（10-28：NVGEMM 低精度 decode 调优、NCCL2 默认、NIXL CUDA-graph 可捕获、Apple FP8）+ llama.cpp×AMD 公共基准面板（11-26）→ 算子/雷达行。
- 昇腾 950DT 生产兑现（12/1 DeepInfer 更新：decode 2.75×、$17.60/卡时、155T tokens/日、KV 命中率 97.2%；12/5 MiniMax M4 1,589 tok/s/卡 对齐 GB300；供给上限：2026 数十万卡、CXMT HBM 良率）→ 芯片窄卡 + watch。
- SK 海力士 Q3（10/28：营收首破 100T、OPM 80%、LTA 锁 2027–28 产能 >50% 带调价条款）+ 三星正式财报（10/29：DS OP 106.5T 占 99.2%、DS capex 76.8T）+ TrendForce 2027 曲线（HBM4 $3.0–5.5/Gb、季度涨幅递减）与 2028 下跌风险 flag（11/27）+ TSMC 11 月月报在轨（12/10）→ 芯片窄卡 + 深挖 02。
- 数据中心债券利差量化（12/2：项目债 +118bp、CoreWeave 17.5%、Oracle +178bp）+ Nscale Monarch 停工（12/10：$45bn Anthropic 合同卡融资）+ Amazon $220bn capex 维持 + 五家债务 $550.6bn → 宏观宽卡 + 深挖 02。
- DC Circuit 12/04 驳回 DOE Campbell 全院复审（90 天 SCOTUS 窗口）+ 窗口内 5 道新 202(c) 令（最新 Centralia U2 12/11）+ DOE $5bn 核电贷款（10/27，NRC 12 项增容申请为真闸门）+ 明州 ESA 至 12/12 未裁决（CUB 10/19 不合规认定）→ 宏观宽卡。
- DeepSeek 三级门槛开源政策发布即撤回（12/3→12/4，L1/L2/L3、API 与权重分开评估；官方文件已撤，转述两级，可核验度中等）+ V4.2/V5 传闻与官方否认（12/6-8）+ dsh-superagent-prototype（10/31 建仓，25.4k 星）+ Harness 0.2.2→0.3.0 功能增量（自有搜索吃进默认路径）+ DeepInfer eval/rollout 打分进主库（12/10 #397）→ deepseek 雷达卡 + watch。
- 摩尔线程 S5000 两万卡单体集群交付点亮（12/6 公告：MFU >60%、线性度 95%；Q3 扣非转正 2007 万；12/7 解禁 39.55% 对冲）→ 宏观中文卡头部。
- 运营商超节点集采（移动 117 亿/20480 卡、电信 258 亿限价、广电 7.2 亿）+ 黑河 71.8 亿/12000P 备案列 950（11/3）+ CANN 生态量化（12/12 大会：月活 8622、外部贡献 74%、1700 万行、下载破亿）+ BIS 远程访问新规（11/18-27，台积电/三星部分停货，BIS 原文未一手核验）→ 宏观中文卡。
- 智谱 GLM-5 正式发布（10/18 空档补录：744B/40B、DSA 稀疏注意力、slime RL、SWE-bench 77.8 开源最高）+ Claude Fable/Mythos 5.2（11/9，日期佐证存疑）+ Qwen4-35B-A3B 开放权重（12/4：35B/3.8B 激活+20B 查表、Apache 2.0、1M 上下文）+ DeepSeek 全家桶 API（11/13）→ 模型窄卡。
- Codex 0.177.1 周更维持（7 周 13 minor）+ Claude Code stable 冻结 18 天（11/24 起 2.1.332，latest 日更——结构性滞后无官方说明）+ pi 1.9.1 + Harness 版本线 → 工具卡。
- vLLM 12-08 八条 GHSA（MediaDecodedBudget 预算旁路，全 medium 无 CVE 号）+ vLLM #66387（DFlash TP>1 坍塌自愈）+ SGLang #49336（SM90 draft metadata 回归）+ #47481（HiCache 命中率 87.4%→64.0%）+ llama.cpp #33761（HIP FA gqa_ratio≥2 分派缺口）→ 社区雷达行 + 深挖 03。
- Cadence（2612.04294 投机外部性 26–31% 请求受损）+ proximity law（2612.03576 drafter 输入距离）+ KVBytePack（2612.14019 命中率静默归零 + CPU 盈亏 0.054–0.100 GB/s）+ SamePath（2612.11575 跨 GPU 逐位确定性代价 55–81%）+ PressureCache（2612.13943，低置信）→ 论文区 + 深挖 03。

## 编辑判断

本期主线是**预告与默认进入清算期**：四十八天窗口把此前的承诺与默认都变成可核对结果——退役与涨价按期硬执行（GPT-5/o3 整代摘除、Argon 账单翻倍且本体两周后弃用）、性能默认的代价首次被官方标价（extensible KV 的 TPOT +6–18%、NVIDIA 毛利率 −3pt 的存储传导、投机解码三条独立安全/质量定界）、归因被对照组翻案（AMD 供应商缺口 → 调度批组成层，并落地厂商中立周 CI）、供给预测逐项兑现成合同与运营数据（HBM4 LTA 锁价、950DT 生产运行、Rubin 进损益表）。同时执行开始分层：capex 不收缩（$202bn/季）与 Nscale 停工、+61bp 与 +557bp 的利差并存。SGLang 官方对标把上期"参考实现"悬念收口为对照数字——收敛之后，差距进入个位数百分比时代。

**KPI：Top5 新颖度均值 4.5；覆盖桶数 5（inference-systems、models-agents、chips、community、deepseek-radar；infra-capital/china-industry/papers-oss 并入分类与深挖）；社区/非官方一手 2（#66699、SGLang 官方对标博客）；落选候选 16 组；degraded：否（8 桶 anysearch 主通道可用，内置搜索 0 次，反爬页面按预案只读 curl/旁证并注明）。**
