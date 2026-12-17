# 2026-12-18 deepseek-radar 桶侦察报告

窗口 2026-12-13 → 12-18。anysearch 4 次；GitHub API/HF API 只读 curl；内置搜索 0 次。总判断：政策撤回后官方栈第一笔实质动作是「1214 快照 + Harness CUA 同步交付」，关键增量是**开放权重线未被砍掉**（MIT 许可），与撤回前"收紧开源"叙事相反。窗口内无新仓库、无 V5 可核验信号。

## 候选

**候选 1｜V4.1-Flash-1214 开放权重核验：MIT 许可、非 gated，"API-only"传言被证伪｜HF 建仓 12/12 15:40Z（早于 12/14 官宣），权重最后推送 12/12 15:00Z｜官方一手+社区二手**
- gated=false、private=false、85 个 safetensors 文件（tags 含 fp8/8-bit、image-text-to-text、license:mit、deepseek_v41）；上架 4 天 66,827 下载 / 3,560 赞；官方 changelog 明文 "API calling method and pricing remain unchanged"。
- 影响：三级门槛政策撤回后首个模型动作保留完整开源发布，直接反驳 12/15 ainvest「无下载链接、仅 API」报道；权重仓库比官宣早约两天，节奏为"先建仓后官宣"。
- URL：https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 ；反方报道：https://www.ainvest.com/news/deepseeks-new-model-has-no-download-link-2612/
- 新事实：开源许可与权重仓库时间线、"仅 API"传言证伪为本桶增量。

**候选 2｜Harness 0.3.0-rc 功能级增量：Computer Use 首次入栈并在 48 小时内翻转为默认启用｜rc.2 12/14、rc.3 12/16（72h 内）、rc.4 12/17｜官方一手**
- rc.2：CUA 以内置插件上架（「内置插件配置」开启）+ 官方 `cua-mcp` profile 模板（`dsh --profile cua-mcp` 直接启动）+ NPM 分发的 CUA 辅助程序补签名；rc.3：CUA 插件**默认启用**，投屏预览新增虚拟指针显示操作轨迹与点击位置，附 5 项 macOS/Windows CUA 修复；rc.4：仅一项（Bash 工具省略 `description` 参数可直接执行）。
- 影响：官方桌面栈首次产品化交付 Computer Use，与 1214 模型端 CU 能力构成"模型+harness"配对发布；rc.3 默认启用说明 12/16 前后官方信心升级。
- URL：https://github.com/deepseek-ai/deepseek-harness/releases
- 新事实：rc.2 上架→rc.3 默认启用的功能级翻转与 cua-mcp 官方模板。

**候选 3｜官方公告 news261214：首次把 "recursive self-improvement" 写入标题级表述，并承认与领先闭源模型存在差距｜12/14｜官方一手**
- 公告原文 "it now rivals open-source models several times its size in overall performance, though a gap remains with leading proprietary models"；末节标题 "Building towards recursive self-improvement"，指向 kernel authoring 与 infrastructure/framework design 等"模型自训练所需能力"；changelog 披露 1214 的 coding agent 分数系 **Claude Code harness** 取得，OSWorld V2.1 用 82 任务无网官方离线子集评测；THU-ResearchMath 为清华 65 题私有集。
- 影响：政策撤回后官方口径两个新元素——路线图首次公开"递归自我改进"表述；评测口径主动承认闭源差距并披露 harness 依赖（与 12 月初 LMSYS 对标争议形成对照）。
- URL：https://api-docs.deepseek.com/news/news261214/
- 新事实："recursive self-improvement" 官方表述、承认闭源差距、分数用 Claude Code harness 取得。

**候选 4｜官方栈窗口内其余位置安静（负面结果清单）｜官方一手探针**
- org 全仓按 created_at 降序扫描无新仓库（最新仍 chat-demo 11-12、dsh-superagent-prototype 10-31，25,587 星）；org 公共事件流（最近 100 条，截至 12/17 22:05Z）全部为 Watch/Fork/Issues/PR，无 Create/Push/Release 异常；changelog 窗口内仅 12/14 一条，无新快照/定价/endpoint；HF 最新 tags 仍 deepseek_v41，无 V5 命名出现在任何可核验官方位置。
- 影响：撤回后官方选择"原地更新快照"而非新模型/新仓库；V5 传闻线无官方动作背书。
- URL：https://api.github.com/orgs/deepseek-ai/repos
- 新事实：确认"撤回后无新仓库、无 V5 官方信号"基线，防止后续传闻误报。

**候选 5（次要）｜Baseten 12/18 与 12/23 分批退役旧 V4.1 Flash 托管｜第三方提供商**
- 旧版 deepseek v4.1 Flash 于 Baseten 12-18 17:00 PT 与 12-23 17:00 PT 两批退役（通知 11/20）。
- 影响：官方 12/14 原地换快照后，第三方托管两周内清理旧权重——开源生态出现"快照滚动淘汰"节奏。
- URL：https://www.baseten.co/resources/changelog/model-api-deprecations-december-18-2026/
- 新事实：第三方托管侧旧快照退役时间表首次入册。
