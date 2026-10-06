# 2026-10-07 deep-02：环境钉因方法论——把"环境差异"变成第一变量

问题：本周五条社区/官方证据都在回答同一个问题：出事时，第一变量是硬件、构建、开关还是拓扑？

| 案例 | 症状 | 排除链 | 第一变量 |
|---|---|---|---|
| vLLM #60174 | DFlash2 前缀缓存投毒（第 3 请求起单 token 循环） | 版本（0.29 正常）→ GPU 架构（sm_121 TP2 干净、sm_120 排除）→ TP1 路径 → fp8 KV 假设（自我纠正） | TP1 下 drafter 滑窗 KV block size 不整除主 block → backend 选择 |
| llama.cpp #29980 | 3×RTX PRO 6000 prompt 处理慢 2× | 手动 bisect 到单个 commit（#29184 MMVQ 融合），好坏构建目录对照 | 融合 PR 本身；且 llama-bench 测不出、llama-completion 才复现 |
| llama.cpp #30004 | B200 ADD/GELU 慢 38–54%（30 次中位数、抖动 <0.3%） | PDL 运行时开关（无效）→ 同 commit 改 89-virtual 构建即恢复 → H200（sm_90）复现 | 构建 arch 触发的 sm_100 专属代码路径 |
| vLLM #60160 | MI355X 高并发精度崩溃 | collect_env 全量钉死；AITER 开关 on/off 对照 | `VLLM_ROCM_USE_AITER=1` 单开关翻转结论 |
| FlashMLA pin bump（#59305，上期） | T=32768 瞬时 8.2 GiB | 公式闭合 + 恢复守卫 bit-identical | 上游内核同步静默回滚守卫 |

方法论要点：
1. **一次只动一个轴，且轴要选对**：#60174 的价值在于双轴（拓扑 × 架构）对照后还自我纠正了一次假设——钉因是迭代过程，不是单次 A/B。
2. **基准工具本身有盲区**：#29980 里 llama-bench 干净而真实负载回归 2×；性能门禁需要至少两条互不相干的工作负载形态（对应 vLLM 本周给 `vllm bench serve` 加 openai-responses 后端与每请求抢占直方图是同一方向）。
3. **"怎么编译"先于"开什么开关"**：#30004 证明同一 commit 的构建 arch 差异可以吃掉 PDL 开关的全部效果——环境采集要包含构建矩阵（构建 arch、内核库 pin、发行版镜像）。
4. **环境开关是精度变量**：#60160 的 AITER 单开关翻转 FP8 高并发精度结论——精度验收必须记录全部 ROCm/CUDA 内核库开关。
5. 证伪条件：#60160 若无第二复现或被归因于特定 collect_env 组合，收窄为个案；#30004 若被定位为 sm_100 编译器 bug 并修复，"构建 arch"结论具体化为编译器版本。本页未声称独立复现。

来源：bucket 文件 community.md、inference-systems.md 所列链接。
