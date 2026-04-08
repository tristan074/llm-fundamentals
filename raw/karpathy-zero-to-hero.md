---
title: "Neural Networks: Zero to Hero"
author: Andrej Karpathy
url: https://karpathy.ai/zero-to-hero.html
playlist: https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ
date_fetched: 2026-04-08
type: video-series
transcripts: raw/transcripts/clean/zero-to-hero-*.txt
---

# Neural Networks: Zero to Hero

Andrej Karpathy 的深度学习入门系列课程。从 backpropagation 基础出发，逐步构建到现代 Transformer 语言模型（GPT）。前置要求：扎实的 Python 编程能力和高中水平的微积分基础。

全系列共 10 集，总时长约 19 小时 20 分钟。

## 配套 GitHub 仓库

| 仓库 | 说明 |
|------|------|
| [nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero) | 课程主仓库，包含所有 Jupyter notebook |
| [micrograd](https://github.com/karpathy/micrograd) | 微型 autograd 引擎，教学用 backpropagation 实现 |
| [makemore](https://github.com/karpathy/makemore) | 字符级语言模型（bigram、MLP、CNN） |
| [nanoGPT](https://github.com/karpathy/nanoGPT) | 最简 GPT 训练/微调仓库（已废弃，被 nanochat 取代） |
| [ng-video-lecture](https://github.com/karpathy/ng-video-lecture) | "Let's build GPT" 视频配套代码 |
| [minbpe](https://github.com/karpathy/minbpe) | Byte Pair Encoding tokenizer 实现 |
| [build-nanogpt](https://github.com/karpathy/build-nanogpt) | "Let's reproduce GPT-2" 视频配套代码，逐 commit 构建 |
| [llm.c](https://github.com/karpathy/llm.c) | 纯 C/CUDA 实现的 LLM 训练，90 分钟/$20 复现 GPT-2 |

---

## Ep 1: The Spelled-Out Intro to Neural Networks and Backpropagation: Building Micrograd

- **时长**：2h25m52s
- **YouTube**：https://www.youtube.com/watch?v=VMj-3S1tku0
- **配套代码**：https://github.com/karpathy/micrograd
- **Notebook**：https://github.com/karpathy/nn-zero-to-hero/tree/master/lectures/micrograd

### 概述

最详尽的 backpropagation 逐步讲解。仅假设基础 Python 知识和高中微积分。从零构建一个微型 autograd 引擎 micrograd，实现完整的神经网络训练。

### 核心内容

- 单变量函数的导数（数值/解析）
- 多变量函数的偏导数
- 构建 Value 对象和计算图的可视化
- 手动 backpropagation：简单表达式 → 单个 neuron
- 为每个运算实现 backward 函数
- 处理一个节点被多次使用的 bug（梯度累加）
- 将 tanh 拆解为更细粒度的运算
- 与 PyTorch 的对比验证
- 构建 neural net 库（MLP）：Layer、Neuron 类
- 创建数据集、loss 函数、参数收集
- 手动 gradient descent 优化训练
- micrograd 完整代码走读
- PyTorch 中 tanh 的 backward pass 源码

### 章节时间线

| 时间 | 内容 |
|------|------|
| 00:00 | intro |
| 00:25 | micrograd 概览 |
| 08:08 | 单输入函数的导数 |
| 14:12 | 多输入函数的导数 |
| 19:09 | 构建 Value 对象和计算图可视化 |
| 32:10 | 手动 backprop #1：简单表达式 |
| 51:10 | 单步优化预览 |
| 52:52 | 手动 backprop #2：一个 neuron |
| 1:09:02 | 为每个运算实现 backward |
| 1:17:32 | 整个表达式图的 backward |
| 1:22:28 | 修复节点多次使用的 bug |
| 1:27:05 | 拆解 tanh，更多运算练习 |
| 1:39:31 | PyTorch 对比验证 |
| 1:43:55 | 构建 neural net 库（MLP） |
| 1:51:04 | 创建数据集，loss 函数 |
| 1:57:56 | 收集所有参数 |
| 2:01:12 | gradient descent 训练 |
| 2:14:03 | 总结，走向现代神经网络 |
| 2:16:46 | GitHub 完整代码走读 |
| 2:21:10 | PyTorch 中 tanh backward 源码 |

---

## Ep 2: The Spelled-Out Intro to Language Modeling: Building Makemore

- **时长**：1h57m45s
- **YouTube**：https://www.youtube.com/watch?v=PaCmpygFfXo
- **配套代码**：https://github.com/karpathy/makemore
- **Notebook**：https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/makemore/makemore_part1_bigrams.ipynb

### 概述

实现 bigram 字符级语言模型，后续视频将逐步复杂化为现代 Transformer。重点：(1) torch.Tensor 的使用和高效神经网络评估，(2) 语言建模的整体框架——训练、采样、loss 评估（negative log likelihood）。

### 核心内容

- 探索 32k 人名数据集
- 统计 bigram 频率（Python dict → 2D torch tensor）
- 可视化 bigram 频率矩阵
- 从模型中采样生成名字
- 向量化行归一化，tensor broadcasting
- Loss 函数：negative log likelihood
- 模型平滑（fake counts）
- 神经网络方法：one-hot encoding → 线性层 → softmax
- one-hot 编码等价于选择权重矩阵的一行
- 模型平滑作为 regularization loss
- 从神经网络采样

### 章节时间线

| 时间 | 内容 |
|------|------|
| 00:00 | intro |
| 03:03 | 数据集读取和探索 |
| 06:24 | 探索数据集中的 bigrams |
| 09:24 | Python 字典统计 bigrams |
| 12:45 | 2D torch tensor 统计 bigrams（"训练模型"） |
| 18:19 | 可视化 bigram tensor |
| 20:54 | 删除 (S)(E) token，使用单一 `.` token |
| 24:02 | 从模型采样 |
| 36:17 | 向量化行归一化，tensor broadcasting |
| 50:14 | Loss 函数（negative log likelihood） |
| 1:00:50 | 模型平滑（fake counts） |
| 1:02:57 | Part 2：神经网络方法 intro |
| 1:05:26 | 创建神经网络的 bigram 数据集 |
| 1:10:01 | one-hot encoding |
| 1:13:53 | 单线性层 + 矩阵乘法 |
| 1:18:46 | softmax 输出概率 |
| 1:26:17 | 总结，下一步预览 |
| 1:35:49 | 向量化 loss |
| 1:38:36 | backward 和参数更新 |
| 1:42:55 | 完整代码整合 |
| 1:47:49 | one-hot 等价于选择权重矩阵的行 |
| 1:50:18 | 模型平滑 = regularization |
| 1:54:31 | 从神经网络采样 |

---

## Ep 3: Building Makemore Part 2: MLP

- **时长**：1h15m39s
- **YouTube**：https://www.youtube.com/watch?v=TCH_1BHY58I
- **配套代码**：https://github.com/karpathy/makemore
- **Notebook**：https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/makemore/makemore_part2_mlp.ipynb
- **参考论文**：Bengio et al. 2003 "A Neural Probabilistic Language Model"

### 概述

实现多层感知器（MLP）字符级语言模型。引入机器学习的核心基础：模型训练、learning rate 调优、hyperparameters、评估、train/dev/test splits、欠拟合/过拟合等。

### 核心内容

- Bengio et al. 2003 MLP 语言模型论文走读
- 构建训练数据集（context window）
- Embedding lookup table 实现
- Hidden layer 实现 + torch.Tensor 内部机制（storage, views）
- Output layer + negative log likelihood loss
- F.cross_entropy 及其优势
- 训练循环：先 overfit 一个 batch，再扩展到全数据集
- Minibatch 训练
- 寻找好的初始 learning rate
- 数据集划分：train/val/test splits（80/10/10）
- 实验：更大的 hidden layer、更大的 embedding size
- 可视化字符 embeddings
- 从模型采样

### 章节时间线

| 时间 | 内容 |
|------|------|
| 00:00 | intro |
| 01:48 | Bengio et al. 2003 论文走读 |
| 09:03 | 重建训练数据集 |
| 12:19 | embedding lookup table |
| 18:35 | hidden layer + torch.Tensor 内部机制 |
| 29:15 | output layer |
| 29:53 | negative log likelihood loss |
| 32:17 | 网络结构总结 |
| 32:49 | F.cross_entropy |
| 37:56 | 训练循环，overfit 单 batch |
| 41:25 | 全数据集 + minibatch 训练 |
| 45:40 | 寻找好的初始 learning rate |
| 53:20 | train/val/test splits |
| 1:00:49 | 实验：更大 hidden layer |
| 1:05:27 | 可视化字符 embeddings |
| 1:07:16 | 实验：更大 embedding size |
| 1:11:46 | 最终代码总结 |
| 1:13:24 | 从模型采样 |

---

## Ep 4: Building Makemore Part 3: Activations & Gradients, BatchNorm

- **时长**：1h55m57s
- **YouTube**：https://www.youtube.com/watch?v=P6sfmUTpUmc
- **配套代码**：https://github.com/karpathy/makemore
- **Notebook**：https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/makemore/makemore_part3_bn.ipynb
- **参考论文**：Kaiming init (He et al. 2015), BatchNorm (Ioffe & Szegedy 2015)

### 概述

深入 MLP 内部，检查前向传播的激活值统计、反向传播的梯度统计，以及它们缩放不当时的陷阱。学习诊断工具和可视化方法来理解深度网络的健康状态。引入第一个使深度网络训练变得可行的现代创新：Batch Normalization。

### 核心内容

- 修复初始 loss（初始化导致的不均匀概率分布）
- 修复 tanh 饱和问题（激活值统计）
- 计算初始化缩放："Kaiming init"
- Batch Normalization 原理和实现
- ResNet50 实际案例走读
- PyTorch 化代码重构
- 四种诊断可视化：
  - 前向激活值统计
  - 反向梯度统计
  - 完全线性情况下的梯度行为
  - 参数激活值和梯度统计
  - update:data ratio 随时间变化

### 章节时间线

| 时间 | 内容 |
|------|------|
| 00:00 | intro |
| 01:22 | 起始代码 |
| 04:19 | 修复初始 loss |
| 12:59 | 修复 tanh 饱和 |
| 27:53 | 计算 init scale："Kaiming init" |
| 40:40 | Batch Normalization |
| 1:03:07 | BatchNorm 总结 |
| 1:04:50 | 实际案例：ResNet50 走读 |
| 1:14:10 | 讲座总结 |
| 1:18:35 | Part 2：PyTorch 化代码 |
| 1:26:51 | 可视化 #1：前向激活值统计 |
| 1:30:54 | 可视化 #2：反向梯度统计 |
| 1:32:07 | 完全线性情况 |
| 1:36:15 | 可视化 #3：参数统计 |
| 1:39:55 | 可视化 #4：update:data ratio |
| 1:46:04 | 加入 BatchNorm 后的可视化 |
| 1:51:34 | 真正的总结 |

---

## Ep 5: Building Makemore Part 4: Becoming a Backprop Ninja

- **时长**：1h55m24s
- **YouTube**：https://www.youtube.com/watch?v=q8SA3rM6ckI
- **配套代码**：https://github.com/karpathy/makemore
- **Notebook**：https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/makemore/makemore_part4_backprop.ipynb
- **练习 Colab**：https://colab.research.google.com/drive/1WV2oi2fh9XXyldh02wupFQX0wh5ZC-z-

### 概述

不使用 PyTorch autograd 的 loss.backward()，手动对包含 BatchNorm 的 2 层 MLP 进行 backpropagation。逐层手动推导：cross entropy loss → 第二线性层 → tanh → BatchNorm → 第一线性层 → embedding table。在 tensor 层面（而非 micrograd 的 scalar 层面）建立对梯度流动的直觉。

**重要提示**：本视频不适合纯观看，建议配合练习 notebook 动手实现。

### 核心内容

- 为什么要理解 backpropagation（历史和实用价值）
- 原子计算图的 backpropagation 练习
- Bessel's correction 在 BatchNorm 中的作用
- Cross entropy loss 的手动 backward pass
- BatchNorm layer 的手动 backward pass
- 完整整合：所有层的 backward pass

### 章节时间线

| 时间 | 内容 |
|------|------|
| 00:00 | intro：为什么要关心 & 有趣的历史 |
| 07:26 | 起始代码 |
| 13:01 | 练习 1：原子计算图的 backprop |
| 1:05:17 | 插曲：Bessel's correction |
| 1:26:31 | 练习 2：cross entropy loss backward |
| 1:36:37 | 练习 3：BatchNorm backward |
| 1:50:02 | 练习 4：完整整合 |
| 1:54:24 | outro |

---

## Ep 6: Building Makemore Part 5: Building a WaveNet

- **时长**：56m21s
- **YouTube**：https://www.youtube.com/watch?v=t3YJ5hKiMQ0
- **配套代码**：https://github.com/karpathy/makemore
- **Notebook**：https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/makemore/makemore_part5_cnn1.ipynb
- **参考论文**：WaveNet (van den Oord et al. 2016, DeepMind)

### 概述

将之前的 2 层 MLP 加深为树状结构，构建类似 DeepMind WaveNet (2016) 的卷积神经网络架构。在此过程中深入理解 torch.nn 的工作原理，以及典型的深度学习开发流程（大量阅读文档、跟踪多维 tensor 形状、在 notebook 和仓库代码之间切换）。

### 核心内容

- 修复 learning rate 图表
- PyTorch 化代码：layers、containers、torch.nn
- WaveNet 概述和架构
- 将 context size 提升到 8
- 实现 WaveNet 的层级融合结构
- 修复 BatchNorm1d bug
- 扩大模型规模
- 实验框架设计
- Dilated causal convolutions 概念（论文中更高效的实现）
- torch.nn 的设计哲学
- 深度神经网络的开发流程

### 章节时间线

| 时间 | 内容 |
|------|------|
| 00:00 | intro |
| 01:40 | 起始代码走读 |
| 06:56 | 修复 learning rate 图表 |
| 09:16 | PyTorch 化代码 |
| 17:11 | WaveNet 概述 |
| 19:33 | 数据集 context size 提升到 8 |
| 21:36 | 实现 WaveNet |
| 37:41 | 训练 WaveNet：第一次 |
| 38:50 | 修复 BatchNorm1d bug |
| 45:21 | bug 修复后重新训练 |
| 46:07 | 扩大模型规模 |
| 46:58 | 实验框架 |
| 47:44 | dilated causal convolutions |
| 51:34 | torch.nn |
| 52:28 | 深度神经网络开发流程 |
| 54:17 | 展望 |

---

## Ep 7: Let's Build GPT: From Scratch, in Code, Spelled Out

- **时长**：1h56m20s
- **YouTube**：https://www.youtube.com/watch?v=kCc8FmEb1nY
- **配套代码**：https://github.com/karpathy/ng-video-lecture
- **nanoGPT 仓库**：https://github.com/karpathy/nanoGPT
- **参考论文**：Attention Is All You Need (Vaswani et al. 2017), GPT-3 (Brown et al. 2020)

### 概述

从零构建 Generatively Pretrained Transformer (GPT)，参照 "Attention is All You Need" 论文和 OpenAI 的 GPT-2/GPT-3。讨论与 ChatGPT 的关联。GitHub Copilot（本身是一个 GPT）辅助写 GPT 代码（meta!）。建议先看 makemore 系列以熟悉 autoregressive language modeling 框架。

### 核心内容

- Shakespeare 数据集，字符级 tokenization
- Data loader：batches of chunks
- Bigram 基线模型
- **Self-attention 的关键推导**：
  - Version 1：用 for loop 平均过去的 context（最弱聚合）
  - Version 2：矩阵乘法作为加权聚合
  - Version 3：加入 softmax
  - **Version 4（核心）：self-attention**
- Attention 的六个关键注意事项：
  - Attention as communication
  - Attention 没有空间概念，在集合上操作
  - Batch dimension 之间没有通信
  - Encoder blocks vs. decoder blocks
  - Attention vs. self-attention vs. cross-attention
  - Scaled attention：为什么除以 sqrt(head_size)
- 构建完整 Transformer：
  - Multi-headed self-attention
  - Feedforward layers
  - Residual connections
  - LayerNorm（与 BatchNorm 的关系）
  - Dropout
- Encoder vs. decoder vs. both Transformers
- nanoGPT 快速走读
- ChatGPT、GPT-3、pretraining vs. finetuning、RLHF

### 章节时间线

| 时间 | 内容 |
|------|------|
| 00:00 | intro：ChatGPT、Transformers、nanoGPT、Shakespeare |
| 07:52 | 读取和探索数据 |
| 09:28 | tokenization，train/val split |
| 14:27 | data loader |
| 22:11 | bigram 基线模型 |
| 34:53 | 训练 bigram 模型 |
| 38:00 | 移植到脚本 |
| 42:13 | V1：for loop 平均 context |
| 47:11 | 矩阵乘法 = 加权聚合 |
| 51:54 | V2：矩阵乘法 |
| 54:42 | V3：softmax |
| 58:26 | 代码清理 |
| 1:00:18 | positional encoding |
| 1:02:00 | **V4：self-attention（核心）** |
| 1:11:38 | 注意事项 1-6 |
| 1:19:11 | 插入 self-attention block |
| 1:21:59 | multi-headed self-attention |
| 1:24:25 | feedforward layers |
| 1:26:48 | residual connections |
| 1:32:51 | LayerNorm |
| 1:37:49 | 扩大模型 + dropout |
| 1:42:39 | encoder vs. decoder |
| 1:46:22 | nanoGPT 走读 |
| 1:48:53 | ChatGPT、pretraining、finetuning、RLHF |

---

## Ep 8: State of GPT

- **时长**：42m40s
- **YouTube**：https://www.youtube.com/watch?v=bZQun8Y4L2A
- **演讲场合**：Microsoft Build 2023
- **Slides PDF**：https://karpathy.ai/stateofgpt.pdf

### 概述

在 Microsoft Build 2023 发表的演讲。系统讲解 GPT 系列助手（如 ChatGPT）的训练流水线：从 tokenization 到 pretraining、supervised finetuning (SFT)、RLHF。以及模型的有效使用：prompting 策略、finetuning 方法、工具生态和未来扩展。

### 核心内容

- **训练流水线四阶段**：
  - Pretraining（数月，数千 GPU）
  - Supervised Finetuning / SFT（数小时到数天）
  - Reward Modeling
  - Reinforcement Learning from Human Feedback (RLHF)
- Base model vs. assistant model 的区别（base model 不是 assistant，只是补全文本）
- 数据收集和 tokenization
- Chain-of-thought prompting 和 self-reflection
- 实用指导：
  - Prompt engineering 策略
  - LoRA 等 finetuning 方法
  - Tool use（计算器、代码解释器、搜索）
  - 检索增强（RAG）和 context window 优化
- 推荐场景：低风险应用、有人类监督、灵感生成、Copilot 模式
- 局限性：偏见、hallucination、推理错误、知识截止、prompt injection

---

## Ep 9: Let's Build the GPT Tokenizer

- **时长**：2h13m34s
- **YouTube**：https://www.youtube.com/watch?v=zduSFxRajkE
- **配套代码**：https://github.com/karpathy/minbpe
- **Colab**：https://colab.research.google.com/drive/1y0KnCFZvGVf_odSfcNAws6kcDD7HsI0L

### 概述

Tokenizer 是 LLM 中必要且无处不在的组件，负责 string 和 token 之间的转换。它有自己的训练集、训练算法（Byte Pair Encoding），以及 encode() 和 decode() 两个基本函数。从零构建 GPT 系列使用的 tokenizer。揭示 LLM 的许多怪异行为其实源于 tokenization。

### 核心内容

- Tokenization 相关的 LLM 问题
- 通过 tiktokenizer Web UI 理解 tokenization
- Python 中的字符串、Unicode code points
- Unicode 字节编码：ASCII、UTF-8、UTF-16、UTF-32
- "如果能删掉 tokenization 就好了"
- **Byte Pair Encoding (BPE) 算法**：
  - 统计连续 pair 频率
  - 合并最频繁的 pair
  - 训练循环和压缩率
- Tokenizer 与 LLM 是完全独立的阶段
- decode()：tokens → strings 实现
- encode()：strings → tokens 实现
- Regex patterns 强制按类别分割
- tiktoken 库：GPT-2 vs. GPT-4 的 regex 差异
- OpenAI 发布的 GPT-2 encoder.py 走读
- Special tokens 处理
- **minbpe 练习**：自己实现 GPT-4 tokenizer
- sentencepiece 库（Llama 2 的 tokenizer）
- Vocabulary size 如何设定
- 训练新 tokens，prompt 压缩示例
- 多模态 tokenization：图像、视频、音频的 vector quantization
- 回顾和解释 LLM tokenization 的各种怪癖

### 章节时间线

| 时间 | 内容 |
|------|------|
| 00:00 | intro：tokenization 和 GPT-2 论文 |
| 05:50 | tiktokenizer Web UI 示例 |
| 14:56 | Python 字符串，Unicode code points |
| 18:15 | Unicode 字节编码 |
| 22:47 | 畅想：删掉 tokenization |
| 23:50 | BPE 算法走读 |
| 27:02 | 开始实现 |
| 28:35 | 统计 pair 频率 |
| 30:36 | 合并最频繁 pair |
| 34:58 | 训练 tokenizer：while 循环和压缩率 |
| 39:20 | tokenizer/LLM 关系图 |
| 42:47 | decode：tokens → strings |
| 48:21 | encode：strings → tokens |
| 57:36 | regex patterns 分割 |
| 1:11:38 | tiktoken 库，GPT-2/GPT-4 regex 差异 |
| 1:14:59 | GPT-2 encoder.py 走读 |
| 1:18:26 | special tokens |
| 1:25:28 | minbpe 练习 |
| 1:28:42 | sentencepiece 库（Llama 2） |
| 1:43:27 | vocabulary size 设定 |
| 1:48:11 | 训练新 tokens，prompt 压缩 |
| 1:49:58 | 多模态 tokenization |
| 1:51:41 | LLM tokenization 怪癖解释 |
| 2:10:20 | 最终建议 |

---

## Ep 10: Let's Reproduce GPT-2 (124M)

- **时长**：4h01m26s
- **YouTube**：https://www.youtube.com/watch?v=l8pRSuU81PU
- **配套代码**：https://github.com/karpathy/build-nanogpt
- **nanoGPT 仓库**：https://github.com/karpathy/nanoGPT
- **llm.c 仓库**：https://github.com/karpathy/llm.c
- **参考论文**：Attention Is All You Need, GPT-2 paper, GPT-3 paper

### 概述

从空文件开始完整复现 GPT-2 (124M)。覆盖全流程：构建网络 → 优化训练速度 → 设置训练参数（按 GPT-2/GPT-3 论文） → 运行训练 → 次日查看结果。本视频可视为构建 nanoGPT 仓库的过程，最终代码约 90% 相似。

### 核心内容

- **Section 1：实现 GPT-2 nn.Module**
  - 探索 OpenAI GPT-2 (124M) checkpoint
  - 加载 HuggingFace GPT-2 参数
  - 前向传播获取 logits
  - Sampling：init、prefix tokens、tokenization
  - 训练：data batches (B,T) → logits (B,T,C)
  - Cross entropy loss
  - 优化循环：overfit 单 batch
  - Data loader lite
  - Parameter sharing：wte 和 lm_head
  - 模型初始化：std 0.02，residual init

- **Section 2：让它变快**
  - GPU 基础，mixed precision，从 1000ms 开始
  - Tensor Cores，TF32 precision → 333ms
  - float16，gradient scalers，bfloat16 → 300ms
  - torch.compile，Python overhead，kernel fusion → 130ms
  - Flash Attention → 96ms
  - "Nice numbers"：vocab size 50257 → 50304 → 93ms

- **Section 3：超参数设置**
  - AdamW optimizer，gradient clipping
  - Learning rate scheduler：warmup + cosine decay
  - Batch size schedule，weight decay，FusedAdamW → 90ms
  - Gradient accumulation
  - Distributed Data Parallel (DDP)

- **Section 4：数据集和评估**
  - GPT-2、GPT-3 使用的数据集，FineWeb (EDU)
  - Validation data split 和 validation loss
  - HellaSwag 评估基准
  - 训练结果：GPT-2、GPT-3 复现
  - llm.c：等效但更快的 C/CUDA 实现

### 章节时间线

| 时间 | 内容 |
|------|------|
| 00:00 | intro |
| 03:39 | 探索 GPT-2 OpenAI checkpoint |
| 13:47 | **Section 1**：实现 GPT-2 nn.Module |
| 28:08 | 加载 HuggingFace 参数 |
| 31:00 | 前向传播 → logits |
| 33:31 | sampling init，tokenization |
| 37:02 | sampling loop |
| 41:47 | 自动检测 device |
| 45:50 | 训练：data batches → logits |
| 52:53 | cross entropy loss |
| 56:42 | overfit 单 batch |
| 1:02:00 | data loader lite |
| 1:06:14 | parameter sharing |
| 1:13:47 | 模型初始化 |
| 1:22:18 | **Section 2**：让它变快（1000ms） |
| 1:28:14 | Tensor Cores，TF32（333ms） |
| 1:39:38 | float16，bfloat16（300ms） |
| 1:48:15 | torch.compile（130ms） |
| 2:00:18 | Flash Attention（96ms） |
| 2:06:54 | vocab size 对齐（93ms） |
| 2:14:55 | **Section 3**：AdamW，gradient clipping |
| 2:21:06 | learning rate scheduler |
| 2:26:21 | batch size，weight decay（90ms） |
| 2:34:09 | gradient accumulation |
| 2:46:52 | Distributed Data Parallel (DDP) |
| 3:10:21 | 数据集：GPT-2/GPT-3/FineWeb |
| 3:23:10 | validation loss，sampling |
| 3:28:23 | HellaSwag 评估，启动训练 |
| 3:43:05 | **Section 4**：次日结果 |
| 3:56:21 | llm.c：C/CUDA 实现 |
| 3:59:39 | 总结 |

---

## 系列时长汇总

| # | 标题 | 时长 |
|---|------|------|
| 1 | Building Micrograd | 2h25m |
| 2 | Building Makemore | 1h57m |
| 3 | Makemore Part 2: MLP | 1h15m |
| 4 | Makemore Part 3: Activations & Gradients, BatchNorm | 1h55m |
| 5 | Makemore Part 4: Becoming a Backprop Ninja | 1h55m |
| 6 | Makemore Part 5: Building a WaveNet | 56m |
| 7 | Let's Build GPT: From Scratch | 1h56m |
| 8 | State of GPT | 42m |
| 9 | Let's Build the GPT Tokenizer | 2h13m |
| 10 | Let's Reproduce GPT-2 (124M) | 4h01m |
| | **总计** | **~19h20m** |
