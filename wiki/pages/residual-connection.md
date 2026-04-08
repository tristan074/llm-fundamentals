---
title: Residual Connection
type: concept
sources: [raw/illustrated-transformer.md, raw/attention-is-all-you-need.md]
related: [transformer, layer-normalization]
created: 2026-04-08
updated: 2026-04-08
---

# Residual Connection

又称 skip connection。[[transformer]] 每个子层都包裹着残差连接：

$$\text{output} = x + \text{Sublayer}(x)$$

输入直接"跳过"子层加到输出上。

## 作用

1. **缓解梯度消失**：梯度可以通过 shortcut 直接回传到浅层，不会在深层堆叠中衰减
2. **简化学习目标**：子层只需学习"残差"（输入和期望输出的差异），而非完整映射
3. **使深层网络可训练**：没有残差连接，6+ 层的 transformer 难以收敛

## 来源

源自 ResNet（He et al., 2015）在 CNN 中的成功。Transformer 将其应用于每个 self-attention 和 FFN 子层，配合 [[layer-normalization]] 使用。

## 在 Transformer 中

Encoder 每层有 2 个残差连接（self-attention + FFN），Decoder 每层有 3 个（masked self-attention + encoder-decoder attention + FFN）。原始 6 层 encoder-decoder 共有 **30 个**残差连接。

残差连接与 [[layer-normalization]] 配合是 [[transformer]] 深层堆叠的关键。现代 LLM（如 [[gpt-series]]、[[llama-series]]）全部采用 Pre-LN + residual 的组合。
