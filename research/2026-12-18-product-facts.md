# 2026-12-18 research ledger

## 采集、去重与流水线

按 2026-12-13 → 2026-12-18 六天窗口采集（12-14、12-16 两次排程未触发；重点 12/15–12/18）。八桶并行侦察由 ZCode 子代理分批（3+3+2）完成；主通道 anysearch 全程可用，全部 8 桶内置 WebSearch/WebFetch 使用 0 次（个别抓取失败按预案改用同族官方页/搜索摘要并注明：aistudio whats-new、arXiv XML http 首跳、知乎 2 次 extract 失败），非降级、无限速。选题见 [selection](pipeline/2026-12-18/selection.md)；深挖底稿 [deep-01](pipeline/2026-12-18/deep-01.md)、[deep-02](pipeline/2026-12-18/deep-02.md)、[deep-03](pipeline/2026-12-18/deep-03.md)。

与 dedup 表核对：vLLM v0.34/0.35、SGLang v1.0.0、#66699 翻案链、TSMC 月报、NVIDIA Q3、DeepInfer 生产数据、摩尔线程 20k 卡、CANN 量化、债券利差均未原样重述。**计划事件执行核查（dedup 指定必查 8 项）全部完成**：① Argon→Carbon 12/15 按日执行；② OpenAI 12/15 微调关闸执行（提前+历史清空）；③ Azure 12/15 档=V4-Pro-0813 单项无替身，whisper/tts 实为 2027-01/02（纠错）；④ #66699/#73477 窗口内无周 KVV 首报；⑤ Claude Code stable 冻结解除（2.1.345）；⑥ Nscale FT 独家（董事会讨论出售）；⑦ 明州 12/17 议程无裁决、202(c) cert 期限届满未提交；⑧ vLLM 无新 release（v0.36.0rc0 tag 已切）、SGLang 安静、TRT-LLM rc7、FlashInfer 0.7.8 正式版。

## 口径修正

- **Azure whisper/tts 到期日**（12/12 期写"12/15 whisper/tts 到期"）：退役表实查为 whisper 2027-02-26、tts/tts-hd 2027-01-20——12/15 档实为 DeepSeek-V4-Pro-0813 单项且无替身。
- **昇腾 2026 出货口径**（12/12 期引"2026 数十万卡上限"估算）：官方 12/11 首披 >100 万卡，估算被上修/部分推翻；"CXMT HBM 良率约束"从出货上限修正为爬坡节奏表述。

## 入选事实（Top 5）

