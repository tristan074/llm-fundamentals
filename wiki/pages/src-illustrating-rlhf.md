---
title: "来源摘要：Illustrating RLHF"
type: source-summary
sources: [raw/illustrating-rlhf.md]
related: [rlhf, supervised-fine-tuning, pretraining, dpo]
created: 2026-04-08
updated: 2026-04-08
---

# Illustrating Reinforcement Learning from Human Feedback (RLHF)

**作者**: Nathan Lambert, Louis Castricato, Leandro von Werra, Alex Havrilla (Hugging Face)
**链接**: https://huggingface.co/blog/rlhf

图文并茂的 RLHF 入门教程，将复杂的三阶段流程讲得清晰易懂。

## 内容结构

### 1. Pretraining Language Models
- RLHF 的起点是一个已完成 [[pretraining]] 的模型
- 可以选用现有开源模型（如 GPT-2、LLaMA）

### 2. Reward Model Training
- 核心挑战：将人类偏好转化为可优化的 scalar signal
- 标注者对同一 prompt 的多个回答进行排名
- 使用 Elo 评分系统或 pairwise comparison 训练
- Reward model 通常比 policy model 小（如 6B vs 175B）

### 3. Fine-tuning with RL
- 使用 PPO（Proximal Policy Optimization）算法
- 模型生成回答 → reward model 打分 → PPO 更新参数
- KL 约束防止偏离初始模型太远
- 需要同时在 GPU 上放 4 个模型：policy, reference, reward model, value model

### 4. Open-source Tools
- **TRL** (Transformer Reinforcement Learning): Hugging Face 的开源库
- **TRLX**: 支持分布式训练的扩展
- **RL4LMs**: 另一个开源框架

## 价值

- RLHF 入门的最佳图文教程
- 补充了 [[src-instructgpt]] 论文中工程实现的直觉
- 对 reward model 训练和 PPO 优化有清晰的可视化
