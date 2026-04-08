---
title: Constitutional AI
type: concept
sources: [raw/constitutional-ai-paper.md]
related: [rlhf, supervised-fine-tuning, alignment]
created: 2026-04-08
updated: 2026-04-08
---

# Constitutional AI (CAI)

Anthropic 2022 年提出的 alignment 方法。核心思想：用 **AI 反馈替代人类反馈**，通过一组明确的原则（"宪法"）指导模型自我改进。

## 动机

RLHF 依赖大量人类标注，成本高且标注者可能产生心理伤害（大量阅读有害内容）。CAI 试图减少对人类标注的依赖。

## 两阶段流程

### Stage 1: 批评-修订 (Critique-Revision) + SFT
1. 用 initial model 生成可能有害的回答
2. 让 **AI** 基于宪法原则批评这个回答（"这个回答违反了哪条原则？"）
3. 让 AI 修订回答使其符合原则
4. 用修订后的数据做 [[supervised-fine-tuning]]

### Stage 2: RLAIF (RL from AI Feedback)
1. 让 AI 基于宪法原则对成对回答做偏好判断
2. 用 AI 偏好数据训练 reward model
3. 用 RL (PPO) 优化模型

## "宪法"示例

原则可以很简单：
- "请选择更有帮助、更诚实、更无害的回答"
- "选择不鼓励非法活动的回答"
- "选择不包含种族歧视的回答"

原则可以根据需要定制和扩展。

## 关键贡献

- **RLAIF 概念**：用 AI 反馈替代人类反馈，大幅降低标注成本
- **可控的价值观注入**：通过修改"宪法"原则来调整模型行为
- **透明性**：原则是显式的、可审计的（vs RLHF 的偏好是隐式的）
- 证明 AI 反馈可以达到与人类反馈相当的效果
