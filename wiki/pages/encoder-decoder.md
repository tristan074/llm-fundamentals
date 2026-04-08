---
title: Encoder-Decoder 架构
type: concept
sources: [raw/illustrated-transformer.md, raw/attention-is-all-you-need.md]
related: [transformer, self-attention, multi-head-attention]
created: 2026-04-08
updated: 2026-04-08
---

# Encoder-Decoder 架构

[[transformer]] 原始论文使用的架构模式，继承自 seq2seq 传统。输入序列经 encoder 编码为连续表示，decoder 逐步生成输出序列。

## 结构

### Encoder（每层）
1. **Self-Attention** — 序列中每个位置关注所有位置（双向）
2. **Feed-Forward Network** — 逐位置的两层全连接（512 → 2048 → 512 + ReLU）
3. 每个子层外包 **residual connection** + **[[layer-normalization]]**

### Decoder（每层）
1. **Masked Self-Attention** — 只能看到当前及之前的位置（防止信息泄漏）
2. **Encoder-Decoder Attention** — Q 来自 decoder，K/V 来自 encoder 顶层输出
3. **Feed-Forward Network** — 同 encoder
4. 每个子层同样有 residual + layer norm

### 输出层
Decoder 最后一层输出经 **Linear projection** 映射到词汇表大小，再通过 **Softmax** 得到下一个 token 的概率分布。

## 三种 Transformer 变体

| 架构 | Attention 类型 | 训练目标 | 代表模型 | 适用任务 |
|------|--------------|---------|---------|---------|
| **Encoder-only** | 双向 self-attention | Masked Language Modeling | BERT, RoBERTa | 分类、NER、理解 |
| **Decoder-only** | Causal self-attention | Next Token Prediction | GPT, LLaMA | 文本生成 |
| **Encoder-Decoder** | 完整结构 | Seq2seq | T5, BART | 翻译、摘要 |

## 为什么现代 LLM 选择 Decoder-only？

- **统一性**：所有任务都可以 formulate 为文本生成
- **简单性**：只需一种 attention 模式
- **Scaling 效率**：实践中 decoder-only 在同等算力下表现更好
- GPT-3 的成功确立了 decoder-only 的主导地位，后续 LLaMA、Mistral、Claude 等均沿用

Encoder-only 路线（[[src-bert]]）在理解/分类任务上仍有优势。Decoder-only 路线的演进详见 [[gpt-series]] 和 [[llama-series]]。
