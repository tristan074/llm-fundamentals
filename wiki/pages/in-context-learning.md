---
title: In-Context Learning
type: concept
sources: [raw/gpt3-paper.md]
related: [next-token-prediction, pretraining, scaling-laws, gpt-series]
created: 2026-04-08
updated: 2026-04-08
---

# In-Context Learning

GPT-3 确立的范式——模型通过 prompt 中的几个示例"学会"新任务，**不更新任何参数**。所有"学习"发生在 forward pass 中，通过 [[self-attention]] 在 context 内匹配模式。

## 三种模式

| 模式 | Prompt 中提供 | 示例 |
|------|-------------|------|
| **Zero-shot** | 任务描述 | "Translate to French: cheese =>" |
| **One-shot** | 1 个示例 | "sea otter => loutre de mer, cheese =>" |
| **Few-shot** | K 个示例 | 多个示例 + 新输入 |

## 为什么有效？

尚无完全共识，主要假说：
1. **模式匹配**: attention 机制在 context 中找到 input-output 模式并应用到新输入
2. **隐式贝叶斯推断**: 示例帮助模型缩小"当前任务是什么"的后验分布
3. **预训练中已见过类似格式**: 互联网文本中天然包含很多"示例→答案"格式的内容

## 与 Fine-tuning 的关系

| | In-Context Learning | Fine-tuning |
|---|---------------------|-------------|
| 参数更新 | 无 | 更新全部/部分参数 |
| 所需数据 | 几个示例（放入 prompt） | 数千-数万样本 |
| 持久性 | 仅当前推理有效 | 永久改变模型 |
| 受限于 | context window 大小 | 计算资源 |

## Scale 的影响

GPT-3 论文的核心发现：in-context learning 能力**随模型规模涌现**。小模型（~百万参数）几乎无法 few-shot，大模型（175B）的 few-shot 接近专门微调的模型。这是 [[scaling-laws]] 的重要佐证。
