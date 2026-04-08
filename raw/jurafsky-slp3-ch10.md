---
title: "Speech and Language Processing, 3rd ed. — Ch.7-8-10: LLMs, Transformers, and Masked Language Models"
authors: Jurafsky, Martin
url: https://web.stanford.edu/~jurafsky/slp3/
date_fetched: 2026-04-08
type: textbook
note: >
  SLP3 2026 版已重新编号章节。原 Ch10 (Transformers and LLMs) 拆分为:
  Ch7 Large Language Models, Ch8 Transformers, Ch10 Masked Language Models.
  本文件收录三章完整内容。
---

# Speech and Language Processing, 3rd ed.

Jurafsky & Martin. January 2026 draft.

Homepage: https://web.stanford.edu/~jurafsky/slp3/

## SLP3 Volume I 章节目录 (2026)

1. Introduction
2. Words and Tokens
3. N-gram Language Models
4. Logistic Regression and Text Classification
5. Embeddings
6. Neural Networks
7. **Large Language Models** ← 收录
8. **Transformers** ← 收录
9. Post-training: Instruction Tuning, Alignment, and Test-Time Compute
10. **Masked Language Models** ← 收录
11. Information Retrieval and Retrieval-Augmented Generation
12. Machine Translation
13. RNNs and LSTMs
14. Phonetics and Speech Feature Extraction
15. Automatic Speech Recognition
16. Text-to-Speech

---

# Chapter 7: Large Language Models

PDF: https://web.stanford.edu/~jurafsky/slp3/7.pdf

## Core Definition

LLMs are neural networks that predict the next word given a context, enabling text generation through iterative sampling from probability distributions.

## Three Architecture Types

- **Decoders:** Generate text left-to-right (GPT, Claude, Llama)
- **Encoders:** Produce vector representations, used for classification tasks
- **Encoder-Decoders:** Map between different token sequences (translation, speech recognition)

## Training Pipeline

LLMs undergo three stages:

1. **Pretraining:** Models learn to predict next words on massive web-sourced corpora (100s of billions of tokens) using cross-entropy loss. Self-supervised — the text itself provides supervision signals.
2. **Instruction Tuning:** Fine-tuning on instruction-response pairs to follow commands.
3. **Alignment:** Training via reinforcement learning to maximize helpfulness while minimizing harm.

## Generation and Sampling Methods

- **Random Sampling:** Generate tokens probabilistically according to model predictions
- **Temperature Sampling:** Adjust probability distributions by scaling logits (τ < 1 sharpens; τ > 1 flattens)

## Evaluation Metrics

- **Perplexity:** Length-normalized inverse probability measuring prediction accuracy
- **Downstream Tasks:** MMLU dataset tests knowledge and reasoning across 57 domains
- **Broader Factors:** Energy usage, fairness, computational efficiency

## Prompting and In-Context Learning

Few-shot prompting (providing labeled examples) improves performance over zero-shot approaches. System prompts (often 1700+ words) define model behavior and tone.

## Ethical and Safety Concerns

- **Hallucinations:** Models generate false information confidently
- **Bias and Stereotypes:** Training data perpetuates discrimination
- **Privacy Violations:** Models can extract training data
- **Sycophancy:** Excessive agreement with incorrect user statements
- **Misuse Risks:** Generation of fraud, propaganda, disinformation

---

# Chapter 8: Transformers

PDF: https://web.stanford.edu/~jurafsky/slp3/8.pdf

> "The true art of memory is the art of attention" — Samuel Johnson, Idler #74, September 1759

## 8.1 Attention

### Motivation: Contextual Representations

Static embeddings assign the same vector to words regardless of context. Transformers build contextual embeddings by integrating information from surrounding tokens across layers.

### Attention Formally

Basic attention computes output aᵢ as a weighted sum:

```
aᵢ = Σ(j≤i) αᵢⱼ xⱼ
```

Weights via softmax over similarity scores:

```
score(xᵢ, xⱼ) = xᵢ · xⱼ
αᵢⱼ = softmax(score(xᵢ, xⱼ))  ∀j ≤ i
```

### Single Attention Head with Query, Key, Value

Three projection matrices capture different roles:

```
qᵢ = xᵢWQ;  kᵢ = xᵢWK;  vᵢ = xᵢWV

score(xᵢ, xⱼ) = (qᵢ · kⱼ) / √dₖ

αᵢⱼ = softmax(score(xᵢ, xⱼ))  ∀j ≤ i

headᵢ = Σ(j≤i) αᵢⱼ vⱼ

aᵢ = headᵢ WO
```

Scaling by 1/√dₖ prevents numerical issues.

