---
title: "来源摘要：Neural Networks (3Blue1Brown)"
type: source-summary
sources: [raw/3b1b-neural-networks.md, raw/transcripts/clean/3b1b-nn-*.txt]
related: [backpropagation, transformer, self-attention, positional-encoding, language-modeling, decoding-strategies]
created: 2026-04-08
updated: 2026-04-08
---

# Neural Networks — 3Blue1Brown

**作者**: Grant Sanderson (3Blue1Brown) | **格式**: YouTube 视频系列（9 集）
**链接**: https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi

以精美动画著称的数学可视化频道。这个系列用动画从直觉到数学逐步讲清神经网络和 Transformer，是建立几何直觉的最佳资源。

## 系列结构

### Part 1: 经典 Neural Network 基础（Ch.1-4）

| # | 标题 | 时长 | 核心概念 |
|---|------|------|---------|
| 1 | But what is a neural network? | 18:40 | Neuron, layer, weight, bias, activation function (sigmoid/ReLU) |
| 2 | Gradient descent | 20:33 | Cost function, gradient descent 几何含义, 训练流程 |
| 3 | Backpropagation, intuitively | 12:47 | [[backpropagation]] 直觉, SGD, mini-batch |
| 4 | Backpropagation calculus | 10:18 | Chain rule, 偏导数, reverse mode differentiation |

### Part 2: LLM & Transformer 深入（Ch.5-7 + 概览）

| # | 标题 | 时长 | 核心概念 |
|---|------|------|---------|
| 5 | LLMs explained briefly | 7:58 | LLM 全局概览，为 Ch.6-8 导引 |
| 6 | Transformers, the tech behind LLMs | 27:14 | [[transformer]] 数据流, word embedding, unembedding, softmax with temperature |
| 7 | Attention in transformers, step-by-step | 26:10 | [[self-attention]] 逐步拆解, Q/K/V, masking, [[multi-head-attention]], 参数量分析 |
| 8 | How might LLMs store facts | 25:29 | MLP 层如何存储事实知识, superposition, 可解释性 |

### 番外

| # | 标题 | 时长 | 说明 |
|---|------|------|------|
| 9 | But how do AI images and videos work? (Welch Labs) | 27:57 | Guest video, diffusion model（与 LLM 主线无直接关系） |

## 与其他教学资源的对比

| 资源 | 侧重 | 适合 |
|------|------|------|
| **3Blue1Brown** | 数学直觉 + 几何可视化 | 建立对 attention、gradient 等的**视觉直觉** |
| **[[src-karpathy-zero-to-hero]]** | 从零写代码 | 理解每一行**实现细节** |
| **[[src-illustrated-transformer]]** | 架构图解 | 理解**组件间数据流** |

三者互补，建议顺序：3Blue1Brown（直觉）→ Illustrated Transformer（架构）→ Karpathy（代码）。

## 价值

- 全网最好的 neural network **数学可视化**
- Ch.6-7 对 embedding、attention 的动画讲解是独一无二的
- Ch.8 (How LLMs store facts) 涉及前沿可解释性研究（superposition），其他入门资源少见
- 累计观看量 ~60M+，被广泛推荐为深度学习入门第一站
