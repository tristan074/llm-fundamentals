---
title: Positional Encoding
type: concept
sources: [raw/illustrated-transformer.md, raw/attention-is-all-you-need.md, raw/yarn-paper.md]
related: [transformer, self-attention, context-window-extension]
created: 2026-04-08
updated: 2026-04-08
---

# Positional Encoding

[[self-attention]] 是排列不变的（permutation invariant）——打乱输入顺序，输出完全一样。为了让 [[transformer]] 理解序列顺序，需要显式注入位置信息。

## 原始方案：Sinusoidal Encoding

论文使用 sin/cos 函数生成固定的位置向量，**加到** word embedding 上：

$$PE_{(pos, 2i)} = \sin\left(\frac{pos}{10000^{2i/d_{model}}}\right)$$
$$PE_{(pos, 2i+1)} = \cos\left(\frac{pos}{10000^{2i/d_{model}}}\right)$$

- pos: 序列中的位置
- i: 维度索引
- d_model: 模型维度（512）

### 设计直觉
- 每个维度是不同频率的 sin/cos 波，从低频到高频
- 低维度变化慢（大尺度位置信息），高维度变化快（细粒度位置信息）
- 相对位置可通过线性变换表示：PE(pos+k) 可以表示为 PE(pos) 的线性函数
- 可泛化到训练时未见过的更长序列

## 现代方案

| 方案 | 类型 | 特点 | 代表模型 |
|------|------|------|---------|
| Sinusoidal | 绝对、固定 | 原始方案，不可学习 | 原始 Transformer |
| Learned | 绝对、可学习 | 为每个位置学习一个向量 | BERT, GPT-2 |
| RoPE | 相对、旋转 | 在 Q/K 上应用旋转矩阵编码相对位置 | LLaMA, Mistral |
| ALiBi | 相对、偏置 | 在 attention score 上加距离惩罚 | BLOOM |

现代 LLM 主流使用 **RoPE (Rotary Position Embedding)**，因为它天然编码相对位置且更易扩展上下文窗口。

## 绝对 vs 相对位置编码

- **绝对**：给每个位置一个固定向量。简单，但对超出训练长度的位置泛化差
- **相对**：编码两个位置之间的距离。更灵活，泛化更好

这是 [[context-window-extension]] 的核心议题之一。
