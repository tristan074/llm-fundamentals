---
title: Self-Attention
type: concept
sources: [raw/illustrated-transformer.md, raw/attention-is-all-you-need.md]
related: [transformer, multi-head-attention, query-key-value]
created: 2026-04-08
updated: 2026-04-08
---

# Self-Attention

又称 Scaled Dot-Product Attention。[[transformer]] 的核心机制——让序列中的每个位置能"关注"其他所有位置，从而编码上下文信息。

## 直觉

处理 "The animal didn't cross the street because **it** was too tired" 时，self-attention 让模型知道 "it" 指的是 "animal" 而非 "street"——通过学习到的 attention 权重自动建立这种关联。

## 计算过程

### Query / Key / Value

每个输入向量 x 通过三个可训练矩阵投影为三个向量：
- **Q (Query)**: "我在找什么？"
- **K (Key)**: "我能提供什么？"
- **V (Value)**: "我的实际内容是什么？"

$$Q = xW^Q, \quad K = xW^K, \quad V = xW^V$$

### Attention 公式

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right) V$$

分步理解：
1. **QK^T** — 计算每对位置之间的相似度（dot product）
2. **/ √d_k** — 缩放因子，防止 dot product 过大导致 softmax 梯度消失（d_k=64 时，√d_k=8）
3. **softmax** — 归一化为概率分布
4. **× V** — 用概率加权汇聚各位置的 value

### 为什么需要缩放？
当 d_k 较大时，Q 和 K 的 dot product 的方差也大，softmax 会被推向极端值（接近 one-hot），梯度几乎为 0。除以 √d_k 将方差标准化回 1。

## Masked Self-Attention

在 decoder 中，生成位置 t 时不能看到 t+1 及之后的位置（会造成信息泄漏）。通过在 softmax 之前将未来位置的分数设为 **-∞** 实现 masking。

## 复杂度

| 操作 | 时间复杂度 | 空间复杂度 |
|------|-----------|-----------|
| Self-Attention | O(n² · d) | O(n²) |
| RNN | O(n · d²) | O(1) |

n² 是 self-attention 的主要瓶颈，催生了 FlashAttention 等优化（详见 [[inference-optimization]]）。

## 与传统 Attention 的区别

传统 seq2seq attention（Bahdanau, 2014）是 decoder 对 encoder 输出做 attention。Self-attention 是序列对**自身**做 attention——Q、K、V 都来自同一个序列。
