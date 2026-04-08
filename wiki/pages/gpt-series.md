---
title: GPT 系列
type: concept
sources: [raw/gpt2-paper.md, raw/gpt3-paper.md]
related: [transformer, pretraining, language-modeling, in-context-learning, scaling-laws]
created: 2026-04-08
updated: 2026-04-08
---

# GPT 系列

OpenAI 的 Generative Pre-trained Transformer 系列模型。确立了 **decoder-only + 大规模预训练 + scale up** 的技术路线。

## 演进对比

| | GPT-1 | GPT-2 | GPT-3 | GPT-4 |
|---|-------|-------|-------|-------|
| **年份** | 2018 | 2019 | 2020 | 2023 |
| **参数** | 117M | 1.5B | 175B | 未公开 |
| **层数** | 12 | 48 | 96 | 未公开 |
| **Context** | 512 | 1024 | 2048 | 8K-128K |
| **训练数据** | BooksCorpus | WebText 40GB | ~300B tokens | 未公开 |
| **核心创新** | Pre-train + fine-tune | Zero-shot multitask | [[in-context-learning]] | 多模态 |
| **使用方式** | Fine-tune | Zero-shot | Few-shot in context | Chat + Tools |

## 关键里程碑

### GPT-2 (2019)
- 证明足够大的语言模型能 zero-shot 执行任务
- "语言模型就是无监督多任务学习器"
- 性能随规模 log-linear 增长（[[scaling-laws]] 早期信号）
- 详见 [[src-gpt2]]

### GPT-3 (2020)
- 175B 参数，规模飞跃
- 确立 [[in-context-learning]] 范式（few-shot 在 context 中完成）
- 催生 prompt engineering 领域
- 详见 [[src-gpt3]]

### InstructGPT → ChatGPT (2022)
- GPT-3 + [[supervised-fine-tuning]] + [[rlhf]]
- 从"文本补全器"变成"遵循指令的助手"
- 详见 [[src-instructgpt]]（待导入）

### GPT-4 (2023)
- 多模态（文本 + 图像输入）
- 技术细节未公开
- 安全对齐的工程实践

## 设计哲学

GPT 系列始终坚持的核心原则：
1. **Decoder-only**: 统一用 causal attention，不用 encoder
2. **Scale up**: 更大的模型 + 更多数据 = 更好的能力
3. **统一接口**: 所有任务 formulate 为 text generation
4. **Pretraining 为主**: 大量知识在 pretraining 阶段获得
