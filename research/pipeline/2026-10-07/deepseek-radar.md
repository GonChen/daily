# 2026-10-07 deepseek-radar 桶候选

## 1. vLLM v0.31.0 的 DeepSeek 补充面：V4.1-Flash 跑通 ROCm/gfx950 量化路径，Engram 主机内存布局定稿
- 日期：10/5（v0.31.0，主体已由 inference-systems 桶覆盖，本条为 DeepSeek 集成补充）｜类型：集成侧
- 事实：AMD ROCm 线：DeepSeek-V4/V4.1 HCA dual-stream（#56853）、layer-aware CSA2 overlap（#57407）、gfx950 原生 32x32 scale MXFP8 GEMM（#58510）、inverse RoPE 融入 sparse decode reduce 且 grouped FP8 `wo_a` 输出 MXFP8（#57435/#57451/#58456）、支持 AMD-Quark 混合精度 DeepSeek-V4.1-Flash-**MXFP4** checkpoint（#57071）、`VLLM_DSV4_LOGITS_FIX` 修 gfx950/gfx942 sparse-indexer logits（#50455，opt-in）。**明确能力缺口：SWA bounded replay 在 ROCm 被禁用（#57906）——AMD 侧 V4.1-Flash 路径不完整、非对等。**Engram：`wkv` 按 TP rank 分片（#58678）、host 表默认跨同位 DP 副本共享（#57651/#57914/#59068）、huge-page host 表串行化查找（#56926）。V4 线：FlashInfer sparse MLA 融合 inverse RoPE + FP8 quant（#58621）、DSpark non-causal attention 走 FlashInfer（#57432）、V4 FIM completion（#44229）。
- 影响：V4.1-Flash 的"可跑硬件"从 SM100 为主扩展到 gfx950 量化路径，但属"能跑但非默认对等"；Engram 主机表共享改变 DP 多副本内存规划。
- 来源：https://github.com/vllm-project/vllm/releases/tag/v0.31.0
- 新事实：AMD-Quark MXFP4 checkpoint 支持与 gfx950 MXFP8 GEMM 落地，同时明示 SWA replay 在 ROCm 禁用。

## 2. FlashInfer v0.7.1rc4（10/6）：sparse MLA 向 Spark 集成 GPU、SM120、Rubin SM107 三线推进
- 类型：kernel 库 pre-release｜事实（rc4 notes 截断，条目来自共享 PR 列表，无法逐一隔离到 rc4）：sparse-MLA cpb L2 guard-rail 在集成 GPU（Spark）上减半；trtllm-gen sparse MLA kernel tile 选择加入 Q8 floor；SM120 运行时 KV row stride + canonical 528B NOPE 行 + NaN-safe masked gather；Paged-MQA logits 在 **Rubin（SM107）**启用含 FP4 next_n=4；topk_varlen 新增 4K–8K 行 gvr_2 dispatch 档位（对应 DeepSeek-V4 top-K 选择）。
- 影响：DSA 类稀疏注意力栈在非 SM100 硬件（AMD iGPU、SM120 消费卡、下代 Rubin）的可用性补齐；FP4 Paged-MQA logits 是 Rubin 上的新量化路径。
- 来源：https://github.com/flashinfer-ai/flashinfer/releases
- 新事实：Paged-MQA logits FP4 路径推到 Rubin SM107。

## 3. deepseek-harness：无 0.2.0 GA，0.2 线直接滚到 v0.2.1-alpha.1（10/3，窗口边缘）
- 类型：官方工具链 pre-release｜事实：新 tag `dsh-v0.2.1-alpha.1`（commit 5badb15，Pre-release）；最重要新功能是**实验性 Claude Code Mods 兼容层**——官方明确现阶段目的是"验证 Claude Code Mods API 功能大致为 DSH 插件 API 的子集"；另有插件管理页"让 Agent 创建插件"入口、Web `--public-url` 反代路径前缀支持。没有 0.2.0 GA。
- 影响：harness 属 agent 侧非硬件矩阵；Claude Code Mods 兼容层是生态信号——第三方 agent 插件可低成本迁入 DeepSeek 生态。
- 来源：https://github.com/deepseek-ai/deepseek-harness/releases
- 新事实：0.2.0 GA 落空，主线越过 rc 直接开 0.2.1 alpha，首个特性是 Claude Code Mods 兼容验证。

## 已核查、无实质变化（10/04–10/07）
**deepseek-ai 官方 org 全部 44 个 source 仓库窗口内零 push**（罕见安静期）。最后活动：deepseek-harness 10/3；FlashMLA、DeepGEMM(-Ascend)、DeepEP(-Ascend)、DeepJIT、TileKernels、DeepSelect 等全部停在 9/30；clangd-ascend 9/29。SGLang（无新 release）、TensorRT-LLM（无新 release）。

## 方法与偏差说明
anysearch 抓取 10 次；sgl-project/flashinfer releases 页与 api.github.com 三端点返回空，按预案改用内置 WebFetch 补核 3 次（注明）。FlashInfer rc4 条目因 notes 截断存在归属不确定性。
