# 2026-10-07 research ledger

## 采集、去重与流水线

按 2026-10-03 → 2026-10-07 四天窗口采集（重点 10/04 后 72 小时）。八桶并行侦察由 ZCode 子代理分批（3+3+2）完成；主通道 anysearch 全程可用，其中两个子代理对被反爬拦截/无 release notes 的个别页面按预案各用 1–3 次内置 WebFetch/只读 curl 补核并在桶文件注明（Google 模型页、Benzinga 原页、三个 GitHub releases 端点），非降级、无限速。DeepSeek 官方 org 全部 44 个 source 仓库窗口内零 push（罕见安静期），雷达条目降入分类。选题见 [selection](pipeline/2026-10-07/selection.md)；深挖底稿 [deep-01](pipeline/2026-10-07/deep-01.md)、[deep-02](pipeline/2026-10-07/deep-02.md)、[deep-03](pipeline/2026-10-07/deep-03.md)。

与 dedup 表核对：FlashMLA 0930 批次、DevDay、SGLang v0.5.21/vLLM v0.30.0、neocloud 三档债券、社区三连旧案均未原样重述。上期遗留跟踪复核：Ollama 泄漏根因（无更新）、SGLang #39087 与 vLLM #57680（无新复现）、CleanSpark 债券二级（无可核验异动）、#29774/#29867（无新增长）。

## 入选事实（Top 5）

