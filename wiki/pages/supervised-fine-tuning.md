---
title: Supervised Fine-Tuning (SFT)
type: concept
sources: [raw/karpathy-general-audience.md]
related: [pretraining, rlhf, hallucination]
created: 2026-04-08
updated: 2026-04-08
---

# Supervised Fine-Tuning (SFT)

LLM 训练流水线的第二阶段。用人类标注的对话数据将 base model 变成能遵循指令的 assistant。

## 流水线位置

```
Pretraining → **SFT** → RLHF/DPO
  base model    assistant model    aligned model
```

## 数据格式

用 chat template 定义对话结构：
```
<|im_start|>system
You are a helpful assistant.
<|im_end|>
<|im_start|>user
What is the capital of France?
<|im_end|>
<|im_start|>assistant
Paris is the capital of France.
<|im_end|>
```

引入 special tokens（`<|im_start|>`, `<|im_end|>`）标记角色边界。

## 特点

- **速度快**: 远快于 [[pretraining]]（小时 vs 月），数据量也小得多
- **不改变知识**: SFT 不注入新知识，只是"解锁"base model 已有知识的**呈现方式**
- **关键转变**: 从"补全网页文本"变为"遵循指令回答问题"

## SFT 阶段解决的问题

| 问题 | SFT 解决方案 |
|------|------------|
| Base model 不遵循指令 | 用指令-回答对训练 |
| 模型不知道自己是谁 | 在数据集中硬编码身份信息 |
| 回答格式不对 | 用示范数据教会格式 |

## SFT 阶段遗留的问题

- **[[hallucination]]**: 模型倾向于"总是给答案"，即使不确定 → 需要 [[rlhf]] 进一步对齐
- **安全性**: 模型可能回答有害请求 → 需要 alignment 训练
- **质量一致性**: 不同 prompt 的回答质量不稳定
