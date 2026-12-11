# 2026-12-12 deepseek-radar 桶侦察报告

窗口 2026-10-26 → 12-12，重点 12/09–12/12。anysearch 7 次（batch_search 3、extract 3、search 1）；GitHub 只读 API 若干；内置搜索 0 次。

## 候选

**候选 1｜SGLang 官方博客逐点对标 DeepInfer：官方基准上追平并补齐缺失三件套｜2026-10-24（窗口起点前 2 天，注明）｜社区一手（LMSYS/SGLang 团队官方博客，同硬件复测）**
- 用 DeepInfer 自家基准、同硬件、DeepInfer@774ce24 对比——prefill 4×GB300/4×B300 最高 1.04×；decode 64×GB300（EP64、16–256 req/GPU）步时长缩短 1.1–7.4%，其余点位差 <1%。已进 SGLang main 的官方栈组件：Mega 系列（MegaAttention/MegaMoE/MegaGate/Mega-mHC）、DSpark 投机解码、SWA bounded replay（128-token 后缀）、双 Engram 放置（host 表/NVLink peer shards）；并补齐 DeepInfer README 自认不含的 KV cache 系统（Linker→3FS/Mooncake）、PD 分离（Mooncake/NIXL/MORI）、副本负载均衡。
- 影响：直接改写"要跑 V4.1-Flash 该用什么引擎"的部署答案——第三方栈在官方基准上打平官方引擎且是完整 serving 系统。
- URL：https://lmsys.org/blog/2026-10-24-dsv41-deepinfer/
- 新事实：dedup 只记了 DeepInfer"不含 KV/PD/负载均衡"与官方基准数字；本条是第三方对同一基准的量化对标与缺口闭环声明。

**候选 2｜《DeepSeek AI 系统性风险管理政策摘要》12/3 上线、12/4 凌晨撤下：开源改为三级门槛｜官方文件（经转述，官网已撤，原文需存档件核验）**
- L1（低于当前最强开源模型）常规评估后可开权重；L2（达到/超过最强开源、未到前沿）需红线分析、风险缓解、无护栏评测与专项审批；L3（达到/超过全球前沿）安全余量不足则禁止公开权重；L2 以上权重开放需伦理委员会审批；同一模型的 API 在线服务与权重开放分开评估；聚焦网络攻击、生化、有害操纵、失控四类风险。海外博主 Zane 12/4 披露撤回。
- 影响：开源承诺从"能力优先"转向条件式；边界收窄恰落在未来旗舰（V5）可能所处 L3 档——发布形态（API-only vs 带权重）成为最关键观察变量。
- URL：https://news.qq.com/rain/a/20261203A0FL5300 ；https://www.aitop100.cn/infomation/details/35104.html
- 新事实：该政策的存在及其"发布即撤回"此前均未报道。

**候选 3｜dsh-superagent-prototype 开源（10/31 建仓）：官方栈从交互式 Coding Agent 伸向"全队自主 Agent"｜官方仓库（自述 research prototype）**
- 截至 12-12 星标 25,421；定位 "per-repo proactive coding agent，打包成 DeepSeek Harness bundle"，监听 GitHub（可选飞书），被授权后自动开 work item、独立会话与目录干活、回到原会话以 PR 回答，Web 面板只把"需要人"的事项留给人；README 明确与内部版本及文章所述不完全一致。配套文章《Exploring Super-agent Design: Towards a More Autonomous Agent System》（知乎 11-01、英译 11-13）。
- 影响：Harness "Everything is a Plugin" 之外补上自主执行层原型。
- URL：https://github.com/deepseek-ai/dsh-superagent-prototype
- 新事实：该新仓库与配套架构文未入册。

