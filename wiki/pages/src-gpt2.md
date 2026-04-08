---
title: "来源摘要：GPT-2 — Language Models are Unsupervised Multitask Learners"
type: source-summary
sources: [raw/gpt2-paper.md]
related: [language-modeling, next-token-prediction, pretraining, tokenization, transformer, gpt-series]
created: 2026-04-08
updated: 2026-04-08
---

# GPT-2: Language Models are Unsupervised Multitask Learners

**作者**: Radford, Wu, Child, Luan, Amodei, Sutskever (OpenAI)
**年份**: 2019 | **链接**: https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf

## 核心贡献

证明**足够大的语言模型可以在 zero-shot 条件下执行多种 NLP 任务**——不需要为每个任务单独微调。关键思想：任务本身可以用自然语言描述，language modeling 隐含地学习了 multitask learning。

## 关键创新

### 1. WebText 数据集
- 从 Reddit 高赞链接爬取（至少 3 karma），作为质量过滤
- 约 800 万文档，40GB 文本
- 不同于仅用维基百科/新闻的前辈——**数据多样性**是泛化的关键

### 2. 模型架构
- 基于 [[transformer]] decoder-only 架构（沿用 GPT-1）
- 最大模型 1.5B 参数，48 层，d_model=1600
- 使用 BPE [[tokenization]]（词表 ~50K）
- 输入表示：不用 task-specific 头，所有任务统一为 text → text

### 3. Zero-Shot 范式
- 不做任何微调，直接用文本 prompt 指定任务
- 例：翻译通过 "translate to french, english text, french text" 格式触发
- 核心论点：p(output | input, task) 可以被语言模型隐式学习

## 模型规模

| 模型 | 参数 | 层数 | d_model |
|------|------|------|---------|
| GPT-2 Small | 117M | 12 | 768 |
| GPT-2 Medium | 345M | 24 | 1024 |
| GPT-2 Large | 774M | 36 | 1280 |
| GPT-2 XL | 1.5B | 48 | 1600 |

## 关键发现

- 性能随模型规模 **log-linear** 增长——[[scaling-laws]] 的早期信号
- 在 7/8 个语言建模数据集上达到 SOTA（zero-shot）
- CoQA 阅读理解达到 55 F1（匹配 3/4 基线系统，无需训练数据）
- **1.5B 模型仍然 underfit WebText**——暗示更大模型会继续提升

## 历史意义

- 确立了 **decoder-only + 大规模预训练** 的路线
- 从 GPT-2 的 zero-shot 到 [[src-gpt3]] 的 few-shot 是自然演进
- WebText 的质量过滤思路影响了后来的 FineWeb 等数据集
- OpenAI 最初因安全考虑延迟发布完整模型——开启了 AI 安全讨论
