# 2026-10-07 selection

窗口 2026-10-03 → 2026-10-07（4 天，重点 10/04 后 72 小时）。8 桶侦察完成：主通道 anysearch（两个子代理对被反爬/无 notes 的个别页面按预案各用 1–3 次内置 WebFetch/只读 curl 补核并注明，anysearch 主通道未失效），无限速，非 degraded。DeepSeek 官方 org 窗口内零 push（罕见安静期）。

## Top 5（按部署影响、证据完整度与桶覆盖排序）

| # | 事实 | 桶 | 准入线 | 类型 |
|---|---|---|---|---|
| 01 | vLLM v0.31.0（10/5）：以"正确性复现条件"组织 release note——HiSparse 硬化逐条带故障语义、prefix-cache 纳入 LoRA/cache_salt 隔离、`--max-num-active-seqs`、抢占直方图与 bench serve 工具链；V4.1-Flash FlashMLA mega attention + NVFP4 压缩 KV 成 SM100 默认；破坏性清单（slow tokenizer、fp8 量化改名、enforce-eager 语义、CUDA 13.0） | inference-systems | 准入 2（正式 release + 语义变化） | 官方 release |
| 02 | Google–Constellation 20 年核电 PPA：11 机组增容 890 MW、投资超 $4.3bn、2028 交付，另附 2,700 MW 存量核电长约（合计约 3.6 GW）（10/6） | infra-capital | 准入 3（官方公告，合同级条款） | 官方公告 |
| 03 | 明尼苏达州 AG 援引 216B.1622 正式挑战 Xcel–Google ESA：成本隔离成法定义务、>$1bn 转嫁风险、PUC 有批准/修改/否决权（10/1 递交） | infra-capital | 准入 3（官方监管文件） | 官方文件 |
| 04 | vLLM #60174：DFlash2 前缀缓存投毒——TP1/TP2 × sm_120/sm_121 双轴对照把第一变量钉到"drafter 滑窗 KV block size 是否整除主模型 block size"，修复 PR #60252 当天挂出（10/6） | community | 准入 4（三方具名、双轴对照、修复在途） | 社区一手 |
| 05 | 四篇论文把性能特性重新定性为泄露面/失效面：共享 KV 来源盲复用（跨 adapter 碰撞 0.94→0.64、93% prompt 计时侧信道，修复已进 vLLM/SGLang）、稀疏注意力侧信道（属性推断 90.9%）、长度预测调度攻击（83.4%/1.53×）、非前缀 KV 复用顺序敏感性（答案变异 69%） | papers-oss | 准入 1（量化失效证据 + 可复现工件） | 论文（作者报告） |

配额核对：桶覆盖 4（inference-systems、infra-capital、community、papers-oss）≥3 ✓；动态发现 5/5 ≥3 ✓；社区源 1 组 ≥1 ✓；固定雷达触发 0 ≤1 ✓。与 dedup 表核对无原样重复（DeepSeek 官方 org 零 push，雷达条目降入分类）。

## 落选与降档理由

- **DeepSeek 定价契约明文化 + V4 Pro 反转条款**（models-agents）：满足准入 2，但为文档级澄清（上期已报路由事件本体）→ 模型分类卡 + 深挖 03。
- **Google `antigravity-preview-05-2026` 10/5 硬关停 + Gemini 4 Argon 分级放行未 GA**（models-agents）：preview ID 契约样本 → 模型卡 + 深挖 03。
- **Claude Code `stable` dist-tag 与 latest 分叉（2.1.292 vs 2.1.285）**（models-agents）：版本钉住成为官方契约 → 工具卡 + 深挖 03。
- **llama.cpp #29980（2× bisect 修复）与 #30004（构建 arch vs PDL 开关）**（community）：#29980 已闭环、#30004 未定论 → 深挖 02 与加速地图。
- **CVE-2026-105757 vLLM EngineCore DoS、fix deferred**（community）：官方公告一手 → 算子行 + 深挖 02。
- **vLLM #60160 MI355X AITER 开关精度崩溃**（community）：孤证待复现 → 雷达行。
- **vLLM v0.31.0 的 DeepSeek 集成补充（ROCm MXFP4 checkpoint、SWA replay 在 ROCm 禁用）**（deepseek-radar）：并入框架卡窄栏。
- **FlashInfer 0.7.1rc4（Rubin SM107 FP4 Paged-MQA）**（deepseek-radar）：rc 无 notes → 雷达行。
- **三星 Q3 财报 10/8 定档**（chips）：前瞻共识非官方 → 芯片卡留位。
- **寒武纪 278.32 亿索赔（9/30 窗口边缘）+ vLLM-Ascend"完全验证清单/v0.28.0 裁撤 DSv3/R1"（9/3-9/21 背景）**（china-industry）→ 宏观简讯 + 深挖 03 背景。
- **Harness v0.2.1-alpha.1（Claude Code Mods 兼容层）**（deepseek-radar）：pre-release → 工具卡简讯。

## 深挖分配（3 题，编辑基于桶内一手事实成文）

1. **隔离性成为一级发布标准**：vLLM v0.31.0 的 Security 标签 + CVE-2026-105757 + #60174 + 四篇论文（KV 来源、侧信道、调度攻击、顺序敏感性）；表：层 × 失效 × 证据 × 防线。
2. **环境钉因方法论**：#60174 双轴对照、#29980 bisect 与 llama-bench 盲区、#30004 构建 arch、#60160 AITER 开关；变量隔离清单如何进升级流程。
3. **模型选择权契约化**：DeepSeek 定价脚注 + Google preview 硬关停/Argon 分级放行 + Claude Code stable 分叉 + pi models.json + Harness Mods 兼容；表：厂商 × 选择权机制 × 用户代价。

## 主线（Executive readout 单一论点）

**边界正在变成可执行语义。**vLLM v0.31.0 把"KV 压力下的正确性 + 缓存隔离"写成发布标准，CVE 证明请求边界可被结构化输出击穿，社区用双轴对照把"TP 拓扑 × block size"钉成投毒第一变量，四篇论文把共享 KV、稀疏注意力、调度预测重新定性为泄露面；资本侧同一周，Google 用 20 年核电 PPA 给增容定价 $4.3bn，明州 AG 用州法给"超大型用户"成本隔离主张否决权。技术线与资本线说同一句话：过去靠默认和默契的地方，现在都要求显式条款。
