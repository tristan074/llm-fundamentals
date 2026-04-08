---
title: LLaMA 系列
type: concept
sources: [raw/llama1-paper.md, raw/llama2-paper.md, raw/llama3-paper.md]
related: [pretraining, scaling-laws, supervised-fine-tuning, rlhf, transformer]
created: 2026-04-08
updated: 2026-04-08
---

# LLaMA 系列

Meta 的开源大语言模型系列。证明了公开数据 + Chinchilla 最优 scaling 可以训练出 SOTA 模型，是开源 LLM 生态的基石。

## 演进对比

| | LLaMA 1 | Llama 2 | Llama 3 |
|---|---------|---------|---------|
| **年份** | 2023.02 | 2023.07 | 2024.07 |
| **最大规模** | 65B | 70B | 405B |
| **训练数据** | 1.0-1.4T tokens | 2T tokens | 15T+ tokens |
| **Context** | 2048 | 4096 | 128K |
| **开源程度** | 权重公开（研究许可） | 权重公开（商用许可） | 权重公开（商用许可） |
| **核心创新** | Chinchilla 最优 + 公开数据 | 详细 RLHF 流程 | 多模态、超长上下文 |

## LLaMA 1 (2023.02)

来源：raw/llama1-paper.md。

- **核心论点**：用更多数据训练较小模型 > 用更少数据训练巨大模型
- LLaMA-13B 在大多数 benchmark 上超越 GPT-3 (175B)
- 架构改进：Pre-LN（RMSNorm）、SwiGLU 激活、RoPE 位置编码
- 数据全部来自公开来源（CommonCrawl、C4、GitHub、Wikipedia、Books、ArXiv、StackExchange）

## Llama 2 (2023.07)

- 训练数据增加 40%（2T tokens）
- **详述 RLHF 流程**：对 InstructGPT 范式的重要补充
  - 两个 reward model（helpfulness + safety）
  - Rejection sampling + PPO
  - Ghost Attention（GAtt）保持多轮对话一致性
- 引入 Grouped-Query Attention (GQA) 用于 34B/70B 模型

## Llama 3 (2024.07)

- **405B 参数** — 当前最大开源密集模型
- 15T+ tokens 训练（远超 Chinchilla 比例）
- 128K 上下文窗口
- 多模态扩展（视觉 + 语音实验）
- 训练基础设施详述（16K H100 GPU 集群）

## 架构特点（相对于原始 Transformer）

| 组件 | 原始 Transformer | LLaMA 系列 |
|------|-----------------|-----------|
| 归一化 | Post-LN (LayerNorm) | Pre-LN ([[layer-normalization|RMSNorm]]) |
| 激活函数 | ReLU | SwiGLU |
| 位置编码 | Sinusoidal | [[positional-encoding|RoPE]] |
| Attention | MHA | GQA (Llama 2/3 大模型) |

## 影响

- 开启了开源 LLM 生态（Alpaca、Vicuna、Mistral 等都基于 LLaMA）
- 证明了数据质量和 scaling 策略比闭源数据更重要
- Llama 2 的 RLHF 细节是仅次于 InstructGPT 的最详细公开文档
