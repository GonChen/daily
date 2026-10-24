# 2026-10-25 research ledger

## 采集、去重与流水线

按 2026-10-07 → 2026-10-25 十八天窗口采集（10-09 至 10-23 八次排程未触发，本期合刊补跑；重点最近 72 小时，空档期候选均注明日期）。八桶并行侦察由 ZCode 子代理分批（3+3+2）完成；主通道 anysearch 全程可用，infra/community/papers 三桶对被反爬拦截或 arXiv XML 端点失败的个别页面按预案少量内置补核/只读 curl 并已在桶文件注明，非降级、无限速。选题见 [selection](pipeline/2026-10-25/selection.md)；深挖底稿 [deep-01](pipeline/2026-10-25/deep-01.md)、[deep-02](pipeline/2026-10-25/deep-02.md)、[deep-03](pipeline/2026-10-25/deep-03.md)。

与 dedup 表核对：vLLM v0.31.0、核电 PPA、明州 AG、泄露面四篇、FlashMLA 0930、DevDay 系均未原样重述。**计划事件执行核查（dedup 指定必查项）全部完成**：三星 10/8 财报已发（实际低于共识）、GPT-5.5 10/14 已退役、10/23 API 大限已执行、Gemini 4 Argon 10/13 已 GA、950DT 未上市（供货口径改"年底或明年初"）、v0.28.0 裁撤预告被跳版 v0.30.0rc1 取代。上期遗留复核：#60174/#60252 无合入新事实、CVE-2026-105757 归因与 dashboard 落地（见社区桶）、Ollama 根因/SGLang #39087/vLLM #57680 仍无更新。

## 口径修正

- **CleanSpark 债券票息**（10/03 期报道"8.25%"）：交割确认最终条款为 **7.875%、发行价 98.5、$2.276B**（10/9 运营更新）。10/03 期引用的是初步定价报道口径，以交割条款为准。
- **昇腾 950DT 上市时点**：原口径"2026Q4 上市"——徐直军 10/9 访谈改口"规模供货今年年底或明年初"，隐含小幅后移；950PR 实际已于 2026Q1 上市（量不大）。

## 入选事实（Top 5）

