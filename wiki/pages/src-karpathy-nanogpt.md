---
title: "来源摘要：nanoGPT / build-nanogpt"
type: source-summary
sources: [raw/karpathy-nanogpt.md]
related: [transformer, pretraining, andrej-karpathy]
created: 2026-04-08
updated: 2026-04-08
---

# nanoGPT / build-nanogpt

**作者**: [[andrej-karpathy]] | **类型**: 代码仓库
**链接**: https://github.com/karpathy/build-nanogpt | https://github.com/karpathy/nanoGPT

两个互补的 GPT 实现，定位不同。

## build-nanogpt（教学导向）

- **Stars**: 4.9k | **License**: MIT
- 从空文件逐 commit 构建完整的 GPT-2 (124M) 复现
- 配套 [[src-karpathy-zero-to-hero]] Ep 10 视频（4h01m）
- **训练成本**: ~1h / ~$10（云 GPU）
- 核心文件：`train_gpt2.py`（主训练脚本）、`fineweb.py`（数据处理）、`hellaswag.py`（评估）

## nanoGPT（实用导向）

- **状态**: 2025-11 起被 [nanochat](https://github.com/karpathy/nanochat) 取代
- 训练循环 ~300 行 + 模型定义 ~300 行
- 支持 fine-tune GPT-2 预训练 checkpoints（最大 1.3B）
- 支持多节点分布式训练
- `torch.compile()` 将 iteration time 从 ~250ms 降到 135ms
- GPT-2 (124M) 在 OpenWebText 上用 8x A100 约 4 天训练完成

## 学习建议

1. 先看 Ep 7 "Let's Build GPT" 理解架构
2. 看 Ep 10 "Let's Reproduce GPT-2" 同时跟着 build-nanogpt 的 commit history 走
3. 理解训练流程后，可以用 nanoGPT/nanochat 做实际实验
