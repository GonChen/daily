# 2026-12-18 community 桶侦察报告

窗口 2026-12-13 → 12-18，重点 12/15 起。anysearch 2 次 batch_search；GitHub REST/HN Algolia 只读 curl；内置搜索 0 次。总判断：年末 code freeze 期，四个仓库的上期焦点 issue 全部冻结，但 SGLang 出现一次集中安全公告爆发 + 一条钉层级新缺陷；llama.cpp 上期 issue 逆势出现维护者修复 PR + 具名对照增量。HN ≥40 分相关故事 0 条；Reddit 无窗口内一手帖。

## 候选

**候选 1｜SGLang #58514：hisparse KV-cache 内核按 USE_ROCM 宏锁定 WARP_SIZE=64，RDNA（32-lane）上两 token 分到同一槽位｜12/15｜社区一手/作者报告**
- RX 9060 XT（gfx1200，warp_size=32）、torch 2.14.1+rocm7.2、HIP 7.2.53211、main c768541c5；自带 test_hisparse.py 复现 4 failed/24 passed/2 skipped；唯一性断言 `len(set(locs))==len(locs)` 实测 32==50（请求 50 token 仅返回 32 个不同槽位）；代码层 `#ifdef USE_ROCM → WARP_SIZE=64` 且 ops 层只查 is_arch_support_pdl()，无架构门控。
- 影响：静默正确性损坏（token 数据互相覆盖），波及消费级 RDNA 而非仅 MI355。
- URL：https://github.com/sgl-project/sglang/issues/58514
- 新事实：首个被钉到"用平台宏当架构代理"这一编译期层的 RDNA 静默数据损坏，带 CI 级复现。

**候选 2｜llama.cpp #33761 + 新开 PR #34629：HIP FA MHA 分派缺口修复落地与"阈值随工具链漂移"对照｜12/13 与 12/16｜作者报告+维护者**
- pcc0x 12/13 开 PR #34629（RDNA3/RDNA4 无 GQA masked attention 用 mma FA kernel，2 文件，仍 open），采用 RDNA4 全 head size 下限 48（两组独立扫描一致）。fox5611 12/16 对照：ROCm 7.2.1+clang 22 vs ROCm 7.1.0+clang 21.1.8；同工具链下两卡差 <2%；ROCm 7.2.1 上 MMA head size 128、nb=16/32 仍负增益 0.85×/0.88×；小 batch 回退横跨 3 数据集 × 2 工具链 × 2 卡，全在 ROCm 7.x；并向维护者质疑跳过阈值是否随工具链变化。code freeze 期 PR 未合并。
- 影响：HIP FA 分派启发式是否该由编译器版本决定成为正式议题；剩余不一致钉到 clang 版本层。
- URL：https://github.com/ggml-org/llama.cpp/issues/33761 ；https://github.com/ggml-org/llama.cpp/pull/34629
- 新事实：维护者修复 PR（下限 48）+ 具名对照把剩余不一致钉到工具链层。

