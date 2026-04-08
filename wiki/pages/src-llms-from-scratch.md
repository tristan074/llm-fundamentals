---
title: "来源摘要：Build a Large Language Model (From Scratch)"
type: source-summary
sources: [raw/llms-from-scratch-raschka.md]
related: [transformer, pretraining, supervised-fine-tuning, self-attention]
created: 2026-04-08
updated: 2026-04-08
---

# Build a Large Language Model (From Scratch)

**作者**: Sebastian Raschka | **链接**: https://github.com/rasbt/LLMs-from-scratch

用 PyTorch 从零实现 LLM 全流程的书+代码仓库。与 Karpathy 的视频系列互补——Karpathy 偏视频讲解，Raschka 偏书面教材+结构化代码。

## 章节结构

| 章节 | 主题 | Wiki 关联 |
|------|------|----------|
| Ch1 | 理解 LLM | [[language-modeling]] |
| Ch2 | 文本数据处理 | [[tokenization]] |
| Ch3 | Attention 机制 | [[self-attention]] |
| Ch4 | 从零实现 GPT | [[transformer]] |
| Ch5 | 预训练 | [[pretraining]] |
| Ch6 | 分类微调 | [[supervised-fine-tuning]] |
| Ch7 | 指令微调 | [[supervised-fine-tuning]] |
| 附录 | PyTorch 入门, LoRA | — |

## Bonus 内容

- GQA、MoE、KV Cache 实现
- DPO alignment
- 多架构从零实现：Llama 3.2, Qwen3, Gemma 3 等
- 续作 *Build A Reasoning Model (From Scratch)*

## 价值

- 与 [[src-karpathy-zero-to-hero]] 和 [[src-annotated-transformer]] 形成互补
- 更适合喜欢阅读文字而非看视频的学习者
- Bonus 内容覆盖前沿架构实现
