# 2026-12-12 community 桶侦察报告

窗口 2026-10-26 → 12-12，重点 12/09–12/12。anysearch 3 次 search + 1 次 extract（2 次 search 结果偏旧）；GitHub issues/security-advisories API、HN Algolia 只读 curl；Reddit 反爬无返回，用 HN Algolia 旁证。内置搜索 0 次。Rubin SM107 / MI450(gfx1250) 专项无可核验新条目，该子角度安静。

## 候选

**候选 1｜vLLM #66699：AMD 供应商归因被具名维护者 8×MI355X 全套复现推翻，矛头改指框架级"批次组成依赖"调度层；周 KVV 准确率 CI 落地｜11-10 → 12-08 结案 → 12-10 重开（72h 内更新）｜社区一手+维护者复现**
- AndreasKaratzas（11-24）8×MI355X 全量 Kimi Vendor Verifier（Kimi K3/K3.1 Pro：OCRBench、MMMU Pro、Tool Call、1M context BEAM、DeepSWE）逐项溯源后结论 "the premise of this issue is not correct. There is no AMD-specific accuracy gap"；SRKRZ23（11-26）指出共性根因类别——答案依赖同批其他请求：chunked-prefill 续段/前缀缓存命中紧邻长 prompt（#67789，TurboQuant prefill fast path 跳过条件含 cached KV）、CUDA-graph padding 行参与 per-tensor FP8 scale（#65734）；其开源 label-free 调度 fuzzer invfuzz.py（约 5 分钟/配置）盲测抓住两例、bf16 参考无误报。12-08 维护者宣布相关 PR 全合入、关票并明确 "not a ROCm specific problem"；12-10 重开为 vendor-neutral 主票+子票（#73477 等），josh-schell-amd/micah-wil 负责周 KVV；functionstackx（12-11）仍反驳：MiniMax M3.1 Flash DeepSWE mean@3 vLLM CUDA 73.45 vs ROCm Quark-MXFP4 有残差（数字被页面截断，可核验性有限）。
- 影响：把 10/07 期 MI355X AITER"孤证"与"AMD 精度不足"叙事重归因为调度/批处理组成层缺陷；催生首个厂商中立每周生产级准确率 CI；GSM8K 被维护者公开认定不再代表质量退化。
- URL：https://github.com/vllm-project/vllm/issues/66699
- 新事实：首次以具名对照组复现推翻供应商归因，改为调度批组成（#67789/#65734）并落地周 KVV CI——对上期 AMD 归因的直接翻案。

**候选 2｜vLLM #66387：DFlash 接受率在 TP>1 坍塌——首个指向"张量并行分派 × cudagraph 模式"层的 DFlash 事故，已自愈｜11-08 → 11-10 自愈｜社区一手+独立第三方复现**
- MiMo-V2.6-Flash-MOPD（rev 5220c3f5），v0.33.0 官方镜像与 nightly 1648fefab；mean acceptance length：TP1 3.12–3.18 / TP2 1.10–1.31 / TP4 1.01–1.02（含 Pro-MOPD 自带 drafter）；TP2 per-position 0.153, 0.015, 0.001, 0.000…；对照组 tomasruizt B300（main dbc36f00d）TP2/TP4 保持 TP1 水平（45k prompt c=4：3.12 vs 3.15）；v0.33.0 无论采样均坍塌、nightly 仅采样时坍塌；换 PIECEWISE cudagraph 仍 1.02，排除 #64059；enforce-eager 与 FULL_DECODE_ONLY 无差异；11-10 "on today's nightly image the collapse is gone"。
- 影响：DFlash 接受率第三种独立失效模式（TP 分派路径），与投毒案、量化坍塌案不同源；存活数天被 nightly 修复。
- URL：https://github.com/vllm-project/vllm/issues/66387
- 新事实：首次把 DFlash 坍塌归因到 TP 分派/cudagraph 层，有正反对照与自愈记录。

