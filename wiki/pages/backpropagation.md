---
title: Backpropagation
type: concept
sources: [raw/karpathy-zero-to-hero.md]
related: [transformer, language-modeling]
created: 2026-04-08
updated: 2026-04-08
---

# Backpropagation

神经网络训练的核心算法。通过链式法则（chain rule）从 loss 反向传播梯度到所有参数，指导参数更新方向。

## 核心思想

1. **前向传播 (Forward pass)**: 输入数据经过网络，计算输出和 loss
2. **反向传播 (Backward pass)**: 从 loss 出发，用链式法则逐层计算每个参数的梯度 ∂L/∂w
3. **参数更新**: 用梯度下降（或 Adam 等优化器）更新参数：w = w - lr · ∂L/∂w

## 计算图与自动微分

现代框架（PyTorch、JAX）使用**自动微分 (autograd)**：
- 前向计算时构建计算图（DAG），记录每个运算
- 反向传播时自动遍历图，调用每个运算的 backward 函数
- Karpathy 的 [micrograd](https://github.com/karpathy/micrograd) 用 ~100 行 Python 实现了核心 autograd 引擎

## 关键细节

- **梯度累加**: 一个节点被多次使用时，梯度需要**加起来**而非覆盖
- **拓扑排序**: backward 需要按反拓扑序遍历计算图
- **梯度消失/爆炸**: 深层网络中梯度可能指数衰减或增长，[[residual-connection]] 和 [[layer-normalization]] 是关键缓解手段

## 在 Transformer 中

[[transformer]] 的训练完全依赖 backpropagation（详见 [[src-llm-survey-zhao]] 综述中的训练章节）。关键挑战：
- 模型参数量达数十亿，计算图极大
- [[self-attention]] 的 O(n²) 复杂度使得长序列的梯度计算代价高
- 需要 mixed precision training、gradient checkpointing 等技巧

## 学习资源

最佳入门：[[src-karpathy-zero-to-hero]] Ep 1（Building Micrograd），2h25m 从零构建 autograd 引擎。