- **DeepSeek 开源官方生产推理框架 DeepInfer，10/16 建仓、10/20-21 首轮更新｜官方开源：**"驱动 DeepSeek 大规模生产服务的高性能推理框架"，Apache 2.0，自述 primarily built on vLLM，数日内 ~22k stars。仅支持 DeepSeek-V4.1-Flash（1017 快照默认）；硬件 NVIDIA SM100 + 华为昇腾 950 NPU（CUDA 13 / CANN 9.2）；内核栈 FlashMLA + DeepGEMM + DeepEP + TileKernels + DeepSelect + 自研 TileLang；特性：DSpark 与置信度调度验证、decoder SWA bounded replay（KEEP_TOKENS=140 默认）、零开销异步批调度、batch-invariant、确定性采样、结构化输出；明确不含 KV cache 系统、VE/PD 分离、DP 负载均衡；官方基准 4×SM100 prefill / 64×SM100 decode。[DeepInfer](https://github.com/deepseek-ai/DeepInfer)
- **vLLM v0.32.0（10/18）+ SGLang v0.5.22（10/19）｜官方 release：**vLLM：量化 KV 全线铺开（NVFP4 KV 覆盖 SM8x/SM12x/SM90、ROCm 4-bit），GLM-5.3 SM100 默认 FP8 KV 且首次量化边界——KV 显存减半、吞吐 +2.3–5.5%、TTFT +7–11%（作者报告）；cascade attention 移除、Python 3.10 移除。SGLang：PD 分离首次量化 A/B——长 prompt 吞吐最高 +27%、p95 TTFT 减半（#40703，作者报告）；披露投机解码×结构化输出×hybrid linear mamba 状态三方交叉正确性 bug（Baseten 报告，#43029）；V4.1 H200 每卡吞吐最高 2.3×；Python 3.11+。[v0.32.0](https://github.com/vllm-project/vllm/releases)、[v0.5.22](https://github.com/sgl-project/sglang/releases)
- **OpenAI 退役治理执行 + 第二波，10/14-10/23｜官方公告：**10/23 大限已执行（官方页移入 Past 段：gpt-4o-0513/gpt-4 系/o1/o1-pro→gpt-5.6-sol、o4-mini/3.5-turbo→terra、4.1-nano→luna、gpt-image-1→2.5）；10/14 新增通知：gpt-4o(08-06/11-20)、gpt-4o-mini、gpt-4.1、gpt-4.1-mini 于 2027-01-14 关停、统一替换 gpt-6-luna；GPT-5.5 已于 10/14 从消费计划全量迁 GPT-6 Astra（社区有质量抱怨）。Azure 平台日期不同（11/19、12/9）。[deprecations](https://developers.openai.com/api/docs/deprecations)
- **TSMC Q3 法说会（10/15）+ 三星 Q3 预备（10/8）｜官方发布：**TSMC：全年指引上调至 ~44%、Q4 环比 +10–15% 官方点名 Rubin、Q3 净利 NT$7,631 亿（+69%）创纪录、对 2027 表态"审慎"。三星：营收 195 万亿/OP 107.4 万亿韩元，低于共识 5–6%，但 OP 环比 +20% 精确兑现 DRAM 涨价预期、同比 +782.5% 创纪录。[TSMC](https://pr.tsmc.com/english/news/3343)、[三星](https://news.samsung.com/global/samsung-electronics-announces-earnings-guidance-for-third-quarter-2026)
- **vLLM #63455：AWQ 在 ROCm 比 BF16 慢 2.5×，矛头指向量化方法分派层，10/24｜社区一手：**Metrum AI 团队（具名）在 gfx1151 官方镜像实测：AWQ 解码 6.75 vs BF16 16.6 tok/s（0.41×）；对照组证明 RDNA W4A16 kernel 根本未被选中（GPTQ 有 kernel 日志、AWQ 无；显式禁用对 AWQ 无影响）；根因在 `AutoAWQConfig.get_quant_method` 只给 CPU/XPU 走新路径，ROCm 恒落 legacy 全量反量化实现——近期 gfx1151 W4A16 提速 PR 对所有 AutoAWQ 格式用户不可达。已 CC 四位 ROCm 维护者、进 AMD 项目板。[issue](https://github.com/vllm-project/vllm/issues/63455)

## 分类雷达与落选

- TRT-LLM 1.4.0rc1（10/22：KV cache V2 转默认、PD/流式取消 A100 known-issue、V4.1-Flash 首次进矩阵 #19727、Rubin SM107 线铺开）→ 算子行 + 深挖 01。
- FlashInfer 0.7.2（10/15：Rubin SM107 转正、DSv4 NVFP4 下探 RTX PRO 6000/5090、PyTorch 2.14 + CUDA 13.4 依赖）→ 算子行 + 深挖 01。
- FlashAttention beta36（10/21：paged KV CUDA graph capture 修复 + capture/replay 回归测试）→ 算子行。
- FlashMLA ABI 稳定化（10/15 #230）→ 维护态信号，深挖 01。
- vLLM 九 CVE 归因 Patch the Planet（Trail of Bits + OpenAI，68 库受审、466 补丁上游合并、dashboard 可跟踪）→ 社区雷达行。
- 昇腾 950DT 供货节点（徐直军 10/9：年底/明年初、>25 万元、"份额超英伟达"首表态、950 智算集群云服务 9/30 商用）→ 宏观 + 深挖 02。
- 沐曦扭亏预告（10/15：前三季营收 25.41–31.06 亿、净利 5.87–7.17 亿）+ 寒武纪三季报（10/23）→ 宏观 + 深挖 02。
- vLLM-Ascend 跳版 v0.30.0rc1/rc2（10/12-13：四旗舰具名支持、TurboQuant 4-bit latent KV、CANN 9.2.0）→ 深挖 01。
- MiniMax M3.1 Flash（10/19：近 3 倍速、成本 -70%）+ 智谱 GLM-5.4/5.5 万亿参数暗示（10/8，报道级）→ 宏观简讯。
- Gemini 4 Argon GA（10/13：$2/$10，12/1 起 $4/$20）→ 模型卡 + 深挖 03。
- Claude Haiku 5.5（10/7：$0.10/$0.50，较上代最高降 75-90%）→ 模型卡。
- DeepSeek V4.1-Flash-1017 快照 + 旧名退役 + Search API 开放（10/17）→ 模型卡 + 深挖 01。
- Codex weekly stable（0.162→0.163→0.164）+ Claude Code stable 追平（2.1.308）+ pi 1.0 GA→1.4.0 + Cursor Canvases/Environments API → 工具卡。
- DOE 202(c) 第 5 令（10/12，PJM 供暖季）+ 明州 PUC 10/22 听证（780+500 MW 首披露，未裁决）+ FT 二级抛售报道（10/15，可核验度中等）→ 宏观卡 + 深挖 02。
- 四篇测量论文（2610.21500 / 2610.30644 / 2610.23818 / 2610.31479）+ 备选（2610.29013 target 重生成缩水）→ 论文区 + 深挖 03。
- Rubin NVL72 第三方实测（CoreWeave 4.8×、Artificial Analysis 5.7×，9/28-30）→ 芯片卡。

## 编辑判断

本期主线是**参考实现上场，答案开始收敛**：DeepSeek 把生产同款引擎 DeepInfer 开源（V4.1-Flash 专用、SM100 + 昇腾 950 双平台、不含编排层）——"谁能在什么硬件上跑 V4.1"从各栈自说自话变成可对标的官方基线，且官方把 KV cache/PD/负载均衡明确留给了第三方生态；同周 TRT-LLM（首次支持）、FlashInfer（消费卡）、vLLM/SGLang（同周对齐）把四条第三方路径补齐，vLLM v0.32.0 与 SGLang v0.5.22 还首次官方量化了 FP8 KV 的吞吐-TTFT 交换和 PD 分离的 A/B 收益。供给侧，TSMC 把 Q4 增长钉在 Rubin、三星营收低于共识、950DT 供货滑到年底；信用侧 CleanSpark 7.875% 交割与 FT 报道的二级抛售并存。当参考实现和供给读数同时收口，选型辩论就让位于对标。

**KPI：Top5 新颖度均值 4.6；覆盖桶数 5（deepseek-radar、inference-systems、models-agents、chips、community；infra-capital/china-industry/papers-oss 并入分类与深挖）；社区/非官方一手 2（#63455、九 CVE 归因）；落选候选 15 组；degraded：否（8 桶 anysearch 主通道可用，个别反爬/端点页面按预案内置补核已注明）。**
