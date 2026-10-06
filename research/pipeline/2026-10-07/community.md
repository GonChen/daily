# 2026-10-07 community 桶候选

## 1. vLLM #60174：TP 拓扑 × drafter 滑窗 KV block size 被钉为 DFlash2 前缀缓存投毒的第一变量（DSpark 家族新证据）
- 日期：10/6（当天完成隔离并挂出修复 PR）｜平台/作者：报告人 @sinmkd（具名，生产环境用户）；隔离者 @ZeroKernel798、协调者 @nej1gotnochill（具名）
- 事实：Qwen3.8-27B NVFP4（compressed-tensors 混合精度）+ DFlash2 drafter（k=7）+ 前缀缓存，在 vLLM 0.30/0.31 上从第 3 个请求起输出坍缩为重复单 token（`duct` 循环），drafter 接受长度 1.00、零接受；同一五请求回放（31,776→67,502 prompt tokens、25 个工具 schema、seed 17）在 0.29.0 上全部正常，每版本各跑两遍。逐层剥变量：DGX Spark GB10（sm_121）TP2 十次干净 → 单卡 DGX Spark TP1 对照失败方式与 RTX PRO 5000 完全一致（排除 sm_120、钉到 TP1 路径）→ 先猜 drafter 继承 fp8 KV cache、次日自我纠正：真变量是 **drafter 滑窗 KV 组的 block size 是否整除主模型 block size**（决定 attention backend 选择）；换 TRITON_ATTN 可绕过。修复 PR #60252（"Keep SW draft block a divisor of the primary block"，10/6 创建，open）。
- 可信度：高（三方独立复现、硬件/拓扑双轴对照、根因收窄、修复在途）。
- 来源：https://github.com/vllm-project/vllm/issues/60174 ；https://github.com/vllm-project/vllm/pull/60252
- 新事实：相对已报 #59104（KV 覆写）为新 issue 新症状（前缀缓存命中后输出投毒）；首次用 TP1/TP2 + sm_120/sm_121 双轴对照把环境变量钉到"TP1 下 SW drafter block size 与 backend 选择"。

## 2. llama.cpp #29980：~2× prompt 处理回退被 bisect 钉死到单个 PR，12 小时内修复关闭
- 日期：10/5 报告、当晚修复｜平台/作者：报告人 @madsmith；回应者 @ggerganov（创始人）、@am17an（CUDA 维护者）
- 事实：Qwen3.6-35B-A3B GGUF 在 3×RTX PRO 6000 Blackwell 上 prompt 处理慢约 2 倍。报告人自行 bisect 出坏 commit bed0a8566（PR #29184 "fuse shared experts into MMVQ"），保留好坏两个构建目录对照。关键细节：**llama-bench 无法复现，llama-completion 可以**——基准工具本身存在盲区。#29986 修复，报告人当天确认。
- 可信度：高（作者+维护者双重确认，闭环）。
- 来源：https://github.com/ggml-org/llama.cpp/issues/29980
- 新事实：构建级 2× 回退；MMVQ 融合类 PR 的回归只有特定负载形态暴露且 llama-bench 测不出。

## 3. llama.cpp #30004：B200 上 ADD/GELU 慢 38–54%，真变量是构建 arch 而非 PDL 运行时开关；H200 跨架构复现
- 日期：10/5 报告、10/6 PDL 作者回应（open）｜平台/作者：报告人 @renmengye（具名）；@am17an 转交 PDL 作者 @aendk
- 事实：ggml v0.9.9→v0.25.3 升级后 B200（sm_100）上 CUDA ADD/GELU_ERF 慢 38–54%（ADD 0.633→0.977 ms，带宽 3818→2492 GB/s，30 次中位数、3 轮交错、抖动 <0.3%）。四列对照：父 commit / 坏 commit 7b28f950 / `GGML_CUDA_PDL=0`（无效）/ **同 commit 按 89-virtual 构建恢复 0.650 ms**——变量从"PDL 特性"剥到"sm_100 专属代码路径"。随后 H200（sm_90）复现（ADD 0.714→1.141 ms）；@aendk 认可"PDL 单 kernel 不应慢于非 PDL"，将核查 H100/B200。另 FLASH_ATTN_EXT 同期 6.84→7.90 ms 未 bisect 回退。
- 可信度：高（公开 API 可复现、量化矩阵完整、维护者介入）；结论未定。
- 来源：https://github.com/ggml-org/llama.cpp/issues/30004
- 新事实：第一手环境钉因案例："怎么编译"比"开什么开关"更是第一变量。

## 4. vLLM #60160：MI355X 高并发精度崩溃，AITER 环境开关是开/关对照的唯一变量（暂无维护者定性）
- 日期：10/6｜平台/作者：报告人 @weathon（具名）；仅 bot CC ROCm 团队
- 事实：Qwen3.8-27B-FP8、TP4、AMD MI355X（gfx950）：`VLLM_ROCM_USE_AITER=1` 时高并发精度崩溃、`=0` 正常。collect_env 全量钉死环境（PyTorch 2.12.0+rocm10.0.0、ROCm 7.15、HIP 7.16、EPYC 9575F、ROCm 自建 Clang 23）。第三方请求独立复现，尚无结果。
- 可信度：中高（开/关对照明确、环境完整；无第二复现方与维护者结论）。
- 来源：https://github.com/vllm-project/vllm/issues/60160
- 新事实：AITER 这一个环境开关即可翻转 FP8 高并发精度结论——"软件栈差异=事故第一变量"的最小对照。

## 5. CVE-2026-105757 / GHSA-85xf-c7hm-whqw：vLLM 结构化输出错误穿透请求边界击穿共享 EngineCore，Red Hat 全线 fix deferred
- 日期：公告 10/5、10/6 更新｜来源：vLLM 官方 Security Advisory + NVD/Red Hat
- 事实：三个位点（per-request backend mismatch 重抛语法异常、ngram_gpu 投机解码 padding 传负 token、Rust 前端放行空结构化输出）均可让普通受限生成请求终止共享 EngineCore；<0.30.0 受影响，修复 PR #51450。CVSS 3.1 6.5（A:H），无在野利用。Red Hat AI Inference Server 全部 27 个镜像（cuda/rocm/neuron/tpu/gaudi/spyre…）标记 "Fix deferred"。
- 可信度：高（官方公告 + commit）。
- 来源：https://github.com/vllm-project/vllm/security/advisories/GHSA-85xf-c7hm-whqw ；https://nvd.nist.gov/vuln/detail/CVE-2026-105757
- 新事实：EngineCore 致命 DoS 官方公告 + 各发行版镜像修复普遍 deferred——多数托管环境短期无法靠升级止血。

## 覆盖说明
已跟踪条目窗口内无新证据（#29774 最后更新 10/1、#29867 10/3 后无增长、#59305/#59104/#57413 无新动态）。Reddit r/LocalLLaMA JSON 端点被拒（anysearch 与 curl 均失败），为覆盖缺口；知乎/V2EX 无窗口内命中。
