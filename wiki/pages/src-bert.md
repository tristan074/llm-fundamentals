---
title: "来源摘要：BERT"
type: source-summary
sources: [raw/bert-paper.md]
related: [transformer, pretraining, encoder-decoder, masked-language-modeling]
created: 2026-04-08
updated: 2026-04-08
---

# BERT: Pre-training of Deep Bidirectional Transformers

**作者**: Devlin, Chang, Lee, Toutanova (Google AI Language)
**年份**: 2019 | **链接**: https://arxiv.org/abs/1810.04805

## 核心贡献

提出 **BERT (Bidirectional Encoder Representations from Transformers)**——首个深度双向预训练语言表示模型。证明双向上下文对语言理解至关重要。

## 关键创新

### 1. Masked Language Modeling (MLM)
- **问题**: 标准语言模型只能单向（left-to-right 或 right-to-left），无法同时利用左右上下文
- **解决方案**: 随机 mask 15% 的输入 token，训练模型预测被 mask 的词
- 类似完形填空（Cloze task），但应用于 [[transformer]] encoder 的预训练
- Mask 策略：80% 替换为 [MASK]，10% 替换为随机词，10% 保持不变（防止 train/test mismatch）

### 2. Next Sentence Prediction (NSP)
- 训练模型判断两个句子是否相邻（50% 真实相邻，50% 随机配对）
- 帮助学习句子间关系（后来被证明不那么关键）

### 3. 架构：Encoder-only
- 使用 [[transformer]] **encoder**（双向 [[self-attention]]），不用 decoder
- BERT-Base: 12 层, 768 hidden, 12 heads, 110M 参数
- BERT-Large: 24 层, 1024 hidden, 16 heads, 340M 参数
- 与 GPT 的关键区别：BERT 每个 token 看到**所有位置**，GPT 只看到**前面的位置**

### 4. Fine-tuning 范式
- 预训练一次，然后对每个下游任务只需加一层输出层 + fine-tune 全部参数
- 不需要 task-specific 架构设计——简单、通用

## 结果

在 11 个 NLP 任务上达到 SOTA：
- GLUE: 80.5% (+7.7%)
- SQuAD v1.1: 93.2 F1 (+1.5)
- SQuAD v2.0: 83.1 F1 (+5.1)

## 消融实验关键发现

- 去掉 MLM 改为 left-to-right LM → 性能显著下降（证明双向性至关重要）
- 去掉 NSP → 对某些任务有轻微下降
- 更大模型持续提升性能（即使在小数据集上）
- Feature-based（冻结 BERT，只用 embedding）也有效但弱于 fine-tuning

## BERT vs GPT：两条路线

| | BERT | GPT |
|---|------|-----|
| 架构 | Encoder-only | Decoder-only |
| Attention | 双向（看所有 token） | 单向（只看前面） |
| 预训练目标 | MLM + NSP | Next Token Prediction |
| 下游使用 | Fine-tune + 输出层 | Zero/Few-shot (GPT-3+) |
| 适合任务 | 理解/分类（NER, QA, NLI） | 生成（对话, 写作） |
| 后续影响 | RoBERTa, ALBERT, DeBERTa | GPT-3, ChatGPT, LLaMA |

现代 LLM 走了 GPT 路线（decoder-only），但 BERT 的理念（双向理解）仍在编码器模型中广泛使用。

## 历史意义

- 开启了 NLP 的 "pre-train then fine-tune" 时代
- 证明 [[transformer]] 可以超越 task-specific 架构
- BERT 和 GPT 分别代表了 encoder-only 和 decoder-only 两条技术路线的起点
