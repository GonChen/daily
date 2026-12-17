# 2026-12-18 inference-systems 桶侦察报告

窗口 2026-12-13 → 12-18，重点 12/15–18。anysearch 3 次 batch（6 查询），内置搜索 0 次，GitHub 只读 curl 8 次。基调：年末冻结期，vLLM/SGLang 大版本线安静；NVIDIA 系（TRT-LLM rc7、FlashInfer 0.7.8 正式、vLLM v0.36.0rc0 tag）在 12/15–16 密集落子，共同特征是把默认按（SM 架构 × KV/权重精度 × 拓扑）条件重划，known issues 随行。

## 候选

**候选 1｜TensorRT-LLM v1.4.0rc7｜12/15｜官方 release**
- 上期 known issues 修复进展：**"KV V2 + chunked prefill 容量溢出崩溃"仍在列未修复**；GB200 KV V2 启动慢数倍在列（Feature 侧新增 KVCacheManagerV2 warmup 后原地扩展 #23372，方向对应）。新增条件化 known issues：GLM-5.3-Flash NVFP4 GB200/TP4/无 EP 权重加载超 20 分钟；Mistral Large 4 TP4 NFS 加载约 1 小时；Kimi K3 suffix-automaton 投机掉精度；Mooncake NGC 不支持。平台默认重划：x86_64 Python 3.14 wheel（rc6 为 3.12）；DeCo-Attention 改 Rubin 通道默认（BREAKING）#22970；2.5/3.5-bit TurboQuant 冷页 KV 格式 #22622；新目标 Qwen4-35B-A3B（RTX PRO 6000）、DeepSeek-V4.1-Flash 4×RTX PRO 6000（SM120）、Kimi K3 NVFP4 Helix16 ultra-low-latency（SM107）#22512、9 个 GB300 布局 #23500。破坏性 API：openai>=1.108.1、拒绝未声明 engine 特性、拒绝 drafter 不可读的 DSpark block reuse。
- 影响：官方选择"保留 V2 默认 + 崩溃条件写进面板 + 原地扩展优化"而非回退——"默认重划+代价随行"最典型样本。
- URL：https://github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.4.0rc7
- 新事实：rc6 之后 V2 崩溃仍未修复且继续在列；Python 3.14 wheel；DeCo 改 Rubin 默认；TurboQuant 冷页格式。

**候选 2｜FlashInfer v0.7.8 正式版｜12/16（rc4/rc5 12/15 连发后转正）｜官方 release（notes 只给 PR 与条件，无实测加速比）**
- Rubin SM107：msa_blockscore_topk_indexer（MiniMax 稀疏注意力融合 top-k 块索引 #9590）、QSA FP8 specialized 后端（#9591）、实验性 FireflyNvfp4Config NVFP4 MoE（#10276）、prepare_weights(localize=True) 在双 locality domain 卡（Rubin/GB200/GB300）把专家权重放每 die 本地内存（#10460）。DeCo-Attention 上游化：flashinfer.deco_attention（NVFP4 QK SM100/103/107/120 + FP8 SM90–107），内核来自 TRT-LLM。SM103：FP8 paged KV 块稀疏 MSA decode specialized 后端（#9586）、融合 FP8 paged-MQA top-k 稀疏 prefill 索引器（#9587）、DeepSeek-R1 geometry LSE ragged MLA prefill（#9612）。默认路径：MLA decode backend="auto" 在 B200/GB300 为更多 BF16 sink decode bucket 提供 CAKE（#10434/10442）——auto 分派网格按（SM × dtype × bucket）加密。batch-invariant 增量：NVFP4 4over6 per-tensor/per-token、fp8-block MoE 扩到 DeepSeek FP8、预量化专家权重加载。AOT：precompile_prims_ts_sparse_mla_decode 无 GPU worker 预编译（#10730）。
- 影响：Blackwell 双代 + Rubin 的 kernel 网格年末一次落齐；稀疏/MLA 栈向 TRT-LLM 的 DeCo 收敛——引擎与 kernel 库共同重划"哪张卡哪个精度走哪条后端"。
- URL：https://github.com/flashinfer-ai/flashinfer/releases/tag/v0.7.8
- 新事实：SM107 稀疏索引器 + Firefly NVFP4 MoE + die-locality 权重放置；SM103 稀疏/MLA prefill 三件套；DeCo 上游化；AOT 预编译。

**候选 3｜vLLM：无新 release，v0.36.0rc0 tag 于 12/15 切出｜GitHub tag**
- v0.36.0rc0 指向 commit 86057816（12/15 07:03Z，"Keep a token-ID prompt that ends mid-character out of the output" #68699）；releases 页截至 12/18 无对应 release 说明。v0.35.1 不存在。
- 影响：v0.36 切版发生在窗口内，下周正式说明值得盯；无法从 tag 预设默认变化。
- URL：https://github.com/vllm-project/vllm/tree/v0.36.0rc0
- 新事实：v0.36.0rc0 tag 已切、说明未发。

**候选 4｜SGLang：release 线安静，main 高频性能提交，#49336 窗口内零进展｜12/17 commits｜GitHub**
- 无 v1.0.1/v1.0.2（最新仍 12/04 v1.0.0）。main 12/17 合并多条性能/内核提交（无量化数字）：SM103a TMA HC-mix 与 Sinkhorn decode kernel（#56577）、PD 分离 opt-in 非阻塞 decode prealloc/admit（#56023）、dspark verify ids 原地写 + 融合 relay gather（#50049）、muse-spark MegaMoE 对称缓冲跨专家精度共享（#58264）。#49336（SM90 回归）仍 open，最后评论 11/17：0.5.24 分支验证修复、分支被删、main 领先 560 commits——窗口内零新评论。
- 影响：v1.0 后高频 main 迭代无 release 节奏；上期 known issue 追踪项确认"修复已在分支验证但 issue 未关"。
- URL：https://github.com/sgl-project/sglang/issues/49336
- 新事实：确认 11/17 后无新评论；12/17 SM103a/PD/dspark 提交清单（无数字）。

**候选 5｜DeepInfer 与基座/基线面板：本期安静｜核查结果**
- DeepInfer 窗口内无新 release，唯一 commit 12/16 "fix(sampler): fall back to EOS for fully masked logits"；**未回应 LMSYS 对标**。CUDA 13.5（11/05）、cuDNN 9.29.0（12/02）均在窗口外；ML.ENERGY/Artificial Analysis/ggml-org 无窗口内可核验更新。第三方移植仓库（昇腾 910C、DTK/HCU FP8、Gaudi2、Apple MLX 跑 V4.1-Flash 754B）均为 0–14 星新仓库，数字不可核验，不列为候选。
- 影响：DeepInfer 生产叙事停留在 12/1；对标已一周无回应。
- URL：https://github.com/deepseek-ai/DeepInfer
- 新事实：确认窗口内无新 release、未回应 LMSYS、仅 sampler 兜底修复。

## 核对说明

GLM-5.3-Flash 加载 >20 分钟、Mistral Large 4 ~1 小时、#49336 +33–45% per-step 均为作者报告并附硬件/拓扑条件；FlashInfer 0.7.8 官方 notes 无实测加速比，只列条件；vLLM v0.35.1 与 SGLang v1.0.x 确认不存在；TRT-LLM 1.4.0 正式版未发。
