---
title: KV Cache
type: concept
sources: [raw/nvidia-inference-optimization.md, raw/vllm-pagedattention-paper.md]
related: [inference-optimization, self-attention, multi-head-attention]
created: 2026-04-08
updated: 2026-04-08
---

# KV Cache

自回归生成中缓存历史 Key/Value 向量的机制，避免每步重新计算所有位置的 K/V。是 LLM 推理的核心组件。

## 原理

生成第 t 个 token 时，需要对前 t-1 个位置做 attention。这些位置的 K/V 在之前的步骤已经计算过——缓存起来直接复用。

每步只需计算新 token 的 Q/K/V，然后与缓存的 K/V 做 attention。

## 内存占用

每个 token 每层缓存：2 × n_heads × d_head × precision_bytes

示例（Llama 2 70B, FP16）：
- 每 token: 2 × 64 × 128 × 2 bytes × 80 layers ≈ 2.6MB
- 4096 context: ≈ 10.5GB
- Batch of 32: ≈ 336GB（超过单卡显存）

这是 LLM 推理的主要内存瓶颈。

## 优化方法

| 方法 | 原理 | 效果 |
|------|------|------|
| **MQA/GQA** | 多 head 共享 K/V（[[multi-head-attention]]） | KV cache 减少 h/g 倍 |
| **PagedAttention (vLLM)** | OS 分页思想管理 KV 内存 | 减少碎片，提高吞吐 |
| **KV Cache 量化** | 将缓存的 K/V 从 FP16 压缩到 INT8/INT4 | 内存减半或更多 |
| **Token 淘汰** | 丢弃不重要的历史 token 的 KV | 固定内存上限 |
| **Sliding Window** | 只缓存最近 w 个 token | Mistral 使用 |

## PagedAttention (vLLM)

来自 Kwon et al., 2023。核心洞察：

传统 KV cache 为每个序列预分配连续内存（按最大长度），造成严重浪费和碎片。PagedAttention 借鉴 OS 虚拟内存：
- 将 KV cache 分成固定大小的 **block**
- 用 **block table** 映射逻辑位置到物理位置
- 按需分配，不需要连续内存
- 结果：内存浪费从 60-80% 降到 <4%，吞吐提升 2-4x
