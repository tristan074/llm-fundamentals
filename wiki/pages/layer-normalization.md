---
title: Layer Normalization
type: concept
sources: [raw/illustrated-transformer.md, raw/attention-is-all-you-need.md]
related: [transformer, residual-connection]
created: 2026-04-08
updated: 2026-04-08
---

# Layer Normalization

[[transformer]] 中用于稳定训练的归一化技术。对单个样本的所有特征维度做归一化（而非 Batch Normalization 对整个 batch 的同一特征做归一化）。

## 公式

$$\text{LayerNorm}(x) = \gamma \cdot \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} + \beta$$

- μ, σ²: 该层所有特征的均值和方差
- γ, β: 可学习的缩放和偏移参数
- ε: 数值稳定项（防止除零）

## 在 Transformer 中的位置

### Post-LN（原始论文）
$$\text{output} = \text{LayerNorm}(x + \text{Sublayer}(x))$$

先做残差连接，再做 layer norm。

### Pre-LN（现代主流）
$$\text{output} = x + \text{Sublayer}(\text{LayerNorm}(x))$$

先做 layer norm，再进子层，最后残差连接。训练更稳定，不需要 learning rate warmup。GPT-2 之后的模型几乎都用 Pre-LN。

### RMSNorm（LLaMA 系列）
$$\text{RMSNorm}(x) = \gamma \cdot \frac{x}{\sqrt{\frac{1}{n}\sum x_i^2 + \epsilon}}$$

去掉均值中心化，只用 RMS（均方根）做归一化。计算更快，效果相当。LLaMA、Mistral 等采用。

RMSNorm 也是 [[llama-series]] 的标准配置之一。

## 为什么不用 Batch Normalization？
- BN 依赖 batch 统计量，在序列长度可变时不稳定
- BN 在推理时需要 running statistics，在自回归生成中不自然
- LN 对单个样本独立操作，不受 batch size 影响
