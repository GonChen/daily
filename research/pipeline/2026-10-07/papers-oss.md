# 2026-10-07 papers-oss 桶候选

## 1. Preserving Provenance in Shared KV Caches for LLM Serving（arXiv:2609.38706，9/30）
- 类型：系统负结果 + 修复实现（cs.DC）｜事实：生产栈把引擎本地前缀缓存与集群级共享 KV 层组合时，共享层只按 token 内容 + 粗粒度模型元数据做键会抹掉来源（adapter、权重配置、共享域），导致不相容上下文的相同 token 碰撞。对 3 个 vLLM connector 源码审计确认结构性缺失；运行时实验覆盖 vLLM 与两个 SGLang 版本、7 个模型家族 12 个模型（0.5B–32B）、160+ 配置：**跨 adapter 碰撞使准确率 0.94→0.64；不相容 KV 表示使推理准确率归零；省略 salt 时 93% 的 prompt 可经计时侧信道识别**。作者形式化"KV 来源契约"（共享键须对计算与共享来源单射），修复以 canonical descriptor 绑定 lookup/store 键，已在 vLLM 与 SGLang 0.5.20 的 3 条缓存路径落地，hit-path 延迟变化 <0.34 ms。
- 启示：共享 KV 复用层的默认键控策略需要加来源维度——不是调参，是改默认契约。
- 来源：https://arxiv.org/abs/2609.38706
- 新事实：首次把"共享 KV 键不含来源"变成跨 vLLM/SGLang 的量化失效证据 + 已合并形态修复。

## 2. Request Order Matters: Cache-History Sensitivity in Selective KV-Cache Reuse for Rolling Agents（arXiv:2610.05833，10/5）
- 类型：负结果/失效条件｜事实：滚动 agent 的非前缀 KV 选择性复用（CacheBlend 式 token top-k 重算）是**历史依赖的**：同一 prompt 的答案随之前处理过哪些请求而变。匹配 5% 重算预算下，文档对齐重算把跨请求顺序的答案变异率从 **69.0% 降到 26.1%**；各 prompt 前置不同请求序列时，对全量 prefill 的保真度比 token top-k 高 **34.5–52.5 个百分点**，两者 TTFT 加速均约 5.7×。消融显示连续性（contiguity）是鲁棒选择的主导因素。
- 启示：agent 场景下"省 95% 重算"的默认策略产出不可复现答案；重算选择应从 token 粒度默认改为文档对齐/连续段粒度。
- 来源：https://arxiv.org/abs/2610.05833
- 新事实：新失效轴——非前缀 KV 复用的顺序敏感性（69% 答案变异）。

## 3. Jumping the Line: Exploiting Length Predictions in LLM Scheduling（JIL，arXiv:2610.03430，10/2）
- 类型：负结果/安全（调度）｜事实：以 TRAIL 输出长度探针 + SJF 类调度为案例，JIL 通过对抗后缀让长度探针低估请求长度：**预测长度最多被压低 83.4%，对抗请求平均最快 1.53× 提前完成**；预测长度降幅远大于真实长度变化。缓解：把长度预测聚成粗区间分组调度，可削弱攻击并减轻对良性请求的延迟伤害（调度优势与质量有权衡）。
- 启示：多租户默认不应直接用原始预测长度排序；粗区间分组是低成本默认防线。
- 来源：https://arxiv.org/abs/2610.03430
- 新事实：首个针对"预测长度→调度优先级"默认链路的攻击量化 + 调度侧默认防御。

## 4. SparLeak: Privacy Leakage from Sparse Attention in LLM Inference on Shared GPUs（arXiv:2609.38830，9/30）
- 类型：负结果/侧信道安全｜事实：新 GPU 微架构侧信道 SIMA（稀疏诱导内存访问）：稀疏注意力的密钥相关 KV 访问模式在页级可观测。SparLeak 分相提取轨迹，在 3 种 LLM 架构 × 3 种稀疏注意力 × 3 个隐私数据集下：**属性推断平均成功率 90.9%，自回归响应重建 87.3%**（真实服务设定）。放出匿名化 SIMA 轨迹、攻击模型与评测脚本。
- 启示：稀疏注意力默认只当性能开关卖；多租户环境它是泄露面——部署前需页级访问模式混淆或隔离评估。
- 来源：https://arxiv.org/abs/2609.38830
- 新事实：把稀疏注意力从加速特性重新定性为 90%+ 成功率的侧信道源，证据链可复现。

## 备选
BreadthKV（2610.05685，10/5）：固定字节预算下"低精度换广度"17/18 设定胜过纯驱逐；驱逐导致 91% AIME 样本撞长度上限（vs 40%）；离线注意力误差不能可靠预测最优位宽。