**候选 4｜Harness 0.2.2-rc.5 → 0.3.0-alpha.1 功能级增量：官方客户端把 11/13 API 面+自有搜索吃进默认路径｜官方 release notes**
- rc.5（11/18）DeepSeek 模型走服务端搜索且不按次收费，非 DeepSeek 模型默认接 DeepSeek Search API；alpha.1（11/22）Linear/Notion/腾讯文档/飞书/企业微信/腾讯会议/钉钉官方连接器、MCP OAuth 自动刷新、Git 仓库插件源、GitHub PR 集中审阅、远程登录设备配对；alpha.3（11/28）云端 ASR 语音输入、TTS 朗读、Office 桌面原生预览、IM 插件；alpha.4（12/5）会话续跑插件、Telegram 适配器、扫码绑定机器人；0.3.0-alpha.1（12/11）导入已登录 DeepSeek 账号会话+聊天模式、远程连接设备管理。
- 影响：第三方模型在官方客户端里也默认走 DeepSeek 自有搜索 API；全家桶 API 从开发者面下沉为客户端默认体验。
- URL：https://github.com/deepseek-ai/deepseek-harness/releases
- 新事实：版本行已由 models-agents 报；功能级内容首次入册。

**候选 5｜V4.2/V5 传闻周期与官方否认 + 训练侧昇腾信号；V4.1-Pro 缺位顺延｜传闻（含官方否认）**
- 12/6 合作 API 平台 CommandCode 发帖 "V5 or V4.2" 引发热议；12/7 DSH 负责人崔添翼群内否认"假新闻"；12/8 二轮传闻"新 Flash 降价 50%"（输入 $0.15/输出 $0.6——恰为现行闲时价，可信度低）、参数规模 2 万亿→未来 8 万亿（可溯源至 9 月 The Information 报道的梁文锋投资人演讲）；官方文档曾现 "V5" 占位符。训练侧：11/3 科创板日报（产业链人士）称 V5 计划首次基于昇腾芯片做预训练；同步消息称 DeepSeek 最早 Q4 拿到新一批华为训练芯片（950DT Q4、960DT 排 2027）。截至 12/12 官方定价页仅 deepseek-flash（V4.1-Flash-1017）与 deepseek-v4-pro（V4-Pro-0813），V4.1-Pro 未上架（第 ~94 天）。
- 影响：与候选 2 的 L2/L3 政策互为映照——下一代模型发布形态与训练算力路线是 Q1 前最大变量。
- URL：https://tech.ifeng.com/c/8yfS1SLR1iQ ；https://api-docs.deepseek.com/zh-cn/quick_start/pricing/
- 新事实：官方否认 + 政策撤回 + 命名占位符为新增；V4.1-Pro 缺位仅作状态顺延。

**候选 6｜DeepInfer 主库功能增量：eval/rollout 打分进主库，昇腾产线持续修复｜12-01 → 12-10｜官方仓库一手**
- 12/10 "chore(eval): answer extraction and rollout scoring (#397)"——评测答案抽取与 rollout 打分合入主库，部署框架向 RL/评测 rollout 引擎扩展（与 SGLang "verified RL rollout backend" 定位正面相遇）；12/10 docs 修正部署 Q&A 异步调度顺序；12/2 修复 NPU task queue 初始化期间禁用问题（昇腾产线）；12/1 runtime/依赖更新。同期内核栈：FlashMLA 11/26 为昇腾加 Fused Kernel 与 head128、12/2 修 Ascend sparse prefill topk_length=0；DeepJIT（xPU 内核 JIT，9 月建仓）12/5 push。
- 影响：DeepInfer 边界不止 serving——官方把生产引擎同时当 rollout/评测底座建设。
- URL：https://github.com/deepseek-ai/DeepInfer/commits
- 新事实：commit 级功能均为增量。

## 安静/状态确认

- API 更新日志最后 entry 仍为 11/13；其后无新快照、无定价变动。官网 News 最新仍 9/10 V4.1-Flash。
- 定价页（12/12 核验）：deepseek-flash 1M 上下文/输出上限 384K，缓存命中闲时 0.02 元/高峰 0.04 元、未命中 1/2 元，输出 4/8 元，并发 2500；deepseek-v4-pro 并发 500，输出闲时 13.5/高峰 27 元。V4.1-Pro 未出现。
- 无 V4.2/V4.1-Pro 权重、无新模型仓库；3FS、dsh-libreoffice-kit 维护级；chat-demo（11/12 建仓，5.7k 星）为全家桶配套演示，不单列。
- 背景（注脚）：OpenRouter 11/23–29 周 V4.1-Flash-1017 约 100T tokens、周环比 +54%，超其后 9 名合计。
