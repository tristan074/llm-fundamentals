---
title: "来源摘要：Chinchilla — Training Compute-Optimal Large Language Models"
type: source-summary
sources: [raw/chinchilla-paper.md]
related: [scaling-laws, pretraining]
created: 2026-04-08
updated: 2026-04-08
---

# Chinchilla: Training Compute-Optimal Large Language Models

**作者**: Hoffmann et al. (DeepMind)
**年份**: 2022 | **链接**: https://arxiv.org/abs/2203.15556

推翻 Kaplan scaling laws 的关键论文。证明参数量和训练数据应**等比扩展**。

## 核心贡献

- 用三种独立方法估算最优 N:D 比例，结论一致
- **Chinchilla 法则**：每个参数约需 20 个训练 tokens
- 70B Chinchilla（1.4T tokens）全面优于 280B Gopher（300B tokens）
- 结论：当时大多数大模型都是 **undertrained**（参数过多、数据不足）

## 影响

直接改变了行业方向：从"堆参数"转向"数据质量和效率"。LLaMA 系列明确遵循此法则。
