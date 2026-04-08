---
title: "来源摘要：Neural Networks: Zero to Hero"
type: source-summary
sources: [raw/karpathy-zero-to-hero.md, raw/transcripts/clean/zero-to-hero-*.txt]
related: [backpropagation, language-modeling, transformer, tokenization, pretraining, andrej-karpathy]
created: 2026-04-08
updated: 2026-04-08
---

# Neural Networks: Zero to Hero

**作者**: [[andrej-karpathy]] | **格式**: YouTube 视频系列（10 集，~19h20m）
**链接**: https://karpathy.ai/zero-to-hero.html
**前置要求**: Python 编程 + 高中微积分

公认最好的从零理解深度学习和 LLM 的课程。从 backpropagation 基础逐步构建到完整的 GPT-2 复现。

## 系列概览

| # | 标题 | 时长 | 核心概念 | 配套代码 |
|---|------|------|---------|---------|
| 1 | Building Micrograd | 2h25m | [[backpropagation]], autograd, 计算图 | [micrograd](https://github.com/karpathy/micrograd) |
| 2 | Building Makemore | 1h57m | Bigram [[language-modeling]], 频率统计 vs 神经网络 | [makemore](https://github.com/karpathy/makemore) |
| 3 | Makemore Part 2: MLP | 1h15m | MLP 语言模型, embedding, mini-batch | makemore |
| 4 | Makemore Part 3 | 1h55m | Activations, gradients, BatchNorm | makemore |
| 5 | Makemore Part 4 | 1h55m | 手动实现 backprop（成为 "backprop ninja"） | makemore |
| 6 | Makemore Part 5: WaveNet | 56m | 扩张因果卷积, 层级架构 | makemore |
| 7 | **Let's Build GPT** | 1h56m | 从零实现 [[transformer]], [[self-attention]] | [ng-video-lecture](https://github.com/karpathy/ng-video-lecture) |
| 8 | State of GPT | 42m | [[pretraining]] → SFT → RLHF 流水线 | — |
| 9 | **GPT Tokenizer** | 2h13m | BPE [[tokenization]] 从零实现 | [minbpe](https://github.com/karpathy/minbpe) |
| 10 | **Reproduce GPT-2** | 4h01m | 完整复现 GPT-2 124M | [build-nanogpt](https://github.com/karpathy/build-nanogpt) |

## 关键学习路径

### 阶段 1: 神经网络基础（Ep 1-6）
- Ep 1 从零构建 autograd 引擎，彻底理解 backpropagation
- Ep 2-6 用字符级语言模型学习核心训练技巧：embedding、MLP、BatchNorm、梯度诊断

### 阶段 2: Transformer（Ep 7-8）
- Ep 7 从零实现 GPT（decoder-only transformer），涵盖 [[self-attention]]、[[multi-head-attention]]、[[positional-encoding]]、[[layer-normalization]]
- Ep 8 综述 GPT 训练流水线：pretraining → SFT → reward modeling → RLHF

### 阶段 3: 完整 LLM（Ep 9-10）
- Ep 9 从零实现 BPE tokenizer，深入理解 [[tokenization]] 对模型行为的影响
- Ep 10 完整复现 GPT-2 124M 训练（~1h/$10），包含数据加载、分布式训练、评估

## 配套仓库

| 仓库 | 说明 |
|------|------|
| [nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero) | 主仓库，所有 Jupyter notebooks |
| [micrograd](https://github.com/karpathy/micrograd) | 微型 autograd 引擎 |
| [makemore](https://github.com/karpathy/makemore) | 字符级语言模型 |
| [minbpe](https://github.com/karpathy/minbpe) | BPE tokenizer 实现 |
| [build-nanogpt](https://github.com/karpathy/build-nanogpt) | GPT-2 复现（逐 commit 构建） |
| [llm.c](https://github.com/karpathy/llm.c) | 纯 C/CUDA LLM 训练 |
