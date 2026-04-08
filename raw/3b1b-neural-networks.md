---
title: "Neural Networks (3Blue1Brown)"
author: Grant Sanderson (3Blue1Brown)
playlist: https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi
date_fetched: 2026-04-08
type: video-series
transcripts: raw/transcripts/clean/3b1b-nn-*.txt
---

# Neural Networks — 3Blue1Brown

播放列表：[Neural networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)
视频总数：9
总观看量：~10.2M（播放列表页面统计）
最后更新：2025-09-26

系列简介：Learn the basics of neural networks and backpropagation, one of the most important algorithms for the modern world.

---

## 第 1 集：But what is a neural network? | Deep Learning Chapter 1

- **视频 ID**：aircAruvnKk
- **时长**：18:40
- **观看量**：22M

### 核心内容

- 什么是 neuron、为什么有 layer、背后的数学是什么
- 以手写数字识别（MNIST）为例，直观解释 neural network 的结构
- neuron 作为 0~1 之间的激活值，layer 之间的 weight 和 bias
- 引入 sigmoid / ReLU 等 activation function 的动机

---

## 第 2 集：Gradient descent, how neural networks learn | Deep Learning Chapter 2

- **视频 ID**：IHZwWFHWa-w
- **时长**：20:33
- **观看量**：8.9M

### 核心内容

- Cost function 的定义与直觉理解
- Gradient descent 的几何含义：在高维参数空间中沿最陡方向下降
- 训练 neural network 的完整流程：前向传播、计算 cost、反向调整 weight
- 参考资源：Michael Nielsen《Neural Networks and Deep Learning》、Chris Olah 博客、Distill

---

## 第 3 集：Backpropagation, intuitively | Deep Learning Chapter 3

- **视频 ID**：Ilg3gGewQ5U
- **时长**：12:47
- **观看量**：5.9M

### 章节

| 时间 | 内容 |
|------|------|
| 0:00 | Introduction |
| 0:23 | Recap |
| 3:07 | Intuitive walkthrough example |
| 9:33 | Stochastic gradient descent |
| 12:28 | Final words |

### 核心内容

- Neural network 学习时"实际发生了什么"
- 直观解释 backpropagation：看到 2 时被激活的 neuron 与"想到 2"的 neuron 之间的连接被增强
- Stochastic gradient descent (SGD)：用 mini-batch 近似全量梯度
- 用动画可视化使复杂概念变得直观

---

## 第 4 集：Backpropagation calculus | Deep Learning Chapter 4

- **视频 ID**：tIeHLnjs5U8
- **时长**：10:18
- **观看量**：3.7M

### 章节

| 时间 | 内容 |
|------|------|
| 0:38 | The Chain Rule in networks |
| 3:56 | Computing relevant derivatives |
| 4:45 | Understanding derivative meanings |
| 5:39 | Sensitivity to weights and biases |
| 6:42 | Layers with additional neurons |
| 9:13 | Recap |

### 核心内容

- 用更形式化的数学语言描述 backpropagation 的直觉
- Chain rule 在 network 中的应用
- 对 weight 和 bias 的 sensitivity 分析（偏导数的含义）
- 多 neuron layer 的推广
- 补充说明：实际实现用向量化公式（Hadamard product、weight matrix transpose）
- Backpropagation 是 reverse mode differentiation 的特例

---

## 第 5 集：Large Language Models explained briefly

- **视频 ID**：LPZh9BOjkQs
- **时长**：7:58
- **观看量**：5.8M

### 核心内容

- LLM、chatbot、pretraining、transformer 的入门概述
- LLM 本质上是一个"预测下一个词的复杂数学函数"
- 为 Computer History Museum 展览制作的概览视频
- 作为深入系列（Chapter 5-7）的导引

---

## 第 6 集：Transformers, the tech behind LLMs | Deep Learning Chapter 5

- **视频 ID**：wjZofJX0v4M
- **时长**：27:14
- **观看量**：9.7M

### 章节

| 时间 | 内容 |
|------|------|
| 0:00 | Predict, sample, repeat |
| 3:03 | Inside a transformer |
| 6:36 | Chapter layout |
| 7:20 | The premise of Deep Learning |
| 12:27 | Word embeddings |
| 18:25 | Embeddings beyond words |
| 20:22 | Unembedding |
| 22:22 | Softmax with temperature |
| 26:03 | Up next |