### Multi-head Attention

Multiple attention heads (typically A=8) in parallel, each with separate WQ, WK, WV:

```
qᶜᵢ = xᵢWQᶜ;  kᶜⱼ = xⱼWKᶜ;  vᶜⱼ = xⱼWVᶜ;  ∀c 1≤c≤A

scoreᶜ(xᵢ, xⱼ) = (qᶜᵢ · kᶜⱼ) / √dₖ

αᶜᵢⱼ = softmax(scoreᶜ(xᵢ, xⱼ))  ∀j ≤ i

headᶜᵢ = Σ(j≤i) αᶜᵢⱼ vᶜⱼ

aᵢ = (head₁ ⊕ head₂ ... ⊕ headₐ)WO
```

Multiple heads enable specialization in modeling different linguistic relationships.

## 8.2 Transformer Blocks

### Residual Stream Perspective

Each token's processing is a continuous stream where components read from and add output back to the stream.

### Feedforward Layer

```
FFN(xᵢ) = ReLU(xᵢW₁ + b₁)W₂ + b₂
```

Hidden layer dff typically exceeds model dimension d (e.g., d=512, dff=2048).

### Layer Normalization

```
μ = (1/d) Σ xᵢ
σ = √[(1/d) Σ(xᵢ - μ)²]
LayerNorm(x) = γ(x - μ)/σ + β
```

γ and β are learnable gain and offset.

### Complete Transformer Block

```
t¹ᵢ = LayerNorm(xᵢ)
t²ᵢ = MultiHeadAttention(t¹ᵢ, [t¹₁, ..., t¹ₙ])
t³ᵢ = t²ᵢ + xᵢ                    # residual connection
t⁴ᵢ = LayerNorm(t³ᵢ)
t⁵ᵢ = FFN(t⁴ᵢ)
hᵢ = t⁵ᵢ + t³ᵢ                    # residual connection
```

Input/output dimensions match (d), enabling stacking.

## 8.3 Parallelizing Computation Using Matrix X

```
Q = XWQ;  K = XWK;  V = XWV

head = softmax(mask(QKᵀ/√dₖ)) V
```

### Masking Future Tokens

Mask matrix M sets Mᵢⱼ = -∞ for j > i (upper-triangular), preventing information leakage in causal language modeling.

### Full Layer Computation (matrix form)

```
T¹ = LayerNorm(X)
T² = MultiHeadAttention(T¹)
T³ = T² + X
T⁴ = LayerNorm(T³)
T⁵ = FFN(T⁴)
H = T⁵ + T³
```

Both X and H maintain shape [N×d].

## 8.4 The Input: Embeddings for Token and Position

- **Token Embeddings:** Each vocabulary token gets a vector from embedding matrix E (shape [|V|×d]).
- **Positional Embeddings:** Absolute (learned), sinusoidal (static sine/cosine), or relative (distances in attention).
- Final input X = token embeddings + positional embeddings.

## 8.5 The Language Modeling Head

### Unembedding Layer

```
u = hₗₙ Eᵀ
```

Unembedding matrix U = Eᵀ (weight tying with embedding matrix).

### Softmax Layer

```
y = softmax(u)
```

## 8.6 More on Sampling

### Top-k Sampling

Keep top k most likely words, renormalize, sample. When k=1, reduces to greedy decoding.

### Nucleus (Top-p) Sampling

Keep words comprising top p percent of probability mass:

```
V(p) = smallest set where Σ(w∈V(p)) P(w|w<t) ≥ p
```

Dynamically adjusts vocabulary size based on distribution flatness.

## 8.7 Training

Cross-entropy loss on next-token prediction. Context windows of 4096-8192 tokens, packing multiple documents with end-of-text tokens. Batch sizes typically millions of tokens.

## 8.8 Dealing with Scale

### Scaling Laws

```
L(N) = (Nₒ/N)^αₙ      # parameters
L(D) = (Dₒ/D)^αᴅ      # dataset size
L(C) = (Cₒ/C)^αᶜ      # compute budget
```

Parameter count approximation: N ≈ 12 nₗₐᵧₑᵣ d²

Example: GPT-3 with 96 layers, d=12,288 → ~175B parameters.

### KV Cache

Cache key and value vectors for all prior tokens during inference, avoiding recomputation.

### LoRA (Low-Rank Adaptation)

Freeze W, add low-rank update:

```
h = xW + xAB
```

Where A (shape [k×r]) and B (shape [r×d]), r << min(d,k). Only A and B updated during fine-tuning. No inference-time overhead.

## 8.9 Interpreting the Transformer

### In-Context Learning and Induction Heads

