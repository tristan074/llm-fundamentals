---
title: "来源摘要：Deep Dive into LLMs like ChatGPT"
type: source-summary
sources: [raw/karpathy-general-audience.md, "raw/transcripts/clean/general-audience-02-Deep Dive into LLMs like ChatGPT.txt"]
related: [pretraining, supervised-fine-tuning, rlhf, tokenization, hallucination, andrej-karpathy]
created: 2026-04-08
updated: 2026-04-08
---

# Deep Dive into LLMs like ChatGPT

**作者**: [[andrej-karpathy]] | **时长**: 3h31m | **发布**: 2025-02-05 | **观看量**: 6M
**链接**: https://www.youtube.com/watch?v=7xTGNNLPyMI

信息密度极高的 LLM 全景讲解。覆盖完整训练流程三个阶段，是理解"一个 ChatGPT 是怎么做出来的"最好的单一资源。

## 三阶段框架

### Stage 1: Pretraining（~0:00 - 59:23）

从互联网数据训练 base model：
- **数据**: 互联网文本经过大量过滤（FineWeb 等，12 亿+ 网页）
- **[[tokenization]]**: BPE 将文本转为 token 序列（GPT-4 词表 ~100K tokens）
- **训练目标**: [[next-token-prediction]]——给定上下文，预测下一个 token
- **神经网络内部**: 数十亿参数与输入 token 交互，输出概率分布
- **推理**: 模型是 stochastic 的，基于概率采样生成
- **GPT-2 案例**: 1.6B 参数, 1024 context, ~100B tokens, 原始成本 ~$40K，现在 llm.c 可 ~$672 复现
- **Base model 本质**: "昂贵的自动补全"，需要 fine-tuning 才能实际使用

### Stage 2: Supervised Fine-Tuning（~59:23 - 2:07:28）

用对话数据将 base model 变成 assistant：
- **Post-training 数据**: 人类/助手对话格式，用 chat template + special tokens
- **速度**: 远快于 pretraining（小时 vs 月）
- **[[hallucination]]**: 模型倾向于"总是给答案"，即使不确定
  - Meta 的方案：训练模型认识自己的知识边界
  - Tool use 防止编造——让模型查询外部资源
- **记忆模型**: 参数 = "模糊记忆"（vague recollections），context = "工作记忆"（working memory）
- **"Models need tokens to think"**: 逐步推理比直接跳到结论更可靠
- **Jagged intelligence**: LLM 能力分布极不均匀，某些超人类、某些很差

### Stage 3: Reinforcement Learning（~2:07:28 - 3:09:39）

用 RL 进一步优化：
- **基本流程**: 模型对同一问题尝试多种解法，在正确方案上训练
- **DeepSeek-R1**: 公开 RL 方法细节，展示"aha moments"的涌现
- **AlphaGo 类比**: 模型可以发展出超越人类的推理能力（如 Move 37）
- **[[rlhf]]**: 人类偏好训练，Bradley-Terry 模型，reward model
- **Trade-off**: 更好的推理消耗更多 token

## 关键洞察

1. **LLM 不是 chatbot，是操作系统内核** — 协调各种工具和资源解决问题
2. **参数 vs 上下文** — 参数存长期知识（模糊），上下文存短期知识（精确）
3. **Token 是模型的思考单元** — tokenization 直接影响模型能力（如拼写困难）
4. **能力不均匀** — 用户需要理解 LLM 的能力边界才能有效使用

## 与其他素材的关系

- 技术细节版本：[[src-karpathy-zero-to-hero]]（动手实现）
- 论文原理：[[src-attention-is-all-you-need]]（transformer 架构）
- RLHF 深入：[[src-illustrating-rlhf]]（待导入）
