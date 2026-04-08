---
title: Andrej Karpathy
type: entity
sources: [raw/karpathy-zero-to-hero.md, raw/karpathy-general-audience.md, raw/karpathy-nanogpt.md]
related: [transformer, pretraining, tokenization]
created: 2026-04-08
updated: 2026-04-08
---

# Andrej Karpathy

深度学习和 LLM 领域最有影响力的教育者之一。前 Tesla AI 总监，前 OpenAI 创始成员。

## 与本 Wiki 的关系

Karpathy 是本知识库最重要的素材来源之一。他的教学内容以"从零实现"著称——不是讲概念，而是手搓代码，让学习者从底层理解每一个组件。

## 核心教学作品

| 作品 | 类型 | Wiki 页面 |
|------|------|----------|
| Neural Networks: Zero to Hero | 视频系列 (10集, ~19h) | [[src-karpathy-zero-to-hero]] |
| Deep Dive into LLMs like ChatGPT | 视频 (3.5h) | [[src-karpathy-deep-dive-llms]] |
| nanoGPT / build-nanogpt | 代码仓库 | [[src-karpathy-nanogpt]] |
| Intro to Large Language Models | 视频 (1h) | — |
| How I use LLMs | 视频 (2h) | — |

## 代码仓库

| 仓库 | Stars | 说明 |
|------|-------|------|
| [nanoGPT](https://github.com/karpathy/nanoGPT) | 38k+ | 最简 GPT 实现（已被 nanochat 取代） |
| [micrograd](https://github.com/karpathy/micrograd) | — | 微型 autograd 引擎 |
| [minbpe](https://github.com/karpathy/minbpe) | — | BPE tokenizer 实现 |
| [llm.c](https://github.com/karpathy/llm.c) | — | 纯 C/CUDA 的 LLM 训练 |
| [nanochat](https://github.com/karpathy/nanochat) | — | 完整 ChatGPT 复现 |

## 教学风格

- 从最简单的实现开始，逐步增加复杂度
- 所有代码从零写，不依赖框架抽象
- 强调"理解每一行代码在做什么"
- 善用类比（如"参数是模糊记忆，上下文是工作记忆"）
