# 2026-10-25 deep-01：V4.1 部署矩阵成形

问题：十八天窗口后，"谁能在什么硬件上跑 DeepSeek-V4.1-Flash"第一次有了完整答案——官方参考实现 + 四条第三方路径 + 从数据中心到消费卡的覆盖。

| 引擎/栈 | 平台 | V4.1-Flash 状态 | 依赖与边界 |
|---|---|---|---|
| **DeepInfer**（官方，10/16-21） | SM100 + 昇腾 950 NPU（CUDA 13 / CANN 9.2） | 唯一支持模型（1017 快照默认）；SWA bounded replay（KEEP_TOKENS=140 默认）、DSpark、batch-invariant、确定性采样、结构化输出 | Apache 2.0、自述基于 vLLM；**不含** KV cache 系统、VE/PD 分离、DP 负载均衡；官方基准 4×SM100 prefill / 64×SM100 decode |
| vLLM v0.32.0（10/18） | SM100 默认 mega attention + NVFP4 压缩 KV（#56935，10/5 起）；ROCm MXFP4 checkpoint（但 SWA replay 禁用）；DSv4 NVFP4 sparse MLA 下探 SM120/121（FlashInfer 0.7.2 供 kernel） | 完整 + SWA replay 进 CUDA graph（#58132）+ 64-head FlashMLA sparse prefill 1.16–1.18× TTFT（#60029） | Python 3.11+（0.32 起）；CUDA 13.0 发行物 |
| SGLang v0.5.22（10/19） | H200 每卡吞吐最高 2.3×（#41251）；MI350X/355X 经 DSpark 1.9×；捆绑 FlashMLA MegaAttention（#43918） | 完整 + V4.1 opt-in TRT-LLM sparse attention（#41603）+ NIXL PD 分离 | Python 3.11+ |
| TRT-LLM 1.4.0rc1（10/22） | Rubin（SM107）locality-domain、SM107 MegaMoE、Kimi K3 on Rubin | **首次进入支持矩阵（#19727）** | KV cache V2 默认切换；PD/流式取消 A100 known-issue |
| vLLM-Ascend v0.30.0rc1/rc2（10/12-13） | 昇腾（V4.1 限 950DT/A2A3 线，TurboQuant 4-bit latent KV） | 四旗舰具名支持（V4.1/GLM-5.3/GLM-5.3-Flash/Qwen3.8-27B） | CANN 9.2.0；Model Runner V2；DSA 稀疏限 A2/A3 |

共性结论：
1. **官方参考实现的功能边界就是生态的边界清单**：DeepInfer 明确不含 KV cache 系统/PD 分离/DP 负载均衡——这三件事被留给 vLLM/SGLang/TRT-LLM 生态，等于官方画出了"生产编排层"的外包图。
2. **内核栈的密集更新在此收口**：近月 FlashMLA/DeepGEMM/DeepEP/TileKernels/DeepSelect 的迭代（含 9/30 昇腾批次）在 DeepInfer 里被编排为一条 V4.1-Flash 专用路径；FlashMLA 随后转入 ABI 稳定化的维护态（10/15）是同一步棋。
3. **昇腾 950 从"路线图"变成"受支持硬件"**：官方框架 + vLLM-Ascend 双确认，但两者都要求 CANN 9.2——硬件采购与软件栈版本从此绑定。
4. 证伪条件：DeepInfer 的官方基准（4×SM100 prefill / 64×SM100 decode）尚无第三方对照；若第三方在 vLLM/SGLang 上复现出显著优于 DeepInfer 的 V4.1 serving 数字，或 DeepInfer 长期不更新（演进停滞），"参考实现"的实际约束力下降。本页未声称独立复现。

来源：bucket 文件 deepseek-radar.md、inference-systems.md、china-industry.md 所列链接。
