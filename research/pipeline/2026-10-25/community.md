# 2026-10-25 community 桶候选

## 1. vLLM #63455：ROCm 上 AutoAWQ checkpoint 永远走不到 RDNA W4A16 kernel——AWQ 解码比 BF16 慢 2.5 倍
- 日期：10/24（72 小时内）｜平台/作者：GitHub issue，作者 chetan-metrum-ai（具名团队 Metrum AI）
- 事实：官方镜像 rocm/vllm:rocm10.1.0（vllm-0.29.0）、AMD Ryzen AI Max+ 395（gfx1151，RDNA 3.5 iGPU，128GB 统一内存）：Qwen2.5-7B-Instruct-AWQ 单流解码 6.75 tok/s，同模型 BF16 为 16.6 tok/s（0.41×），8 流并发 0.44–0.45×——而 AWQ 每 token 权重读取约为 BF16 的 1/3.6，理论应更快。对照组完整：同镜像 GPTQ 会打 `Using RDNAHybridW4A16LinearKernel` 日志，AWQ 无此日志；显式禁用 RDNA W4A16 kernel 对 AWQ 无影响（6.72/6.81 tok/s）→ kernel 根本未被选中；`VLL_USE_TRITON_AWQ=1` 修复大部分 prefill 差距（0.95–0.97×）但解码不变。median of 3、固定 revision、关 prefix caching。矛头：`auto_awq.py` 的 `AutoAWQConfig.get_quant_method` 只给 CPU/XPU 走新路径，ROCm 恒落 legacy `AutoAWQLinearMethod`（≥256 token 时每次 forward 全量反量化再 matmul）——近期 gfx1151 W4A16 提速 PR（#52619/#57199/#60644）对所有 AutoAWQ 格式用户不可达；compressed-tensors AWQ 反而正常。已 CC 四位 ROCm 维护者、进 vLLM AMD 项目板（Todo，无 PR）。
- 可信度：高（环境/镜像/commit pin/复现命令/对照齐全，原始数据 on request）。
- 来源：https://github.com/vllm-project/vllm/issues/63455
- 新事实：把"4-bit 反而远慢于 BF16"的矛头从 kernel/硬件层改指**量化方法分派（get_quant_method 平台路由）层**——此前 vLLM 案件无一涉及此层。

## 2. vLLM 九 CVE 批次（CVE-2026-105752–105760）归因落地：Patch the Planet（Trail of Bits + OpenAI）
- 日期：LinkedIn 帖约 10/8-11（空档期）；ToB 页面持续更新｜来源：LinkedIn（二手）+ trailofbits.com 官方页（一手）
- 事实：10/5 批次的九个 vLLM CVE 全部记在 "Patch the Planet"（Trail of Bits 与 OpenAI 联合计划，用 GPT-5-cyber 级模型代理找洞）名下。ToB 官方页确认 vLLM 在受审列表（68 个代码库），提供按项目 dashboard（全项目累计 1,995 个 issue、466 个补丁被上游合并、占 23%）。甄别注意："4 天找到 9 个漏洞"的引语出自 aiohttp 维护者，非 vLLM。
- 可信度：中（项目归属官方页证实；"九 CVE 全归 PtP"仅二手表述）。
- 来源：https://trailofbits.com/patch-the-planet/ ；dashboard：/patch-the-planet/dashboard/
- 新事实：发现方归因（AI 代理驱动的协调披露）+ 可跟踪修复裁决入口（dashboard）。

## 安静说明
HN（Algolia 全量扫 10/08-25 vLLM 相关 story）：无事故/复现帖；有 vLLM 官方博客"Humming: Fast, Flexible Kernels for Quantized Inference"（10/21 发）与 LLM-d v1.0.0（10/23）发布公告。Reddit 两轮查询未命中窗口内可核验回归帖。知乎/中文渠道无窗口内一手复现。已跟踪旧案（#29774/#29867/#30004/#60160/#57413 等）窗口内无修复合入或裁决新事实。OpenAI 10/21"coordinated-disclosure"文经核实为 PHP 漏洞、与 vLLM 无关（排除一次误报）。
