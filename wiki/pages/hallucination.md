---
title: Hallucination
type: concept
sources: [raw/karpathy-general-audience.md]
related: [next-token-prediction, pretraining, supervised-fine-tuning, rlhf]
created: 2026-04-08
updated: 2026-04-08
---

# Hallucination

LLM 生成看似合理但实际错误或虚构的内容。不是 bug，是 [[next-token-prediction]] 机制的固有特性。

## 根本原因

1. **概率采样**: 模型生成基于概率分布采样，随机性带来创造力也带来错误
2. **参数记忆的模糊性**: Karpathy 的比喻——参数存储"模糊记忆"（vague recollections），像人的长期记忆，知道大概但细节不可靠
3. **"总是给答案"的倾向**: [[supervised-fine-tuning]] 阶段的数据通常都是给出答案的，模型学会了总是回答，即使不确定

## 缓解方法

| 方法 | 机制 | 阶段 |
|------|------|------|
| 训练模型认识知识边界 | 让模型学会说"我不确定" | SFT |
| Tool use | 让模型查询外部资源而非"编造" | SFT |
| [[rlhf]] / DPO | 惩罚不准确的回答 | RL |
| 知识检索 (RAG) | 将事实知识放入 context（工作记忆）而非依赖参数（长期记忆） | 推理时 |

## 参数 vs 上下文

来自 [[src-karpathy-deep-dive-llms]] 的核心概念：
- **参数** = 长期记忆，模糊，不可靠 → hallucination 来源
- **Context** = 工作记忆，精确，可信 → 减少 hallucination 的手段

这也解释了为什么 RAG 有效：将事实信息从"模糊的参数记忆"搬到"精确的上下文记忆"。

Hallucination 是 [[alignment]] 需要解决的核心问题之一，也是 [[rlhf]] 和 [[constitutional-ai]] 的重要训练目标。
