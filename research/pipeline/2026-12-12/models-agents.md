# 2026-12-12 models-agents 桶侦察报告

窗口 2026-10-26 → 12-12，重点 12/09–12/12。anysearch 14 次（1 次 extract 失败），内置搜索 0 次；GitHub releases 与 npm dist-tags 为只读 curl。

## 候选

**候选 1｜Gemini 4 Argon：12/1 涨价执行 + 12/15 弃用自动路由新旗舰 Carbon｜12-01/12-15｜官方**
- 定价页实时抓取：Argon 输出价已显示 $20.00/1M（$2/$10 → $4/$20 双倍如期执行；cache 0.10→0.20、Batch/Flex 1/5→2/10、Priority 3.60/18→7.20/36）。Effective December 15, 2026 起 `gemini-4-argon` 请求自动路由 `gemini-4-carbon`，官方明示 "Standard, Batch, Flex, and Priority rates match"；Carbon 以 Argon 同款介绍价 $2/$10 起步（10/28 公告、11 月开发者可用）；另有更快的 Gemini 4 Neon 作低开销替代。
- 影响：10 月按介绍价做预算的团队 12 月账单翻倍，且两周后模型本体退役——需迁移 Carbon 或 Neon。
- URL：https://ai.google.dev/gemini-api/docs/pricing ；https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/
- 新事实：上期只报了 12/1 涨价预告；本期确认已执行，并新增 Argon 自身 12/15 弃用、自动路由 Carbon 且各档费率不变。

**候选 2｜OpenAI：12/11 GPT-5 全系 + o3/o3-pro 退役执行；11/30 Evals/Agent Builder 关停；12/15 self-serve 微调关闸提前｜官方**
- 12/11 关停 `gpt-5`、`gpt-5-mini`、`gpt-5-nano`、`gpt-5-pro`、`o3`、`o3-pro`（通知期 2026-06-11，整 6 个月），替换 `gpt-6.2-sol` / `gpt-6.1-terra` / `gpt-6-luna`；11/30 已执行关停 Evals API 与仪表盘（官方替代指向第三方 Promptfoo）、Agent Builder（→Agents SDK/ChatGPT Workspace Agents）、/v1/prompts；12/01 已执行 gpt-image-1.5/1-mini/chatgpt-image-latest → gpt-image-2.6-sunburst/flare。12/15 起停收新 self-serve 微调任务并下线 Fine-tuning 面板（截止从 2027-01-06 提前到 12/15）。窗口内新退役通知：11/05 gpt-5.5-cyber-preview（→2027-02-01）、11/10 gpt-image-2（→2027-02-10）、11/18 GPT-5.2/5.4 EU 数据驻留 fast/priority（→2027-01-11）、12/01 gpt-realtime-2→2.1 与 gpt-live-1→1.1（→2027-06-01）。GPT-6 系现状：sol 已迭代到 6.2、terra 6.1、luna 6.0；5.6 系在 Azure 仍 GA 至 2028-01-11。
- 影响：GPT-5 代 API 用户 12/11 硬断；Evals 官方外移到 Promptfoo 属治理级变化。
- URL：https://developers.openai.com/api/docs/deprecations
- 新事实：GPT-5/o3 整代下架执行 + 11/30 基础设施关停 + 12/15 微调提前关闸。

**候选 3｜Azure/Foundry 退役时刻表：11/19 o 系 7 模型已执行；11/30 Claude Sonnet 4.5 下架；12/09 Mistral 系到期；12/15 DeepSeek-V4-Pro-0813 到期｜官方**
- 11/19 退役 o1/o1-pro/o3/o3-deep-research/o3-mini/o3-pro/o4-mini（替换 gpt-5.6-sol/terra）；11/30 claude-sonnet-4-5 → claude-sonnet-5-5；12/09 Ministral-3B→4b、mistral-medium-2505→3-5；12/15 DeepSeek-V4-Pro-0813（Preview）到期，V4.1-Flash-1017 Preview 至 2027-03-06；12/15 whisper/tts 到期（第三方汇总）。表内可见 gpt-6.1-terra 于 10/26 在 Azure GA；gpt-6.2-sol 截至表更新（11/24）未列名。
- 影响：Foundry 把第三方模型纳入同一退役治理；12/15 DeepSeek V4-Pro 预览下架直接影响依赖该 API 的用户。
- URL：https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule
- 新事实：逐日核实 11/19 已执行；首次给出 12/9 档具体名单（Mistral 系）与 11/30 Claude Sonnet 4.5 下架。

