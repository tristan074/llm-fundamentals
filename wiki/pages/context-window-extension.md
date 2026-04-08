---
title: Context Window Extension
type: concept
sources: [raw/yarn-paper.md, raw/context-length-survey.md]
related: [positional-encoding, self-attention, inference-optimization]
created: 2026-04-08
updated: 2026-04-08
---

# Context Window Extension

将 LLM 的上下文窗口从训练长度（如 4K）扩展到更长（如 128K+）的技术。核心挑战是 [[positional-encoding]] 的外推能力。

## 为什么难？

- [[self-attention]] 的 O(n²) 复杂度随长度急剧增长
- 位置编码（尤其是 learned PE）在训练范围外表现崩溃
- KV cache 内存随长度线性增长

## 方法分类

### 1. 位置编码外推

| 方法 | 原理 | 效果 |
|------|------|------|
| **Position Interpolation** | 将长位置压缩到训练范围内 | 简单有效，Meta 提出 |
| **YaRN** | NTK-aware 插值 + 动态缩放 | 免调优扩展到 128K |
| **LongRoPE** | 非均匀位置插值 | 扩展到 2048K |
| **ALiBi** | attention score 加距离偏置 | 天然支持外推 |

### YaRN 详解
来自 Peng et al., ICLR 2024。改进 RoPE 插值：
- **NTK-aware scaling**：高频维度保持不变（编码局部），低频维度压缩（编码全局位置）
- 加入 attention scaling factor 和 temperature 修正
- 不需要微调即可扩展（但微调 400 步效果更好）

### 2. Attention 近似
- **Sparse Attention**：只计算局部 + 全局的 attention pattern
- **Linear Attention**：用核方法将 O(n²) 降到 O(n)
- **Ring Attention**：分布式计算长序列 attention

### 3. 压缩方法
- **KV Cache 压缩**：量化、token 淘汰、合并
- **Prompt 压缩**：将长 prompt 压缩为短表示

## 现代模型的上下文长度

| 模型 | 上下文 | 方法 |
|------|--------|------|
| GPT-3 | 2K | — |
| Llama 2 | 4K | RoPE |
| Llama 3 | 128K | RoPE + 渐进训练 |
| Claude 3.5 | 200K | 未公开 |
| Gemini 1.5 | 1M+ | Ring Attention 等 |
