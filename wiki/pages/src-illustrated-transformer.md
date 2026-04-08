---
title: "来源摘要：The Illustrated Transformer"
type: source-summary
sources: [raw/illustrated-transformer.md]
related: [transformer, self-attention, multi-head-attention, positional-encoding, encoder-decoder]
created: 2026-04-08
updated: 2026-04-08
---

# The Illustrated Transformer

**作者**: Jay Alammar | **发布**: 2018-06-27 | **类型**: 博客教程
**链接**: https://jalammar.github.io/illustrated-transformer/

被 Stanford、Harvard、MIT、Princeton、CMU 等大学课程引用，公认最佳 Transformer 可视化入门。2025 年扩展为书籍 [LLM-book.com](https://llm-book.com/)。

## 核心要点

### 1. 高层架构
- Transformer 由 **encoding component** 和 **decoding component** 组成
- Encoder 堆叠 6 层（数量可调），每层包含 **self-attention** + **feed-forward network** 两个子层
- Decoder 同样 6 层，额外多一层 **encoder-decoder attention**

### 2. Self-Attention 机制
- 解决指代消歧问题（"it" 指 "animal" 还是 "street"？）
- 6 步计算流程：
  1. 为每个输入词生成 **Q(Query)、K(Key)、V(Value)** 三个向量（通过乘以训练好的 W^Q、W^K、W^V 矩阵）
  2. 对目标词的 Q 与所有词的 K 做 **dot product** 得到分数
  3. 除以 √d_k（论文中 d_k=64）稳定梯度
  4. 通过 **softmax** 归一化为概率
  5. 用 softmax 分数加权各词的 V 向量
  6. **求和**得到该位置的输出向量
- 矩阵形式：Attention(Q, K, V) = softmax(QK^T / √d_k) · V

### 3. Multi-Head Attention
- 使用 **8 个并行的 attention head**（8 组独立的 W^Q/W^K/W^V）
- 每个 head 关注不同的 representation subspace
- 8 个输出矩阵 **concat** 后乘以 W^O 压回原始维度
- 例：编码 "it" 时，一个 head 聚焦 "animal"，另一个聚焦 "tired"

### 4. Positional Encoding
- Transformer 本身没有序列顺序概念，需要额外注入位置信息
- 使用 sin/cos 函数生成位置向量，**加到** word embedding 上
- 左半用 sine，右半用 cosine，可泛化到训练中未见过的更长序列

### 5. Residual Connection & Layer Norm
- 每个子层（self-attention、FFN）都有 **residual connection**（跳跃连接）
- 之后接 **layer normalization**
- 公式：LayerNorm(x + Sublayer(x))

### 6. Decoder 特殊之处
- Self-attention 是 **masked** 的——只能看到已生成的前面的位置
- Encoder-decoder attention：Q 来自 decoder 下层，K/V 来自 encoder 顶层输出
- 最终通过 **Linear + Softmax** 将向量映射为词汇表上的概率分布

### 7. 训练与推理
- 训练时用 **cross-entropy loss** 比较预测分布与 one-hot 目标
- 推理时可用 **greedy decoding**（取最高概率词）或 **beam search**（保留 top-k 候选）

## 文章价值
- 39 张可视化图解，从黑箱到细节逐步展开
- 是学习 [[transformer]] 的最佳第一站，适合零基础建立直觉
- 后续可对照 [[src-annotated-transformer]] 看代码实现，再读 [[src-attention-is-all-you-need]] 原论文
