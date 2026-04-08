---
title: Next Token Prediction
type: concept
sources: [raw/karpathy-general-audience.md]
related: [language-modeling, pretraining, transformer]
created: 2026-04-08
updated: 2026-04-08
---

# Next Token Prediction

LLM 的核心训练目标和推理机制。模型接收一个 token 序列，输出下一个 token 的概率分布。

## 训练

- 输入：context window 内的 token 序列（如 8K-128K tokens）
- 输出：词表上的概率分布
- Loss：cross-entropy（预测分布与真实下一个 token 的 one-hot 分布之间的差异）
- 通过 [[backpropagation]] 调整参数，最小化 loss

## 推理（生成）

自回归生成：
1. 输入 prompt tokens
2. 模型输出下一个 token 的概率分布
3. 从分布中**采样**一个 token（受 temperature、top-k、top-p 等参数控制）
4. 将新 token 追加到序列，重复 2-3
5. 直到生成 EOS token 或达到最大长度

模型是 **stochastic** 的——同一输入每次可能生成不同输出。这是特性而非 bug：随机性带来创造力，但也导致 [[hallucination]]。

## 为什么如此强大？

准确预测下一个 token 隐含着对语言、逻辑、事实知识的深层理解。要预测 "巴黎是法国的__"，模型必须"知道"巴黎是法国首都。Scaling 模型参数和训练数据会让这种隐含知识持续增长（[[scaling-laws]]）。

生成时的 token 选择策略对输出质量影响很大，详见 [[decoding-strategies]]。推理阶段的性能瓶颈和优化方法见 [[inference-optimization]]。
