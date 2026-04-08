---
title: "LLM Course"
author: Maxime Labonne
url: https://github.com/mlabonne/llm-course
date_fetched: 2026-04-08
type: course
---

# LLM Course

Course to get into Large Language Models (LLMs) with roadmaps and Colab notebooks.

## Overview

The LLM course is divided into three parts:

1. **LLM Fundamentals** — Optional section covering mathematics, Python, and neural networks
2. **The LLM Scientist** — Building optimal LLMs using latest techniques
3. **The LLM Engineer** — Creating and deploying LLM-based applications

Based on this course, the author co-wrote the *LLM Engineer's Handbook*, a hands-on resource covering end-to-end LLM application development from design through deployment.

---

## Tools

| Notebook | Description |
|----------|-------------|
| LLM AutoEval | Automatically evaluate LLMs using RunPod |
| LazyMergekit | Merge models using MergeKit in one click |
| LazyAxolotl | Fine-tune models in cloud using Axolotl |
| AutoQuant | Quantize LLMs in GGUF, GPTQ, EXL2, AWQ, HQQ formats |
| Model Family Tree | Visualize merged model family trees |
| ZeroSpace | Create Gradio chat interface using free ZeroGPU |
| AutoAbliteration | Abliterate models with custom datasets |
| AutoDedup | Deduplicate datasets using Rensa library |

## Fine-tuning Notebooks

- Fine-tune Llama 3.1 with Unsloth
- Fine-tune Llama 3 with ORPO
- Fine-tune Mistral-7b with DPO
- Fine-tune Mistral-7b with QLoRA
- Fine-tune CodeLlama using Axolotl
- Fine-tune Llama 2 with QLoRA

## Quantization

- Introduction to Quantization (8-bit)
- 4-bit Quantization using GPTQ
- Quantization with GGUF and llama.cpp
- ExLlamaV2: The Fastest Library to Run LLMs

## Other Techniques

- Merge LLMs with MergeKit
- Create Mixture of Experts (MoEs) with MergeKit
- Uncensor LLMs with abliteration
- Improve ChatGPT with Knowledge Graphs
- Decoding Strategies in Large Language Models

---

# Part 1: LLM Fundamentals

## 1. Mathematics for Machine Learning

- **Linear Algebra:** vectors, matrices, determinants, eigenvalues, eigenvectors, vector spaces
- **Calculus:** derivatives, integrals, limits, series, multivariable calculus, gradients
- **Probability and Statistics:** probability theory, random variables, distributions, hypothesis testing, Bayesian inference

Resources: 3Blue1Brown (Essence of Linear Algebra), StatQuest, Seeing Theory (Brown University), Immersive Linear Algebra, Khan Academy

## 2. Python for Machine Learning

- Python Basics: syntax, data types, error handling, OOP
- Data Science Libraries: NumPy, Pandas, Matplotlib, Seaborn
- Data Preprocessing: feature scaling, normalization, missing data handling, outlier detection
- Machine Learning Libraries: Scikit-learn, linear regression, logistic regression, decision trees, random forests, K-NN, K-means, PCA, t-SNE

Resources: Real Python, freeCodeCamp, Python Data Science Handbook

## 3. Neural Networks

- Fundamentals: layers, weights, biases, activation functions (sigmoid, tanh, ReLU)
- Training and Optimization: backpropagation, loss functions (MSE, Cross-Entropy), optimizers (SGD, RMSprop, Adam)
- Overfitting: regularization (dropout, L1/L2, early stopping, data augmentation)
- Implementation: Multilayer Perceptron (MLP) using PyTorch

Resources: 3Blue1Brown, freeCodeCamp (Deep Learning Crash Course), Fast.ai, Patrick Loeber (PyTorch Tutorials)

## 4. Natural Language Processing (NLP)

- Text Preprocessing: tokenization, stemming, lemmatization, stop word removal
- Feature Extraction: Bag-of-Words, TF-IDF, n-grams
- Word Embeddings: Word2Vec, GloVe, FastText
- Recurrent Neural Networks: RNNs, LSTMs, GRUs

Resources: Lena Voita (Word Embeddings), colah's blog (Understanding LSTM Networks), Jay Alammar (Illustrated Word2Vec)

---

# Part 2: The LLM Scientist

## 1. The LLM Architecture

- Architectural Overview: encoder-decoder Transformers to decoder-only (GPT) architectures
- Tokenization: converting text to numerical representations
- Attention Mechanisms: self-attention and variants, long-range dependencies
- Sampling Techniques: greedy search, beam search, temperature sampling, nucleus sampling

Resources: 3Blue1Brown (Visual intro to Transformers), LLM Visualization (Brendan Bycroft), nanoGPT (Andrej Karpathy), Attention? Attention! (Lilian Weng)

## 2. Pre-Training Models

- Data Preparation: massive datasets (Llama 3.1 trained on 15 trillion tokens), curation, cleaning, deduplication
- Distributed Training: data parallelism, pipeline parallelism, tensor parallelism
- Training Optimization: adaptive learning rates, warmup, gradient clipping, mixed-precision, AdamW, Lion
- Monitoring: loss tracking, gradient norms, GPU statistics

