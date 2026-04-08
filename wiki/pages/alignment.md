---
title: Alignment
type: concept
sources: [raw/instructgpt-paper.md, raw/constitutional-ai-paper.md, raw/red-teaming-paper.md, raw/rlhf-alternatives-raschka.md]
related: [rlhf, dpo, constitutional-ai, supervised-fine-tuning, hallucination]
created: 2026-04-08
updated: 2026-04-08
---

# Alignment

让 LLM 的行为符合人类意图和价值观的过程。包括遵循指令、提供有用回答、避免有害输出、承认不确定性。

## 为什么需要 Alignment？

[[pretraining]] 只教会模型预测下一个 token，不教它：
- 遵循指令 vs 继续补全文本
- 拒绝有害请求 vs 盲目回答
- 承认不确定 vs 编造答案（[[hallucination]]）

## 标准流水线

```
Pretraining → SFT → Alignment (RLHF/DPO/CAI)
  知识获取     格式学习     价值对齐
```

## 方法谱

| 方法 | 反馈来源 | 复杂度 | 代表 |
|------|---------|--------|------|
| [[rlhf]] + PPO | 人类偏好 | 高 | InstructGPT, ChatGPT |
| [[dpo]] | 人类偏好 | 中 | Zephyr, 很多开源模型 |
| [[constitutional-ai]] | AI 反馈 | 中 | Claude |
| RLAIF | AI 偏好 | 中 | Gemini |
| Rejection Sampling | 人类偏好 | 低 | Llama 2 第一轮 |

## HHH 框架

Anthropic 提出的 alignment 目标三要素：
- **Helpful**: 有用——回答问题、完成任务
- **Honest**: 诚实——不编造、承认不确定
- **Harmless**: 无害——拒绝有害请求、不输出歧视内容

## 评估

- **Red Teaming**: 人类/AI 尝试诱导有害输出（详见 [[src-red-teaming]]）
- **Benchmark**: TruthfulQA（诚实）、BBQ（偏见）、toxicity 评估
- **Human evaluation**: 人类偏好评估（A/B 测试）

## 开放问题

- Alignment tax：对齐训练是否会降低模型能力？（InstructGPT 说影响小）
- Reward hacking：模型学会"骗过"reward model 而非真正变好
- 谁的价值观？不同文化、群体的偏好不同
- Scalable oversight：模型比人类更强后，谁来监督？