**候选 4｜Anthropic：Claude Fable 5.2 与 Claude Mythos 5.2 发布（11/09）｜官方+作者报告（日期佐证存疑）**
- 官方定位 "our most capable models for daunting technical work…coding, finance, and the sciences"；newsroom 还列与 OpenAI 的密码学联合声明（后量子标准，未标日期）及 12/11 Jared Kaplan 预训练 loss 曲线视频。Haiku 5.5 之后无新定价动作；新模型线 Fable/Mythos 双旗舰（叙事中无 Opus 6）。注意：官方 newsroom 顶部 12/11 时间戳归属存疑，11/09 日期来自第三方引用（felloai），需在页面标注口径。
- 影响：Anthropic 旗舰线改名扩容（Fable/Mythos 并行）。
- URL：https://www.anthropic.com/claude-fable-and-mythos-5-2 ；https://www.anthropic.com/news
- 新事实：Haiku 5.5 之后 Anthropic 首个新旗舰事件 + Anthropic×OpenAI 密码学联合声明。

**候选 5｜Qwen：Qwen4-Max 闭源旗舰约 11 月中亮相（报道级），Qwen4-35B-A3B 开放权重 12/04 发布｜官方+媒体**
- Qwen4-35B-A3B：MoE 35B 总参、每 token 约 3-3.8B 激活、另约 20B 常见词序列查表（合计约 57B）；Apache 2.0 可商用；文本/图像/视频输入，1M 上下文；官方 DeepSWE 61.8（高于 Qwen3.8-Flash-Next 58.7）；Artificial Analysis 列同规模 17 个开放权重模型第一；Unsloth 把查表留 SSD 后 18GB 内存可跑 3bit。Qwen4-Max 专有旗舰未开源。
- 影响：Qwen4 系落地开源端点，1M 上下文 + 多模态 + Apache 2.0 在小尺寸档罕见。
- URL：https://www.notebookcheck-cn.com/Qwen4-AI-18-GB.1469091.0.html
- 新事实：Qwen4 开放权重首模型确切日期（12/04）、参数结构与许可证。

**候选 6｜DeepSeek：V4.1-Pro 仍缺席（第 87 天）；11/13 上线"全家桶"对话能力 API（Messages/Responses 端点）｜官方**
- `deepseek-flash` 在 Messages、Responses 与 Chat Completions 三接口下新增服务端联网搜索（含思考中搜索）、文件输入（PDF/Office/图片）、读链接、安全审核；Search/Fetch/OCR/ASR/TTS 可独立调用。更新日志 11/13 后无条目——V4.1-Pro 自 9 月起未上架；Azure 旁证 V4-Pro-0813 Preview 12/15 退役、V4.1-Flash-1017 Preview 至 2027-03-06。
- 影响：DeepSeek API 面从补全式转向对话式全栈（对标 Responses/Messages 生态）；旗舰持续跳票。
- URL：https://api-docs.deepseek.com/zh-cn/updates/
- 新事实：10/17 快照之后第一条官方增量（11/13 全家桶 API）+ V4.1-Pro 缺席确认。

## 版本 bump / 通道治理（单独标注）

- Codex：latest 0.177.1（12/11 GitHub+npm 同日）；自 10/23 的 0.164.0 起 7 周走完 13 个 minor，周更维持，无 LTS/新通道。
- Claude Code：stable=2.1.332（11/24）、latest=2.1.341（12/09）、next=2.1.346（12/11）；latest 近乎日更，但 stable 指针自 11/24 冻结 18 天——与此前"周更 stable"节奏出现结构性滞后（未见官方说明）。
- pi：v1.9.1（12/10 stable）；1.4.0 后 1.5.0→1.6.0→1.7.0→1.8.0→1.9.0 每周一个 minor，无 LTS。
- DeepSeek Harness：仍未 GA。npm latest=0.2.2-rc.5（11/18），0.2.3-alpha.1–4（11/22–12/05），0.3.0-alpha.1 于 12/11 开线；GitHub releases/latest 404（从未有非预发布）。

## 安静/空档期

- MiniMax：M3.1 Flash 后无新模型；已上市（00100.HK），11–12 月主线是资本动作。安静。
- 智谱 GLM：上期"万亿参数暗示"的实际落点是 **GLM-5 于 10/18 正式发布（上期遗漏的空档事件，窗口开始前 8 天）**：744B 总参/40B 激活、预训练 28.5T tokens、DSA 稀疏注意力、自研 slime 异步 RL 基建；SWE-bench Verified 77.8、Terminal-Bench 2.0 56.2 开源最高，对标 Claude Opus 4.5（80.9）；未出现 GLM-5.4/5.5 命名，744B 未到万亿。URL：https://ai.gitcode.com/zai-org/GLM-5
- Gemini Flash 线 11–12 月无新动作；GPT-6.2-sol 未出现在 Azure Foundry 时刻表（11/24 更新）。
