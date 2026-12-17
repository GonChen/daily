# 2026-12-18 models-agents 桶侦察报告

窗口 2026-12-13 → 12-18，重点 12/15–18。anysearch 9 次（search 2、batch_search 2、extract 5；aistudio whats-new 抓取失败改用同族 changelog）；npm/GitHub/Azure 官方页只读 curl；内置搜索 0 次。总体判断：不安静，但属"执行周"而非"发布周"；EvalMap 截至 12/17 判定下周 0 在途发布预期。

## 候选

**候选 1｜Gemini Argon→Carbon 自动路由 12/15 按日执行，同日发布 Gemini Decision 2｜12/15-16｜官方更新日志**
- changelog 明确 "Effective December 15, 2026"：`gemini-4-argon` 已废弃，存量项目请求自动路由至 `gemini-4-carbon` 并按 Carbon 费率计费（Carbon 12/1 起 $4/$20）；新项目无法调用 argon。迁出选项：改模型串为 carbon，或用 `gemini-4-neon` 换更低延迟。同页 12/15 还发布 `gemini-decision-2`（Decisions API v1beta）；12/16 发布 Gemini Live 1 GA（70+ 语言、2000+ 预置音色）与 Live Duplex 1（全双工语音 + 1 FPS 摄像头/屏幕视频，WebRTC/WebSocket）。
- 影响：仍传 argon 的存量项目在不知情下已按更高费率计费——迁移现实即"账单已变"。
- URL：https://ai.google.dev/gemini-api/docs/changelog
- 新事实：路由从预告变已执行，确认按 Carbon 费率、新项目封死、neon 替代项与同日 Decision 2 发布。

**候选 2｜OpenAI 12/15 微调关闸执行，比原计划提前约 3 周，任务历史同步清空｜12/15｜官方弃用页**
- self-serve 微调 API 与 dashboard Fine-tuning 标签页于 December 15, 2026 关闭，"ahead of the original January 6, 2027 cutoff"；微调模型推理仍可用至基座关停；**"Job history is no longer available"**——只能凭已保存 file ID 下载训练/验证/结果文件。
- 影响：未提前导出 job 元数据的团队无法追溯训练配置；文件 ID 是唯一遗产通道。
- URL：https://developers.openai.com/api/docs/deprecations
- 新事实：执行提前至 12/15 + 任务历史即刻清空。

**候选 3｜Azure 12/15 到期档核查：只有 DeepSeek-V4-Pro-0813 按期退役且无指定替身；whisper/tts 并非 12/15｜12/15（页面更新 12/16）｜官方退役表**
- Foundry 退役表：DeepSeek-V4-Pro-0813（Preview）Retirement 2026-12-15，Replacement 列 "—"（无自动升级目标）；whisper 001 退役 2027-02-26、tts 001 与 tts-hd 001 为 2027-01-20（替换：Azure TTS、gpt-transcribe、MAI-Transcribe-2.5 等）——纠正上期"whisper/tts 12/15"认知。DeepSeek-V4.1-Flash-1017（Preview）退役 2027-03-06；且 DeepSeek 官方 API 12/14 已把 flash 别名切到 1214 版，Azure 快照落后一代。
- 影响：押注 V4-Pro-0813 的 Azure 客户无人接盘，需自选迁移目标。
- URL：https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule
- 新事实：12/15 档实为 DeepSeek 单项+无替身；whisper/tts 实为 2027-01-20/02-26。

**候选 4｜DeepSeek-V4.1-Flash-1214 上线（12/14）：首次官宣 NVIDIA + 昇腾 950DT 联合训练，V4.1-Pro 仍无日期｜12/14｜官方更新日志**
- V4.1 Flash "jointly trained on NVIDIA and Ascend 950DT GPUs"，Web/App/API 全量生效，价格不变（`deepseek-flash` 别名）。分数：Terminal Bench 4.1 61.1、Terminal Bench Science 0.1 46.5、SWE-sweep 13.1、OSWorld V2.1 83.3（离线 82 任务子集）、THU-ResearchMath 65.7（私有集）；coding 分数用 Claude Code harness 跑出；主打并行工具调用缩短端到端时延与长程 Computer Use（支持 DeepSeek Harness/Codex/Claude Code/OpenCode）。旁证（EvalMap 12/17）：定价仍把 deepseek-v4-pro 映射到 V4-Pro-0813，"until V4.1-Pro launches" 折扣注记仍在；Polymarket 12 月内发 Pro 仅 8%。
- 影响：Pro 缺位下 Flash 成为事实旗舰迭代通道；NVIDIA/昇腾混训官方披露是供应链信号。
- URL：https://api-docs.deepseek.com/updates.md
- 新事实：1214 版本号、昇腾 950DT 联训表述与全部分数；Pro 缺席仅报增量（别名映射与赔率）。

**候选 5｜【版本 bump】Claude Code stable 冻结解除：stable=2.1.345，latest=2.1.352｜12/13-17｜npm registry**
- dist-tags：`stable: 2.1.345`（12/10 19:01Z 发布）、`latest = next: 2.1.352`（12/17 15:32Z）。stable 频道自 12/14 起连发 2.1.347→352 共 6 个版本；冻结始于 11/24 的 2.1.332，标签在本窗口内移开。
- 影响：stable 频道恢复跟进，长期钉 2.1.332 的部署可升级。
- URL：https://registry.npmjs.org/@anthropic-ai/claude-code
- 新事实："冻结 18 天"状态终结，解冻时点与版本号为新增。

**候选 6｜【版本 bump】Codex 0.178.0（0.179 缺号）+ alpha 0.180.0-alpha.3；pi v1.10.0；Harness 0.3.0 rc 密集推进｜12/15-17｜npm + GitHub releases**
- `@openai/codex` latest=0.178.0（12/15 22:19Z），0.179.0 稳定版从未上 npm，alpha 标签 0.180.0-alpha.3（12/17）。pi 最新 v1.10.0（12/11）。`@deepseek-ai/dsh` 0.3.0 线：rc.1 12/12 → rc.2 12/14 → rc.3 12/16（现 latest）→ rc.4 12/17（next），正式版未切——4 个 rc/6 天显示 0.3.0 正式版临近。
- 影响：年末 agent CLI 全线高频迭代。
- URL：https://registry.npmjs.org/@openai/codex ；https://registry.npmjs.org/@deepseek-ai/dsh
- 新事实：Codex 跳版+缺号、pi 1.10.0、Harness rc 全序列。

## 窗口内其余核实发布（一行扫）

Meta Muse Image 2 + Muse Video 2（12/16）；NVIDIA Nemotron 3.5 Decision（12/15）；Kling 4.5 Preview、PixVerse V7、Perplexity 开源 Hydra 1 Flash（12/10-17）。GPT-6.3 Astra 12/11 发布（窗口外一天，训练截止 2026-05-18）；Anthropic 窗口内无新模型。OpenAI 新披露：EU 数据驻留 fast/priority 档 GPT-5.2/5.4 将于 2027-01-11 关闭。
