---
title: "来源摘要：GPT-3 — Language Models are Few-Shot Learners"
type: source-summary
sources: [raw/gpt3-paper.md]
related: [scaling-laws, pretraining, in-context-learning, transformer, gpt-series]
created: 2026-04-08
updated: 2026-04-08
---

# GPT-3: Language Models are Few-Shot Learners

**作者**: Brown, Mann, Ryder, Subbiah, Kaplan, et al. (OpenAI, 31 位作者)
**年份**: 2020 | **链接**: https://arxiv.org/abs/2005.14165

## 核心贡献

训练 175B 参数的自回归语言模型，证明**规模足够大的模型可以通过 few-shot 示例在 context 中学习新任务**，无需梯度更新或微调。正式确立了 **[[in-context-learning]]** 范式。

## 关键创新

### 1. In-Context Learning（三种模式）
| 模式 | 描述 | 示例 |
|------|------|------|
| **Zero-shot** | 只有任务描述 | "Translate to French: cheese =>" |
| **One-shot** | 任务描述 + 1 个示例 | "sea otter => loutre de mer, cheese =>" |
| **Few-shot** | 任务描述 + K 个示例 | 多个示例 + 新输入 |

关键点：**所有 few-shot 学习都在 forward pass 中完成，不更新任何参数**。

### 2. 模型规模
- **175B 参数**——比 GPT-2 大 100 倍，比此前最大非稀疏模型大 10 倍
- 96 层，d_model=12288，96 个 attention heads
- Context window: 2048 tokens
- 训练数据: ~300B tokens（混合 CommonCrawl 过滤版、WebText2、Books、Wikipedia）

### 3. 训练成本
- 约 3640 petaflop/s-days 的算力
- 相当于在单个 V100 上训练 355 年

## 关键发现

- Few-shot 性能随模型规模增长**急剧提升**——小模型 few-shot 几乎没用，大模型 few-shot 接近微调水平
- 在翻译、QA、完形填空、3 位数算术等任务上表现强劲
- 生成的新闻文章难以被人类评估者区分真假
- 某些任务（如自然语言推理）仍然困难

## 历史意义

- **确立 in-context learning 作为新范式**——不再需要为每个任务微调
- 验证了 [[scaling-laws]]（Kaplan et al. 同期发表）的预测
- 催生了 prompt engineering 这个新领域
- 从 GPT-3 到 InstructGPT ([[rlhf]]) 的路径奠定了 ChatGPT 的基础
- 证明了 **scale is all you need**（至少在当时看来）
