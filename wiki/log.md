# Log

操作日志，只追加。每条格式 `## [YYYY-MM-DD] type | title`，可用 `grep "^## \[" log.md` 快速查看。

## [2026-04-08] ingest | 3Blue1Brown Neural Networks 系列（9 集）

抓取 9 集 YouTube 脚本（~33K 词），创建 src-3b1b-neural-networks source-summary。
系列覆盖：neural network 基础（Ch.1-4）+ Transformer/LLM 深入（Ch.5-8）+ diffusion（番外）。
数学可视化入门的最佳资源，与 Karpathy（代码）和 Alammar（架构图）形成互补。

## [2026-04-08] lint | Wiki 健康检查 + 修复

修复 8 个悬空链接：flash-attention, src-flash-attention, batch-normalization, src-dpo, src-llama1, src-switch-transformer + 2 个转义问题。
消除 12 个孤岛页面（补充入站链接）：alignment, gpt-series, llama-series, inference-optimization, mixture-of-experts, residual-connection, src-bert, src-jurafsky-slp3, src-llm-course-labonne, src-llm-survey-zhao, src-llms-from-scratch, src-transformer-family-v2。
最终状态：0 悬空链接，0 孤岛页面。

## [2026-04-08] ingest | 吴恩达课程（2 门）

导入 Generative AI with LLMs (Coursera) + Pretraining LLMs (DeepLearning.AI)。
新建: src-ng-genai-with-llms, src-ng-pretraining-llms。

## [2026-04-08] ingest | 剩余素材全部导入完成

抓取最后 8 篇素材：vLLM PagedAttention, Min-p Sampling, YaRN, Context Length 综述, LLM Survey (Zhao), Jurafsky SLP3, LLMs-from-scratch, llm-course。

新建 concept 页面：
- kv-cache — KV Cache 原理、内存分析、PagedAttention
- context-window-extension — 上下文扩展方法综述

新建 source-summary 页面：
- src-llm-survey-zhao, src-jurafsky-slp3, src-llms-from-scratch, src-llm-course-labonne

更新已有页面 sources：
- inference-optimization, decoding-strategies, positional-encoding

Wiki 达到 48 pages / 30+ sources。全部 10 个 batch 核心素材导入完毕。

## [2026-04-08] ingest | Batch 5-9 — Scaling Laws, Tokenization, 开源模型, 推理优化, 解码策略

抓取 13 篇新素材到 raw/。

Batch 5 (Scaling Laws):
- scaling-laws-kaplan.md, chinchilla-paper.md, scaling-laws-survey-wolfe.md
- 新建: scaling-laws (concept), src-scaling-laws-kaplan, src-chinchilla

Batch 6 (Tokenization):
- bpe-paper.md, hf-tokenizer-summary.md
- 更新: tokenization (补充来源)

Batch 7 (开源模型 + MoE):
- llama1-paper.md, llama2-paper.md, llama3-paper.md, switch-transformer-paper.md
- 新建: llama-series (concept), mixture-of-experts (concept)

Batch 8-9 (推理优化 + 解码):
- nvidia-inference-optimization.md, flash-attention-paper.md, decoding-strategies-labonne.md, transformer-family-v2-weng.md
- 新建: inference-optimization (concept), decoding-strategies (concept), src-transformer-family-v2

共触及 10 个新页面 + 1 个更新页面。Wiki 达到 40 pages / 22 sources。

## [2026-04-08] ingest | Batch 4 — 训练方法与 Alignment（6 素材）

抓取 4 篇论文 + 2 篇博客：InstructGPT, DPO, Constitutional AI, Red Teaming, Illustrating RLHF, RLHF Alternatives。

创建 4 个 source-summary 页面：
- src-instructgpt — RLHF 工业级范本
- src-illustrating-rlhf — RLHF 图文入门
- src-rlhf-alternatives-raschka — 方法全景对比
- src-red-teaming — 安全评估方法论

创建 3 个新 concept 页面：
- dpo — Direct Preference Optimization
- constitutional-ai — AI 反馈替代人类标注
- alignment — Alignment 全景（HHH 框架、方法谱）