**候选 3｜SGLang #49336：SM90 解码回归 v0.5.22→v0.5.23（+33~45% per-step），自纠错式定位到调度器 host 侧 draft metadata 单一调用点 + Hopper DeepSelect 路径｜11-09 → 11-12（三次更正）｜社区一手（8×H20-3e 生产栈）**
- DeepSeek-V4.1-Flash + DSPARK，TP8/EP4/CP8；c=12 时 8K–64K 各档 per-step +33~45%，c=1 不变；py-spy 显示 v0.5.23 有 37.2% 采样卡在 init_forward_metadata_dspark_draft_block（v0.5.22 为 0），>1ms cudaMemcpyAsync 0 → 55 次/1180ms；full_topk.py 中 use_deep_select_decode 在 SM90 恒 True，强制关闭使 tokens_per_step 3.59→4.22（8K）、3.99→4.66（64K）而 step_ms 仅 -3~4%；回归由 #46891+#46897 修复；报告人随后 retract 两项声明（byte-identity、吞吐缺口系测量污染，per-step 缺口保留）。
- 影响：版本回归归因到调度器构造 draft 前向元数据的 host 侧调用点；暴露 SM90 DeepSelect 非接受率中立的未文档化行为。
- URL：https://github.com/sgl-project/sglang/issues/49336
- 新事实：带完整度量自纠链条的新版本回归，首次指向"调度器 draft metadata 构造"组件层。

**候选 4｜SGLang #47481：HiCache+Mooncake 三级 KV 缓存在 L2/L3 容量压力下可复现命中率骤降｜10-30 → 11-12 验证中（开放）｜社区一手+复现协作**
- 前缀命中率第 8 轮 87.4% → 第 10 轮 64.0%，TTFT 0.63s→1.78s，第 12 轮起部分恢复；同配置同种子独立复现 3 次、800 请求零失败；A40 46GB、Qwen3-4B FP16、L1 178,752 tokens / L2 48GiB / L3 48GiB+SSD；baseline 澄清为报告人本地快照；#47626（11-10 合入）被维护者判定与本 dip 无关。
- 影响：首个多级 KV 缓存容量压力→驱逐/未命中时序的量化复现。
- URL：https://github.com/sgl-project/sglang/issues/47481
- 新事实：首次给出带容量表与三次复现的多级缓存命中率坍塌数字。

**候选 5｜vLLM 12-08 一波 8 条 GHSA（全部 medium、无 CVE 号）：多模态预处理"资源预算"新防线被批量绕过｜官方**
- GHSA-gv8j/jpvv/8gqf/6gwm/v5c4/fvgp/724g/f5pj；代表样本：180 字节 padding 请求 OOM-kill 服务端（6gwm）、单条 1MiB 无鉴权 /rerank 卡死 Jina reranker >30s（jpvv）、Gemma4 视频帧与 Qwen3VL/LlavaOneVision 单视频处理器累积绕过 MediaDecodedBudget（724g/f5pj）、慢速图片 URL 卡死全部 /pooling 请求（fvgp）；同日 SGLang、Ollama、transformers 公告线零新公告；Patch the Planet dashboard 11–12 月无可核验公开更新。
- 影响：修复扩散叙事增量——上期九 CVE 是"缺防线"，这波是新增预算防线本身被绕过；均 DoS/资源耗尽类，未再现 EngineCore 级击穿。
- URL：https://github.com/vllm-project/vllm/security-advisories
- 新事实：九 CVE 之后首个新公告批量；类别转为"预算旁路"。

**候选 6｜HN 452 分热帖一手增量：AMD RDNA fork 实测 + 上游 AMD 内核分派缺口（llama.cpp #33761）｜11 下旬博客/11-26 HN；#33761 12-05｜社区一手**
- stew675/llama-cpp-rdma-boosts（对 pinned commit 重放小补丁集）使作者 tok gen 35→55 t/s、prefill 700→1300 t/s（RDNA，未给卡型号，YMMV）；同帖点名 Strata 为加速偏向轮询驻留 VRAM 的专家而非实际选中专家（正确性事故类）；llama.cpp #33761（open，c=9）：HIP 路径 MMA_F16 flash attention 要求 gqa_ratio≥2，MHA 模型在 AMD 上到不了 matrix cores——上游内核分派层结构性缺口。
- 影响：高热帖下的一手事实：上游 AMD 路径分派缺口 + fork 量化增益；提示"改思考方式提速"引擎的正确性风险。
- URL：https://devnull.land/amd-specific-llama-cpp ；https://github.com/ggml-org/llama.cpp/issues/33761
- 新事实：首次给出上游 HIP FA 的 gqa_ratio 分派限制与独立 fork 增益数字。

## 其余线索（一句话级）

vLLM #72719（12-08，4 天 21 评论）Qwen3.6-35B-A3B DCP=2 × MTP NaN logits + 结构化输出 "grammar rejected tokens [0]"——"解码上下文并行×投机"新交互层，热度高未读正文；Ollama #20253（12-07）thinking 档位不复用 KV、#20254 /v1/systemone 并行、#19866（11-24）0.40.17 M4 Pro MLX 回归；HN 12-09 weight-quant-audit、12-11 Vk-evolve 小工具；Ollama #19439（10-31）窗口边缘。
