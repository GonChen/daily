# 2026-10-25 selection

窗口 2026-10-07 → 2026-10-25（十八天合刊；重点最近 72 小时，空档期候选均注明日期）。8 桶侦察完成：主通道 anysearch（infra/community/papers 三桶对个别被反爬或 XML 端点失败的页面按预案少量内置补核/只读 curl 并注明），无限速，非 degraded。

## Top 5（按部署影响、证据完整度与桶覆盖排序）

| # | 事实 | 桶 | 准入线 | 类型 |
|---|---|---|---|---|
| 01 | DeepSeek 开源官方生产推理框架 **DeepInfer**（10/16-21）：V4.1-Flash 专用、SM100 + 昇腾 950 双平台、Apache 2.0、自述基于 vLLM、内核栈 FlashMLA/DeepGEMM/DeepEP/TileKernels/DeepSelect | deepseek-radar | 准入 2（新开源组件 + 官方生产同款） | 官方开源 |
| 02 | vLLM v0.32.0（10/18：量化 KV 全线铺开、GLM-5.3 FP8 KV 默认并首次量化"吞吐 +2.3–5.5% 换 TTFT +7–11%"、cascade attention 移除）与 SGLang v0.5.22（10/19：PD 分离首次量化 +27%/p95 减半、投机×结构化×mamba 正确性 bug、Python 3.11+） | inference-systems | 准入 1/2（量化边界 + 量化 A/B） | 官方 release |
| 03 | OpenAI 退役治理执行：10/23 大限已执行（官方页移入 Past 段）+ 第二波通知（gpt-4o/4.1 系 2027-01-14 → gpt-6-luna）+ GPT-5.5 10/14 消费端已退役 | models-agents | 准入 2（断供执行 + 新迁移日历） | 官方公告 |
| 04 | TSMC Q3 法说会：全年指引上调 ~44%、Q4 +10–15% QoQ 官方点名 Rubin、对 2027"审慎"；三星 Q3 实际 195/107.4 万亿韩元低于共识 5-6% 但 OP +20% QoQ 精确兑现涨价预期 | chips | 准入 3（财报/指引级官方数字） | 官方发布 |
| 05 | vLLM #63455：AWQ 在 ROCm 比 BF16 慢 2.5×——矛头首次指向量化方法分派层（get_quant_method 平台路由使 RDNA W4A16 kernel 不可达），对照实验完整（10/24） | community | 准入 4（具名团队、对照组完整） | 社区一手 |

配额核对：桶覆盖 5（deepseek-radar、inference-systems、models-agents、chips、community）≥3 ✓；动态发现 5/5 ≥3 ✓；社区源 1 组 ≥1 ✓；固定雷达触发 1 ≤1 ✓。与 dedup 表核对无原样重复。

## 落选与降档理由

- **TRT-LLM 1.4.0rc1（KV cache V2 转默认、PD/流式取消 A100 known-issue、V4.1-Flash 首次进矩阵 #19727）**：满足准入 1/2，但为 rc 通道 → 算子行 + 深挖 01。
- **FlashInfer 0.7.2（Rubin SM107 转正 + DSv4 NVFP4 下探 RTX PRO 6000/5090）**：并入深挖 01（部署矩阵的消费卡一格）与算子行。
- **FlashAttention beta36（paged KV CUDA graph capture 修复 + 回归测试）**：正确性边界改写 → 算子行。
- **昇腾 950DT 供货节点（徐直军 10/9 访谈：年底/明年初、>25 万元、"份额超英伟达"首表态）**：垂直博客整理的访谈口径 → 宏观/深挖 02，标注交叉核实需求。
- **沐曦扭亏预告（10/15）+ 寒武纪三季报（10/23，经营现金流 -0.84 亿）**：财报级可核对数字 → 宏观简讯与深挖 02。
- **vLLM-Ascend 跳版 v0.30.0rc1/rc2（四旗舰具名支持、CANN 9.2.0）**：并入深挖 01 昇腾格。
- **Gemini 4 Argon GA（10/13，$2/$10 → 12/1 起 $4/$20）**：定价时间表明确 → 模型卡 + 深挖 03。
- **Claude Haiku 5.5（10/7，$0.10/$0.50）**：断档期遗漏的首发 → 模型卡。
- **DeepSeek V4.1-Flash-1017 快照/旧名退役 + Search API 开放（10/17）**：官方文档实抓 → 模型卡 + 深挖 01。
- **MiniMax M3.1 Flash（-70% 成本）+ 智谱 GLM-5.4/5.5 万亿参数暗示**：宏观简讯。
- **四篇测量方法论论文（远程 KV break-even 2610.21500、位置衰减证伪 2610.30644、长度膨胀 2610.23818、Apple 移植性 2610.31479）**：论文区双卡 + 深挖 03。
- **CleanSpark 交割条款修正（7.875%/98.5，低于先前 8.25% 口径）+ DOE 202(c) 第 5 令（供暖季）+ 明州 PUC 10/22 听证（780+500 MW 首披露，未裁决）+ FT 二级抛售报道**：宏观卡。
- **Codex weekly stable（0.162→0.164）+ Claude Code stable 追平（2.1.308）+ pi 1.0 GA + Cursor Canvases**：工具卡。
- **九 CVE 归因 Patch the Planet（Trail of Bits + OpenAI，dashboard 可跟踪）**：社区雷达行。

## 深挖分配（3 题，编辑基于桶内一手事实成文）

1. **V4.1 部署矩阵成形**：DeepInfer（官方生产同款、双平台）+ TRT-LLM #19727 + FlashInfer 0.7.2 消费卡 + vLLM/SGLang 同周对齐 + vLLM-Ascend v0.30 跳版；表：引擎 × 平台 × V4.1 状态 × 依赖。
2. **供给与信用的十八天读数**：TSMC Q4 钉 Rubin/2027 审慎 + 三星低于共识 + HBM4 Q4 +10-15% + 950DT 滑到年底/>25 万 + 寒武纪现金流负 + 沐曦扭亏 + CleanSpark 7.875% + FT 抛售；读数表 + 证伪点。
3. **测量的方法论三连**：远程 KV break-even 公式（2.53 GB/s、0.33s、17k token）+ 位置衰减证伪（1.78M 轮）+ 长度膨胀（1.34× vs 1.54×）+ Apple 移植性；直觉→公式对照表。

## 主线（Executive readout 单一论点）

**参考实现上场，答案开始收敛。**DeepSeek 把生产同款引擎 DeepInfer 开源（V4.1-Flash 专用、SM100 + 昇腾 950 双平台），"谁能在什么硬件上跑 V4.1"从各栈自说自话变成可对标的官方基线；同周 TRT-LLM/FlashInfer/vLLM/SGLang 四条第三方路径全部到位（数据中心到消费卡），量化 KV 与 PD 分离的收益-代价边界首次被官方量化。供给侧，TSMC 把 Q4 增长官方钉在 Rubin、三星营收低于共识、950DT 供货滑到年底——当参考实现和供给读数同时收口，选型辩论就让位于对标。
