# 2026-10-25 deepseek-radar 桶候选

## 1. DeepSeek 开源官方生产推理框架 DeepInfer（10/16 建仓、10/20-21 首轮更新）
- 类型：新仓库/引擎发布｜事实：org 新建 `deepseek-ai/DeepInfer`（created_at 10/16T07:47Z），10/20 initial commit + Q&A 文档，10/21 bump DeepEP 至 f6aa38fe（#157），Apache 2.0，数日内 ~22k stars。可核验：这是"驱动 DeepSeek 大规模生产服务的高性能推理框架"开源版，提供离线推理；**仅支持 DeepSeek-V4.1-Flash**（默认 checkpoint 即 1017 快照）；硬件 **NVIDIA SM100 + 华为昇腾 950 NPU**（CUDA 13 / CANN 9.2）；内核栈 FlashMLA + DeepGEMM + DeepEP + TileKernels + DeepSelect + 自研 TileLang 算子；特性含 DSpark 与置信度调度验证、decoder SWA bounded replay（`DEEPINFER_YOCO_PREFILL_KEEP_TOKENS=140` 为 V4.1 默认）、零开销异步批调度、batch-invariant 推理、确定性采样、结构化输出；README 自述"primarily built on vLLM"；明确不含 KV cache 系统、VE/PD 分离与 DP 副本负载均衡；官方基准 4×SM100 prefill / 64×SM100 decode（同一 scale-up 域）。
- 影响：部署答案改变——首次可用官方"生产同款"引擎对标 vLLM/SGLang/TRT-LLM 的 V4.1-Flash 路径；解释了近月官方 kernel 库密集更新是为编排层服务；昇腾 950 列为受支持硬件是官方首次从框架侧确认其生产用途。
- 来源：https://github.com/deepseek-ai/DeepInfer ；https://thenewstack.io/deepseek-deepinfer-huawei-nvidia/
- 新事实：生产引擎以 Apache 2.0 开源：V4.1-Flash 专用、SM100 + 昇腾 950 双平台、基于 vLLM。

## 2. TRT-LLM 1.4.0rc1（10/22）首次加入 DeepSeek-V4.1-Flash 支持
- 类型：框架 release｜事实：release notes 首条 "Add DeepSeek-V4.1-Flash support #19727"；同批 DeepSeek 专属项：V4 tensor-parallel decode all-reduce 走非 NCCL 路径（#20233）、V4 tokenizer 不再深拷贝 pending media loads（#20191）、SM120 DSA KV append 崩溃修复（#20062）。
- 影响：V4.1-Flash 的 NVIDIA 官方优化栈部署路径从无到有；V4 量化/通信路径在 Rubin 一代继续加码。
- 来源：https://github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.4.0rc1
- 新事实：#19727 让 V4.1-Flash 首次进入 TRT-LLM 支持矩阵。

## 3. FlashInfer 0.7.2（10/15）：DSv4 NVFP4 sparse MLA 下探到 RTX PRO 6000 / RTX 5090
- 类型：内核库 release｜事实：cake backend 系列——DSv4 NVFP4 sparse-MLA decode 上 SM100/103（#6103）、SM120 decode（#5914）、**SM120 NVFP4 prefill（#5959，面向 RTX PRO 6000/RTX 5090）**、SM120/121 的 V4.1 混合缓存 decode（528B FP8 SWA + 288B 主干，#5983）、SM107 Rubin 的 TRTLLM-GEN DSv4 sparse MLA/RopeQuant（#5391）、DSA 64-query-head 原生 sparse kernel（#5657）。
- 影响：V4/V4.1 的量化部署答案从数据中心 GPU 扩展到工作站/消费级卡；NVFP4 KV + sparse MLA 成为 SM100→SM121 连续支持面。
- 来源：https://github.com/flashinfer-ai/flashinfer/releases/tag/v0.7.2
- 新事实：DSv4 NVFP4 sparse-MLA prefill+decode 首次覆盖 RTX PRO 6000/5090。

## 4. vLLM v0.32.0 / SGLang v0.5.22 同周对齐 V4.1 部署路径（DeepSeek 专属补充）
- 类型：框架 release｜事实：vLLM：DSv4/V4.1 decoder-side SWA bounded replay 进 CUDA graph（#58132）；原生 64-head FlashMLA sparse prefill on SM100（1.16–1.18× TTFT，#60029）；block-FP8 DeepGEMM experts 跳过 padding（#59128）；ROCm V4 AITER MegaMoEV2（#59685）；Intel XPU MLA 进 FLASH_ATTN_MLA（#58297）；`VLLM_DEEPEP_V2_ALLOW_HYBRID` 成新默认。SGLang：V4.1 H200 单卡吞吐最高 2.3×；MI350X/355X 经 DSpark 1.9×（#41251）；DSpark draft sampling 收进 AUTO（#42987）；NIXL 用于 DSpark PD 分离（#43734）；V4.1 opt-in TRT-LLM sparse attention（#41603）；捆绑 FlashMLA MegaAttention kernels（#43918）。
- 影响：三家引擎（加 DeepInfer）同一周把 V4.1 的 SWA bounded replay + DSpark 组合路径对齐。
- 来源：https://github.com/vllm-project/vllm/releases/tag/v0.32.0 ；https://github.com/sgl-project/sglang/releases/tag/v0.5.22
- 新事实：SGLang 官方口径 V4.1 H200 每 GPU 吞吐 +2.3×、MI350X/355X 经 DSpark +1.9×。

## 5. DeepSeek API 开放官方内置 Search API（10/17）
- 类型：API 平台公告｜事实：changelog 10/17 两条：V4.1-Flash-1017 快照（models 桶已报）+ **自研 DeepSeek Search API 开放**：web/APP 搜索同源、索引"数千亿网页"、多语言、实时过滤 SEO 垃圾/GEO 操纵/低质 AIGC（Search & Fetch guide）。
- 影响：Agent 工具调用部署答案变化——官方搜索原语入场，与第三方搜索集成竞争。
- 来源：https://api-docs.deepseek.com/updates/ ；https://api-docs.deepseek.com/guides/search
- 新事实：搜索能力 API 化（与 1017 快照同日但独立条目）。

## 已核查、无实质变化（或仅次要维护）
FlashMLA（10/15 = 已报 ABI 稳定化 #230）；DeepGEMM（10/14/20：FP8 epilogues 更新、paged sparse MQA alignment、mega_mhc split barriers CUDA graph replay 修复 #471/#478）；DeepGEMM-Ascend（10/14：Public Release 2026/10 月度版）；TileKernels（10/14：v2.1.0）；DeepJIT（10/9-17：SGID 权限/backtrace 线程安全修复）；DeepEP（10/15-21：lint/子模块维护）；deepseek-recipe（10/19：Release 0.2.0）；deepseek-harness（最新 tag 仍 dsh-v0.2.1-rc.3，10/23 push 为文档/打包例行）；API changelog 窗口内仅 10/17 有条目；V4.1-Pro 未上线与上期一致。
