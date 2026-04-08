---
title: Tokenization
type: concept
sources: [raw/karpathy-zero-to-hero.md, raw/karpathy-general-audience.md, raw/bpe-paper.md, raw/hf-tokenizer-summary.md]
related: [language-modeling, pretraining, bpe]
created: 2026-04-08
updated: 2026-04-08
---

# Tokenization

将文本转换为 token（数字序列）的过程。是 LLM 的"感官入口"——模型看到的不是字符或单词，而是 token。

## 为什么需要 Tokenization？

神经网络处理数字，不处理文字。需要一个从文本到整数序列的映射。直接用字符效率太低（序列过长），直接用单词词表太大（无法处理新词）。**Subword tokenization** 是折中方案。

## 主流算法

| 算法 | 原理 | 代表模型 |
|------|------|---------|
| **BPE** (Byte Pair Encoding) | 迭代合并最频繁的 byte pair | GPT 系列, LLaMA |
| **WordPiece** | 类似 BPE，但用似然增益选择合并 | BERT |
| **Unigram** | 从大词表开始，迭代移除贡献最小的 token | SentencePiece (T5) |

## BPE 工作原理

1. 从 UTF-8 byte 序列开始（256 个基础 token）
2. 统计所有相邻 token pair 的频率
3. 合并最频繁的 pair 为新 token
4. 重复直到达到目标词表大小

GPT-4 词表约 ~100K tokens。Karpathy 在 [[src-karpathy-zero-to-hero]] Ep 9 中 2h13m 从零实现了完整 BPE，配套代码 [minbpe](https://github.com/karpathy/minbpe)。

## Tokenization 对模型行为的影响

这是 Karpathy 在 [[src-karpathy-deep-dive-llms]] 中强调的关键洞察：

- **拼写困难**: "strawberry" 可能被 tokenize 为 "straw"+"berry"，模型不"知道"里面有多少个 r
- **多语言不公平**: 同样的文本，中日韩等语言的 token 数通常远多于英文
- **代码/数学**: 数字和特殊符号的 tokenization 影响算术能力
- **Token ≠ 字符 ≠ 单词**: 用户需要理解这一点才能理解 LLM 的怪异行为

## 工具

- [Tiktokenizer](https://tiktokenizer.vercel.app/) — 可视化 GPT tokenization
- [tiktoken](https://github.com/openai/tiktoken) — OpenAI 的 BPE tokenizer（Rust + Python）
- [SentencePiece](https://github.com/google/sentencepiece) — Google 的语言无关 tokenizer
