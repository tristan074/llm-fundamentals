---
title: "来源摘要：Generative AI with Large Language Models (Andrew Ng)"
type: source-summary
sources: [raw/andrew-ng-genai-with-llms.md]
related: [transformer, pretraining, supervised-fine-tuning, rlhf, scaling-laws, inference-optimization]
created: 2026-04-08
updated: 2026-04-08
---

# Generative AI with Large Language Models

**作者**: DeepLearning.AI & AWS | **平台**: Coursera | **时长**: ~16h（3 周）
**链接**: https://www.coursera.org/learn/generative-ai-with-llms

吴恩达团队出品的 LLM 系统课程，覆盖从 [[transformer]] 架构到 [[rlhf]] 对齐的完整流水线。与本 wiki 的底层原理方向最匹配的吴恩达课程。

## 课程结构

### Week 1: Pre-training
- [[transformer]] 架构回顾
- Prompt engineering 和生成配置
- LLM [[pretraining]]：数据、目标、计算
- Multi-GPU 训练策略（数据并行、模型并行、FSDP）
- [[scaling-laws]]：模型规模与性能的关系
- Domain adaptation 案例：BloombergGPT
- Lab：对话摘要

### Week 2: Fine-tuning
- Instruction [[supervised-fine-tuning]]（单任务/多任务）
- 模型评估：ROUGE、BLEU、benchmarks
- PEFT 参数高效微调：LoRA、soft prompts
- Lab：微调 FLAN-T5

### Week 3: RLHF & Applications
- [[rlhf]] 完整流程：reward model → PPO → reward hacking
- 模型部署优化（蒸馏、量化、剪枝）
- Chain-of-thought、PAL、ReAct
- LLM 应用架构
- Responsible AI
- Lab：用 RL 微调 FLAN-T5

## 价值

- 结构化程度最高的 LLM 全流程课程
- 有动手 Lab（Jupyter notebook），不只是理论
- 覆盖了工程实践（multi-GPU、PEFT、部署优化）
- 与 Karpathy 系列互补：Karpathy 从零构建，Ng 从全局理解
- 另一个优秀的学习路线图：[[src-llm-course-labonne]]