**Induction Heads:** Circuit that predicts repeated sequences. Given pattern AB...A, predicts B.

- Prefix Matching: QK circuit finds prior occurrence of current token
- Copying: OV circuit increases output logit of following token

Ablation studies show removing induction heads degrades in-context learning performance.

### Logit Lens

Interpretability tool: take vector from any layer, multiply by unembedding matrix, apply softmax to visualize word distribution at intermediate layers.

## 8.10 Summary

- Transformers use multi-head self-attention for contextual representations
- Blocks stack attention + FFN with residual connections and layer normalization
- Input = token embeddings + positional encodings
- Language modeling head: unembedding → softmax → word probabilities
- Scaling laws govern performance vs model size, data, compute
- KV caching and LoRA for efficiency

### Historical Notes

The transformer (Vaswani et al., 2017) built on self-attention and memory networks research. Key predecessors: Graves (2013) handwriting, Bahdanau et al. (2015) MT attention, Sukhbaatar et al. (2015) memory networks.

---

# Chapter 10: Masked Language Models

PDF: https://web.stanford.edu/~jurafsky/slp3/10.pdf

> "Larvatus prodeo [Masked, I go forward]" — Descartes

## 10.1 Bidirectional Transformer Encoders

Bidirectional encoders allow attention to access both preceding and following tokens (unlike causal models). Implementation: remove attention masking.

```
# Causal (masked):
head = softmax(mask(QKᵀ / √dₖ)) V

# Bidirectional:
head = softmax(QKᵀ / √dₖ) V
```

**BERT Specifications:**
- 30,000-token vocabulary (WordPiece)
- 512-token context window
- 768-dimensional representations
- 12 layers, 12 attention heads
- ~100M parameters

**XLM-RoBERTa (multilingual):**
- 250,000-token vocabulary
- 512-token context, 1024 dimensionality
- 24 layers, 16 attention heads
- ~550M parameters

## 10.2 Training Bidirectional Encoders

### Masked Language Modeling (MLM)

15% of tokens undergo manipulation:
- 80% replaced with [MASK]
- 10% replaced with random word
- 10% left unchanged

Loss computed only for manipulated tokens:

```
L_MLM = -1/|M| Σ log P(xᵢ|hᵢᴸ)
```

### Next Sentence Prediction (NSP)

Binary classification of consecutive vs. random sentence pairs. Uses special tokens:
- [CLS]: prepended to input
- [SEP]: between and after sentences
- Segment embeddings distinguish sentences

### Training Data

Original BERT: 3.3B words (English Wikipedia + BooksCorpus). XLM-R: ~300B tokens across 100 languages from Common Crawl.

Multilingual upweighting: q_i = p_i^α / Σ_j p_j^α (α = 0.3)

"Curse of multilinguality" — performance degrades as language count increases.

## 10.3 Contextual Embeddings

Each word instance receives a unique vector based on sentential context. Final layer output hᵢᴸ serves as contextual embedding. Often average vectors from final four layers.

### Word Sense Disambiguation

Nearest-neighbor over sense-labeled embeddings:

```
sense(t) = argmax_{s∈senses(t)} cosine(t, vₛ)
```

### Anisotropy and Standardization

Contextual embeddings exhibit anisotropy. Fix with z-scoring:

```
z = (x - μ) / σ
```

## 10.4 Fine-Tuning for Classification

### Sequence Classification

```
y = softmax(h_CLS^L W_C)
```

W_C dimensions: [d × number_of_classes]. Cross-entropy loss.

### Sequence-Pair Classification

Paired inputs separated by [SEP]. [CLS] vector → classification head.

### Natural Language Inference (NLI)

MultiNLI: classify premise-hypothesis as entails / contradicts / neutral.

## 10.5 Fine-Tuning for Sequence Labeling: NER

### BIO Tagging

- B: beginning a span
- I: inside a span
- O: outside all spans

Produces 2n + 1 tags. Variants: IO, BIOES.

### Implementation

```
yᵢ = softmax(hᵢᴸ Wₖ)
tᵢ = argmax_k(yᵢ)
```

Optional CRF layer for tag-transition constraints.

### Tokenization Alignment

Word-level BIO tags vs subword tokens:
- Training: propagate tags to all subword tokens
- Inference: use first subword token's tag only

Evaluation: precision, recall, F1 at entity level.

## 10.6 Summary

- Bidirectional encoders generate contextualized representations using full input context
- MLM trains by predicting obscured tokens
- Contextual embeddings capture meaning in context; word senses cluster naturally
- Pretrained models fine-tune with lightweight classifier heads
- Applications: sequence classification, pair classification, sequence labeling (NER)
