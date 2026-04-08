---
title: "来源摘要：Attention Is All You Need"
type: source-summary
sources: [raw/attention-is-all-you-need.md]
related: [transformer, self-attention, multi-head-attention, positional-encoding, encoder-decoder, layer-normalization, residual-connection, beam-search]
created: 2026-04-08
updated: 2026-04-08
---

# Attention Is All You Need

**作者**: Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, Polosukhin
**机构**: Google Brain / Google Research / University of Toronto
**发表**: NeurIPS 2017 | **链接**: https://arxiv.org/abs/1706.03762

Transformer 架构的奠基论文。提出完全基于 attention 的序列转换模型，抛弃 RNN 和 CNN。

## 核心贡献

1. 提出 **Transformer** 架构——首个完全基于 [[self-attention]] 的序列转换模型
2. 提出 **Scaled Dot-Product Attention** 和 **[[multi-head-attention]]**
3. 使用 sinusoidal **[[positional-encoding]]** 注入序列顺序信息
4. 在机器翻译任务上达到 SOTA，同时训练成本大幅降低

## 架构细节

详见 [[transformer]]。论文中的关键超参数：

| 参数 | Base | Big |
|------|------|-----|
| N (层数) | 6 | 6 |
| d_model | 512 | 1024 |
| d_ff | 2048 | 4096 |
| h (heads) | 8 | 16 |
| d_k = d_v | 64 | 64 |
| 参数量 | 65M | 213M |

### 特殊设计决策
- **Weight tying**: embedding 层和 pre-softmax linear 层共享权重矩阵，embedding 乘以 √d_model 缩放
- **FFN**: 两层全连接 + ReLU，FFN(x) = max(0, xW₁ + b₁)W₂ + b₂

## Section 4: Why Self-Attention（重要分析）

论文从三个维度对比 self-attention vs RNN vs CNN：

| | Self-Attention | RNN | CNN |
|---|---------------|-----|-----|
| 每层复杂度 | O(n²·d) | O(n·d²) | O(k·n·d²) |
| 最小顺序操作 | O(1) | O(n) | O(1) |
| 最大路径长度 | O(1) | O(n) | O(log_k(n)) |

**关键洞察**：
- 当 n < d 时（大多数 NLP 任务），self-attention 比 RNN 更快
- O(1) 的路径长度让学习长距离依赖更容易
- Attention 权重可解释——不同 head 学到了语法/语义不同的模式

## 训练细节

### 数据
- EN-DE: WMT 2014, 4.5M 句对, 37K token BPE 共享词表
- EN-FR: WMT 2014, 36M 句对, 32K WordPiece 词表

### 硬件与时间
- 8x NVIDIA P100 GPU
- Base: 100K steps, ~12 小时
- Big: 300K steps, ~3.5 天

### Optimizer
Adam (β₁=0.9, β₂=0.98, ε=10⁻⁹) + **warmup schedule**:
$$lr = d_{model}^{-0.5} \cdot \min(step^{-0.5}, step \cdot warmup\_steps^{-1.5})$$
warmup_steps = 4000。先线性增加 lr，然后按步数的倒数平方根衰减。

### 正则化
- **Dropout** P=0.1（每个子层输出 + embedding + positional encoding）
- **Label smoothing** ε=0.1（降低 perplexity 但提高 BLEU）

## 消融实验（Table 3）

关键发现：
- **Head 数量**: 单 head 比 8 head 差 0.9 BLEU，但太多 head（32）也会掉
- **d_k 减小**: attention key 维度过小会降低质量
- **模型规模**: 更大的 d_model 和 d_ff 持续提升性能
- **Dropout 重要**: 去掉 dropout 掉 1.2 BLEU
- **Learned vs sinusoidal PE**: 效果几乎完全相同（25.7 vs 25.8 BLEU）

## 结果

- EN-DE: **28.4 BLEU**（超越所有模型和 ensemble，+2 BLEU）
- EN-FR: **41.0 BLEU**（新 SOTA，训练成本仅为前 SOTA 的 1/4）
- 英语句法分析也表现出色，证明 Transformer 可泛化到非翻译任务

## 论文中预见的未来方向

- 应用于图像、音频、视频等非文本模态 → 后来的 Vision Transformer (ViT)
- 局部/受限 attention 处理长序列 → 后来的 sparse attention
- 让生成更少依赖自回归 → 后来的 non-autoregressive 模型
- 参考文献 [32] 就是 MoE 论文（Shazeer, 同为本文作者）→ 后来的 Switch Transformer

## 作者贡献（脚注）

- **Jakob Uszkoreit**: 提出用 self-attention 替代 RNN 的想法
- **Ashish Vaswani + Illia Polosukhin**: 设计并实现了第一个 Transformer 模型
- **Noam Shazeer**: 提出 scaled dot-product attention、multi-head attention 和位置表示
