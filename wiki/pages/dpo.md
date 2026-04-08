---
title: Direct Preference Optimization (DPO)
type: concept
sources: [raw/dpo-paper.md, raw/rlhf-alternatives-raschka.md]
related: [rlhf, supervised-fine-tuning, pretraining]
created: 2026-04-08
updated: 2026-04-08
---

# Direct Preference Optimization (DPO)

2023 年 Rafailov et al. 提出的 alignment 方法。跳过 reward model 和 PPO，直接用偏好数据优化语言模型。当前最流行的 RLHF 替代方案之一。

## 核心思想

RLHF 的标准流程需要三步：训练 reward model → 用 PPO 优化 → KL 约束。DPO 证明这个 RL 问题有**闭式解**——可以将 reward model 的最优解代入 RL 目标函数，得到一个直接在偏好数据上优化的分类 loss。

"Your Language Model is Secretly a Reward Model"——语言模型的 log probability 本身就隐含了 reward 信息。

## 损失函数

$$\mathcal{L}_{\text{DPO}}(\pi_\theta; \pi_{\text{ref}}) = -\mathbb{E}_{(x, y_w, y_l)} \left[ \log \sigma \left( \beta \log \frac{\pi_\theta(y_w|x)}{\pi_{\text{ref}}(y_w|x)} - \beta \log \frac{\pi_\theta(y_l|x)}{\pi_{\text{ref}}(y_l|x)} \right) \right]$$

- $y_w$: 人类偏好的回答（winner）
- $y_l$: 人类不偏好的回答（loser）
- $\pi_{\text{ref}}$: SFT 模型（参考策略）
- $\beta$: 控制偏离参考策略的程度
- $\sigma$: sigmoid 函数

直觉：增大 preferred response 相对于 reference 的概率，同时减小 dispreferred response 的概率。

## DPO vs RLHF

| | RLHF (PPO) | DPO |
|---|-----------|-----|
| 需要 reward model | 是 | 否 |
| 需要 RL 算法 | PPO（复杂） | 否（简单分类 loss） |
| 训练稳定性 | 较差（RL 固有问题） | 较好 |
| 实现复杂度 | 高（4 个模型同时在内存） | 低（只需 policy + reference） |
| 性能 | 成熟，工业验证 | 与 PPO 相当或略好 |
| 超参数 | 多且敏感 | 主要只有 β |

## 其他 RLHF 替代方案

来自 [[src-rlhf-alternatives-raschka]]：

| 方法 | 核心思路 |
|------|---------|
| **Constitutional AI** | AI 生成反馈替代人类标注 |
| **RLAIF** | 用另一个 LLM 作为 reward model |
| **ReST** | 采样→过滤→微调的迭代循环 |
| **KTO** | 只需要好/坏二元标签，不需要 pairwise 偏好 |
| **IPO** | 修正 DPO 的过拟合问题 |

## 学习资源

- 原论文：raw/dpo-paper.md
- RLHF 全景：[[src-illustrating-rlhf]]
- 方法对比：[[src-rlhf-alternatives-raschka]]
