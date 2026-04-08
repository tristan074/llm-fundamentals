---
title: "Mastering LLM Techniques: Inference Optimization"
author: NVIDIA
url: https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/
date_fetched: 2026-04-08
type: blog
---

# Mastering LLM Techniques: Inference Optimization

**Published:** November 17, 2023

## Understanding LLM Inference

Large language models undergo two distinct phases during text generation. The prefill phase processes input tokens to compute intermediate states (keys and values) needed for generating the first new token. This phase is highly parallelized and saturates GPU utilization effectively as a matrix-matrix operation.

The decode phase generates output tokens autoregressively, one at a time. "Each sequential output token needs to know all the previous iterations' output states (keys and values)." This phase operates as a memory-bound matrix-vector operation, where data transfer speed dominates latency rather than computation speed.

### Key-Value Caching

A critical optimization for the decode phase is KV caching. Rather than recomputing key and value tensors repeatedly, they are cached in GPU memory and added to running caches during each iteration. For a model like Llama 2 7B in 16-bit precision with batch size 1, "the size of the KV cache will be 1 * 4096 * 2 * 32 * 4096 * 2 bytes, which is ~2 GB."

The memory requirement scales linearly with batch size and sequence length, creating significant challenges for long-context applications.

### Batching Strategies

Traditional static batching proves suboptimal because different requests generate varying completion lengths. "All requests in the batch must wait until the longest request is finished," reducing efficiency.

In-flight batching addresses this by immediately removing finished sequences and executing new requests while others remain active, substantially improving real-world GPU utilization.

## Model Parallelization Approaches

### Pipeline Parallelism

This technique vertically partitions model layers across multiple devices. While it reduces per-device weight storage, sequential processing creates "pipeline bubbles" where devices remain idle waiting for previous layer outputs. Microbatching mitigates but doesn't eliminate these inefficiencies.

### Tensor Parallelism

This method horizontally partitions individual layers into independent computation blocks. In multi-head attention, individual heads or head groups can be distributed across devices for parallel execution. MLPs can similarly split weight matrices for independent computation on different devices.

### Sequence Parallelism

Operations like LayerNorm and Dropout don't partition well with tensor parallelism but remain computationally inexpensive. Sequence parallelism partitions these operations along the input sequence dimension, improving memory efficiency by reducing redundant activation storage.

## Attention Mechanism Optimization

### Multi-Query and Grouped-Query Attention

Multi-query attention (MQA) shares keys and values among multiple query heads, reducing memory-bandwidth requirements and KV cache size. "While the amount of computation done in MQA is identical to MHA, the amount of data (keys, values) read from memory is a fraction of before."

Grouped-query attention (GQA) strikes a middle ground, projecting keys and values to several head groups rather than one shared head. "Models originally trained with MHA, can be 'uptrained' with GQA using a fraction of the original training compute," achieving quality close to standard attention with improved efficiency.

### FlashAttention

FlashAttention reorders computations to leverage GPU memory hierarchy more effectively. It uses tiling to fully compute small matrix sections rather than partial computations on entire matrices, achieving significant speedups through I/O awareness and operation fusion.

## KV Cache Management: PagedAttention

Traditional KV cache allocation reserves space for maximum sequence length regardless of actual usage, causing fragmentation. PagedAttention partitions each request's KV cache into fixed-size blocks stored noncontiguously in memory. "As new tokens are generated, new block allocations are made. The size of these blocks is fixed, eliminating inefficiencies," significantly reducing memory waste and enabling larger batch sizes.

## Model Optimization Techniques

### Quantization

Reducing precision from 32 or 16 bits to 8 or fewer bits per parameter decreases memory footprint and increases bandwidth efficiency. Weight quantization proves straightforward since parameters are fixed after training, though activation quantization presents challenges due to outlier values.

### Sparsity

Pruning values near zero creates sparse matrices with many elements replaced by zero. These matrices require compressed representation consuming less space. GPUs offer hardware acceleration for structured sparsity patterns, and sparse representations combine effectively with quantization.

### Distillation

This approach trains smaller "student" models to mimic larger "teacher" models. "DistilBERT, which compresses a BERT model by 40% while retaining 97% of its language understanding capabilities at a speed 60% faster," exemplifies successful distillation. Alternative approaches use teacher-synthesized data or intermediate reasoning steps to train efficient student models.

## Model Serving Techniques

### Speculative Inference

Also termed assisted generation or blockwise parallel decoding, this method uses cheaper draft models to predict multiple future tokens, which a verification model then processes in parallel. If predictions match, tokens are accepted; mismatches trigger recomputation with a new draft, enabling parallel token generation despite autoregressive constraints.

## Implementation Resources

NVIDIA provides TensorRT-LLM, an open-source library combining optimized kernels, compilers, and multi-GPU communication primitives. The Nemotron 3 family and community models like Llama include optimized configurations. NVIDIA NIM microservice containers package these optimization techniques with industry-standard APIs for streamlined deployment.