- **vLLM v0.31.0，10/5 发布｜官方 release：**release note 以"正确性复现条件"组织：HiSparse 硬化逐条带故障语义（MTP 验证 union residency、FULL cudagraph 下 MTP 接受率崩塌、chunked-prefill 抢占活锁、KV 容量按池实际 groups 等，#59235/#59309/#59494/#59450）；调度新增 `--max-num-active-seqs`（#56758）、持 KV block 请求优先调度（#58947）；**隔离语义带 Security 标签**：prefix-cache block hash 纳入 LoRA 路径（#59335）、extra key 防与 LoRA 名冲突（#51899）、encoder-cache embedding 数不匹配即拒绝（#57696）、min_tokens 超界拒绝（#57731）；工具链 `vllm bench serve` 新增 openai-responses 后端、每请求抢占直方图；DeepSeek-V4.1-Flash 的 FlashMLA mega attention + NVFP4 压缩 KV 成 SM100 默认（#56935）。Breaking：slow tokenizer 移除、`fp8` 改 `fp8_per_tensor` 简写、Quark 静默在线量化移除、`--enforce-eager` 同时禁 JIT 预热、发行物默认 CUDA 13.0。[release](https://github.com/vllm-project/vllm/releases/tag/v0.31.0)
- **Google–Constellation 20 年核电 PPA，10/6｜官方公告：**11 座现役机组增容 890 MW 新容量、Constellation 投资超 $4.3bn、2028 年交付；另附约 2,700 MW 存量核电长约，合计约 3.6 GW——迄今披露金额最大的"增容型"超大规模核电采购；背景为 9/30 Constellation–Amazon Calvert Cliffs 20 年 PPA，一周两单。[BusinessWire](https://www.businesswire.com/news/home/20261006125246/en/)、[Utility Dive](https://www.utilitydive.com/news/constellation-google-deal-will-bring-890-mw-of-new-nuclear-to-pjm/832223/)
- **明尼苏达州 AG 挑战 Xcel–Google ESA，10/1 递交｜官方监管文件：**援引 Minn. Stat. 216B.1622（超大型用户成本须自担），主张 15 年合同期后转嫁成本可能超 $1bn、Xcel 对 ESA 成本数字大量涂黑；Xcel 回应 Google 自费配建 1,900 MW 新能源；州法授权 PUC 批准/修改/否决。首例州 AG 以成文法要求把 AI 负荷成本隔离当法定义务审（有 11 月中期选举背景）。[MPR](https://www.mprnews.org/story/2026/10/03/pine-island-data-center-raises-electricity-cost-concerns-from-attorney-general-keith-ellison)、[AG 公告](https://www.ag.state.mn.us/Office/Communications/2026/10/01_XCEL-Energy.asp)
- **vLLM #60174 DFlash2 前缀缓存投毒，10/6｜社区一手：**Qwen3.8-27B NVFP4 + DFlash2 + 前缀缓存从第 3 请求起输出坍缩为单 token 循环（0.29.0 正常，每版本各跑两遍）；三方具名逐层剥变量：DGX Spark TP2 干净 → TP1 失败方式与 RTX PRO 5000 一致（排除 sm_120）→ 自我纠正后钉到"drafter 滑窗 KV block size 是否整除主 block size（决定 attention backend）"；修复 PR #60252 当天挂出（open）。[issue](https://github.com/vllm-project/vllm/issues/60174)、[PR](https://github.com/vllm-project/vllm/pull/60252)
- **四篇论文把性能特性重新定性为泄露/失效面，9/30–10/5｜论文（作者报告，附工件）：**①共享 KV 来源盲复用（2609.38706）：跨 adapter 碰撞 0.94→0.64、不相容 KV 表示归零、93% prompt 计时识别；来源契约修复已落地 vLLM/SGLang 0.5.20 三条缓存路径、hit-path 代价 <0.34 ms；②SparLeak（2609.38830）：稀疏注意力页级访问模式侧信道，属性推断 90.9%、响应重建 87.3%（轨迹+模型+脚本公开）；③JIL（2610.03430）：对抗后缀压低长度预测 83.4%、攻击请求 1.53× 提前完成，粗区间分组为默认防线；④顺序敏感性（2610.05833）：非前缀 KV 复用答案变异 69%，文档对齐重算降至 26.1%、保真度高 34.5–52.5 pp。[2609.38706](https://arxiv.org/abs/2609.38706)、[2610.03430](https://arxiv.org/abs/2610.03430)、[2610.05833](https://arxiv.org/abs/2610.05833)、[2609.38830](https://arxiv.org/abs/2609.38830)

## 分类雷达与落选

- DeepSeek 定价契约明文化（10/7 实抓：旧名退役仍服务脚注、V4 Pro 反转条款、峰谷成文；V4.1 Pro 未上架）+ Google preview 10/5 硬关停/Argon 分级放行未 GA → 模型卡 + 深挖 03。
- Claude Code 2.1.289→292 四版、`stable`=2.1.285 分叉；Codex 0.160.1（纯 backport）+ alpha 0.162.0-alpha.17 → 工具卡。
- pi v1.0.2–1.0.4（models.json/thinking 档位采样、Azure Foundry 的 deepseek-v4-pro、工具通配）+ Harness v0.2.1-alpha.1（Claude Code Mods 兼容层，0.2.0 GA 落空）→ 工具卡 + 深挖 03。
- CVE-2026-105757（vLLM 结构化输出击穿共享 EngineCore，CVSS 6.5 A:H，修复 PR #51450，Red Hat 27 镜像 fix deferred）→ 算子行 + 深挖 01。
- llama.cpp #29980（2× bisect 闭环 + llama-bench 盲区）、#30004（构建 arch vs PDL，H200 复现，未定论）、vLLM #60160（MI355X AITER 开关精度崩溃，孤证）→ 深挖 02 与雷达。
- TRT-LLM rc29 补充核实（acceptance regression coverage 进发布回归、PD 测试禁 context overlap、notes 无 Known Issues）；FlashInfer 0.7.1rc4（Rubin SM107 FP4 Paged-MQA，notes 截断）；vLLM v0.31.0 DeepSeek 集成补充（ROCm MXFP4 checkpoint、gfx950 MXFP8、SWA replay 在 ROCm 禁用）→ 算子/框架卡。
- 三星 Q3 预备财报 10/8 定档（共识 OP ~113.6 万亿韩元、DRAM +20% QoQ）→ 芯片卡留位；埃及昇腾 950 招标（单源传闻不采信）→ 芯片卡传闻档。
- 寒武纪梁军索赔上调 278.32 亿元（9/30 窗口边缘）+ vLLM-Ascend 完全验证清单与 v0.28.0 裁撤 DSv3/R1 预告（9/3-9/21 背景）+ BlackRock AI-muni $11bn/<2% 上限 + CAISO 走 FERC 205 自报路线 → 宏观简讯。

## 编辑判断

本期主线是**边界正在变成可执行语义**：vLLM v0.31.0 把 KV 压力下的正确性与缓存隔离写成发布标准（带 Security 标签与故障语义），CVE 证明请求边界可被结构化输出击穿而发行版补丁普遍 deferred，社区用 TP/架构双轴对照把投毒第一变量钉到 block size 整除关系，四篇论文把共享 KV、稀疏注意力、调度长度预测从性能特性重新定性为泄露面；资本侧同一周，Google 以 20 年核电 PPA 给增容定价 $4.3bn、明州 AG 以州法给"超大型用户"成本隔离主张法定否决权。技术线与资本线同构：过去靠默认与默契之处，现在都要求显式条款。

**KPI：Top5 新颖度均值 4.3；覆盖桶数 4（inference-systems、infra-capital、community、papers-oss；models-agents/deepseek-radar/china-industry 并入分类与深挖）；社区/非官方一手 3（#60174、#29980/#30004 系列、CVE 公告）；落选候选 9 组；degraded：否（anysearch 主通道可用；个别反爬页面按预案内置补核已注明）。**