### 核心内容

- LLM 的数据流可视化：predict → sample → repeat
- Transformer 内部结构总览
- Deep learning 的核心前提：用大量参数拟合复杂函数
- Word embedding 的直觉与几何意义（引用 Word2Vec 论文 arxiv:1301.3781）
- Embedding 不仅编码词义，还编码位置和上下文信息
- Unembedding：从向量空间映射回词汇表
- Softmax with temperature：控制输出分布的锐度
- 参考资源：Andrej Karpathy "Build a GPT from scratch"、Anthropic Transformer Circuits

---

## 第 7 集：Attention in transformers, step-by-step | Deep Learning Chapter 6

- **视频 ID**：eMlx5fFNoYc
- **时长**：26:10
- **观看量**：3.9M

### 章节

| 时间 | 内容 |
|------|------|
| 0:00 | Recap on embeddings |
| 1:39 | Motivating examples |
| 4:29 | The attention pattern |
| 11:08 | Masking |
| 12:42 | Context size |
| 13:10 | Values |
| 15:44 | Counting parameters |
| 18:21 | Cross-attention |
| 19:19 | Multiple heads |
| 22:16 | The output matrix |
| 23:19 | Going deeper |
| 24:54 | Ending |

### 核心内容

- 从 embedding recap 出发，逐步拆解 attention mechanism
- Attention pattern：Query-Key 点积如何决定"谁关注谁"
- Masking：autoregressive 模型中防止"看到未来"
- Context size 的限制与影响
- Value matrix：attention 权重如何加权提取信息
- 参数量计算：Q、K、V、O 矩阵的参数规模
- Cross-attention：encoder-decoder 架构中的跨序列注意力
- Multi-head attention：多个 head 并行学习不同的注意力模式
- Output matrix 的作用

---

## 第 8 集：How might LLMs store facts | Deep Learning Chapter 7

- **视频 ID**：9-Jl0dxWQs8
- **时长**：22:43
- **观看量**：1.99M

### 章节

| 时间 | 内容 |
|------|------|
| 0:00 | Where facts in LLMs live |
| 2:15 | Quick refresher on transformers |
| 4:39 | Assumptions for our toy example |
| 6:07 | Inside a multilayer perceptron |
| 15:38 | Counting parameters |
| 17:04 | Superposition |
| 21:37 | Up next |

### 核心内容

- 拆解 transformer 中的 MLP（multilayer perceptron）层
- 探讨事实知识如何被存储在 MLP 的 weight 中
- 用 toy example 直觉化理解 MLP 的计算过程
- 参数量分析：MLP 层占模型参数的大部分
- Superposition：neuron 如何在有限维度中编码超量特征
- 引用 DeepMind 和 Anthropic 的 mechanistic interpretability 研究
- 参考资源：Alignment Forum、相关学术论文

---

## 第 9 集：But how do AI images and videos actually work? | Guest video by Welch Labs

- **视频 ID**：iv-5mZ_9CPY
- **时长**：37:20
- **观看量**：1.7M
- **作者**：Stephen Welch (Welch Labs)，Grant Sanderson 协助审阅

### 章节

| 时间 | 内容 |
|------|------|
| 3:37 | CLIP |
| 6:25 | Shared Embedding Space |
| 8:16 | Diffusion Models & DDPM |
| 11:44 | Learning Vector Fields |
| 22:00 | DDIM |
| 25:25 | DALL-E 2 |
| 26:37 | Conditioning |
| 30:02 | Guidance |
| 33:39 | Negative Prompts |

### 核心内容

- Diffusion model 的数学原理：从噪声中恢复图像
- CLIP：文本与图像的共享 embedding space
- DDPM（Denoising Diffusion Probabilistic Models）：逐步去噪的生成过程
- 学习 vector field：噪声到图像的映射
- DDIM（Denoising Diffusion Implicit Models）：更高效的采样方法
- DALL-E 2 的架构与工作原理
- Conditioning：如何将文本条件注入 diffusion 过程
- Classifier-free guidance：控制生成结果与文本提示的匹配程度
- Negative prompts：通过"反向引导"避免不想要的生成内容
- 参考论文：Jonathan Ho (DDPM, Classifier Free Guidance)、Preetum Nakkiran diffusion tutorial
