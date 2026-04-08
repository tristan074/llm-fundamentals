---
title: Mixture of Experts (MoE)
type: concept
sources: [raw/switch-transformer-paper.md]
related: [transformer, scaling-laws, multi-head-attention]
created: 2026-04-08
updated: 2026-04-08
---

# Mixture of Experts (MoE)

一种条件计算（conditional computation）架构——模型总参数量很大，但每个输入只激活一小部分参数。在不增加推理计算量的前提下，大幅增加模型容量。

## 核心思想

将 [[transformer]] 的 Feed-Forward Network 替换为多个**专家网络 (experts)**，每个 token 由**路由器 (router)** 选择 top-k 个专家处理：

```
Input → Router → Expert 1 (activated)
                → Expert 2 (activated)
                → Expert 3 (not used)
                → ...
                → Expert N (not used)
```

- 总参数量 = N × 单个专家参数量（很大）
- 每个 token 的计算量 = k × 单个专家参数量（很小）

## Switch Transformer (2021)

Fedus, Zoph, Shazeer (Google), 2021。来源：raw/switch-transformer-paper.md。

关键简化：
- **Top-1 routing**：每个 token 只激活 1 个专家（之前的 MoE 用 top-2）
- 大幅降低通信开销和计算复杂度
- 实现万亿参数模型（1.6T 参数，但每个 token 的计算量与密集模型相当）

### 挑战
- **负载均衡**：router 可能让某些专家过载、某些闲置
- **训练不稳定**：用 auxiliary loss 引导均衡
- **通信开销**：专家分布在不同 GPU 上，需要 all-to-all 通信

## 现代 MoE 模型

| 模型 | 年份 | 总参数 | 激活参数 | 专家数 |
|------|------|--------|---------|--------|
| Switch Transformer | 2021 | 1.6T | ~同 T5 | 128 |
| Mixtral 8x7B | 2024 | 47B | ~13B | 8 |
| DeepSeek-V2 | 2024 | 236B | ~21B | 160 |
| DeepSeek-V3 | 2025 | 671B | ~37B | 256 |

## MoE vs 密集模型

| | MoE | 密集模型 |
|---|-----|---------|
| 参数效率 | 总参数大但激活少 | 全部激活 |
| 推理速度 | 与小密集模型相当 | 与参数量正相关 |
| 内存需求 | 需要加载全部参数 | 同左 |
| 训练难度 | 更高（负载均衡等问题） | 更简单 |
| 代表模型 | Mixtral, DeepSeek | GPT, LLaMA |
