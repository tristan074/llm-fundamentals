---
title: Multi-Head Attention
type: concept
sources: [raw/illustrated-transformer.md, raw/attention-is-all-you-need.md]
related: [self-attention, transformer, query-key-value]
created: 2026-04-08
updated: 2026-04-08
---

# Multi-Head Attention

[[transformer]] 的关键设计——不只做一次 [[self-attention]]，而是并行执行 h 次（原论文 h=8），每次用不同的投影矩阵，让模型同时关注不同类型的信息。

## 动机

单个 attention head 的输出会被当前位置本身主导。多个 head 可以：
1. **关注不同位置**：一个 head 看语法关系，另一个看语义关联
2. **捕捉不同 representation subspace**：不同 head 学到不同的 Q/K/V 投影

例：编码 "it" 时，head 1 聚焦 "animal"（指代关系），head 2 聚焦 "tired"（状态修饰）。

## 计算

$$\text{MultiHead}(Q, K, V) = \text{Concat}(\text{head}_1, \dots, \text{head}_h) W^O$$

其中每个 head：

$$\text{head}_i = \text{Attention}(QW_i^Q, KW_i^K, VW_i^V)$$

### 维度设计
- d_model = 512（总模型维度）
- h = 8（head 数量）
- d_k = d_v = d_model / h = 64（每个 head 的维度）
- W^O 的维度：(h · d_v) × d_model = 512 × 512

这样设计使得多头的总计算量与单个全维度 attention head 接近。

## 变体

| 变体 | 改动 | 优势 |
|------|------|------|
| Multi-Head (原始) | 每个 head 独立的 Q/K/V | 表达力强 |
| Multi-Query Attention (MQA) | 所有 head 共享 K/V，只有 Q 独立 | KV cache 减少 h 倍，推理更快 |
| Grouped-Query Attention (GQA) | K/V 按组共享（介于 MHA 和 MQA 之间） | 平衡质量和效率，Llama 2/3 采用 |

MQA 和 GQA 是推理优化的重要手段，在 [[kv-cache]] 管理中有直接影响。
