---
title: Scaling Laws
type: concept
sources: [raw/scaling-laws-kaplan.md, raw/chinchilla-paper.md, raw/scaling-laws-survey-wolfe.md]
related: [pretraining, transformer, gpt-series]
created: 2026-04-08
updated: 2026-04-08
---

# Scaling Laws

LLM 性能（loss）与模型参数量 (N)、训练数据量 (D)、训练算力 (C) 之间存在**幂律关系**（power law）。这些关系在多个数量级上高度可预测，是 LLM 发展的核心指导原则。

## 两大里程碑

### Kaplan Scaling Laws (2020)

来自 [[src-scaling-laws-kaplan]]。核心发现：

$$L(N) \propto N^{-0.076}, \quad L(D) \propto D^{-0.095}, \quad L(C) \propto C^{-0.050}$$

- Loss 与 N、D、C 各自呈 **power law** 关系
- 模型规模是最重要的因素——增大模型比增加数据更有效
- **推论**：在固定算力下，应该训练一个**更大的模型、用更少的数据**
- 这一结论直接指导了 GPT-3（175B 参数，但只训练了 ~300B tokens）

### Chinchilla (2022)

来自 [[src-chinchilla]]。**推翻** Kaplan 的结论：

- Kaplan 的实验没有充分调整 learning rate schedule，低估了数据的重要性
- **正确关系**：参数量和训练 token 数应等比扩展
- **Chinchilla 法则**：最优配比约 **20 tokens per parameter**
- 70B 参数的 Chinchilla（训练 1.4T tokens）优于 280B 的 Gopher（训练 300B tokens）

### 对比

| | Kaplan | Chinchilla |
|---|--------|-----------|
| 最优策略 | 大模型 + 少数据 | 模型和数据等比扩展 |
| N:D 比例 | ~10:1 更偏模型 | ~1:20（每参数 20 tokens） |
| 代表模型 | GPT-3 (175B, 300B tokens) | Chinchilla (70B, 1.4T tokens) |
| 影响 | 掀起大模型竞赛 | 转向数据质量和效率 |

## 后 Chinchilla 时代

Chinchilla 之后的趋势：
- **LLaMA 系列**：遵循 Chinchilla 法则甚至更激进地增加数据（LLaMA-7B 用 1T tokens）
- **数据墙 (data wall)**：高质量互联网文本的总量有上限
- **合成数据**：用模型生成训练数据突破数据墙
- **推理 scaling**：DeepSeek-R1、o1 等通过增加推理时的 token 数（而非训练时的算力）来提升能力

## 为什么重要？

Scaling laws 让 LLM 训练从"试试看"变成了可预测的工程问题：
- 可以预测训练多大的模型需要多少数据和算力
- 可以在小规模实验上预估大规模模型的性能
- 直接指导训练资源分配决策
