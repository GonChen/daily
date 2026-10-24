# 2026-10-25 papers-oss 桶候选

数字均为作者报告，未独立复现。

## 1. When the KV Cache Is Slower Than the GPU: Scaling Remote KV Tiers for Context-Parallel Prefill（arXiv:2610.21500，10/15）
- 类型：系统+测量（工业级部署）｜事实：远程 KV 复用层（LMCache + Valkey）在 GLM-5.3（FP8 MoE + MLA，8×B300，PCP8 prefill）上首 token 中位时延不变，但 **16k-token p99 从 3.96s 恶化到 17.3s**；重放生产流量发现一次远程命中 0.88s vs 就地重算 0.31s，同步加载把命中密集流变成不稳定队列（p99 83.32s、GPU 利用率仅 7%）。给出两参数成本模型：**命中收益为正当且仅当远程层带宽 > B\* = sR ≈ 2.53 GB/s（该模型+GPU 组合）；固定每命中开销 T₀ ≈ 0.33s 意味着 <约 17k token 的 prompt 在任何带宽下命中都打不过重算**。修复（按 PCP rank 分片 MLA KV + 正确性证明 + 异步加载）把 GET 带宽提升 6.3× 至 10.76 GB/s，命中密集流 p99 83.32s→0.67s、prefill 吞吐 +14%（叠加 kernel 修复 +34%）。改动已提交上游 LMCache。
- 启示：上远程 KV 层前先算本模型+GPU 的 sR 阈值与 T₀；短上下文场景重算可能永远更便宜。
- 来源：https://arxiv.org/abs/2610.21500
- 新事实：首次给出"何时该用远程 KV 层"的可计算 break-even 公式（2.53 GB/s、0.33s、~17k token）+ 生产 p99 实证。

## 2. Speculative Acceptance Does Not Decay with Position（arXiv:2610.30644，10/22）
- 类型：测量/诊断｜事实：用数字推翻"投机解码接受率随位置衰减"的行业默认叙事。首次全长度测量：MATH-500 全 500 题、DS-R1-Distill-Qwen-7B target、同家族与跨家族两个 drafter、greedy+sampling，共 **约 178 万次验证轮**。隔离一个 greedy 重复病理后，**四种配置在支持范围内（greedy 0–8K、sampling 0–12K）接受率均不随位置衰减**，轨迹后半段还略高。sampling 下高熵反思 token 的"退化"是 argmax 一致性的可见性伪象；三臂轻量 LoRA 轨迹对齐（uniform/reflection-marked/entropy-weighted）均未能提升平均接受长度——残余失败定位于决策点熵而非位置。
- 启示：为"位置感知 drafter"付费前先看熵；位置外推的训练长 drafter 论证缺实证。
- 来源：https://arxiv.org/abs/2610.30644
- 新事实：1.78M 轮配对测量证伪位置衰减律 + 熵定位 + 干预失败记录。

## 3. Acceptance Is Not Speed: Length Inflation in Training-Free Lossy Speculative Decoding（arXiv:2610.23818，10/16）
- 类型：测量/评测｜事实：training-free 松弛（lossy）验证存在长度膨胀：12 个 target-drafter 对、同 prompt 对照 lossless：最松弛设置下平均**每轮多接受 1.34× token，但完成长度膨胀 1.54×**——按"接受 token/轮"报加速比会系统性高估。接受长度越高的规则，其被接受 token 的目标模型概率越低、膨胀越重；减少验证轮数的规则通常精度大幅下降。
- 启示：评 lossy 投机解码必须同时报完成长度与验证轮数；只优化接受率的规则不可上线。
- 来源：https://arxiv.org/abs/2610.23818
- 新事实：独立量化"生成长度本身被松弛验证改变"的机制（1.34× vs 1.54×）。

## 4. Evaluating the Applicability of LLM Inference Optimizations on Apple Silicon（arXiv:2610.31479，10/22）
- 类型：移植性评测｜事实：四大优化家族（KV 剪枝、投机解码、GPU kernel 移植、PTQ）在 4 台 Apple 机器 + RTX 4090 对照、统一单请求 decode 负载重测：**KV 剪枝在 Apple 端到端吞吐最高 1.75× 但在桌面 NVIDIA GPU 上可能负收益；所有被测投机解码方法在 Apple 上均降低吞吐**（服务器 GPU 文献报 2–6×）；CUDA kernel 设计只能部分移植（Metal 无异步拷贝、batch-one decode 使若干 serving 机制失效，可移植部分最多 1.20×）；量化收益因机型而异。结论：加速比不是技术本身的属性，而是技术×运行时×硬件契约×负载 regime 的函数。
- 启示：端侧推理优化选型不能照搬服务器结论。
- 来源：https://arxiv.org/abs/2610.31479
- 新事实：首次系统量化"服务器结论迁移到 Apple Silicon 后翻转/失效"的幅度与原因。

## 备选
Target Regeneration Shrinks the Gains（2610.29013，10/21，有代码）：蒸馏/门控等 draft 训练目标收益在 target 重写数据后大幅缩水、门控几乎归零——论文必须对照 target-regenerated baseline。When Does Better Acceptance Pay?（2610.24993，10/18）：对齐训练/推理条件后已发表 drafter 间差距显著收窄。
