---
title: RLHF
type: concept
sources: [raw/karpathy-general-audience.md, raw/instructgpt-paper.md, raw/illustrating-rlhf.md, raw/rlhf-alternatives-raschka.md]
related: [supervised-fine-tuning, pretraining, dpo, constitutional-ai, alignment]
created: 2026-04-08
updated: 2026-04-08
---

# RLHF (Reinforcement Learning from Human Feedback)

LLM 训练流水线的第三阶段。用人类偏好数据训练 reward model，再用 RL 优化模型使其输出更符合人类期望。

## 流水线位置

```
Pretraining → SFT → **RLHF**
                      reward model + PPO
```

## 三步流程（InstructGPT 范式）

1. **收集偏好数据**: 对同一 prompt，模型生成多个回答，人类标注哪个更好
2. **训练 Reward Model**: 用 Bradley-Terry 模型学习人类偏好，输出 scalar reward
3. **RL 优化**: 用 PPO 算法优化 LLM，使其生成高 reward 的回答，同时 KL 约束防止偏离 SFT 模型太远

## 为什么需要 RLHF？

[[supervised-fine-tuning]] 教会模型"怎么回答"，但不能教会它"什么是好回答"。RLHF 解决的问题：
- 减少 [[hallucination]]
- 提高安全性（拒绝有害请求）
- 输出更符合人类偏好的风格和质量

## RL 的本质（Karpathy 的解释）

来自 [[src-karpathy-deep-dive-llms]]：
- 模型对同一问题尝试多种解法
- 在"获胜方案"（正确答案）上强化训练
- 类似 AlphaGo：可以发展出超越训练数据的能力（如 AlphaGo 的 Move 37）
- **DeepSeek-R1** 展示了 RL 过程中"aha moments"的涌现

## InstructGPT 的具体数据

来自 [[src-instructgpt]]——RLHF 工业级实践的范本：
- SFT 数据：~13K prompt-response 对
- Reward model 数据：~33K prompt，每个 4-9 个排序回答
- PPO 数据：~31K prompt（无需标注）
- **关键发现**：1.3B InstructGPT 优于 175B GPT-3——alignment 比规模更重要

## 替代方案

| 方法 | 改动 | 详情 |
|------|------|------|
| [[dpo]] | 跳过 reward model 和 PPO | 更简单，性能相当 |
| [[constitutional-ai]] | AI 反馈替代人类反馈 | 降低标注成本 |
| Rejection Sampling | 采样后过滤最优 | Llama 2 第一轮使用 |
| RLAIF | AI 做偏好判断 | Google Gemini |

详见 [[src-rlhf-alternatives-raschka]]。

## Trade-off

更好的推理能力需要消耗更多 token（"thinking tokens"）。这是推理质量和推理成本之间的根本权衡。

## 学习资源

1. [[src-illustrating-rlhf]] — 图文入门（最佳第一站）
2. [[src-instructgpt]] — 工业级实践
3. [[src-rlhf-alternatives-raschka]] — 方法全景对比
