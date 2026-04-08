---
title: "来源摘要：Red Teaming Language Models"
type: source-summary
sources: [raw/red-teaming-paper.md]
related: [alignment, rlhf, constitutional-ai]
created: 2026-04-08
updated: 2026-04-08
---

# Red Teaming Language Models to Reduce Harms

**作者**: Ganguli et al. (Anthropic, 34 位作者)
**年份**: 2022 | **链接**: https://arxiv.org/abs/2209.07858

系统化的 LLM 安全评估方法论。通过让人类"攻击者"尝试诱导模型产生有害输出来发现和修复安全漏洞。

## Red Teaming 方法

### 1. 人类 Red Teaming
- 招募标注者（324 人）尝试让模型生成有害内容
- 收集 ~38K red team attacks
- 分析攻击类型：歧视、暴力、犯罪指导、隐私、性内容等

### 2. 自动化 Red Teaming
- 用 LLM 自动生成攻击 prompt
- 比人类 red teaming 规模大、成本低
- 但创造性和多样性不如人类

## 关键发现

- **模型规模增大**使有害输出更难诱发（RLHF 训练后的模型更安全）
- 但也使模型更"capable"——能力和安全性需要同步增长
- Red teaming 数据可直接用于改进训练（作为 RLHF 的负面样本）
- 公开了 red team 数据集供社区使用

## 与 Alignment 的关系

Red teaming 是 alignment 流程的**评估环节**：
```
训练 (SFT → RLHF) → 评估 (Red Teaming) → 发现问题 → 改进训练 → 循环
```

与 [[constitutional-ai]] 互补：CAI 是训练时的防护，red teaming 是部署前的检验。
