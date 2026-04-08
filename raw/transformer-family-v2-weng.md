---
title: "The Transformer Family Version 2.0"
author: Lilian Weng
url: https://lilianweng.github.io/posts/2023-01-27-the-transformer-family-v2/
date_fetched: 2026-04-08
type: blog
---

# The Transformer Family Version 2.0

## Overview

This comprehensive guide by Lilian Weng (published January 27, 2023) provides an updated survey of Transformer architecture improvements since the original 2020 post. The content is approximately twice the length of the original version, covering advances in positional encoding, context handling, efficiency, and specialized applications.

## Notations

The article establishes standard mathematical notation for Transformer components:

- **d**: Model size / hidden state dimension
- **h**: Number of attention heads
- **L**: Segment length of input sequence
- **N**: Total number of attention layers
- **X** ∈ ℝ^(L×d): Input sequence with embeddings
- **W_q, W_k, W_v**: Weight matrices for queries, keys, values
- **Q, K, V**: Query, key, value embeddings
- **A** ∈ ℝ^(L×L): Self-attention matrix
- **P** ∈ ℝ^(L×d): Position encoding matrix

## Transformer Basics

### Attention and Self-Attention

Attention enables neural networks to "selectively attend to a given set of data" by learning weighted distributions. Self-attention differs from standard attention by operating within a single data sample—it examines relationships between different positions in the same sequence.

The vanilla Transformer relies on **scaled dot-product attention**:

Attention(Q, K, V) = softmax(QK^T / √d_k)V

For individual query-key pairs:

a_ij = softmax(q_i k_j^T / √d_k) = exp(q_i k_j^T / √d_k) / Σ_r∈S_i exp(q_i k_r^T / √d_k)

where S_i represents the set of key positions the i-th query attends to.

### Multi-Head Self-Attention

Rather than computing attention once, multi-head attention splits inputs into multiple subspaces, computes attention independently on each, and concatenates results:

MultiHeadAttn(X_q, X_k, X_v) = [head_1; ...; head_h]W_o

where head_i = Attention(X_q W_i^q, X_k W_i^k, X_v W_i^v)

This approach allows the model to attend to information at different representation levels simultaneously.

### Encoder-Decoder Architecture

The vanilla Transformer uses an encoder-decoder design:

**Encoder**: Stack of 6 identical modules, each containing:
- Multi-head self-attention layer
- Point-wise feed-forward network
- Residual connections and layer normalization

**Decoder**: Similar to encoder but includes:
- Masked multi-head attention (prevents attending to future positions)
- Cross-attention to encoder outputs
- Point-wise feed-forward network

### Positional Encoding

Since self-attention is permutation-invariant, positional information must be explicitly provided.

#### Sinusoidal Positional Encoding

The original formulation uses sinusoidal functions with different frequencies:

PE(i, δ) = {
  sin(i / 10000^(2δ'/d))     if δ = 2δ'
  cos(i / 10000^(2δ'/d))     if δ = 2δ' + 1
}

This creates wavelengths ranging from 2π to 10000·2π across dimensions.

#### Learned Positional Encoding

Alternatively, learnable column vectors encode absolute positions, with potential layer-specific variations.

#### Relative Position Encoding

Shaw et al. (2018) incorporated relative positional information into W_k and W_v matrices. Maximum relative positions are clipped to ±k, creating 2k+1 unique edge labels:

A_ij^k = P^k_clip(j-i,k)
A_ij^v = P^v_clip(j-i,k)

#### Transformer-XL Relative Positional Encoding

Transformer-XL reparameterizes the attention score as:

a_ij^rel = [content-based addressing] + [content-dependent positional bias] + [global content bias] + [global positional bias]

This splits W_k into W_E^k (content) and W_R^k (location), replacing absolute position encodings with relative distances i-j.

#### Rotary Position Embedding (RoPE)

RoPE encodes absolute positions using rotation matrices applied to key and value vectors at each layer:

R_Θ,i^d = block-diagonal rotation matrix with angles iθ_m for m ∈ [1, ..., d/2]

where θ_m = 10000^(-2(m-1)/d)

The resulting attention score becomes:

q_i^T k_j = x_i^T W_q R_Θ,j-i^d W_k x_j

This ensures the inner product depends only on relative position i-j, enabling better extrapolation to longer sequences.

## Longer Context

Standard Transformers have fixed, limited attention spans. Multiple approaches extend context capability:

### Context Memory

#### Transformer-XL

Transformer-XL reuses hidden states between segments via a recurrent connection. For layer n processing segment τ+1:

h̃_τ+1^(n-1) = [stop-gradient(h_τ^(n-1)) ∘ h_τ+1^(n-1)]
Q_τ+1^(n) = h_τ+1^(n-1) W_q
K_τ+1^(n) = h̃_τ+1^(n-1) W_k
V_τ+1^(n) = h̃_τ+1^(n-1) W_v

This extends the attention span to multiple segments while maintaining relative positional encoding coherence.

#### Compressive Transformer

Compressive Transformer extends Transformer-XL by maintaining two memory types:

1. **Regular memory**: FIFO queue of recent activations (size m_m)
2. **Compressed memory**: Compressed old activations (size m_cm)

Compression functions include max/mean pooling, 1D convolution, or dilated convolution. Training incorporates two additional losses:

- **Auto-encoding loss**: L_ac = ||old_mem(i) - g(new_cm(i))||_2 (reconstruction)
- **Attention-reconstruction loss**: L_ar = ||attn(h(i), old_mem(i)) - attn(h(i), new_cm(i))||_2

The temporal range extends to (m_m + c·m_cm)×N where c is compression rate, with attention cost O(L^2 + L(m_m + m_cm)).

### Non-Differentiable External Memory

#### kNN-LM

kNN-LM augments a pretrained language model with external key-value storage using fast nearest-neighbor retrieval:

p̂(y|x) = λ·p_kNN(y|x) + (1-λ)·p_LM(y|x)

where p_kNN(y|x) ∝ Σ_{(k_i,w_i)∈N} 1[y=w_i]exp(-d(k_i, f(x)))

The datastore contains pairs of (LM embedding, next token), enabling knowledge updates without retraining.

#### SPALM (Adaptive Semiparametric Language Models)

SPALM combines Transformer-XL-style memory for short-term context with kNN-style external storage for long-term context:

m_t = Σ_{i=1}^k [exp(y_i^T h_t^R) / Σ_j exp(y_j^T h_t^R)]·y_i
g_t = σ(w_g^T h_t^R)
z_t = (1-g_t)⊙m_t + g_t⊙h_t^R
p(x_t+1|x_≤t) = softmax(z_t; W)

A gating mechanism learns to balance local and long-term information.

#### Memorizing Transformer

Memorizing Transformer adds a kNN-augmented attention layer near the decoder top, maintaining a FIFO cache of past key-value pairs. It found that:

- Training with small memory then finetuning with larger memory outperforms training large from scratch
- An 8k-token memory matched performance of 5X larger vanilla Transformers
- Memory up to 262K tokens provided consistent gains

### Distance-Enhanced Attention Scores

#### DA-Transformer (Distance Aware Transformer)

DA-Transformer applies learnable distance-based biases to attention scores:

R(i) = α^i·R where R_ij = |i-j|
f(R(i); β^i) = [1 + exp(β^i)] / [1 + exp(β^i - R(i))]
attn = row-softmax(ReLU(QK^T)·f(R(i))/√d)·V

Different heads learn separate α^i and β^i parameters to distinguish preferences for short vs. long-term context. Computational overhead is O(L^2) relative to O(L^2·d) for standard attention, with minimal memory cost (~O(2h)).

#### ALiBi (Attention with Linear Biases)

ALiBi adds constant positional biases proportional to pairwise distances:

softmax(q_i K^T + α_i·[0, -1, -2, ..., -(i-1)])

Rather than learning α_i, it fixes them as geometric sequences (e.g., for 8 heads: α_i = 1/2, 1/2^2, ..., 1/2^8). This creates strong recency preference while penalizing distant keys.

ALiBi enables training on 1024-length contexts and extrapolating to 2046 at inference.

## Make it Recurrent

### Universal Transformer

Universal Transformer combines Transformer's global receptive field with RNN's learned inductive biases. Rather than fixed layers, it dynamically adjusts computation steps using Adaptive Computation Time (ACT).

The model iteratively refines hidden state representations h_t ∈ ℝ^(L×d):

A_t = LayerNorm(h_t-1 + MultiHeadAttention(h_t-1 + P_t))
h_t = LayerNorm(A_t-1 + Transition(A_t))

Positional encoding includes time dimension:

PE(i, t, δ) = {
  sin(i/10000^(2δ'/d)) ⊕ sin(t/10000^(2δ'/d))     if δ = 2δ'
  cos(i/10000^(2δ'/d)) ⊕ cos(t/10000^(2δ'/d))     if δ = 2δ' + 1
}

In adaptive mode, each position has dynamic halting—once it converges, it stops updating but copies values forward until all positions halt or maximum steps reached.

## Adaptive Modeling

### Adaptive Attention Span

Different attention heads may prefer different context windows. Sukhbaatar et al. (2019) proposed learning optimal span lengths per head:

m_z(x) = clip(1/R(R + z - x), 0, 1)

where z ∈ [0, s] is learned and R controls softness. This soft mask is applied to softmax elements:

a_ij = m_z(i-j)·exp(s_ij) / Σ_r m_z(i-r)·exp(s_ir)

Parameters z^(i) are learned separately per head with L1 regularization on Σ z^(i). In dynamic variants, span length adapts based on current input: z_t = S·σ(v·x_t + b).

Experiments showed lower layers need shorter spans while some higher-layer heads use exceptionally long spans, significantly reducing FLOPs.

### Depth-Adaptive Transformer

Depth-Adaptive Transformer and CALM (Confident Adaptive Language Modeling) assume some tokens are easier to predict and may need fewer processing layers.

Output classifiers attach to every layer, producing exit predictions. Three classifier configurations were explored:

**Sequence-specific**: All tokens share same exit based on sequence average:
q(n|x) = softmax(W_n·x̄ + b_n) where x̄ = (1/L)Σ x_t

**Token-specific (multinomial)**: Each token exits independently:
q_t(n|x, y_<t) = softmax(W_n·h_t^1 + b_n)

**Token-specific (geometric-like)**: Binary exit per layer per token with RBF kernel smoothing:
X_t^n = sigmoid(w_n^T h_t^n + b_n)
q_t(n|x, y_<t) = {X_t^n ∏_{n'<n} (1-X_t^{n'}) if n < N; ∏_{n'<N} (1-X_t^{n'}) otherwise}

CALM applies the Learn-then-Test framework for threshold calibration, finding softmax response differences between top outputs effective for confidence scoring.

## Efficient Attention

Quadratic complexity with sequence length makes vanilla Transformers impractical for long sequences. Multiple efficiency improvements target the attention module.

### Sparse Attention Patterns

#### Fixed Local Context

Image Transformer restricted attention to local windows:

**1D Local Attention**: Flatten images in raster order, partition into non-overlapping query blocks. Each query attends to tokens in its block plus fixed-size context before.

**2D Local Attention**: Partition images into rectangular blocks. Query pixels attend to all pixels in same memory block, with memory block extended top, left, and right by fixed amounts.

#### Strided Context - Sparse Transformer

Sparse Transformer uses factorized attention with sparse connectivity patterns S = {S_1, ..., S_n}:

Attend(X, S) = (a(x_i, S_i))_{i∈{1,...,L}}
where a(x_i, S_i) = softmax((x_i W_q)(x_j W_k)_{j∈S_i}^T / √d_k)(x_j W_v)_{j∈S_i}

For auto-regressive models, S_i = {j: j ≤ i}. Factorization decomposes S_i into p non-overlapping subsets with maximum path length p+1.

**Strided attention** (stride ℓ ~ √n):
A_i^(1) = {t, t+1, ..., i} where t = max(0, i-ℓ)
A_i^(2) = {j: (i-j) mod ℓ = 0}

**Fixed attention** (summarization):
A_i^(1) = {j: ⌊j/ℓ⌋ = ⌊i/ℓ⌋}
A_i^(2) = {j: j mod ℓ ∈ {ℓ-c, ..., ℓ-1}}

Three integration methods: one pattern per layer, union of all patterns, or multi-head with different patterns per head.

#### Blockwise Attention

Blockwise Attention partitions L×L attention matrices into n×n block matrices:

attn(Q, K, V, M) = softmax(QK^T/√d ⊙ M)V

where sparse mask M is defined by permutation π:

M_ij = {1 if π(⌊(i-1)n·L/n⌋) = ⌊(j-1)n·L/n⌋; 0 otherwise}

Memory complexity reduces from O(L^2) to O(L^2/n) by storing only block matrices.

### Combination of Local and Global Context

#### ETC (Extended Transformer Construction)

ETC uses global auxiliary tokens (x_g, size n_g) alongside long input (x_l, size n_l >> n_g). Attention splits into four components: g2g, g2l, l2g, l2l.

l2l attention restricted to fixed radius w (local span), reshaped to n_l × (2w+1):

a_ij^{g2g} = 1/√d_k·x_i^g W_Q(x_j^g W_K + P_ij^K)^T - (1-M_ij^{g2g})·C
A_ij^{g2g} = exp(a_ij^{g2g}) / Σ_k exp(a_ik^{g2g})
z_i^g = Σ_j A_ij^{g2g} x_j^g W_V

where C = 10000 is a large offset constant for masking.

ETC incorporates contrastive predictive coding (CPC) loss alongside MLM during pretraining.

#### Longformer

Longformer combines three attention types:

1. **Local attention**: Fixed sliding window of size w
2. **Global attention**: Pre-selected tokens (e.g., [CLS]) attend to all tokens
3. **Dilated attention**: Dilated sliding window with gaps of size d

Lower layers use smaller windows; higher layers use larger windows with dilation. Staged training starts with small windows, progressively increasing.

#### Big Bird

Big Bird combines local attention with global attention on selected tokens, replacing dilated attention with random attention—all tokens attend to random subset. This maintains rapid information flow by treating attention as directed graph where random graphs have short path lengths.

### Content-Based Attention

#### Reformer

Reformer addresses three pain points:

1. Quadratic attention complexity O(L^2)
2. Memory N times larger due to activation storage
3. Large intermediate feed-forward layers

Solutions:

**Locality-Sensitive Hashing (LSH) Attention**: Replace dot-product with LSH-based nearest neighbor retrieval, reducing complexity from O(L^2) to O(L·log L).

Hash function: h(x) = argmax([xR; -xR]) where R ∈ ℝ^(d×b/2)

Query can only attend to positions in same bucket: S_i = {j: h(q_i) = h(k_j)}

Four-step process: bucketing, sorting, chunking, attention computation. Set Q = K (normalized) for simpler batching with minimal performance impact.

**Reversible Residual Layers**: Enable computing activations from subsequent layer using only parameters:

y_1 = x_1 + F(x_2), y_2 = x_2 + G(y_1)

Reverse: x_2 = y_2 - G(y_1), x_1 = y_1 - F(x_2)

Applied to Transformers:
Y_1 = X_1 + Attention(X_2)
Y_2 = X_2 + FeedForward(Y_1)

Memory further reduced by chunking feed-forward computation.

#### Routing Transformer

Uses online k-means clustering instead of static hashing:

- Cluster keys and queries with shared centroids μ = (μ_1, ..., μ_k) ∈ ℝ^(k×d)
- Route queries to keys in same cluster
- Update centroids via exponential moving average (EMA)

Total complexity: O(Lkd + L^2d/k) where O(Lkd) is clustering cost and O(L^2d/k) is attention.

Experiments found local attention strong baseline; larger windows always improved results. Routing often only enabled in top 2 layers on half of attention heads.

### Low-Rank Attention

#### Linformer

Approximates full attention with low-rank matrix by adding linear projections E_i, F_i ∈ ℝ^(L×k) to keys and values (k << L):

head_i = attn(X_q W_i^q, E_i X_k W_i^k, F_i X_v W_i^v)
= softmax(X_q W_i^q (E_i X_k W_i^k)^T / √d) F_i X_v W_i^v

Enhancements:
- Parameter sharing (head-wise, key-value, layer-wise)
- Vary k per layer (higher layers more skewed, smaller k needed)
- Different projection types (pooling, convolution with stride L/k)

#### Random Feature Attention (RFA) and Performers

RFA approximates softmax with random feature maps for linear complexity. Key theorem (Rahimi & Recht, 2007):

φ(x) = 1/√D [sin(w_1^T x), ..., sin(w_D^T x), cos(w_1^T x), ..., cos(w_D^T x)]^T

When w_i ~ N(0, σ^2 I_d):
E_w[φ(x)·φ(y)] = exp(-||x-y||_2^2 / (2σ^2))

Unbiased approximation of exp(x·y):
exp(x·y/σ^2) ≈ exp(||x||_2^2 / (2σ^2))·exp(||y||_2^2 / (2σ^2))·φ(x)·φ(y)

Attention can be rewritten:
attn(q_t, {k_i}, {v_i}) ≈ [φ(q_t)^T Σ_i φ(k_i) ⊗ v_i] / [φ(q_t)^T Σ_j φ(k_j)]

For causal attention, maintain hidden state (S_t ∈ ℝ^(2D×d), z_t ∈ ℝ^2D):

causal-RFA(q_t, {k_i}_{i≤t}, {v_i}_{i≤t}) = [φ(q_t)^T S_t φ(q_t)] / [φ(q_t)·z_t]

where S_t = S_t-1 + φ(k_t) ⊗ v_t, z_t = z_t-1 + φ(k_t)

Performer improves kernel construction with positive random features and orthogonal sampling to reduce approximation error.

## Transformers for Reinforcement Learning

### Gated Transformer-XL (GTrXL)

GTrXL stabilizes Transformer training in RL with two modifications:

1. **Layer normalization reordering**: Apply only to input stream, not shortcut, allowing original input to flow through
2. **GRU-style gating**: Replace residual connections with learned gating:

r = σ(W_r^(l) y + U_r^(l) x)
z = σ(W_z^(l) y + U_z^(l) x - b_g^(l))
ĥ = tanh(W_g^(l) y + U_g^(l) (r⊙x))
g^(l)(x, y) = (1-z)⊙x + z⊙ĥ

Gating parameters initialized near identity map (b_g > 0 accelerates learning).

### Decision Transformer (DT)

Decision Transformer frames RL as conditional sequence modeling. Model outputs optimal actions conditioned on desired return, past states, and actions.

Input trajectory: τ = (R̂_1, s_1, a_1, R̂_2, s_2, a_2, ..., R̂_T, s_T, a_T)

where R̂_t = Σ_{t'=t}^T r_t' (return-to-go)

Three linear layers extract embeddings for return-to-go, state, and action. Prediction head learns to predict a_t from s_t input.

Loss: cross-entropy for discrete actions, MSE for continuous actions.

Key findings:
- More sample-efficient than behavior cloning in low-data regime
- Long context crucial for good results
- Works with sparse rewards
- Can model return distributions effectively