**候选 3｜SGLang 三天内集中发布 10 条安全公告（7 critical）：pickle 反序列化 RCE 家族横跨 ZMQ/多进程面｜12/14 → 12/16｜官方 security advisories**
- 7 critical：GHSA-fpcf（SafeUnpickler 允许清单绕过 RCE，CVE-2026-15969，patched 0.5.21）、GHSA-xmq5（EPD encoder ZMQ pickle RCE，CVE-2026-3060，0.5.21）、GHSA-3cp7（Diffusion ZMQ broker pickle，CVE-2026-3059，0.5.10）、GHSA-f86f（通配 --host 无鉴权 pickle socket，CVE-2026-7301，0.5.22）、GHSA-f4vj（torch.load .tar 回退 RCE，CVE-2026-15976，0.5.23）、GHSA-fm7p（DiffusionServer 前端 pickle 帧，CVE-2026-93088，1.0.0）、GHSA-6c2x（用户可控 RIFE checkpoint RCE，CVE-2026-126021，0.5.23）；GHSA-cpqq（分布式 weight-transfer 无鉴权权重窃取/篡改，CVE-2026-15978，1.0.0）；另 2 high：/load_lora_adapter_from_tensors 缺 admin key（CVE-2026-127222，0.5.22）、/server_info 泄露 API key（CVE-2026-15977，1.0.0）。注意：CVE 记录页标 2026-07-30、CERT 早有条目，窗口内是 repo 侧集中补发；Devin 威胁页（CVSS 9.8）12/15 跟进。
- 影响：运行多进程/EPD/PD/diffusion 服务的部署需立即核对版本 ≥ 各自 patched；共同根因模式是"pickle 反序列化跨越进程/网络边界"。
- URL：https://github.com/sgl-project/sglang/security/advisories
- 新事实：上期安全桶只有 vLLM 八条 GHSA；本期首次覆盖 SGLang 批量公告（7 critical）。

**候选 4｜vLLM #74051：Qwen4-35B-A3B FP8 开 MTP 后 temperature=0 的 greedy 输出翻转｜12/13｜作者报告（受控实验）**
- RTX PRO 6000 Blackwell 96GB；官方 FP8 权重 revision 固定 4d35041fcd017a…；镜像 digest 固定 sha256:63a160da…；max_model_len 262144、temperature 0、thinking off；对照组：spec 关闭→正常复述，spec 开启→把 "token" 当凭证拒答；作者明确与 QwenLM/Qwen4#29 的虚假补全声明分开。
- 影响：把 #72719（DCP=2×MTP NaN）家族扩展为"仅 MTP 即可翻转 greedy 语义"——MTP 本身是正确性风险面。
- URL：https://github.com/vllm-project/vllm/issues/74051
- 新事实：上期 MTP 正确性问题都依赖 DCP 共现；本期给出单因素（仅 MTP、FP8、固定 digest）翻转对照。

**候选 5｜必查项收缩确认 + #72719 正文核实｜官方**
- (a) vLLM #66699 最后活动 12/11、主票 #73477 最后 12/11——窗口内无周 KVV 首批报告；ROCm MXFP4 残差未复现。(b) vLLM 12-08 全部 10 条 medium GHSA（含 MediaDecodedBudget 两条）patched 均 0.35.0，且 v0.35.0 与公告同日（12/08）发布——修复已随版，状态可结。(c) SGLang #49336（最后 11/17）与 #47481（最后 11/16）窗口内冻结。(d) #72719 正文核实：8×H200、PyTorch 2.14.0+cu132；单因素臂 C1（DCP=2+MTP）13/192 结构化 500、`VLLM_COMPUTE_NANS_IN_LOGITS=1` 计 corrupted_requests_total=145（另一次 340），C4（DCP=1）0/192 且 corrupted=0；纯文本全 200；NaN 源 = DCP=2 ∧ MTP，结构化输出只是让 NaN 显形；仍 open。
- 新事实：#72719 从"仅标题"升级为已核正文（单因素对照数字齐备，坐实 DCP×MTP 合取为 NaN 必要条件）。

**候选 6（轻量）｜llama.cpp #34700：GB10/DGX Spark 默认 CPU 构建静默丢失 dotprod/i8mm 内核｜12/14｜社区一手**
- Ubuntu 24.04 + gcc-13 下 cmake ARM 特性探测全部失败；GGML_NATIVE=ON 时 GGML_CPU_ARM_ARCH 被忽略；新 DGX Spark 用户拿到无 i8mm 加速的"能跑但慢"二进制且无警告。
- 新事实：失效钉到构建系统探测层；年末新硬件首发构建陷阱（标题级核实）。
- URL：https://github.com/ggml-org/llama.cpp/issues/34700

## 无增量声明

Ollama 窗口内均为低热度小缺陷（#20598/#20594），不立目；HN/Reddit 无窗口内一手帖。
