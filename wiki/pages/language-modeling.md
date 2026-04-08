---
title: Language Modeling
type: concept
sources: [raw/karpathy-zero-to-hero.md, raw/karpathy-general-audience.md]
related: [next-token-prediction, tokenization, transformer, pretraining]
created: 2026-04-08
updated: 2026-04-08
---

# Language Modeling

给定一段文本，预测下一个 token 的任务。是 LLM [[pretraining]] 的核心训练目标。

## 形式化定义

给定 token 序列 (t₁, t₂, ..., t_{n-1})，模型输出下一个 token t_n 的概率分布：

$$P(t_n | t_1, t_2, ..., t_{n-1})$$

整个序列的概率可以分解为：

$$P(t_1, ..., t_n) = \prod_{i=1}^{n} P(t_i | t_1, ..., t_{i-1})$$

## 训练目标

最大化训练数据的对数似然，等价于最小化 **cross-entropy loss**:

$$L = -\frac{1}{N} \sum_{i=1}^{N} \log P(t_i | t_1, ..., t_{i-1})$$

## 从简单到复杂

Karpathy 的 [[src-karpathy-zero-to-hero]] 系列展示了从最简单到完整 LLM 的渐进路径：

| 模型 | 上下文 | 方法 | 集数 |
|------|--------|------|------|
| Bigram | 1 个字符 | 频率统计 / 神经网络 | Ep 2 |
| MLP | n 个字符 | Bengio 2003 风格 | Ep 3 |
| WaveNet | 层级卷积 | 扩张因果卷积 | Ep 6 |
| GPT | 全序列 | [[transformer]] decoder | Ep 7 |

## 语言模型 vs 助手

- **Base model**（语言模型）：纯粹的 [[next-token-prediction]]，本质是"昂贵的自动补全"
- **Assistant**：经过 [[supervised-fine-tuning]] 和 [[rlhf]] 的模型，能遵循指令、回答问题

这个区分是理解 LLM 训练流水线的关键。详见 [[src-karpathy-deep-dive-llms]]。
