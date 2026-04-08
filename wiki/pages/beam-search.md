---
title: Beam Search
type: concept
sources: [raw/illustrated-transformer.md]
related: [transformer, decoding-strategies]
created: 2026-04-08
updated: 2026-04-08
---

# Beam Search

一种解码策略——在自回归生成时，不只保留最高概率的单一候选（greedy decoding），而是维护 **beam_size 个**最优候选序列并行扩展。

## 工作原理

1. 第 1 步：选择概率最高的 k 个 token（k = beam_size）
2. 第 2 步：对每个候选分别扩展下一个 token，得到 k × V 个候选，再从中保留总概率最高的 k 个
3. 重复直到生成 EOS 或达到最大长度

## 与 Greedy Decoding 对比

| | Greedy | Beam Search |
|---|--------|------------|
| 候选数 | 1 | beam_size (常用 4-10) |
| 质量 | 可能陷入局部最优 | 更可能找到全局更优序列 |
| 速度 | 快 | 慢 beam_size 倍 |

## 现代 LLM 中的角色

在 chat/generation 场景中，beam search 已不是主流——现代 LLM 更多使用**采样策略**（temperature, top-k, top-p/nucleus sampling, min-p）来平衡质量和多样性。Beam search 主要用于需要确定性输出的场景（如机器翻译）。

详见 [[decoding-strategies]]。
