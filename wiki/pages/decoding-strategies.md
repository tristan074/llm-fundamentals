---
title: Decoding Strategies
type: concept
sources: [raw/decoding-strategies-labonne.md, raw/min-p-sampling-paper.md]
related: [next-token-prediction, beam-search, inference-optimization]
created: 2026-04-08
updated: 2026-04-08
---

# Decoding Strategies

LLM 生成文本时，从 [[next-token-prediction]] 输出的概率分布中选择 token 的策略。不同策略在质量、多样性和速度之间取舍。

## 确定性方法

### Greedy Decoding
每步选概率最高的 token。快但容易重复和陷入局部最优。

### Beam Search
维护 k 个最优候选序列。适合翻译等需要确定性输出的场景。详见 [[beam-search]]。

## 采样方法

### Temperature Sampling
用 temperature τ 缩放 logits：softmax(z/τ)
- τ < 1：分布更尖锐（更确定性）
- τ = 1：原始分布
- τ > 1：分布更平坦（更随机/创造性）

### Top-k Sampling
只从概率最高的 k 个 token 中采样。
- 问题：k 固定，但不同位置的概率分布差异很大

### Nucleus Sampling (Top-p)
从累积概率达到 p 的最小 token 集合中采样。
- 自适应：概率集中时选少量 token，分散时选更多
- 通常 p=0.9 或 0.95

### Min-p Sampling
动态截断：只保留概率 ≥ p_base × max_prob 的 token。
- 比 top-p 更稳定，ICLR 2025 oral
- 已被 HuggingFace/vLLM 集成

## 实用建议

| 场景 | 推荐策略 |
|------|---------|
| 代码生成、数学 | Greedy 或 temperature 0 |
| 创意写作 | Top-p + temperature 0.7-1.0 |
| 对话 | Top-p 0.9 + temperature 0.6-0.8 |
| 翻译 | Beam search (beam=4-5) |

大多数 API 使用 **top-p + temperature** 的组合作为默认。
