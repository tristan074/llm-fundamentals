---
title: "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness"
authors: Dao, Fu, Ermon, Rudra, Ré
year: 2022
url: https://arxiv.org/abs/2205.14135
date_fetched: 2026-04-08
type: paper
---

# FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness

## Summary

This arXiv paper (2205.14135) presents FlashAttention, a novel algorithm addressing a critical bottleneck in transformer performance. The authors—Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, and Christopher Ré—identify that standard attention mechanisms suffer from quadratic complexity in sequence length.

## Key Innovation

The core insight involves making "attention algorithms IO-aware -- accounting for reads and writes between levels of GPU memory." Rather than pursuing approximate methods that sacrifice model quality, FlashAttention uses tiling techniques to minimize data movement between GPU high bandwidth memory (HBM) and on-chip SRAM.

## Performance Results

The paper demonstrates substantial improvements:
- **15% speedup** on BERT-large training
- **3× speedup** on GPT-2 with 1K sequence length
- **2.4× speedup** on long-range arena tasks
- Better-than-chance performance on Path-X (16K sequence length: 61.4% accuracy)
- Improved model quality with 0.7 perplexity gains on GPT-2

## Technical Approach

FlashAttention maintains exact attention computations while reducing IO complexity. The authors extend the approach to block-sparse attention, creating an approximate variant outperforming existing methods without sacrificing wall-clock speed.

## Publication Details

- **Submitted:** May 27, 2022 (v1)
- **Revised:** June 23, 2022 (v2)
- **Category:** Machine Learning (cs.LG)
- **DOI:** https://doi.org/10.48550/arXiv.2205.14135
