# 2026-12-12 inference-systems 桶侦察报告

窗口 2026-10-26 → 12-12，重点 12/09–12/12。anysearch batch_search ×2（6 查询）；release notes 主经只读 GitHub REST API，内置搜索 0 次。

## 候选

**候选 1｜vLLM v0.34.0：extensible KV cache 默认、Model Runner V2 成为唯一 runner｜2026-11-16｜官方 release**
- KV cache 改为按 CUDA graph capture+warmup 后实际空闲显存取 size，MiniMax-M3 on H200 单卡容量 433k→672k tokens；代价：部分 H200 模型 concurrency 128 下 TPOT +6–18%（可 `--no-enable-extensible-kv-cache` 退回）。decode 提速 1.95×（Step5 on GB200）、1.6×（GLM-5.3-Flash）、长 prompt TTFT 1.24–1.40×（GLM-5.3）。默认 block size 16→64（ROCm paged attention 仍 16）。
- 影响：对上期 v0.32.0 "FP8 KV + MRV2" 主张的兑现与重新定界——MRV2 删除 V1 回退；KV 容量-延迟权衡首次官方明码标价；block 64 改变 paged KV 访存基线。
- URL：https://github.com/vllm-project/vllm/releases/tag/v0.34.0
- 新事实：MRV2 从"默认"变"唯一"；extensible KV 默认开启并披露 TPOT +6–18% 代价；**#60252（SW draft block 整除修复）已于 2026-11-04 合入 main（merge 59519ec）随 v0.34.0 发布**，DFlash2 投毒后续闭环。

**候选 2｜vLLM v0.35.0：GLM-5.3-Flash latency_specialized 转正、FP8 KV 扩展到 ROCm、PD all2all 新默认｜2026-12-08｜官方 release**
- GLM-5.3-Flash `latency_specialized` 在 GB300 默认开启，E2E 吞吐 +27.0%（#63102/#67099）；MiniMax-M3.1-Flash CuTe DSL 专用 decode GB300 c=1 快 32–33%；`flashinfer_nvlink_one_sided` all2all 在 Blackwell/Rubin 默认开启，Qwen3.5 397B NVFP4 PD 分离 +10.5%；ROCm per-tensor FP8 KV：容量 +12.5%、吞吐至多 +7.6%（MI355X，AITER v0.1.30.post2）；DeepSeek-V4.1-Flash TP8 monokernel 8×MI300X：decode step 2.16×（c=1）/1.71×（c=4）。
- 影响：FP8 KV 从 SM100/CUDA 扩展为跨厂商；PD 分离通信新默认；配套栈 Python 3.14 + CUDA 13.2.1 + FlashInfer 0.7.6.post1。Breaking：Mamba1 移除、`--disable-cascade-attn` 删除、TorchAO 后端 v0.37 移除预告。
- URL：https://github.com/vllm-project/vllm/releases/tag/v0.35.0
- 新事实：FP8 KV 首次带 ROCm 数字；GLM-5.3-Flash 延迟特化路径默认化 +27%。

**候选 3｜SGLang v1.0.0：首个 1.0，PD 分离主张在 GB300 上重定标｜2026-12-04｜官方 release**
- DeepSeek-V4.1-Flash PD 分离 on GB300、agentic 多轮流量下单卡吞吐至多 +59%；4×B300 长 shared prefix 首 token 提前 36–49%；MI325X TP4 Qwen3-235B FP8（AITER CK blockscale GEMM 转默认）低并发输出吞吐翻倍以上；Gemma-4 H200 opt-in FP8 KV：容量 2×、输出吞吐至多 +25%；DeepSeek-V4-Flash（167GB 权重）经 Paged Experts 在 1×RTX 5070 Ti 16GB + 62GB RAM 达约 14 tok/s。
- 影响：上期 v0.5.22 PD A/B +27% 在 GB300/agentic 条件下重定标 +59%；可靠性修复——投机解码接近 context length 时不再写入其他请求槽位（#52926/#53185/#53339），是上期 #43029 之后的直接增量；sgl-router 0.1.0（Rust）原生 PD 路由；FA3/FlashMLA 拆独立 wheel（`sgl-fa3`、`sgl-flash-mla`），flash-attn-4 不再默认装；不支持参数从"警告"改"拒绝启动"。v0.5.23（11-02）为过渡版。
- URL：https://github.com/sgl-project/sglang/releases/tag/v1.0.0
- 新事实：PD 数字上修（+27% → +59% GB300 agentic）；投机解码跨请求内存写入安全修复。

**候选 4｜TRT-LLM v1.3.0 正式版（11-20）与 v1.4.0rc6（12-09，72h 内）：KV Manager V2 默认被 known issue 重新定界｜官方 release**
- v1.3.0：Rubin（SM107）预览支持落地、KV Cache Manager V2 对多数模型家族默认、NVFP4 KV cache、TriAttention/NVFP4 冷页压缩与磁盘 KV cache；为 SM10x 新增 cascade attention（与 vLLM 移除方向相反）；投机 drafter 新增 DSpark/DFlash/Suffix Automaton/PARD。v1.4.0rc6（12-09）known issues：**默认 KV cache manager V2 在 chunked prefill 下请求超 KV 容量时可能崩溃停服**；Kimi K3 用 suffix-automaton 投机解码可能掉精度；Mooncake KV 后端 NGC 容器不可用；GLM-5.3-Flash NVFP4 TP4 无 EP 在 GB200 权重加载可超 20 分钟。rc6 升级 NGC PyTorch 26.11 镜像（CUDA 13.5、PyTorch 2.15），要求 Python 3.12（BREAKING）。
- 影响：上期 rc1"KV V2 默认"主张被官方 known issue 重新定界；1.4.0 正式版仍未 cut，1.3.0 才是当前稳定线。
- URL：https://github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.3.0
- 新事实：rc6 首次把"V2 默认"与"chunked prefill 容量溢出崩溃""Kimi K3 投机掉精度"挂钩。

