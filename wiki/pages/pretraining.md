---
title: Pretraining
type: concept
sources: [raw/karpathy-general-audience.md, raw/karpathy-zero-to-hero.md]
related: [next-token-prediction, language-modeling, tokenization, supervised-fine-tuning, scaling-laws]
created: 2026-04-08
updated: 2026-04-08
---

# Pretraining

LLM 训练流水线的第一阶段。在海量互联网文本上训练 [[next-token-prediction]]，构建 base model。

## 流水线位置

```
Pretraining → Supervised Fine-Tuning (SFT) → Reinforcement Learning (RLHF/DPO)
   ↑ 当前阶段          ↑ [[supervised-fine-tuning]]        ↑ [[rlhf]]
```

## 数据

- **来源**: 互联网文本（网页、书籍、代码、维基百科等）
- **规模**: 数万亿 tokens（FineWeb: 12 亿+ 网页）
- **处理**: 大量过滤——去噪、去重、去低质量内容、去 PII
- **[[tokenization]]**: BPE 等方法将文本转为 token 序列

## 训练过程

- 最耗资源的阶段：数周到数月，数千 GPU
- GPT-2 (1.6B): ~100B tokens, 原始成本 ~$40K
- Llama 3.1 (405B): 15T tokens
- 损失函数：cross-entropy loss on next token prediction
- Optimizer：通常 AdamW + cosine lr schedule

## 产出：Base Model

Base model 是一个"互联网文本补全器"：
- 给定开头，它会像补全网页文本一样继续生成
- **不会**遵循指令、回答问题、拒绝有害请求
- 是"昂贵的自动补全"，需要后续 fine-tuning 才能变成助手

Karpathy 的比喻：参数存储"模糊记忆"（vague recollections），像人脑的长期记忆——知道大概，但细节不可靠。这也是 [[hallucination]] 的根源之一。

## 成本趋势

| 模型 | 年份 | 成本估计 |
|------|------|---------|
| GPT-2 (1.6B) | 2019 | ~$40K |
| GPT-2 复现 (llm.c) | 2024 | ~$672 |
| GPT-2 复现 (build-nanogpt) | 2024 | ~$10 (124M 版本) |

训练效率在快速提升，详见 [[src-karpathy-nanogpt]]。

## 学习资源

- [[src-llms-from-scratch]] — Raschka: 用 PyTorch 从零实现预训练全流程
- [[src-ng-genai-with-llms]] — 吴恩达: Week 1 覆盖预训练、multi-GPU、scaling
- [[src-ng-pretraining-llms]] — 吴恩达: 预训练 pipeline 实操短课
- [[src-jurafsky-slp3]] — Jurafsky 教材 Ch7-8: LLM 与 Transformer 系统讲解
