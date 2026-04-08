---
title: Transformer
type: concept
sources: [raw/illustrated-transformer.md, raw/attention-is-all-you-need.md]
related: [self-attention, multi-head-attention, positional-encoding, encoder-decoder, layer-normalization]
created: 2026-04-08
updated: 2026-04-08
---

# Transformer

2017 年由 Google 在 "Attention Is All You Need" 论文中提出的神经网络架构。完全基于 [[self-attention]] 机制，抛弃了 RNN 和 CNN，成为现代 LLM 的基石。

## 核心思想

用 attention 机制替代循环和卷积来建模序列中任意两个位置之间的依赖关系。关键优势：
- **并行化**：不像 RNN 需要按顺序处理，所有位置可同时计算
- **长距离依赖**：任意两个位置之间的路径长度为 O(1)，而 RNN 为 O(n)

## 架构

### Encoder-Decoder 结构
原始 Transformer 是 [[encoder-decoder]] 架构：
- **Encoder**：6 层堆叠，每层 = [[self-attention]] + Feed-Forward Network + [[residual-connection]] + [[layer-normalization]]
- **Decoder**：6 层堆叠，每层 = Masked Self-Attention + Encoder-Decoder Attention + FFN

### 关键组件
| 组件 | 作用 |
|------|------|
| [[self-attention]] | 计算序列中每个位置对其他位置的关注程度 |
| [[multi-head-attention]] | 8 个并行 attention head，捕捉不同 representation subspace |
| [[positional-encoding]] | 注入序列顺序信息（sin/cos 函数） |
| Feed-Forward Network | 两层全连接，d_model=512 → d_ff=2048 → d_model=512，含 ReLU |
| [[layer-normalization]] | 稳定训练 |

### 关键超参数（原论文）
- d_model = 512（模型维度）
- d_ff = 2048（FFN 内部维度）
- h = 8（attention heads 数量）
- d_k = d_v = 64（每个 head 的 Q/K/V 维度）
- N = 6（encoder/decoder 层数）

## 变体演进

| 变体 | 类型 | 代表模型 |
|------|------|---------|
| Encoder-only | 双向 attention | BERT ([[src-bert]]), RoBERTa |
| Decoder-only | Causal (masked) attention | [[gpt-series]], [[llama-series]] |
| Encoder-Decoder | 完整结构 | T5, BART |

现代 LLM 几乎全部采用 **decoder-only** 架构。[[mixture-of-experts]] 是另一个重要变体方向——通过条件计算在不增加推理代价的前提下扩大模型容量。

更全面的变体综述见 [[src-transformer-family-v2]]。

## 原论文训练配置

| | Base | Big |
|---|------|-----|
| 参数量 | 65M | 213M |
| 硬件 | 8× P100 | 8× P100 |
| 训练时间 | 12 小时 | 3.5 天 |
| Optimizer | Adam + warmup (4000 steps) | 同左 |
| Dropout | 0.1 | 0.3 |
| Label smoothing | 0.1 | 0.1 |

详见 [[src-attention-is-all-you-need]]。

## 学习路径
1. [[src-illustrated-transformer]] — 可视化建立直觉
2. [[src-attention-is-all-you-need]] — 原论文细节
3. [[src-annotated-transformer]] — 代码实现对照
