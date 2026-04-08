---
title: "nanoGPT / build-nanogpt"
author: Andrej Karpathy
url: https://github.com/karpathy/build-nanogpt
date_fetched: 2026-04-08
type: code-repo
---

# nanoGPT / build-nanogpt

Karpathy 的两个 GPT 实现仓库，侧重点不同：build-nanogpt 侧重教学（从零构建），nanoGPT 侧重实用（训练和微调中等规模模型）。

---

## 1. build-nanogpt

- **仓库**: https://github.com/karpathy/build-nanogpt
- **Stars**: 4.9k | **Forks**: 778
- **License**: MIT
- **语言**: Python (75.6%), Jupyter Notebook (24.4%)
- **贡献者**: 3 人, 44 commits

### 项目概述

从零开始复现 GPT-2 (124M) 的教学项目。每一步都以 git commit 形式记录，配套 YouTube 视频讲座。从空文件到完整的 GPT-2 复现。

### 核心特点

- **训练成本**: 复现 GPT-2 (124M) 约需 1 小时、$10（云 GPU）
- **推荐 GPU**: Lambda Labs
- **定位**: 语言模型训练，不涉及 chat fine-tuning（chat 功能如 ChatGPT 需要额外步骤）

### 仓库文件

| 文件 | 用途 |
|------|------|
| `train_gpt2.py` | 主训练脚本 |
| `fineweb.py` | 数据处理 |
| `hellaswag.py` | 评估 benchmark |
| `play.ipynb` | 交互式 notebook |
| `input.txt` | 示例输入数据 |

### Errata（已知修复）

- PyTorch 版本兼容性问题：uint16 转换
- autocast device 处理
- gradient synchronization 修复

### 生产替代方案

仓库推荐以下项目用于生产环境：
- **litGPT**: 生产级实现
- **TinyLlama**: 小规模生产实现

### 社区

- GitHub Discussions 提问
- Zero To Hero Discord server，#nanoGPT channel

---

## 2. nanoGPT

- **仓库**: https://github.com/karpathy/nanoGPT
- **链接**: https://github.com/karpathy/nanoGPT
- **状态**: 2025-11 起被 nanochat 取代

### 项目概述

精简的中等规模 GPT 训练和 fine-tuning 仓库。优先实用性而非教学。代码极度精简：训练循环约 300 行，模型定义约 300 行。

### 核心能力

- **GPT-2 复现**: 在 OpenWebText 上用 8x A100 GPU 约 4 天完成 GPT-2 (124M) 训练
- **Character-level 训练**: 可从零训练字符级模型
- **Fine-tuning**: 支持 fine-tune OpenAI GPT-2 预训练 checkpoints（最大 1.3B 参数）
- **多节点训练**: 支持分布式 GPU 集群
- **性能优化**: 利用 PyTorch 2.0 的 `torch.compile()` 将 iteration time 从 ~250ms 降到 135ms

### 依赖

- PyTorch
- NumPy
- Hugging Face Transformers & Datasets
- tiktoken
- Weights & Biases (wandb)
- tqdm

### 快速上手

- **最快路径**: 在 Shakespeare 数据上训练 character-level model，消费级硬件几分钟完成
- **GPU 加速**: 支持 NVIDIA GPU 和 Apple Silicon (MPS)
- **Baseline 对比**: 可与预训练 GPT-2 模型对比
- **Fine-tuning**: 使用较低 learning rate 进行微调
- **Sampling**: 内置文本生成工具

---

## 两个仓库的关系

| 维度 | build-nanogpt | nanoGPT |
|------|---------------|---------|
| 定位 | 教学（从零构建） | 实用（训练和微调） |
| 代码风格 | 逐步 commit，教学导向 | 精简高效，生产导向 |
| 配套内容 | YouTube 视频讲座 | README 使用指南 |
| 模型规模 | GPT-2 124M | GPT-2 124M ~ 1.3B |
| 训练时间 | ~1 小时（单 GPU） | ~4 天（8x A100） |
| 当前状态 | 活跃 | 被 nanochat 取代（2025-11） |
| 适合谁 | 想理解 GPT 训练过程的学习者 | 想快速训练/微调 GPT 的实践者 |

### 学习路径建议

1. 先看 build-nanogpt 配套视频 + 逐步跟 commit，理解 GPT 训练原理
2. 再用 nanoGPT 实际训练自己的模型或 fine-tune 预训练模型
3. 生产环境考虑 litGPT 或 TinyLlama
