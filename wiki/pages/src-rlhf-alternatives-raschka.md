---
title: "来源摘要：RLHF and Its Alternatives"
type: source-summary
sources: [raw/rlhf-alternatives-raschka.md]
related: [rlhf, dpo, constitutional-ai, supervised-fine-tuning]
created: 2026-04-08
updated: 2026-04-08
---

# LLM Training: RLHF and Its Alternatives

**作者**: Sebastian Raschka | **链接**: https://magazine.sebastianraschka.com/p/llm-training-rlhf-and-its-alternatives

系统梳理 RLHF 及其替代方案的技术博客。

## 内容结构

### 1. 标准 LLM 训练流水线
- [[pretraining]] → [[supervised-fine-tuning]] → Alignment
- 明确了每个阶段的目的和数据需求

### 2. RLHF 标准流程（三步详解）
- Step 1: 收集偏好数据（人类排序）
- Step 2: 训练 reward model
- Step 3: PPO 优化

### 3. RLHF in Llama 2
- Llama 2 的 RLHF 实践细节：
  - 使用 **margin loss**（不只看谁赢，还看赢多少）
  - 训练 **两个** reward model（helpfulness + safety）
  - 使用 **rejection sampling**（而非 PPO）作为第一轮优化

### 4. 六种替代方案

| 方法 | 核心思路 | 优势 |
|------|---------|------|
| **[[constitutional-ai]]** | AI 批评+修订+AI 偏好判断 | 减少人类标注 |
| **HIR** | 事后重标注指令 | 不需要偏好数据 |
| **[[dpo]]** | 偏好数据直接优化 | 不需要 reward model 和 RL |
| **CPL** | 对比学习 + 偏好 | 适合连续控制 |
| **ReST** | 采样→过滤→微调循环 | 简单迭代 |
| **RLAIF** | 用 LLM 替代人类标注偏好 | 大幅降本 |

## 价值

- 是理解 alignment 方法全景的最佳单篇文章
- 对 Llama 2 的实践细节有独特补充
- DPO 等替代方案的动机和对比讲得很清楚
