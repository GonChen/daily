# deep-01：推理栈重划边界与代价标价（SGLang v1.0.0 / vLLM v0.34-0.35 / TRT-LLM 1.3.0-rc6）

## 对比表

| 引擎 | 版本 | 关键默认变化 | 量化收益（作者报告，带条件） | 标价出的代价 | Breaking |
|---|---|---|---|---|---|
| SGLang | v1.0.0（12/04） | sgl-router 0.1.0（Rust）原生 PD 路由；FA3/FlashMLA 拆独立 wheel；不支持参数拒启 | V4.1-Flash PD on GB300 agentic 多轮单卡吞吐至多 +59%；4×B300 长 shared prefix TTFT −36~49%；MI325X TP4 Qwen3-235B FP8 低并发输出翻倍以上；V4-Flash 167GB 权重 Paged Experts 1×5070 Ti +62GB RAM ≈14 tok/s | 投机解码接近 context length 时写入其他请求槽位（已修 #52926/53185/53339） | 非预发布 1.0；flash-attn-4 不再默认 |
| vLLM | v0.34.0（11/16） | extensible KV cache 默认（按 capture 后空闲显存取 size）；MRV2 唯一 runner（V1 删除）；block size 16→64 | MiniMax-M3 H200 容量 433k→672k；decode 1.95×（GB200）；TTFT 1.24–1.40× | 部分 H200 模型 c=128 TPOT +6–18%（可 `--no-enable-extensible-kv-cache` 退回） | MRV2 无回退 |
| vLLM | v0.35.0（12/08） | GLM-5.3-Flash latency_specialized GB300 默认；flashinfer_nvlink_one_sided all2all Blackwell/Rubin 默认 | E2E +27.0%；ROCm per-tensor FP8 KV 容量 +12.5%、吞吐至多 +7.6%（MI355X）；V4.1-Flash TP8 monokernel MI300X decode step 2.16×/1.71× | 上期 FP8 KV 的 TTFT 代价口径延伸到 ROCm | Mamba1 移除；`--disable-cascade-attn` 删除；TorchAO v0.37 移除预告；Python 3.14 |
| TRT-LLM | v1.3.0（11-20 正式）/ v1.4.0rc6（12-09） | KV Cache Manager V2 多数模型默认；Rubin SM107 预览落地；SM10x 新增 cascade attention（与 vLLM 反向） | NVFP4 KV、冷页压缩、磁盘 KV cache | known issues：V2 在 chunked prefill 容量溢出可崩溃停服；Kimi K3 + suffix-automaton 投机可能掉精度；Mooncake NGC 不可用 | rc6 要求 Python 3.12、PyTorch 2.15/CUDA 13.5 |

## 上期四条性能主张的裁决

1. **FP8 KV**：兑现并扩张——SM100 默认 → ROCm per-tensor（v0.35）与 TRT-LLM NVFP4 KV（1.3.0）；且 v0.34 又叠加一层"extensible KV"默认，代价（TPOT +6–18%）首次官方标价。
2. **PD 分离**：数字上修——v0.5.22 的 +27%（A/B）→ v1.0.0 的 +59%（GB300 agentic 多轮）；条件变化（硬件与负载）而非同口径提升，比较必须带条件。
3. **投机解码**：从收益叙事转入安全与质量定界——SGLang 修复跨请求槽位写入；TRT-LLM rc6 自曝 Kimi K3 精度回撤；vLLM #66387 TP>1 坍塌自愈。三条独立证据指向"投机默认不是免费的"。
4. **参考实现对标**：SGLang 官方博客（10/24）用 DeepInfer 自家基准同硬件复测——prefill ≤1.04×、decode 步时长 −1.1~7.4%、其余 <1%，并宣布已含 Mega 系组件与 SWA replay，同时补齐 KV/PD/负载均衡三件套。"官方引擎 vs 通用引擎"的答案从猜测变成对照数字。

## 部署/成本含义

- **升级决策从"要不要开"变成"接受哪个代价"**：extensible KV（容量 vs TPOT）、MRV2（无回退）、block 64（访存基线）、latency_specialized（GB300 专属默认）都是默认即代价，回退需要显式 flag。验收规范要为每个默认记录"官方标价的代价项"。
- **版本钉住策略失效**：七周内 vLLM 走了 0.33→0.35、SGLang 走进 1.0、TRT-LLM 稳定线仍是 1.3.0（1.4.0 六个 rc 未 cut）——跨栈的"当前稳定"完全不同相，混部集群的兼容矩阵要按"每栈各自的稳定线"维护。
- **工具链碎片化落地**：PyTorch 2.14（vLLM v0.33+）与 2.15（TRT-LLM rc6）并存，CUDA 13.0/13.2/13.5 三档；同机双栈不再共享环境。

## 证伪条件

- SGLang +59% 若在其他 agentic 负载或非 GB300 硬件上不可复现，则"PD 上修"退化为单点最优而非普适收益。
- DeepInfer 若对 SGLang 对标博客公开回应或修订基准，对标结论需重算；目前官方未回应。
- extensible KV 的 TPOT 代价若在长 prompt 场景被实测放大超过官方 +6–18% 区间，默认开启的净收益转负。
