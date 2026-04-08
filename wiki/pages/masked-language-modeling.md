---
title: Masked Language Modeling (MLM)
type: concept
sources: [raw/bert-paper.md]
related: [pretraining, next-token-prediction, encoder-decoder]
created: 2026-04-08
updated: 2026-04-08
---

# Masked Language Modeling (MLM)

BERT 提出的预训练目标。随机 mask 输入 token，训练模型从双向上下文预测被 mask 的词。

## 与 Next Token Prediction 的对比

| | MLM (BERT) | [[next-token-prediction]] (GPT) |
|---|------------|-------------------------------|
| 方向 | 双向（看所有 token） | 单向（只看前面的 token） |
| 训练 | 预测被 mask 的 ~15% token | 预测每个位置的下一个 token |
| 架构 | Encoder-only | Decoder-only |
| 优势 | 深层双向理解 | 天然支持文本生成 |
| 劣势 | 不能直接生成文本 | 无法利用右侧上下文 |

## Mask 策略

对被选中的 15% token：
- 80% 替换为 `[MASK]` 特殊 token
- 10% 替换为随机 token
- 10% 保持不变

为什么不全部用 `[MASK]`？因为 fine-tuning 时输入不含 `[MASK]`，保持一部分原始 token 减少 pre-train/fine-tune 的 mismatch。

## 历史地位

MLM 开启了 encoder-only 的预训练路线（BERT → RoBERTa → ALBERT → DeBERTa），但现代 LLM 几乎全部采用 decoder-only 的 [[next-token-prediction]]。MLM 的双向理解理念在某些任务（NER、分类、检索）中仍有优势。
