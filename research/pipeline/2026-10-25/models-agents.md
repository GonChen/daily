# 2026-10-25 models-agents 桶候选

## 1. OpenAI 退役治理进入执行期：10/23 大限已执行，同批追加第二波（GPT-4o/4.1 系 2027-01-14）
- 日期：执行 10/23；新通知 10/14（另有 10/1 通知）｜类型：官方公告（deprecations 页实抓）
- 事实：官方页"Past deprecations"确认 10/23 关停已执行：gpt-4o-2024-05-13、gpt-4 全系/o1/o1-pro（→gpt-5.6-sol，pro 需 reasoning.mode: pro）、o4-mini（→gpt-5.6-terra）、gpt-3.5-turbo（→terra）、gpt-4.1-nano（→luna）、gpt-image-1（→gpt-image-2.5）。10/14 新增 GPT-4 系退役通知：gpt-4o(08-06/11-20)、gpt-4o-mini、gpt-4.1、gpt-4.1-mini 于 **2027-01-14** 关停，统一替换目标 **gpt-6-luna**；另 10/1 通知 gpt-5.3-codex/5.1/5.4-nano 2027-04-01 关停（→gpt-6-sol/luna）。GPT-5.5 已于 10/14 从消费计划全量迁 GPT-6 Astra（社区有质量抱怨帖）。Azure 平台日期不同（11/19、12/9）。
- 影响：仍在跑 4o/4.1 系的生产代码只剩 90 天；迁移基准直接对 gpt-6-luna 做，避免二次迁移。
- 来源：https://developers.openai.com/api/docs/deprecations
- 新事实：10/23 执行确认（官方页移入 Past 段）+ 第二波退役通知与 GPT-6 系替换目标。

## 2. Gemini 4 Argon 正式 GA（10/13）：介绍价 $2/$10，12/1 起 $4/$20
- 类型：官方发布｜事实：release notes 将 gemini-4-argon 标记 GA；AI Studio 付费层 + Vertex 开放。定价 $2/M 输入、$10/M 输出，**12/1 起恢复 $4/$20**。此前 10/5 antigravity-preview-05-2026 硬关停的迁移终点即此。
- 影响：预算按 12/1 后翻倍价规划；成本敏感批处理建议 11 月内跑量。
- 来源：https://cloud.google.com/blog/products/ai-machine-learning/gemini-4-argon-available-on-google-cloud
- 新事实：从"未 GA"到正式商用 + 明确涨价时间表。

## 3. Claude Haiku 5.5 发布（10/7，窗口前一天）：$0.10/$0.50，较上代最高降 75-90%
- 类型：官方发布｜事实：Anthropic 发 Haiku 5.5（Haiku 4.5 后一年首个），定价 $0.10/M 输入、$0.50/M 输出（≤100K 上下文），四家云同步。现役旗舰价：Opus 5.5 $4/$20、Sonnet 5.5 $2/$10。
- 影响：高吞吐分类/抽取成本基线大幅下移；Sonnet 4.5 退役后的承接位明确；小模型价格战延伸到 Haiku 档。
- 来源：https://www.activepieces.com/blog/claude-haiku-55-api-pricing-rates-and-costs-for-2026
- 新事实：Haiku 5.5 及定价为断档期遗漏的首发。

## 4. DeepSeek 实抓（10/25）：V4.1-Flash-1017 快照接管 flash 线、旧名退役；V4.1-Pro 未上线；Harness 0.2.0 被跳过
- 类型：官方文档/npm 实抓｜事实：api-docs 模型列表仅 `deepseek-flash`（由 DeepSeek-V4.1-Flash-1017 服务）与 `deepseek-v4-pro`；旧名退役、仍受理并按 Flash 价计费；Pro 线无 4.1 版本。Harness npm latest 0.2.1-rc.2（10/17）、next 0.2.1-rc.3（10/23）；0.2.0 从未 GA（0.2.0-rc.2 后直接进 0.2.1 线），官方仍称 developer preview。
- 影响：引用旧名的部署无需改代码但行为已换模型，回归基线应按 1017 快照重建；等 0.2.0 GA 的团队改盯 0.2.1-rc 线。
- 来源：https://api-docs.deepseek.com/news/ ；https://registry.npmjs.org/@deepseek-ai/dsh
- 新事实：动的是 Flash 线（新快照 + 旧名退役）而非 Pro 上线；0.2.0 版本号被跳过。

## 5. coding agent 工具链集体滚动：Codex 三周三个 stable，Claude Code stable 分叉解除
- 日期：10/8-10/23｜类型：registry 实抓｜事实：Codex stable 连发 0.162.0（10/8）→0.163.0（10/15）→0.164.0（10/23，latest），alpha 0.165.0-alpha.1——转入约每周一个 stable 的节奏。Claude Code latest 2.1.310（10/23）、stable 2.1.308（10/22），此前 stable=2.1.285 的分叉收窄到 2 个版本。pi 1.0.0 GA（10/1）→1.4.0（10/21）。Cursor 10/16 Cloud Agent Canvases + Environments API beta（300 仓库、加载快 5 倍）、10/13 Origin App Marketplace 开放。
- 影响：锁 stable 的 Codex 用户从 0.160.x 直接跳 0.164.0（跨 4 个 minor）；Claude Code 分叉冻结解除。
- 来源：https://registry.npmjs.org/@openai/codex ；https://registry.npmjs.org/@anthropic-ai/claude-code ；https://cursor.com/changelog
- 新事实：stable 节奏 weekly 化 + 分叉解除 + pi GA + Cursor 新功能。

## 核查清单
Qwen4 未发布（10/23 仍无，预测市场 83% 于 11/1 前）；Kimi/智谱窗口内无新旗舰实锤；GLM-5.4/5.5 万亿参数口径为报道级暗示（见 china-industry 桶）。
