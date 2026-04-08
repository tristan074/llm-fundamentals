---
title: Inference Optimization
type: concept
sources: [raw/nvidia-inference-optimization.md, raw/flash-attention-paper.md, raw/vllm-pagedattention-paper.md]
related: [transformer, self-attention, multi-head-attention, kv-cache, context-window-extension]
created: 2026-04-08
updated: 2026-04-08
---

# Inference Optimization

LLM 推理的核心瓶颈是 **memory bandwidth**（不是计算量）。优化方向涵盖 attention 计算、缓存管理、模型压缩和并行化。

## 推理两阶段

| 阶段 | 操作 | 瓶颈 |
|------|------|------|
| **Prefill** | 处理全部 prompt tokens | Compute-bound |
| **Decode** | 逐个生成 token | Memory-bound |

Decode 阶段每步只生成 1 个 token，但需要读取整个 KV cache 和模型参数——memory bandwidth 是瓶颈。

## KV Cache

自回归生成中，每步的 Key 和 Value 不需要重新计算。缓存历史 K/V 向量避免重复计算：
- 每个 token 每层存储 2 × d_model 的 float
- 长序列 + 大 batch 时 KV cache 可能占数十 GB
- [[multi-head-attention]] 的 MQA/GQA 变体直接减少 KV cache 大小

## FlashAttention

Dao et al., 2022。

核心洞察：标准 attention 的瓶颈不是计算量（O(n²d)）而是**内存读写**。

- **Tiling**：将 Q/K/V 分块加载到 SRAM（快但小），在 SRAM 中完成全部计算
- **在线 softmax**：不需要 materialize 完整的 n×n attention 矩阵
- 结果：速度提升 2-4x，内存从 O(n²) 降到 O(n)
- 已成事实标准，PyTorch 2.0+ 内置

## 量化 (Quantization)

将模型权重从 FP16/BF16 转为低精度：

| 精度 | 每参数字节 | 7B 模型大小 | 质量损失 |
|------|-----------|------------|---------|
| FP16 | 2 | ~14GB | 无 |
| INT8 | 1 | ~7GB | 极小 |
| INT4 | 0.5 | ~3.5GB | 小 |

常见方法：GPTQ（权重量化）、AWQ（激活感知量化）、GGUF（llama.cpp 格式）。

## Speculative Decoding

用小模型快速生成候选 token 序列，大模型验证：
- 小模型（draft model）连续生成 k 个 token
- 大模型并行验证这 k 个 token
- 接受的 token 直接用，拒绝的重新生成
- 在大小模型一致性高时可加速 2-3x

## 其他优化

- **Continuous batching**：动态组织 batch，不等最长序列完成
- **PagedAttention (vLLM)**：用操作系统分页思想管理 KV cache
- **Tensor parallelism**：将模型权重切分到多 GPU
- **Pipeline parallelism**：将不同层分配到不同 GPU