Resources: FineWeb, RedPajama v2, nanotron, OLMo 2, LLM360

## 3. Post-Training Datasets

- Storage & Chat Templates: ShareGPT, OpenAI/HF formats; ChatML, Alpaca templates
- Synthetic Data Generation: instruction-response pairs from frontier models
- Data Enhancement: verified outputs, Auto-Evol, Chain-of-Thought, personas
- Quality Filtering: rule-based filtering, deduplication (MinHash, embeddings), reward models

Resources: Synthetic Data Generator (Argilla), Distilabel, Semhash, NeMo-Curator (Nvidia)

## 4. Supervised Fine-Tuning

- Full fine-tuning vs Parameter-efficient techniques (LoRA, QLoRA)
- Key Parameters: learning rate, batch size, gradient accumulation, epochs, LoRA rank/alpha
- Advanced: DeepSpeed, FSDP, gradient checkpointing
- Frameworks: TRL, Unsloth, Axolotl

Resources: Unsloth, Axolotl Documentation, Mastering LLMs (Hamel Husain), LoRA Insights (Sebastian Raschka)

## 5. Preference Alignment

- Rejection Sampling: generate multiple responses, score and create chosen/rejected pairs
- Direct Preference Optimization (DPO): optimizes policy without reward modeling
- Reward Model: predict human preferences
- Reinforcement Learning: GRPO, PPO for iterative policy updates

Resources: Illustrating RLHF (Hugging Face), RLHF and Alternatives (Sebastian Raschka)

## 6. Evaluation

- Automated Benchmarks: MMLU and similar
- Human Evaluation: vibe checks, systematic annotations, arena voting
- Model-Based Evaluation: judge and reward models
- Tools: Open LLM Leaderboard, Language Model Evaluation Harness, Lighteval, Chatbot Arena

## 7. Quantization

- Base Techniques: FP32, FP16, INT8; absmax and zero-point quantization
- GGUF & llama.cpp: consumer hardware deployment
- GPTQ & AWQ: layer-by-layer calibration
- SmoothQuant & ZeroQuant: quantization-friendly transformations

## 8. New Trends

- Model Merging: SLERP, DARE, TIES via mergekit
- Multimodal Models: CLIP, Stable Diffusion, LLaVA
- Interpretability: Sparse Autoencoders (SAEs), abliteration
- Test-Time Compute: RL-trained models, MCTS, Process Reward Models

---

# Part 3: The LLM Engineer

## 1. Running LLMs

- LLM APIs: Private (OpenAI, Google, Anthropic) and open-source (OpenRouter, Hugging Face, Together AI)
- Open-Source LLMs: Hugging Face Hub, LM Studio, llama.cpp, ollama
- Prompt Engineering: zero-shot, few-shot, chain of thought, ReAct
- Structured Outputs: Outlines, JSON schema support

## 2. Building a Vector Storage

- Document Ingestion: loaders for PDF, JSON, HTML, Markdown
- Document Splitting: semantic chunking, recursive splitting
- Embedding Models: task-specific models for semantic search and RAG
- Vector Databases: Chroma, Pinecone, Milvus, FAISS, Annoy

## 3. Retrieval Augmented Generation

- Orchestrators: LangChain, LlamaIndex; Model Context Protocol (MCP)
- Retrievers: query rewriters, generative retrievers (CoRAG, HyDE), hybrid methods
- Memory: conversation history, summarization, vector store + RAG
- Evaluation: Ragas, DeepEval (context precision/recall, faithfulness, relevancy)

## 4. Advanced RAG

- Query Construction: SQL, Cypher, metadata queries
- Tools: agents auto-selecting relevant tools
- Post-Processing: re-ranking, RAG-fusion, classification
- Program LLMs: DSPy framework

## 5. Agents

- Agent Fundamentals: thoughts (reasoning), actions (execution), observations (feedback)
- Agent Protocols: MCP, Agent2Agent (A2A)
- Vendor Frameworks: OpenAI SDK, Google ADK, Claude Agent SDK
- Other Frameworks: LangGraph, LlamaIndex, CrewAI, AutoGen

## 6. Inference Optimization

- Flash Attention: quadratic to linear complexity
- Key-Value Cache: MQA, GQA
- Speculative Decoding: draft models reviewed by larger models; EAGLE-3

## 7. Deploying LLMs

- Local: LM Studio, Ollama, oobabooga, kobold.cpp
- Demo: Gradio, Streamlit; Hugging Face Spaces
- Server: TGI, vLLM; SkyPilot orchestration
- Edge: MLC LLM, mnn-llm

## 8. Securing LLMs

- Prompt Hacking: injection, data/prompt leaking, jailbreaking
- Backdoors: poisoned training data, secret triggers
- Defensive Measures: red teaming, garak, langfuse monitoring

---

## Acknowledgements

Roadmap inspired by the DevOps Roadmap from Milan Milanovic and Romano Roth. Special thanks to Thomas Thelen, Andre Frade, Dino Dunn, Magdalena Kuhn, and Odoverdose.
