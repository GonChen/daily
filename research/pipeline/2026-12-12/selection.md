# 2026-12-12 selection

## Top5 排序与准入线映射

| # | 条目 | 桶 | 准入线 | 关键数字 |
|---|---|---|---|---|
| 1 | 推理双栈边界重划：SGLang v1.0.0 + vLLM v0.34.0/v0.35.0 | inference-systems | 官方 release + 作者报告数字带硬件条件；上期性能主张的重定界与代价标价 | PD +59%（GB300 agentic）；extensible KV TPOT +6–18%；FP8 KV 进 ROCm（MI355X +7.6%） |
| 2 | 治理日历集中执行：OpenAI 12/11 GPT-5/o3 整代摘除 + Gemini Argon 12/1 涨价、12/15 本体弃用 | models-agents | 官方弃用页/定价页实时抓取；上期预告的既成事实化 | 12-11 执行；$2/$10→$4/$20；自动路由 Carbon |
| 3 | NVIDIA FY27Q3：Rubin 进损益表，存储成本开始吃毛利 | chips | 官方 SEC 8-K/CFO 评论；供给成本传导首个硬读数 | GM 74.8%→71–72% 指引；营收 $115.8B；DC $107.6B |
| 4 | vLLM #66699 翻案：AMD 供应商归因被推翻，矛头改指调度批组成层；周 KVV CI 落地 | community | 具名维护者对照组复现 + 维护者结论 | "no AMD-specific accuracy gap"；根因 #67789/#65734 |
| 5 | SGLang 官方对标 DeepInfer：官方基准追平 + 补齐 KV/PD/负载均衡三件套 | deepseek-radar | 官方团队博客同硬件复测；上期"参考实现"主线的闭环 | prefill ≤1.04×；decode 步时长 −1.1~7.4%；其余 <1% |

## 配额核对

- **覆盖桶数：5**（inference-systems、models-agents、chips、community、deepseek-radar）≥3 ✓；infra-capital/china-industry/papers-oss 并入分类卡与深挖。
- **当日动态发现 ≥3** ✓：#66699 翻案链（11-10→12-11 持续更新）、SGLang 官方对标博客（10-24）、Nscale 停工（12-10）、v1.0.0/v0.35.0 release、GLM-5 空档补录。
- **社区/非官方一手 ≥1** ✓：#66699（Top5-04）、SGLang 官方博客对标（Top5-05，团队博客同硬件复测）。
- **固定雷达触发 ≤1** ✓：Top5-05 属 deepseek-radar 桶但为动态对标事件，非例行雷达触发；本期 Top5 无例行雷达条目。

## 落选理由

- **DeepSeek 三级门槛政策发布即撤回（12/3-4）**：治理级信号强，但官方文件已撤、无存档一手，转述链两级，可核验度中等 → 雷达卡 + watch，不进 Top5。
- **摩尔线程两万卡交付（12/6）**：数字硬（公告+点亮+扣非转正），但为厂商自愿性披露且终端反馈口径；进宏观中文卡头部，不进 Top5。
- **Nscale Monarch 停工（12/10）**：Reuters 单源，但证据链（融资未交割 + 12/9 撤 Anyscale 收购 + 10-Q 警示）完整 → 宏观宽卡 + 深挖 02。
- **Cadence 投机外部性 / proximity law / KVBytePack / SamePath**：度量陷阱群像，单一各自不足以进 Top5 → 论文区 + 深挖 03。
- **SK 海力士 LTA / 三星正式财报 / TrendForce 2028 拐点**：供给读数群，NVIDIA GM 传导是最锐利的单点 → 芯片窄卡 + 深挖 02。
- **智谱 GLM-5（10/18）**：上期空档遗漏的补录事件，744B/40B 开源最高 SWE-bench 77.8 → 模型窄卡。
- **债券利差量化（12/2）**：作者报告数据集 → 宏观宽卡。
- **Harness 功能增量 / dsh-superagent-prototype / Claude Code stable 冻结**：工具卡。
- **TRT-LLM 1.3.0/rc6 known issues**：算子行。
- **950DT 生产兑现（12/1、12/5）**：chips 桶已核，数字为厂商/社区口径 → 芯片窄卡 + watch。
- **llama.cpp AMD 基准面板 / HIP gqa_ratio 缺口**：社区雷达行。

## 深挖分配

- **deep-01**：推理栈重划——SGLang v1.0.0、vLLM v0.34/0.35、TRT-LLM 1.3.0/rc6 与上期四条性能主张的裁决表（FP8 KV / PD / 投机 / 参考实现对标）。
- **deep-02**：供给与资本的分层执行——NVIDIA GM 传导、存储三读数、capex 不收缩 vs Nscale 停工与利差、202(c) 司法节点。
- **deep-03**：归因翻案与度量陷阱——#66699/#66387/#49336/#47481 + Cadence/proximity law/KVBytePack/SamePath 的方法论合并审视。

## 单一论点主线

**预告与默认进入清算期：兑现的按期兑现（退役、涨价、供货），代价的首次被官方标价（TPOT、毛利率），归因的被对照组翻案（AMD→批组成）。** 四十八天窗口把"承诺"和"默认"都变成了可核对结果。
