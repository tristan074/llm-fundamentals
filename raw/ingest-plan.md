# LLM Fundamentals — Ingest Plan

素材清单与导入计划。按批次优先级排列，每批导入后更新状态。

## Batch 1：核心骨架（Transformer 架构 + 全局概览）

- [x] **The Illustrated Transformer** — Jay Alammar ✅ 2026-04-08
  - https://jalammar.github.io/illustrated-transformer/
  - 全网最佳 transformer 可视化解释，零基础友好
- [x] **Deep Dive into LLMs like ChatGPT** — Andrej Karpathy ✅ 2026-04-08
  - https://www.youtube.com/watch?v=7xTGNNLPyMI
  - 系列: General Audience playlist
  - LLM 全局概览，信息密度极高
- [x] **Attention Is All You Need** — Vaswani et al., 2017 ✅ 2026-04-08
  - https://arxiv.org/abs/1706.03762
  - Transformer 奠基论文
- [x] **The Annotated Transformer** — Harvard NLP ✅ 2026-04-08
  - https://nlp.seas.harvard.edu/annotated-transformer/
  - 逐行 PyTorch 实现原论文，代码与论文对照

## Batch 2：从零构建（Karpathy 系列）

- [x] **Neural Networks: Zero to Hero** — Andrej Karpathy (10 集) ✅ 2026-04-08
  - https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ
  1. Building micrograd (backpropagation)
  2. Building makemore (language modeling)
  3. makemore Part 2: MLP
  4. makemore Part 3: Activations & Gradients, BatchNorm
  5. makemore Part 4: Becoming a Backprop Ninja
  6. makemore Part 5: Building a WaveNet
  7. Let's build GPT: from scratch
  8. State of GPT
  9. Let's build the GPT Tokenizer
  10. Let's reproduce GPT-2 (124M)
- [x] **General Audience 系列** — Andrej Karpathy (3 集) ✅ 2026-04-08
  - https://www.youtube.com/playlist?list=PLAqhIrjkxbuW9U8-vZ_s_cjKPT_FqRStI
  1. Intro to Large Language Models
  2. Deep Dive into LLMs like ChatGPT
  3. How I use LLMs
- [x] **nanoGPT** / **build-nanogpt** — Andrej Karpathy ✅ 2026-04-08
  - https://github.com/karpathy/nanoGPT
  - https://github.com/karpathy/build-nanogpt
  - ~600 行实现 GPT 训练全流程

## Batch 3：GPT 系列演进

- [x] **GPT-2**: "Language Models are Unsupervised Multitask Learners" — Radford et al., 2019 ✅ 2026-04-08
  - https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf
- [x] **GPT-3**: "Language Models are Few-Shot Learners" — Brown et al., 2020 ✅ 2026-04-08
  - https://arxiv.org/abs/2005.14165
  - 确立 in-context learning 范式
- [x] **BERT** — Devlin et al., 2019 ✅ 2026-04-08
  - https://arxiv.org/abs/1810.04805
  - Encoder-only 架构代表
- [ ] **GPT-4 Technical Report** — OpenAI, 2023
  - https://arxiv.org/abs/2303.08774
  - 多模态、安全对齐的工程实践

## Batch 4：训练方法与 Alignment

- [x] **InstructGPT (RLHF)** — Ouyang et al., 2022 ✅ 2026-04-08
  - https://arxiv.org/abs/2203.02155
  - RLHF 三阶段流程工业级范本
- [x] **DPO** — Rafailov et al., 2023 ✅ 2026-04-08
  - https://arxiv.org/abs/2305.18290
  - 用分类 loss 替代 PPO
- [x] **Constitutional AI** — Bai et al., 2022 ✅ 2026-04-08
  - https://arxiv.org/abs/2212.08073
  - AI 反馈替代人类标注
- [x] **Red Teaming Language Models** — Ganguli et al., 2022 ✅ 2026-04-08
  - https://arxiv.org/abs/2209.07858
  - 系统化 red teaming 方法论
- [x] **Illustrating RLHF** — Hugging Face Blog ✅ 2026-04-08
  - https://huggingface.co/blog/rlhf
  - 图文并茂讲清 RLHF 全流程
- [x] **RLHF and Its Alternatives** — Sebastian Raschka ✅ 2026-04-08
  - https://magazine.sebastianraschka.com/p/llm-training-rlhf-and-its-alternatives
- [ ] **DPO 综述** — 2024
  - https://arxiv.org/abs/2410.15595

## Batch 5：Scaling Laws