**候选 5｜注意力内核层 72 小时密集更新：FlashInfer 0.7.7/0.7.8rc2、FA4 beta43、FlashMLA 昇腾线｜12-09 → 12-11｜官方 release**
- FlashInfer v0.7.7（12-10）：batch-invariant（确定性）模式扩展到 FP8/NVFP4 KV cache、CUDA graph serving、sparse MLA（GLM-5.3/5.3-Flash 几何）与 NVFP4/MXFP4/MXFP8 block-scaled MoE，覆盖 SM100/103/107；数据中心 Blackwell DeepSeek MLA decode 默认选更快 kernel。v0.7.8rc1/rc2（12-09/12-11）连续跟进。FlashAttention fa4-v4.0.0.beta43（12-09）：SM100 原生 MXFP8 PV 增加 FP32 normalizer 选项（#3023/#3024）、sm_107 调度配置（#3032）、MLA 1-CTA O rescale store 竞态修复（#3288）、FA4 block-sparsity CuTe-DSL JIT 崩溃修复（#3333）。FlashMLA：11-26 昇腾 fused kernel + head128 支持与 sparse kernel 优化、12-02 昇腾 sparse prefill topk_length=0 修复；10-27 SM100 sparse decode head64 rowwise_max 竞态修复。
- 影响：FP8/NVFP4 KV 主张补齐确定性对照的内核基础；SM107 调度进 FA4 主线；FlashMLA 增量重心移向昇腾 950 线。
- URL：https://github.com/flashinfer-ai/flashinfer/releases/tag/v0.7.7 ；https://github.com/Dao-AILab/flash-attention/releases/tag/fa4-v4.0.0.beta43
- 新事实：batch-invariant 首次覆盖量化 KV cache；FA4 主线进 SM107。

**候选 6｜参考实现对标线：PyTorch 2.15（10-28）落地、llama.cpp×AMD 公共基准面板（11-26）、DeepInfer 独立复测安静｜混合来源**
- PyTorch 2.15.0（10-28，3117 commits）：NVGEMM 针对低精度 decode 调优（Blackwell NVFP4 LLM decode 减少并重叠 kernel launch）；重写版 NCCL 转默认（挂起时 dump flight recorder，回滚开关 `TORCH_DIST_USE_NCCL2=0`）；torch.distributed 新增 NIXL one-sided 传输且 CUDA-graph 可捕获（与 PD 分离 KV 传输直接相关）；Apple Silicon FP8 `_scaled_mm` 与 grouped_mm decode 快路径；AMD gfx950 FlyDSL kernel、gfx1250（MI450）TDM 预览。生态对齐：vLLM v0.33.0（11-02）升 PyTorch 2.14 并砍 CUDA 12.9 wheel，TRT-LLM rc6 升 PyTorch 2.15/CUDA 13.5——两引擎在 PyTorch 版本上分叉后收敛。llama.cpp：rolling 构建（b13171，12-11）无传统 release；ggml-org 11-26 上线 llama.cpp × AMD 基准面板（HF）：gfx1151 与 gfx1201，PP512/TG128，FA 开/关 ×10 次重复，按周跑，数据桶公开。DeepInfer：12-01 依赖更新、12-02 昇腾 task queue 修复、12-10 eval 脚本文档修补；**窗口内无官方 4×SM100/64×SM100 基准的第三方独立复测**（仅 12-03 知乎科普文）。
- 影响：推理栈基座完成 PyTorch 2.14→2.15 + CUDA 13.0/13.2/13.5 三档并存碎片化；本地推理首次获得按 build 追踪的公共 AMD 基线；DeepInfer 主张仍处"未被复现也未被反驳"。
- URL：https://github.com/pytorch/pytorch/releases/tag/v2.15.0 ；https://huggingface.co/blog/ggml-org/llamacpp-amd-bench
- 新事实：PyTorch 2.15 NVFP4 decode 调优与 NIXL CUDA-graph 传输；llama.cpp 最大增量是公共 AMD 基准面板；DeepInfer 第三方对标本期安静（12-01 → 12-12 仅维护性提交）。

## 上期四条性能主张的裁决总结

FP8 KV：兑现并扩展到 ROCm（v0.35）与 TRT-LLM NVFP4 KV（1.3.0）；PD 分离：作者报告口径上修（SGLang v1.0 +59% GB300 agentic）；投机解码：被 TRT-LLM rc6 known issue（Kimi K3 精度）与 SGLang v1.0 跨请求写入修复重新定界；DeepInfer 参考实现对标：仍无独立复测。
