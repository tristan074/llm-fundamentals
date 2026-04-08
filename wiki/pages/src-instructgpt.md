---
title: "来源摘要：InstructGPT"
type: source-summary
sources: [raw/instructgpt-paper.md]
related: [rlhf, supervised-fine-tuning, pretraining, gpt-series]
created: 2026-04-08
updated: 2026-04-08
---

# InstructGPT: Training Language Models to Follow Instructions with Human Feedback

**作者**: Ouyang et al. (OpenAI, 20+ 位作者)
**年份**: 2022 | **链接**: https://arxiv.org/abs/2203.02155

ChatGPT 的直接前身。首次在工业规模上实现了 RLHF 三阶段流程，将 GPT-3 从"文本补全器"变成"遵循指令的助手"。

## 三阶段流程

### Step 1: Supervised Fine-Tuning (SFT)
- 收集人类标注者写的高质量 prompt-response 对（约 13K）
- 在 GPT-3 上做 [[supervised-fine-tuning]]
- 训练 16 epochs（数据量小所以多轮训练）

### Step 2: Reward Model Training
- 对同一 prompt，SFT 模型生成多个回答
- 人类标注者对回答进行**排序**（不是打分）
- 训练 6B 参数的 reward model，输入 (prompt, response)，输出 scalar reward
- 使用排序数据比 pairwise 比较更高效

### Step 3: PPO (Proximal Policy Optimization)
- 用 reward model 的输出作为 reward signal
- 用 PPO 算法优化 SFT 模型
- **KL 惩罚项**：防止模型偏离 SFT 模型太远（过度优化 reward model 的 bug 而非真正变好）
- 训练集是来自 API 用户的 prompt（约 31K）

## 关键发现

- **1.3B InstructGPT 优于 175B GPT-3**：遵循指令的能力比参数量更重要
- 人类标注者显著偏好 InstructGPT 的输出
- Alignment tax 较低：在 NLP benchmark 上的回归很小
- 模型仍会犯错：hallucination、有害输出、对指令过度服从

## 数据细节

| 数据集 | 用途 | 规模 |
|--------|------|------|
| SFT 数据 | Step 1 微调 | ~13K prompt-response |
| Comparison 数据 | Step 2 reward model | ~33K prompt, 每个 4-9 个排序回答 |
| PPO 数据 | Step 3 RL | ~31K prompt (无标注) |

标注团队：约 40 人，经过筛选和培训。

## 历史意义

- 奠定了 **Pretraining → SFT → RLHF** 流水线，成为行业标准
- 证明了 alignment 可以用相对少的数据完成（几万条 vs 预训练的几万亿 token）
- ChatGPT 本质上就是在此基础上的工程改进
- 直接催生了 [[dpo]] 等替代方案（简化 RLHF 的 RL 部分）