- [x] **Scaling Laws for Neural Language Models** — Kaplan et al., 2020 ✅ 2026-04-08
  - https://arxiv.org/abs/2001.08361
  - 奠基之作，power-law 关系
- [x] **Chinchilla** — Hoffmann et al., 2022 ✅ 2026-04-08
  - https://arxiv.org/abs/2203.15556
  - 参数量与 token 数 20:1 法则
- [x] **Scaling Laws 综述** — Cameron R. Wolfe ✅ 2026-04-08
  - https://cameronrwolfe.substack.com/p/llm-scaling-laws

## Batch 6：Tokenization

- [x] **BPE 原论文** — Sennrich et al., 2016 ✅ 2026-04-08
  - https://arxiv.org/abs/1508.07909
- [x] **Let's Build the GPT Tokenizer** — Karpathy (视频) ✅ 2026-04-08 (脚本在 Batch 2 已抓取)
  - https://www.youtube.com/watch?v=zduSFxRajkE
- [x] **Tokenizer Summary** — Hugging Face ✅ 2026-04-08
  - https://huggingface.co/docs/transformers/tokenizer_summary
- [ ] **SentencePiece** — Google
  - https://github.com/google/sentencepiece

## Batch 7：开源模型（LLaMA 系列 + MoE）

- [x] **LLaMA** — Touvron et al., 2023 ✅ 2026-04-08
  - https://arxiv.org/abs/2302.13971
  - 开源生态起点
- [x] **Llama 2** — Touvron et al., 2023 ✅ 2026-04-08
  - https://arxiv.org/abs/2307.09288
  - 详述 RLHF 流程
- [x] **Llama 3** — Meta, 2024 ✅ 2026-04-08
  - https://arxiv.org/abs/2407.21783
  - 405B 密集模型
- [x] **Switch Transformer** — Fedus et al., 2021 ✅ 2026-04-08
  - https://arxiv.org/abs/2101.03961
  - MoE 里程碑
- [ ] **Mixtral / DeepSeek-V2** — MoE 最新实践

## Batch 8：推理优化

- [x] **NVIDIA: Mastering LLM Inference Optimization** ✅ 2026-04-08
  - https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/
- [x] **FlashAttention** — Dao et al. ✅ 2026-04-08
  - https://arxiv.org/abs/2205.14135
- [x] **vLLM PagedAttention** — Kwon et al. ✅ 2026-04-08
  - https://arxiv.org/abs/2309.06180
- [ ] **KV Cache Management 综述** — 2024
  - https://arxiv.org/abs/2412.19442

## Batch 9：采样、解码与上下文扩展

- [x] **Decoding Strategies in LLMs** — Maxime Labonne ✅ 2026-04-08
  - https://huggingface.co/blog/mlabonne/decoding-strategies
- [x] **Min-p Sampling** — Nguyen et al., ICLR 2025 ✅ 2026-04-08
  - https://arxiv.org/abs/2407.01082
- [x] **YaRN** — Peng et al., ICLR 2024 ✅ 2026-04-08
  - https://arxiv.org/abs/2309.00071
- [x] **Context Length 扩展综述** — 2024 ✅ 2026-04-08
  - https://arxiv.org/abs/2402.02244

## Batch 10：综述、教材与课程

- [x] **A Survey of Large Language Models** — Zhao et al., 2023 (持续更新) ✅ 2026-04-08
  - https://arxiv.org/abs/2303.18223
  - 最全面的 LLM 综述
- [x] **Jurafsky "Speech & Language Processing" 3rd ed.** — Transformer/LLM 专章 ✅ 2026-04-08
  - https://web.stanford.edu/~jurafsky/slp3/
- [x] **The Transformer Family v2.0** — Lilian Weng ✅ 2026-04-08
  - https://lilianweng.github.io/posts/2023-01-27-the-transformer-family-v2/
- [x] **LLMs-from-scratch** — Sebastian Raschka ✅ 2026-04-08
  - https://github.com/rasbt/LLMs-from-scratch
- [x] **llm-course** — Maxime Labonne ✅ 2026-04-08
  - https://github.com/mlabonne/llm-course

## 吴恩达课程（参考，按需导入）

- [x] **Generative AI with LLMs** — Coursera (与 AWS) ✅ 2026-04-08
  - https://www.coursera.org/learn/generative-ai-with-llms
  - transformer 架构、训练流程、RLHF/PPO
- [x] **Pretraining LLMs** — DeepLearning.AI ✅ 2026-04-08
  - https://www.deeplearning.ai/short-courses/pretraining-llms/
  - 预训练 pipeline 实操

---

**总计**: ~45 项素材 | **预计产出**: ~100+ wiki 页面
