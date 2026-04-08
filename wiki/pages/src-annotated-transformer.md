---
title: "来源摘要：The Annotated Transformer"
type: source-summary
sources: [raw/annotated-transformer.md]
related: [transformer, self-attention, multi-head-attention, positional-encoding, encoder-decoder]
created: 2026-04-08
updated: 2026-04-08
---

# The Annotated Transformer

**作者**: Harvard NLP (Alexander Rush et al.) | **链接**: https://nlp.seas.harvard.edu/annotated-transformer/
**类型**: 代码教程（PyTorch 实现）

逐行用 PyTorch 实现 "Attention Is All You Need" 原论文的完整模型。是论文与代码对照阅读的最佳资源。

## 内容结构

### Part 1: Model Architecture
- Encoder/Decoder 堆叠实现（`clones`, `LayerNorm`, `SublayerConnection`）
- [[multi-head-attention]] 的完整实现（Q/K/V 投影、scaled dot-product、concat + W^O）
- Position-wise FFN 实现
- Embedding + [[positional-encoding]]（sin/cos）
- 完整模型组装（`make_model` 函数）

### Part 2: Model Training
- Batch 和 masking 处理（decoder 的 causal mask）
- 训练循环实现
- Optimizer：Adam + warmup lr schedule（论文公式 3）
- 正则化：dropout + label smoothing
- 合成数据上的验证示例（copy task）

### Part 3: Real World Example
- 真实数据加载（Multi30k 德英翻译数据集）
- BPE tokenization（使用 spacy）
- 训练系统完整运行
- Greedy decoding 实现

### Attention 可视化
- Encoder self-attention 各 head 的可视化
- Decoder self-attention 可视化
- Decoder-encoder cross-attention 可视化

## 价值

- **代码与论文一一对应**：每段代码旁边都有论文相关段落的引用
- **可运行**：完整的训练 pipeline，可以在 Colab 上直接跑
- **渐进式**：先合成数据验证，再真实数据训练
- 补充了论文中省略的工程细节（如 mask 的具体实现、batch 处理）

## 学习建议

最佳使用方式是与 [[src-attention-is-all-you-need]] 原论文对照阅读：
1. 读论文某一节的理论描述
2. 读 Annotated Transformer 对应部分的代码实现
3. 尝试修改代码理解每个组件的作用

注意：文章中部分图片为 Jupyter notebook 内嵌的 blob URL，无法直接外部访问。
