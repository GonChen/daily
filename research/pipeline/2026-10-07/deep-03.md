# 2026-10-07 deep-03：模型选择权契约化

问题：本周各家用不同机制回答同一问题——"我用的是哪个模型、谁能换它、什么时候换"正在从默认行为变成明文条款。

| 厂商 | 选择权机制 | 用户可感知的条款 | 代价/约束 |
|---|---|---|---|
| DeepSeek | 定价页脚注：旧模型名退役但仍服务、由 V4.1-Flash 接管并按 Flash 价计费；V4 Pro"继续提供、计费不变"反转条款入档；峰谷半价成文（高峰=UTC 周一至五 01:00–04:00 与 06:00–10:00） | 钉旧名不断但静默换模+换价；峰谷价差 50% 可调度 | 按模型名的成本核算失效，须改用新名；V4.1 Pro 仍未上架 |
| Google | preview 模型 ID 硬关停：`antigravity-preview-05-2026` 10/5 下线，迁移 09-2026；Gemini 4 Argon 三级灰度（政府→Fairwind→付费 API），先公布限时定价后开放 | preview ID 不是稳定接口，无缓冲期直接 4xx | 钉死旧 ID 的自动化当天断；Argon 限时价 $2/$10 每 M tokens |
| Anthropic（Claude Code） | npm `stable` dist-tag（=2.1.285）与 latest（2.1.292）正式分叉 | 无人值守/企业部署有了官方钉版通道 | changelog 滞后 npm，钉 latest 需自行读 diff |
| pi | models.json 显式化模型/thinking 档位/采样参数；`--tools` 通配；Azure Foundry 接入（示例即 azure/deepseek-v4-pro） | 模型选择可版本化、可审计 | 配置维护成本转移到用户侧 |
| DeepSeek（Harness） | v0.2.1-alpha.1 引入 Claude Code Mods 兼容层（验证 Mods API 为 DSH 插件 API 子集） | 第三方 agent 插件可低成本迁入 | 仍为 pre-release，0.2.0 GA 落空 |

部署/成本含义：
1. **"钉模型名"不再是稳定策略**：DeepSeek 的静默换模与 Google 的 preview 硬关停是同一枚硬币——要么接受语义漂移（DeepSeek 旧名），要么接受硬性迁移日（Google preview）。契约化管理需要显式版本清单 + 迁移日历。
2. **峰谷价与档位选择成为一等成本杠杆**：DeepSeek 闲时半价 + pi 的 thinking 档位采样参数组合，意味着批处理任务的调度器要读价目表。
3. **钉版通道官方化**：Claude Code `stable` 分叉承认了一个现实——追 latest 的团队与企业需要不同风险档位；钉版策略应写进部署文档而非口头约定。
4. 证伪条件：若 DeepSeek 后续把旧名请求改为报错而非静默换模，条款收紧；若 Argon GA 后限时价上调超过一档，"先公布价后开放"的契约可信度下降。

来源：bucket 文件 models-agents.md、deepseek-radar.md 所列链接。
