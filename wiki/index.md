# Index

Wiki 主索引。按类别组织所有页面，每次操作后更新。查询时先读此文件定位相关页面。

## Concepts

### Transformer 架构
- [[transformer]] — 核心架构：组件、超参数、变体演进、训练配置
- [[self-attention]] — Scaled Dot-Product Attention：Q/K/V、公式、masked 变体、复杂度
- [[multi-head-attention]] — 多头注意力：动机、维度设计、MQA/GQA 变体
- [[positional-encoding]] — 位置编码：sinusoidal、learned、RoPE、ALiBi、YaRN
- [[encoder-decoder]] — Encoder-Decoder 架构：三种变体、decoder-only 的崛起
- [[layer-normalization]] — Layer Norm：Post-LN vs Pre-LN vs RMSNorm
- [[residual-connection]] — 残差连接：梯度流、深层网络可训练性
- [[mixture-of-experts]] — MoE：条件计算、路由机制、Switch Transformer

### 训练流水线
- [[pretraining]] — 第一阶段：互联网数据训练 base model
- [[supervised-fine-tuning]] — 第二阶段：对话数据变 assistant
- [[rlhf]] — 第三阶段：人类偏好 + PPO 对齐
- [[dpo]] — RLHF 替代：直接偏好优化
- [[scaling-laws]] — Scaling Laws：Kaplan vs Chinchilla，幂律关系

### Alignment 与安全
- [[alignment]] — Alignment 全景：HHH 框架、方法谱、开放问题
- [[constitutional-ai]] — Constitutional AI：AI 反馈替代人类标注
- [[hallucination]] — 幻觉：根因、缓解方法

### 基础概念
- [[backpropagation]] — 反向传播：链式法则、autograd、计算图
- [[language-modeling]] — 语言建模：从 bigram 到 GPT
- [[next-token-prediction]] — 下一 token 预测：训练目标与推理机制
- [[masked-language-modeling]] — MLM：BERT 的双向预训练目标
- [[tokenization]] — Tokenization：BPE、WordPiece、Unigram
- [[in-context-learning]] — In-Context Learning：zero/one/few-shot

### 推理与解码
- [[inference-optimization]] — 推理优化：KV cache、FlashAttention、量化、speculative decoding
- [[kv-cache]] — KV Cache：原理、内存分析、PagedAttention
- [[decoding-strategies]] — 解码策略：greedy、beam search、top-k/p、temperature、min-p
- [[beam-search]] — Beam Search 详解
- [[context-window-extension]] — 上下文扩展：位置插值、YaRN、sparse attention

### 模型系列
- [[gpt-series]] — GPT 演进：GPT-1 → GPT-2 → GPT-3 → GPT-4
- [[llama-series]] — LLaMA 演进：LLaMA → Llama 2 → Llama 3

## Entities

- [[andrej-karpathy]] — 深度学习教育者，前 Tesla AI / OpenAI

## Source Summaries

### 论文 (10)
- [[src-attention-is-all-you-need]] — Transformer 奠基（2017）
- [[src-gpt2]] — GPT-2: zero-shot multitask（2019）
- [[src-bert]] — BERT: 双向预训练（2019）
- [[src-gpt3]] — GPT-3: 175B, in-context learning（2020）
- [[src-scaling-laws-kaplan]] — Kaplan Scaling Laws（2020）
- [[src-chinchilla]] — Chinchilla: compute-optimal scaling（2022）
- [[src-instructgpt]] — InstructGPT: RLHF 三阶段（2022）
- [[src-red-teaming]] — Red Teaming 方法论（2022）
- [[src-llm-survey-zhao]] — LLM 综述：144 页全景（2023, 持续更新）
- [[src-jurafsky-slp3]] — Jurafsky 教材: Transformer/LLM 专章（2026 版）

### 教程与博客 (5)
- [[src-illustrated-transformer]] — Jay Alammar 可视化教程
- [[src-annotated-transformer]] — Harvard NLP PyTorch 实现
- [[src-illustrating-rlhf]] — Hugging Face RLHF 图文教程
- [[src-rlhf-alternatives-raschka]] — RLHF 及替代方案对比
- [[src-transformer-family-v2]] — Lilian Weng: Transformer 变体全家族

### 视频、代码与课程 (7)
- [[src-karpathy-zero-to-hero]] — Karpathy 10 集视频（~19h），含脚本
- [[src-karpathy-deep-dive-llms]] — Karpathy 3.5h LLM 全景，含脚本
- [[src-karpathy-nanogpt]] — nanoGPT / build-nanogpt
- [[src-llms-from-scratch]] — Raschka: 从零构建 LLM（书+代码）
- [[src-llm-course-labonne]] — Labonne: LLM 学习路线图
- [[src-ng-genai-with-llms]] — 吴恩达: Generative AI with LLMs（Coursera, 3 周）
- [[src-ng-pretraining-llms]] — 吴恩达: Pretraining LLMs（短课程, 1h19m）
- [[src-3b1b-neural-networks]] — 3Blue1Brown: Neural Networks 系列（9 集），数学可视化入门

## Comparisons

_（暂无页面）_

## Synthesis

_（暂无页面）_

---

**统计**: 51 pages | 35 sources ingested | last updated: 2026-04-08