- **12/15 治理节点三连按期执行｜官方实抓：**Gemini：`gemini-4-argon` 废弃生效，存量请求自动路由 gemini-4-carbon 并按 Carbon 费率计费（$4/$20），新项目封死——账单已变。OpenAI：self-serve 微调 API 与 dashboard 标签页 12/15 关闭（比原 1/6 提前约 3 周），且 "Job history is no longer available"——任务历史同步清空，文件 ID 成唯一遗产通道。Azure：DeepSeek-V4-Pro-0813（Preview）按期退役且 Replacement 为 "—"；whisper/tts 实为 2027-01-20/02-26（上期口径纠错）。[changelog](https://ai.google.dev/gemini-api/docs/changelog)、[deprecations](https://developers.openai.com/api/docs/deprecations)、[retirement](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule)
- **DeepSeek 1214：MIT 开放权重 + NVIDIA×昇腾 950DT 联训首披 + Harness CUA 配对｜官方一手：**V4.1-Flash-1214 HF 仓库 12/12 建仓（早于 12/14 官宣两天）：MIT 许可、非 gated、85 个 safetensors、4 天 66,827 下载——"仅 API"传言被仓库状态证伪；官宣 "jointly trained on NVIDIA and Ascend 950DT GPUs"；官方公告首次把 "recursive self-improvement" 写入标题级表述并承认与领先闭源模型有差距、披露 coding 分数系 Claude Code harness 取得；Harness 0.3.0-rc.2 上架 CUA 插件（`cua-mcp` 官方模板）、rc.3（12/16）即默认启用——桌面 Computer Use 首次产品化，与模型端 CU 能力配对交付。[HF](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)、[公告](https://api-docs.deepseek.com/news/news261214/)
- **SGLang 三天集中发布 10 条安全公告（7 critical）：pickle RCE 家族｜官方 advisories：**CVE-2026-15969/3060/3059/7301/15976/93088/126021 七条 critical（SafeUnpickler 允许清单绕过、EPD ZMQ pickle、Diffusion broker、通配 --host 无鉴权 socket、torch.load .tar 回退、前端 pickle 帧、用户可控 RIFE checkpoint，均 RCE）+ weight-transfer 无鉴权权重窃取/篡改 + /server_info 泄露 API key 等两条 high；patched 版本横跨 0.5.21/0.5.22/0.5.23/1.0.0；CVE 记录页标 2026-07-30、repo 12/14-16 集中补发（披露滞后）；Devin 威胁页（CVSS 9.8）12/15 跟进。共同根因：pickle 反序列化跨越进程/网络边界。[advisories](https://github.com/sgl-project/sglang/security/advisories)
- **昇腾官方首披 2026 发货 >100 万卡，五年 10 倍目标｜官方一手（内部大会披露）：**徐直军 12/11"2026 全球核心供应伙伴大会"：2026 昇腾发货 >100 万、超年初预期；未来五年 10 倍增长；"未来几年主要短缺仍是供给不足"；路线图确认 960 系列 2027 按季交付。IDC 旁证：2026H1 中国 AI 加速器 200.8 万颗、NVIDIA 67.8 万（-44% YoY、份额 33.8%）、国产 >50%。上期"数十万卡上限"估算被上修；注意口径：内部社区发布、经媒体扩散，无交易所级文件。[报道](https://news.qq.com/rain/a/20261213A0ALL300)
- **vLLM #74051：MTP 单因素翻转 greedy 语义｜社区一手（受控实验）：**Qwen4-35B-A3B 官方 FP8（revision 固定 4d35041f）+ 镜像 digest 固定 + temperature=0：投机关闭→正常复述，开启→把 "token" 当凭证拒答；与 QwenLM/Qwen4#29 的虚假补全声明分开。同窗口 #72719 正文核实坐实 NaN 源 = DCP=2 ∧ MTP 合取（C1 臂 13/192 结构化 500、corrupted 145–340；DCP=1 全零）——投机解码正确性风险条件从合取收拢为单因素。[issue](https://github.com/vllm-project/vllm/issues/74051)

## 分类雷达与落选

- 存储周期分化（NAND 11 月合约 -8% 23 个月首跌、消费现货 -20%；DRAM Q4 收窄至 +10–15%；伯恩斯坦 NAND 6 个月/DRAM 12 个月见顶并下调美光至 Market Perform；海力士产能排至 2029、美光协议延至 2031+）→ 芯片宽卡 + 深挖 02。
- TRT-LLM v1.4.0rc7（12/15：V2 chunked prefill 崩溃 known issue 仍未修复但默认保留；KVCacheManagerV2 原地扩展 #23372；Python 3.14 wheel；DeCo-Attention 改 Rubin 默认；2.5/3.5-bit TurboQuant 冷页；Kimi K3 NVFP4 Helix16 SM107）+ FlashInfer v0.7.8 正式版（12/16：SM107 稀疏索引器/QSA FP8/Firefly NVFP4 MoE/die-locality 权重放置、SM103 稀疏三件套、DeCo 上游化、backend="auto" 扩桶、稀疏 MLA AOT 预编译）→ 算子行。
- vLLM 无新 release 但 v0.36.0rc0 tag 12/15 已切；SGLang release 线安静（main 高频性能提交无数字；#49336/#47481 冻结）；DeepInfer 窗口内仅 sampler 兜底修复、未回应 LMSYS 对标 → 框架/雷达行。
- 电信 258 亿智算超节点开标：百信近 38 亿元、恒山 T950 SuperPoD（昇腾 950、单节点 1024 卡、256TB 统一内存、千卡 MTBF 300 小时）——950 首个可核对运营商合同（候选名单为二手转述）→ 宏观中文卡。
- 寒武纪 2026 限制性股票激励：500 万股/750 元授予价/2028 营收千亿考核（草案日期未核实，待核验项）→ 宏观中文卡。
- 摩尔线程 MDC 2026 定档 12/29-30 + S5000 生态案例（TaiFoldHT 9.8×）→ 宏观中文卡。
- Nscale Monarch：FT 独家（转述层）董事会讨论整体出售，$45bn 租约占未交付订单簿 40%、Anthropic 保留解约权、融资死线 2026 年 2 月 → 宏观宽卡 + watch。
- 监管：202(c) cert 12/10 期限届满未见提交（"沉默即增量"）+ Centralia 后无新令；明州 12/17 议程无裁决、Minnesota Power 提价案转 OAH；ERCOT Batch Zero 出清（234/252 过审、155,555 MW）；BAAJA Sec. 2107（FERC 数据中心成本分摊）为 2027 初节点 → 宏观宽卡。
- Claude Code stable 冻结解除（stable=2.1.345，12/14 起连发 6 版）；Codex 0.178.0（0.179 缺号，alpha 0.180.0-alpha.3）；pi v1.10.0；Harness 0.3.0 rc.1→rc.4（6 天 4 rc）→ 工具卡。
- SGLang #58514（USE_ROCM 宏锁 WARP_SIZE=64，RDNA 静默槽位复用，32==50 断言）+ llama.cpp #34629 修复 PR（RDNA4 下限 48）与工具链漂移对照（clang 21 vs 22）+ #34700（GB10 构建丢 dotprod/i8mm）→ 社区雷达行 + 深挖 03。
- vLLM 12-08 十条 GHSA 确认 patched=0.35.0 同日随版发布（状态可结）→ 雷达行。
- 论文：TierSim（2612.22271，CUDA graph trace 论证既有 serving 模拟器失真）、MoE 互联时间归因（2612.24012，小 batch 宽链路无收益）、PD Next 容量反转定律（2612.26609，AFD 适用域划界）、并行度策略超算实测（2612.17570，窗口边缘）→ 论文区；已报道论文群零复现/零反驳。
- Baseten 12/18、12/23 分批退役旧 V4.1 Flash 托管（快照滚动淘汰）→ 雷达行。

## 编辑判断

本期主线是**执行周：日历按期兑现，叙事开始反转**。治理侧三个 12/15 节点全部按日执行且执行自带后果（账单已变、微调历史清空、V4-Pro-0813 无替身）——"预告期"不再豁免；DeepSeek 政策撤回后的第一笔动作以 MIT 开放权重证伪"收紧开源/仅 API"预期，并首次官宣 NVIDIA×昇腾联训、把 "recursive self-improvement" 写进官方标题——路线叙事三个方向同时反转。供给侧 NAND 23 个月首跌与排产锁至 2029–2031 并存（量确定、价存疑），昇腾官方首披百万卡把国产供给基数上修一个量级。安全与正确性面继续收拢：SGLang 七条 critical 的 pickle 跨边界模式、#74051 把投机解码风险从合取条件压到单因素。六天窗口内安静处（TSMC 月报、年报预告季、V5 信号、周 KVV 首报）如实收缩。

**KPI：Top5 新颖度均值 4.4；覆盖桶数 4（models-agents、deepseek-radar、community、chips；infra-capital/china-industry/inference-systems/papers-oss 并入分类与深挖）；社区/非官方一手 2（#74051、SGLang #58514；另 GHSA 批量为官方公告载体）；落选候选 14 组；degraded：否（8 桶 anysearch 主通道可用，内置搜索 0 次，个别抓取失败按预案替代并注明）。**
