# 2026-12-12 papers-oss 桶侦察报告

窗口 2026-10-26 → 12-12，重点 12/09–12/12。anysearch 14 次（batch_search 3、extract 11，其中 arXiv /list/ 页 1 次硬失败、2612.03576 首次超时重试成功）；内置搜索 0 次。HN Algolia 按日期过滤（12-06 后）"speculative decoding" 0 条——社区面安静。上期四篇测量论文（2610.21500/30644/23818/31479）窗口内无直接反驳/复现/作者更新；最接近的延续是 2612.03576 与 2612.14420。

## 候选

**候选 1｜KVBytePack：字节级 prompt-cache 断点诊断 + 字节精确 KV 压缩｜2026-12-08（v1，窗口外沿 4 天）｜论文 + 开源工件（v0.5.0，含 SDK/CLI/dev proxy/CI action）**
- 作者报告：轻微序列化变动（jsonb key 重排、字节零处时间戳/UUID、滑动窗口偏移、content-block 数组单元素翻转、漏写 Anthropic cache_control 断点）使 prompt-cache 命中率从 75–90% 静默跌至 0%，不报错；六个开源 GitHub issue 合成复现覆盖全部 7 类 break code，自动修复解决 5 个（命中率 0.00%–66.14% → 75.81%–86.88%，零残留），第 6 个（滑动窗口裁剪）判定不可修复（实测 73.29% vs 手工分块压缩上限 79.28%）；KVZ1 字节精确编解码：byte-plane 拆分 + 通道转置使 50 个 Qwen BF16 cell 的 Zstd-1 中位压缩率 1.29× → 1.60×（最好 1.71×）；96 条 Qwen2.5-0.5B BF16 记录给出 CPU 串行 offload 盈亏平衡阈值 0.054 GB/s（128 token）/ 0.100 GB/s（512 token）。
- 影响：给"前缀复用省钱"生产默认打上新失效条件——命中率可无报错归零，问题在客户端序列化层；CI 有了可直接跑的检测器。
- URL：https://arxiv.org/abs/2612.14019
- 新事实：10/07 期共享 KV 盲复用（2609.38706）是服务端来源混淆；本文是客户端字节层断点，且给出比远程 KV break-even（2.53 GB/s）低约 25–47 倍的 CPU 编解码盈亏阈值。单作者 8 页工具论文，数字均为作者报告。

**候选 2｜Cadence: Regulating the Speculation Externality in LLM Serving（Stanford）｜2026-12-02｜论文**
- 作者报告（Qwen3-32B、SGLang、平均负载 33.8 req/s）：投机解码"外部性"——批内每请求共担同一 decode step，一个请求的长 draft 拉长所有人的步时；112 请求单步中 SGLang 默认 SD 相对 AR 吞吐 +13%，但 26% 请求反而变慢（低于纯 AR 基线）；Cadence 每步延迟上限控制器将回归请求占比从 31.4% 压到 0.53%，吞吐 1.30× vs AR、1.26× vs SGL-SD。
- 影响：给"投机解码开箱即赚"默认打了 serving 级度量陷阱——均值吞吐掩盖四分之一到三分之一请求的个体负收益；与长度膨胀（2610.23818）构成两条独立证伪轴。
- URL：https://arxiv.org/abs/2612.04294
- 新事实：即便完全无损的投机解码，批处理 serving 下默认策略也让约 31% 请求比不开投机更慢。摘要未见代码链接。

**候选 3｜Far, Not Just Long: What Limits Long-Context Speculative Decoding｜2026-12-02｜论文**
- 作者报告：提出 "proximity law"——drafter 接受率主要取决于所需文本与 drafter 有效范围（训练中最远见过的距离/注意力窗口）的距离，输入变长本身影响较小；在 EAGLE-3、DFlash、DSpark 多个 target 上成立；配套 FreeLong（免训练无损，把目标模型注意力选出的所需句子移入 2K 工作集）使十个开源 drafter 在 32K/128K 上接受率提至原 1.8–2.6×（RULER）、1.2–2.6×（AgentLongBench），SGLang 内解码较纯 target 快 1.6–6.6×、较原 drafter 快 1.2–2.3×。
- 影响：长上下文投机解码真正瓶颈定位为 drafter 侧输入距离而非长度本身；与 2612.14420 HiDraft（12-09：滑窗 drafter 256K 接受长度跌至多 -43%，检索摘要未核原文）互相印证。
- URL：https://arxiv.org/abs/2612.03576
- 新事实：上期 2610.30644 证伪的是"验证端接受率随输出位置衰减"；本文补全另一面——衰减在 drafter 侧输入距离维度。合并后的度量陷阱：把 drafter 输入距离损失误记为验证端位置衰减会得出相反结论。

**候选 4｜SamePath: Full-Stack Deterministic LLM Inference Across GPU Generations and Vendors（Duke）｜2026-12-07｜论文（代码承诺发布，仓库未见内容，半验证状态）**
- 作者报告（BF16 checkpoint、8 种 GPU、4 个模型）：批调度、投机解码、并行策略、kernel/编译器、ISA/tensor core 任一变化都可打破逐位确定性；Family（Hopper+Blackwell）/Cross（四代 NVIDIA）/XV（NVIDIA+AMD）三档信任模型保留默认非确定吞吐的 60–81%（同族）至 55%（跨厂商），比 SGLang 同 GPU 确定模式快至多 2.6×/2.0×。
- 影响：量化"可复现评测/可验证 serving"这一评测口径默认的失效面——跨 GPU 代际或厂商的 benchmark 对比、on-policy RL 稳定性都建立在会被批大小变化破坏的浮点路径上；首次把逐位一致的代价标定为吞吐损失区间。
- URL：https://arxiv.org/abs/2612.11575
- 新事实：上期 Apple 移植性讲同一方法跨硬件收益符号翻转；SamePath 讲更根本一层——跨硬件连输出本身都逐位不同，无确定性栈时"跨机器复测"不可判。

**候选 5（低置信）｜Understanding the Effectiveness and Limitations of Resource-Aware Routing in LLM Serving（PressureCache）｜2026-12-08｜论文（仅检索摘要，未取原文页）**
- 作者报告：4 组受控研究、320 runs、169,908 请求；外部资源压力（CPU/内存）与 KV-cache 局部性、推理负载三者独立影响性能，仅按路由指标的默认路由决策会失效。
- 影响：给"按 KV 局部性/队列长度路由"默认补上失效条件与实验框架。
- URL：https://arxiv.org/abs/2612.13943
- 新事实：度量陷阱从投机/长上下文口径扩展到路由/调度维度。置信度低：单段摘要未二次核验。

## 空档与安静面

HN 近 6 天无投机解码故事；UltraEP（2606.04101）已撤稿（撤稿日期未能核验，Google 索引 10-19 早于窗口起点），不计入。中文旁证未检索（预算内保 arXiv 一手页）。
