---
title: "来源摘要：Scaling Laws for Neural Language Models"
type: source-summary
sources: [raw/scaling-laws-kaplan.md]
related: [scaling-laws, pretraining, gpt-series]
created: 2026-04-08
updated: 2026-04-08
---

# Scaling Laws for Neural Language Models

**作者**: Kaplan, McCandlish, Henighan, Brown, et al. (OpenAI)
**年份**: 2020 | **链接**: https://arxiv.org/abs/2001.08361

第一篇系统化研究 LLM scaling 行为的论文。发现 loss 与模型规模、数据量、算力之间存在可预测的幂律关系。

## 核心发现

- Loss 与 N（参数）、D（数据）、C（算力）各自呈 power law
- 三者中，**模型规模 N 最重要**
- 模型宽度和深度不太重要，总参数量才是关键
- 推论：固定算力下，应训练更大模型、用更少数据（后被 Chinchilla 修正）

直接影响了 GPT-3 的设计决策（175B 参数但仅 ~300B tokens）。
