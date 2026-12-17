# 2026-12-18 papers-oss 桶侦察报告

窗口 2026-12-13 → 12-18。anysearch 5 次（batch_search 3、extract 2；arXiv XML http 首次失败改 https 成功）；HN Algolia 只读 curl；内置搜索 0 次。总评：年末安静，两篇测量/方法论论文命中角度；已报道论文群（Cadence/proximity/KVBytePack/SamePath/2610 系）窗口内零复现/零反驳/零作者更新。HN 近 6 天 25 分以上仅 4 帖且均与推理无关；Show HN 零推理引擎发布。

## 候选

**候选 1（角度最佳命中）｜TierSim: Plan Before You Deploy——KV-Cache 管理模拟器｜12/14 提交｜论文**
- 作者报告：Ampere/Hopper GPU 上请求延迟预测精度优于既有模拟器（摘要未给数值，需读正文）；定性反驳——广泛使用的两类模拟器方法论（算子级时延加和、忽略跨层 KV 数据移动的粗粒度 serving 模拟器）因与生产引擎 CUDA graph 融合内核不匹配而系统性失真，以录制的融合内核 trace 保证 shape 级模拟-实测匹配；复现包"发表后再放出"，当前无包。
- 影响：若成立，依赖算子级/粗粒度模拟器得出的 KV 管理基准数字普遍需重检——最接近"给被引用基准补复现/反驳"的一篇，但反驳对象是方法论而非单个著名数字。
- URL：https://arxiv.org/abs/2612.22271
- 新事实：首次以 CUDA graph trace 为基准系统论证既有 serving 模拟器数字失真，覆盖 KV 多层缓存+投机+PD 统一模拟。

**候选 2｜Where the Interconnect Time Goes in MoE Decode（SoW→scale-out）｜12/15 提交｜论文（测量/归因）**
- 作者报告：提出 boundness 逐节点归因（计算/内存/网络传输/网络时延/同步五项），回放 DeepSeek-V3 decode（SoW NoC 到 rack/pod/cluster）及另外 4 个 MoE 模型；带宽敏感性与 batch 强相关："小 batch 从更宽链路几乎无收益，大 batch 受益直至内存受限"，单块 2 TB/s SoW fabric 上跨 2.0–167 ktoken/s；复刻 always-on shared expert 消除结构性串行瓶颈；MoE 层主导 fabric 时间。条件：trace 驱动离散事件 fabric 模拟器+晶圆路由器实测参照+生产部署校核，非全栈硬件实测。
- 影响：对"MoE decode 加互联带宽即提速"的容量规划逻辑给出首个分 batch 的限定性反驳；DeepSeek-V3 通信成本假设的独立再核算。
- URL：https://arxiv.org/abs/2612.24012
- 新事实：首次把 DeepSeek-V3 decode 互联时间从片上 NoC 逐级归因到 scale-out 集群，给出三杠杆"核算定律"。

**候选 3｜PD Next: Reconciling Prefill and Decode for Sparse-Attention MoE Serving｜12/16 提交｜论文**
- 作者报告：无量纲"容量反转定律"（N_F·M_gpu/W_F > 2 + M_res,F/W_F）形式化反驳非池化 Attention-FFN Disaggregation（AFD）在高 HBM、低精度加速器上的设计前提（"被搁浅的 FFN 内存超过省下的权重"）；8-GPU NVLink 节点；KV 受限 744B GLM-5.3 NVFP4（TTFT≤10s、TPOT≤20ms）下 AgentX 较最强 cache-aware 1P1D 基线 1.73×（对 DP8 至 3.63×）、128K 稳态/冷突发 1.85×/1.80×（对 1P1D+HiSparse 至 5.46×）；权重受限 1.6T DeepSeek-V4-Pro NVFP4 下对 DP8+EP8 达 5.77×；声称无统计显著精度损失（附检验）。无开源代码，数字全部单节点作者自报。
- 影响：近期被推崇的 AFD 部署形态在高 HBM 低精度硬件上的适用域首次划界。
- URL：https://arxiv.org/abs/2612.26609
- 新事实：首个用闭式 Roofline+6 组负载零重拟合否定 AFD 胜出条件的分析；与 10 月 PD 论文群结论面互补。

**候选 4（窗口边缘，12/10 提交，早窗口起点 3 天）｜Evaluating Parallelism Strategies via Performance Modeling｜论文**
- 作者报告：两台 TOP500 超算上用 vLLM 系统扫 TP/PP/DP/EP 组合（稠密+MoE、多负载），以 KV 容量+通信成本建性能模型解释实测；摘要未给具体倍数；超算级异构互联（非商用云）。
- 影响：为 2610.21500 式 break-even 主张提供第一个非作者方的超算规模实测底座；复现价值大于反驳价值。
- URL：https://arxiv.org/abs/2612.17570
- 新事实：非作者方的超算规模并行度实测底座。

## 安静佐证

已报道论文群零复现/零反驳/零作者更新；SamePath HN 帖仍 1 分 0 评论；Quantization 复现与投机"加速比高估"定向搜索零命中。年末收缩成立；下期以 2612 段 v2 修订为主要跟踪线索。