更新 1 个已有页面：
- rlhf — 补充 InstructGPT 数据、替代方案对比、学习资源

共触及 8 个新/更新页面。Wiki 现有完整的 alignment 知识体系。

## [2026-04-08] ingest | Batch 3 — GPT 系列演进（GPT-2, GPT-3, BERT）

抓取 3 篇论文到 raw/（gpt2-paper.md, gpt3-paper.md, bert-paper.md）。

创建 3 个 source-summary 页面：
- src-gpt2 — zero-shot multitask learning, WebText, 1.5B
- src-gpt3 — 175B, in-context learning, few-shot
- src-bert — 双向预训练, MLM, encoder-only

创建 3 个新 concept 页面：
- in-context-learning — zero/one/few-shot 范式
- gpt-series — GPT 系列演进对比
- masked-language-modeling — BERT 的 MLM 与 GPT 的 NTP 对比

共触及 6 个新页面。Wiki 现有完整的模型演进线：Transformer → BERT/GPT-2 → GPT-3。

## [2026-04-08] supplement | Batch 2 YouTube 脚本抓取

用 yt-dlp 抓取 13 个 YouTube 视频的自动字幕（VTT），转换为干净文本存储在 raw/transcripts/clean/。
总计约 284K 词：Zero to Hero 10 集 ~206K 词，General Audience 3 集 ~78K 词。
更新了 source-summary 页面的 sources 字段指向脚本文件。

## [2026-04-08] ingest | Batch 2 — Karpathy 系列（3 素材）

导入 Karpathy 三组素材：Zero to Hero 视频系列、Deep Dive into LLMs、nanoGPT 仓库。

创建 3 个 source-summary 页面：
- src-karpathy-zero-to-hero — 10 集视频系列概览
- src-karpathy-deep-dive-llms — 3.5h LLM 全景讲解
- src-karpathy-nanogpt — nanoGPT / build-nanogpt 仓库

创建 7 个新 concept 页面：
- backpropagation — 反向传播与 autograd
- language-modeling — 语言建模基础
- next-token-prediction — LLM 核心训练目标
- pretraining — 训练流水线第一阶段
- tokenization — BPE 等 tokenization 方法
- supervised-fine-tuning — 训练流水线第二阶段
- rlhf — 训练流水线第三阶段
- hallucination — 幻觉现象

创建 1 个 entity 页面：
- andrej-karpathy — 核心教育者

共触及 11 个新页面。Wiki 现有 LLM 完整训练流水线的概念骨架。

## [2026-04-08] ingest | The Annotated Transformer (Harvard NLP)

创建 src-annotated-transformer source-summary 页面。PyTorch 逐行实现，与原论文一一对应。
无新概念页面创建（已有概念已覆盖），与 src-attention-is-all-you-need 形成学习闭环。

## [2026-04-08] ingest | Attention Is All You Need (Vaswani et al., 2017)

创建 src-attention-is-all-you-need source-summary 页面。更新 transformer 概念页（补充训练配置表格）。
关键补充：Section 4 Why Self-Attention 的复杂度分析、消融实验发现、warmup lr schedule。

## [2026-04-08] ingest | The Illustrated Transformer (Jay Alammar)

导入第一篇素材。创建 1 个 source-summary + 7 个 concept 页面：
- src-illustrated-transformer — 来源摘要
- transformer — 核心架构概念页
- self-attention — Q/K/V 和 attention 公式
- multi-head-attention — 多头注意力及 MQA/GQA 变体
- positional-encoding — 位置编码方案演进
- encoder-decoder — 三种架构变体
- layer-normalization — Pre-LN/Post-LN/RMSNorm
- residual-connection — 残差连接
- beam-search — 解码策略

共触及 9 个 wiki 页面。建立了 Transformer 架构的核心概念骨架。

## [2026-04-08] init | Wiki 初始化

基于 Karpathy LLM Wiki 模式创建。三层架构：raw（只读素材）、wiki（LLM 维护）、CLAUDE.md（schema）。三个核心操作：ingest、query、lint。
