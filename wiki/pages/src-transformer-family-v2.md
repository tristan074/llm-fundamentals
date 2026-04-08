---
title: "来源摘要：The Transformer Family Version 2.0"
type: source-summary
sources: [raw/transformer-family-v2-weng.md]
related: [transformer, self-attention, positional-encoding, inference-optimization]
created: 2026-04-08
updated: 2026-04-08
---

# The Transformer Family Version 2.0

**作者**: Lilian Weng | **链接**: https://lilianweng.github.io/posts/2023-01-27-the-transformer-family-v2/

系统梳理 Transformer 架构变体全家族的综述博客。覆盖从基础到前沿的各种改进。

## 涵盖的架构类别

### 1. 基础回顾
- Attention 机制、[[positional-encoding]]（含 RoPE 详解）

### 2. 长上下文方案
- Transformer-XL（segment-level recurrence）
- Compressive Transformer
- kNN-LM、Memorizing Transformer
- ALiBi（注意力线性偏置）

### 3. 高效 Attention
- **Sparse**: Sparse Transformer, Longformer, Big Bird
- **低秩近似**: Linformer
- **核方法**: Random Feature Attention, Performer
- **路由**: Routing Transformer

### 4. 自适应模型
- Adaptive attention span
- CALM（自适应深度）

### 5. Transformer for RL
- GTrXL, Decision Transformer

## 价值

- 对理解 [[transformer]] 变体的全局视野极有帮助
- 数学公式和图解保留完整
- 与 [[src-illustrated-transformer]] 互补：后者讲基础，本文讲变体
