---
title: "Build a Large Language Model (From Scratch)"
author: Sebastian Raschka
url: https://github.com/rasbt/LLMs-from-scratch
date_fetched: 2026-04-08
type: code-repo
---

# Build a Large Language Model (From Scratch)

This repository contains the code for developing, pretraining, and finetuning a GPT-like LLM and is the official code repository for the book *Build a Large Language Model (From Scratch)*.

The method described in this book for training and developing your own small-but-functional model for educational purposes mirrors the approach used in creating large-scale foundational models such as those behind ChatGPT. In addition, this book includes code for loading the weights of larger pretrained models for finetuning.

- [Source code repository](https://github.com/rasbt/LLMs-from-scratch)
- [Manning (publisher's website)](http://mng.bz/orYv)
- [Amazon.com](https://www.amazon.com/gp/product/1633437167)
- ISBN 9781633437166

## Table of Contents

| Chapter Title | Main Code | All Code + Supplementary |
| --- | --- | --- |
| Ch 1: Understanding Large Language Models | No code | - |
| Ch 2: Working with Text Data | ch02.ipynb, dataloader.ipynb | ./ch02 |
| Ch 3: Coding Attention Mechanisms | ch03.ipynb, multihead-attention.ipynb | ./ch03 |
| Ch 4: Implementing a GPT Model from Scratch | ch04.ipynb, gpt.py | ./ch04 |
| Ch 5: Pretraining on Unlabeled Data | ch05.ipynb, gpt_train.py, gpt_generate.py | ./ch05 |
| Ch 6: Finetuning for Text Classification | ch06.ipynb, gpt_class_finetune.py | ./ch06 |
| Ch 7: Finetuning to Follow Instructions | ch07.ipynb, gpt_instruction_finetuning.py, ollama_evaluate.py | ./ch07 |
| Appendix A: Introduction to PyTorch | code-part1.ipynb, code-part2.ipynb, DDP-script.py | ./appendix-A |
| Appendix B: References and Further Reading | No code | ./appendix-B |
| Appendix C: Exercise Solutions | list of exercise solutions | ./appendix-C |
| Appendix D: Adding Bells and Whistles to the Training Loop | appendix-D.ipynb | ./appendix-D |
| Appendix E: Parameter-efficient Finetuning with LoRA | appendix-E.ipynb | ./appendix-E |

## Bonus Material

### Chapter 2: Working With Text Data
- Byte Pair Encoding (BPE) Tokenizer From Scratch
- Comparing Various BPE Implementations
- Understanding Embedding Layers vs Linear Layers
- Dataloader Intuition With Simple Numbers

### Chapter 3: Coding Attention Mechanisms
- Comparing Efficient Multi-Head Attention Implementations
- Understanding PyTorch Buffers

### Chapter 4: Implementing a GPT Model From Scratch
- FLOPs Analysis
- KV Cache
- Attention Alternatives: Grouped-Query Attention, Multi-Head Latent Attention, Sliding Window Attention, Gated DeltaNet
- Mixture-of-Experts (MoE)

### Chapter 5: Pretraining on Unlabeled Data
- Alternative Weight Loading Methods
- Pretraining GPT on the Project Gutenberg Dataset
- Adding Bells and Whistles to the Training Loop
- Optimizing Hyperparameters for Pretraining
- Building a User Interface to Interact With the Pretrained LLM
- Converting GPT to Llama
- Memory-efficient Model Weight Loading
- Extending the Tiktoken BPE Tokenizer with New Tokens
- PyTorch Performance Tips for Faster LLM Training
- LLM Architectures from scratch: Llama 3.2, Qwen3 Dense and MoE, Gemma 3, Olmo 3, Tiny Aya, Qwen3.5

### Chapter 6: Finetuning for Classification
- Additional Experiments Finetuning Different Layers and Using Larger Models
- Finetuning Different Models on the 50k IMDb Movie Review Dataset
- Building a User Interface to Interact With the GPT-based Spam Classifier

### Chapter 7: Finetuning to Follow Instructions
- Dataset Utilities for Finding Near Duplicates and Creating Passive Voice Entries
- Evaluating Instruction Responses Using the OpenAI API and Ollama
- Generating a Dataset for Instruction Finetuning
- Improving a Dataset for Instruction Finetuning
- Generating a Preference Dataset With Llama 3.1 70B and Ollama
- Direct Preference Optimization (DPO) for LLM Alignment
- Building a User Interface to Interact With the Instruction-Finetuned GPT Model

## Companion Book / Sequel

*Build A Reasoning Model (From Scratch)* — starts with a pretrained model and implements reasoning approaches including inference-time scaling, reinforcement learning, and distillation.

- [Manning link](https://mng.bz/lZ5B)
- [GitHub repository](https://github.com/rasbt/reasoning-from-scratch)

Topics from the reasoning book:
- Qwen3 Source Code Walkthrough, Optimized Qwen3
- Verifier-Based Evaluation (MATH-500), MMLU, LLM Leaderboard, LLM-as-a-Judge
- Self-Consistency, Self-Refinement
- RLVR with GRPO From Scratch

## Prerequisites

- Strong foundation in Python programming
- Familiarity with deep neural networks helpful
- Uses PyTorch, implemented from scratch without external LLM libraries
- Appendix A provides a concise PyTorch introduction
- Code designed to run on conventional laptops; automatically utilizes GPUs if available

## Video Course

A 17-hour and 15-minute companion video course available at Manning, organized to mirror the book's structure.

## Citation

```bibtex
@book{build-llms-from-scratch-book,
  author       = {Sebastian Raschka},
  title        = {Build A Large Language Model (From Scratch)},
  publisher    = {Manning},
  year         = {2024},
  isbn         = {978-1633437166},
  url          = {https://www.manning.com/books/build-a-large-language-model-from-scratch},
  github       = {https://github.com/rasbt/LLMs-from-scratch}
}
```
