---
title: "来源摘要：Pretraining LLMs (Andrew Ng)"
type: source-summary
sources: [raw/andrew-ng-pretraining-llms.md]
related: [pretraining, tokenization, scaling-laws]
created: 2026-04-08
updated: 2026-04-08
---

# Pretraining LLMs

**作者**: DeepLearning.AI & Upstage | **时长**: 1h19m（短课程）
**链接**: https://www.deeplearning.ai/short-courses/pretraining-llms/

聚焦 LLM 预训练 pipeline 实操的短课程。

## 内容结构

| 节 | 主题 |
|---|------|
| 1 | 为什么从头预训练（vs 用现有模型） |
| 2 | 数据准备与打包（清洗、质量过滤、HuggingFace 集成） |
| 3 | 模型初始化（修改 Llama 架构、权重初始化策略） |
| 4 | 训练执行（训练配置、[[next-token-prediction]]） |
| 5 | 评估（benchmark 策略） |

## 亮点

- **Depth Upscaling** 技术：可降低训练成本达 70%
- 实操导向：6 个代码示例
- 决策框架：什么时候该从头训练 vs fine-tune 现有模型

## 价值

- 补充了 [[pretraining]] 概念页中缺少的工程实操视角
- 短小精悍，适合快速了解预训练 pipeline
