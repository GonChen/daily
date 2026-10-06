# 2026-10-07 inference-systems 桶候选

## 1. vLLM v0.31.0：把"KV 压力下的正确性 + 缓存隔离语义"整体写进 release 标准
- 日期：2026-10-05（GitHub API published_at 核实）｜类型：官方 release
- 事实：notes 以"正确性复现条件"组织条目：①HiSparse 硬化（每条带故障语义）：MTP 验证行 union residency kernel（#59235）、FULL cudagraph 下 MTP 接受率崩塌修复（#59309）、禁止无 host 后备的 GPU 页（#59036）、chunked-prefill 抢占活锁修复（#59494）、KV cache 按池实际 groups 计算容量（#59450）、host prefix 发布/GPU prefix 采纳修复（#59007、#59282）；②调度：新增 `--max-num-active-seqs` 独立限制 RUNNING 准入（#56758）、已持有 KV block 的请求优先调度（#58947）、KV connector + MTP 在 KV 压力下死锁修复（#57104）；③单请求/隔离语义（Security 标签）：prefix-cache block hash 纳入 LoRA 路径（#59335）、extra key 按来源打标防 `cache_salt` 与 LoRA 名冲突（#51899）、encoder-cache 命中但 embedding 数不匹配即拒绝（#57696）、`min_tokens` 超界拒绝而非卡死（#57731）；④可核验服务指标工具：`vllm bench serve` 新增 openai-responses 后端（#54628）、延迟/吞吐 JSON 写入 model_id（#58112）、每请求抢占直方图（#57033）；⑤模型/内核：DeepSeek-V4.1-Flash 的 FlashMLA mega attention + NVFP4 压缩 KV 成为 SM100 默认（#56935）；`vllm preload` 权重常驻守护进程（#56680）。Breaking：`tokenizer_mode="slow"` 移除；`quantization="fp8"` 改 `fp8_per_tensor` 简写、Quark 静默在线量化移除；AllSpark INT8 W8A16 移除；`--enforce-eager` 同时禁用 JIT 预热；XPU graphs 默认开；发行物默认 CUDA 13.0。
- 影响：KV 压力下 P99 尾部与抢占语义实质改变，长尾压测结论不可跨版本比较；升级必须过 breaking 清单。
- 来源：https://github.com/vllm-project/vllm/releases/tag/v0.31.0
- 新事实：窗口内唯一大版本——"错误复现条件随 release note 发布"、prefix-cache 隔离进入 breaking 级标准。

## 2. TRT-LLM v1.3.0rc29 补充核实：投机解码 acceptance-length 进入回归门禁（窗口外 9/29，注明）
- 类型：官方 prerelease｜事实：Test & Infra 新增 "Helix zero-KV、disaggregated closure、speculative acceptance regression coverage"（#18995、#19478、#19176）；因正确性原因在 DeepSeek V4 Pro PD 测试配置中禁用 context overlap（#19424）；Helix 投机验证扩展到 FP8/FP4 MLA 与 DSpark groups（#19273）；MLA 后端独立 DSpark drafter（面向 Inferact 与 Kimi K3，#19040）；PD 下保留 KV 传输结果并同步接收目标（#19377、#19444）；rc29 notes 不再有 Known Issues 一节（rc28 曾列 11 条）。
- 影响：PD + 投机组合的"性能特性默认关"提示正确性边界仍在；acceptance-length 回归可对齐上线 A/B 标准。
- 来源：https://github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.3.0rc29
- 新事实：已报道视角是 known-issue 清单；新事实是 acceptance 回归进入发布覆盖、notes 不再带 Known Issues。

## 3. FlashAttention fa4 beta32/beta33（窗口外 9/23、9/30，注明）：sparse MLA 训练正确性 + 悬赏找 bug
- 类型：作者报告｜事实：已报止于 beta31；beta33 核心为 sparse MLA 训练侧正确性：P 矩阵归一化提升到 fp32、running softmax max 精确跟踪，并启动 "report a bug" 用户悬赏。窗口内无新 beta。
- 来源：https://github.com/Dao-AILab/flash-attention/releases/tag/fa4-v4.0.0.beta33
- 新事实：两版新增；"正确性条件 + 复现悬赏"作为发布策略。

## 安静/核实
SGLang 最新仍 v0.5.21（10/2，已报；v0.5.20 的 Simulator 细节——TTFT 预测偏差 ~6%、prefix 复用与真机差 0.05pp——为窗口外补充归档）；FlashInfer 0.7.1rc4（10/6）无 release notes、不满足准入线；PyTorch 2.14.1（9/30 补丁版，窗口外）；FlashMLA 窗口内无新 release。
