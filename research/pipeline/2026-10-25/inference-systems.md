# 2026-10-25 inference-systems 桶候选

## 1. vLLM v0.32.0：量化 KV cache 全面铺开，首次把 FP8 KV 的收益与代价同时量化
- 日期：2026-10-18｜类型：官方 release（814 commits/363 贡献者）
- 事实：GLM-5.3 在 SM100 上默认 FP8 KV cache（#60140/#60281）：每 rank KV 显存减半、吞吐 +2.3–5.5%、**TTFT +7–11%**（作者报告）——"FP8 KV 近乎免费"被划出明确 TTFT 代价边界。NVFP4 KV 扩到 SM8x/SM12x（#46963）、SM90（#60620）、SM12x XQA decode（#60452）、MiniMax-M3 稀疏注意力 SM100（#59300）；ROCm 4-bit ultraquant（#57057）。`fp8_ds_mla`（SM90）使 GLM-5.3-Flash 输出吞吐最高 +31%（#59246）。Model Runner V2：变长 draft GPU n-gram（#40704）、Elastic EP（#53934）。Serving：多 API worker 按最小负载分发，短请求 req/s +43–85%（#60723）；HiSparse 驻留缓存 B200 长上下文高并发 +58%（#60083）。Breaking：Python 3.10 移除（#60402）、**cascade attention 移除**（#61126）、transformers 钉 5.16.1–5.20.0、torch.compile 序列并行 pass 移除。
- 影响：FP8 KV 默认化的收益以 7–11% TTFT 为代价，长 prompt 场景需重测 TTFT SLO；升级过 breaking 清单。
- 来源：https://github.com/vllm-project/vllm/releases
- 新事实：量化 KV 从 FP8 扩到 NVFP4/4-bit 全线 + 首次量化"吞吐换 TTFT"边界 + 移除 cascade attention。

## 2. SGLang v0.5.22：PD 分离收益首次量化（+27% 吞吐、p95 TTFT 减半），并披露三方交叉正确性 bug
- 日期：2026-10-19｜类型：官方 release（950 PRs/245 贡献者）
- 事实：PD 分离长 prompt 负载吞吐最高 +27%、p95 TTFT 减半（#40703，作者报告）。DeepSeek-V4.1 H200 每卡吞吐最高 2.3×（#41251/#41308）；MI350X/355X DSpark 最高 1.9×。投机：Qwen3.8-Flash-Next B200 decode +12%；GLM-5.3-Flash+DFlash B300 +10%；MiMo-V2.6-Pro+DFlash 1.85×；GLM-5.2/5.3 DCP+MTP 最高 2.1×。InstantTensor 加载最快 10×（#40453）。**正确性：hybrid linear 模型同时开投机解码 + 结构化输出时可能从错误 mamba 状态恢复（Baseten 发现，#43029）。**Breaking：Python 3.11+。
- 影响：PD 部署可对照 +27%/p95 重估收益；投机×结构化×hybrid linear 用户必须升级；Python 3.10 被阻断。
- 来源：https://github.com/sgl-project/sglang/releases
- 新事实：PD 首次量化 A/B + 投机×结构化×mamba 三方交叉 bug 披露。

## 3. TensorRT-LLM 1.4.0rc1：KV cache V2 转默认，known-issue 自曝 PD 分离 A100 传输失败；V4.1-Flash 首次进支持矩阵
- 日期：2026-10-22（最后 72 小时内）｜类型：release（breaking + known issues）
- 事实：Breaking：默认切换 KV cache manager V2 与 Python KV cache transceiver（#17495）。Known issues：PD 分离下流式请求取消后可能以 KV 传输错误失败（A100 观察到）；Qwen3 JSON-schema 示例可能无界回复。Rubin：locality-domain 执行（#19272）、SM107 多节点 MegaMoE（#19183）、Kimi K3 on Rubin（#19960/#20084）；Mooncake 接入 KV V2（#19171）；KV cache lending API（#19722）。模型：**DeepSeek-V4.1-Flash（#19727）**、NVFP4 GLM-5.3-Flash（#20127）。
- 影响：1.3.x→1.4.x 即触发 KV V2 默认切换；PD + A100 + 流式取消是官方承认的故障场景；Rubin SM107 路径正式铺开。
- 来源：https://github.com/NVIDIA/TensorRT-LLM/releases
- 新事实：KV V2 转默认 + 官方首次承认 PD/流式取消组合失败边界 + V4.1-Flash 首次进矩阵。

## 4. FlashInfer v0.7.2（+post1）：Rubin SM107 从实验转正，DSv4 NVFP4 下探到消费卡
- 日期：10/15（post1 10/23 为 wheel 重打）｜类型：官方 release
- 事实：`MoELayer` 在 Rubin SM107 上可跑 cuDNN Frost（CuTe DSL grouped-GEMM：BF16/MXFP8/NVFP4/混合；BF16 覆盖 SM120）（#6035/#5762）；依赖 PyTorch 2.14 + SM107 需 CUDA 13.4+ 工具链。DSv4 NVFP4 sparse MLA 上 B200/B300；`BatchMLAPagedAttentionWrapper(backend="auto")` 支持 SM103/107（#5984/#5391）；EP MoE 新增 Hopper BF16 与 SM120 W4A8。
- 影响：Rubin 上跑 MoE/MLA 需 PyTorch 2.14 + CUDA 13.4 工具链；B200/B300 DSv4 NVFP4 serving 可换此路径。
- 来源：https://github.com/flashinfer-ai/flashinfer/releases/tag/v0.7.2
- 新事实：Rubin SM107 内核覆盖转正 + 依赖边界明确。

## 5. FlashAttention fa4-beta36：修复 paged KV cache 的 CUDA graph capture，并带回归测试
- 日期：beta36=10/21（beta34/35 位置推断在窗口内）｜类型：release + 正确性修复
- 事实：beta36 修复 paged KV cache 的 CUDA graph capture（#2984）；新增 FA4(CuTe) 与 FA2 入口的 capture/replay 测试覆盖（#3007）；SM100 hd256 backward 统一推进（#2965/#2966）。
- 影响：FA4 "能否安全用于 CUDA graph serving" 的隐含边界被改写并带回归测试——默认开 CUDA graph 的框架升级 FA4 的前提变了。
- 来源：https://github.com/Dao-AILab/flash-attention/releases
- 新事实：capture 缺口修复 + 首次带 capture/replay 回归测试。

## 6. FlashMLA：CPython/LibTorch ABI 稳定化（10/15，#230）
- 类型：实质合入（工程性）｜事实：0930 版后唯一新提交：构建产物对 CPython 与 LibTorch ABI 稳定。
- 影响：升级 Python/PyTorch 小版本不再强制重编 wheel——FlashMLA 转入维护态而非性能迭代态。
- 来源：https://github.com/deepseek-ai/FlashMLA/commits/main
- 新事实：ABI 稳定化 = 维护态信号。

## 安静
PyTorch 无新 release（2.14.1 为 9/30）；社区旧案（#60174 等）无修复合入新事实。
