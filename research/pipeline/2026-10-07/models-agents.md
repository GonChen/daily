# 2026-10-07 models-agents 桶候选

## 1. DeepSeek：旧模型名"退役但仍服务"契约明文化；V4 Pro 下线政策公开反转条款入档；V4.1 Pro 仍未上架
- 日期：10/7 实抓（官方 updates 页最新仍为 9/10）｜类型：官方文档实抓
- 事实：定价页仅两模型：`deepseek-flash`（=V4.1-Flash）与 `deepseek-v4-pro`（=V4-Pro-0813）。脚注明文：旧名 `deepseek-v4-flash`/`-vision-exp` 已退役，请求由 V4.1-Flash 接管并按 Flash 价计费。9/10 公告的"9/14 起 v4-pro 全部路由 Flash 计费"同条目已加修订："为响应广大用户需求，9/14 之后继续提供 V4 Pro API、计费方式保持不变"。峰谷规则明文化：闲时=高峰半价，高峰=UTC 周一至周五 01:00–04:00 与 06:00–10:00（剔除中国法定假日）；Flash 峰/谷：缓存命中 $0.006/$0.003、未命中 $0.3/$0.15、输出 $1.2/$0.6；Pro：$0.044/$0.022、$1.32/$0.66、$3.96/$1.98；并发 2500/500；Vision 仅 Flash。V4.1 Pro 未上架。
- 影响：钉旧模型名的调用不断但被静默换模型+换价——按模型名做成本核算必须改用新名；V4 Pro 续命使 Pro 用户暂不需迁移；峰谷价差 50% 可调度套利。
- 来源：https://api-docs.deepseek.com/quick_start/pricing ；https://api-docs.deepseek.com/zh-cn/updates
- 新事实：旧模型名"退役仍按新模型计费"的契约首次在定价页成文 + V4 Pro 反转条款入档。

## 2. Google：`antigravity-preview-05-2026` 于 10/5 硬关停；Gemini 4 Argon 分级放行中、10/6 仍未 GA
- 日期：10/5 关停生效；Argon 公告 9/30｜类型：官方文档 + 报道
- 事实：Gemini API 模型页标注 `antigravity-preview-05-2026` 已 deprecated、10/5 关停，须迁移 `antigravity-preview-09-2026`（托管式通用 agent，隔离 Linux 沙箱）。Gemini 4 Argon（DeepSWE v1.1 77.9%，高于 GPT-6 Astra/Fable 5.1/Opus 5.5）9/30 起三级灰度：先 Fairwind 计划网络防御者与部分政府客户，GA 先付费 API 与 AI Ultra；限时价 $2/M 输入、$10/M 输出、缓存输入 95% 折扣、输出上限 1M。Ars 10/6 稿仍称"你还用不上"。
- 影响：钉死 05-2026 模型 ID 的自动化 10/5 起直接 4xx，preview ID 不是稳定接口；Argon 的"先公布定价与灰度顺序、后开放"是新的发布契约形态。
- 来源：https://ai.google.dev/gemini-api/docs/models/antigravity-preview-05-2026 ；https://arstechnica.com/google/2026/09/google-announces-gemini-4-argon-ai-model-but-you-cant-use-it-yet/
- 新事实：窗口内新事实是 preview 模型 ID 硬下线（带迁移指令）与 Argon 未开放状态。

## 3. pi（已迁 earendil-works/pi）：1.0 后窗口内三连发，模型/采样/工具选择全面显式化
- 日期：v1.0.2（10/4）、v1.0.3（10/5）、v1.0.4（10/5）｜类型：官方 release（GitHub API 核验）
- 事实：仓库 badlogic/pi-mono 301 迁移至 earendil-works/pi（最后推送 10/6）。v1.0.2 新增 `samplingParamsByThinkingLevel`（models.json 按 thinking 档位设 temperature/top_p，任意 OpenAI 兼容 API）；v1.0.3 新增 Azure Foundry 接入，首个示例即 `azure/deepseek-v4-pro`；v1.0.4 新增 `--tools`/`--exclude-tools` 通配与 `--no-mcp`。
- 影响：models.json + thinking 档位采样让"用哪个模型、什么档位"可版本化配置；与 DeepSeek 峰谷价组合可按档位定时切换；工具通配利于最小权限。
- 来源：https://github.com/earendil-works/pi/releases
- 新事实：pi 达 1.0 并换 org；模型选择权做成显式配置项；deepseek-v4-pro 进 Azure Foundry 生态。

## 4. Claude Code：10/03–10/06 连发 4 版（2.1.289→2.1.292），`stable` 通道钉在 2.1.285
- 日期：10/3–10/6｜类型：npm registry + changelog 核验
- 事实：npm 实抓 2.1.289（10/3）、2.1.290（10/5）、2.1.291（10/6）、2.1.292（10/6）；dist-tags：latest/next=2.1.292，**stable=2.1.285（9/29）**。官方 changelog 目前只写到 2.1.289（插件市场/模块解析修复；VSCode 端回退了 2.1.288 对 `claude auth status` 的改动）；2.1.290–292 已上 npm 但 changelog 未收录。
- 影响：`stable` 独立 dist-tag 让无人值守/企业部署有官方钉版通道；changelog 滞后于 npm 意味着钉 latest 需自行读 diff。
- 来源：https://registry.npmjs.org/@anthropic-ai/claude-code ；https://code.claude.com/docs/en/changelog
- 新事实：`stable` 通道与 `latest` 正式分叉（相差 7 个小版本），版本钉住成为官方契约。

## 5. Codex：stable 出 0.160.1（10/5），alpha 推进到 0.162.0-alpha.17
- 类型：npm + GitHub 核验｜事实：npm latest=0.160.1（10/5，唯一内容是把 Windows 远程 stdio MCP 服务器的 SYSTEMROOT/TEMP/TMP 环境变量保留修复 backport，PR #51121）；alpha 通道 10/4–10/6 连发 0.162.0-alpha.12→alpha.17；0.161/0.162 正式版未发。
- 来源：https://registry.npmjs.org/@openai/codex ；https://github.com/openai/codex/releases
- 新事实：stable 仅纯 backport 补丁，无模型/定价语义变化。

## 核查清单（窗口内无变化）
Cursor（changelog 最新仍 9/23）、智谱/GLM（GLM-5.3 后无新；GLM-5.5 仅为预测）、Kimi（K3.1 未上线；存量报道为 9/24/9/28 二手）、Qwen（无）、OpenAI 官网（DevDay 后无新公告页）。anysearch extract 对 ai.google.dev 两次返回空，该条信息取自检索摘要（页面 24h 内更新），全文未逐字核验。
