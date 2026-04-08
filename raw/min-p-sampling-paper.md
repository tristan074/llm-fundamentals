---
title: "Turning Up the Heat: Min-p Sampling for Creative and Coherent LLM Outputs"
authors: Nguyen, Wu, Jiang, Deshmukh, Bai
year: 2024
url: https://arxiv.org/abs/2407.01082
date_fetched: 2026-04-08
type: paper
---

Nguyen Nhat Minh 1, Andrew Baker††footnotemark: 2, Andreas Kirsch 2, Clement Neo††footnotemark: 1, 
1 Apart Research 2 Independent

###### Abstract

Large Language Models (LLMs) generate longform text by successively sampling the next token based on the probability distribution of the token vocabulary at each decoding step. Current popular truncation sampling methods such as top-p 𝑝 p sampling, also known as nucleus sampling, often struggle to balance coherence and creativity in generating text, particularly when using higher temperatures. To address this issue, we propose min-p 𝑝 p, a dynamic truncation sampling method, that establishes a minimum base percentage threshold for tokens, which the scales according to the probability of the top candidate token. Through experiments on several benchmarks, such as GPQA, GSM8K and AlpacaEval Creative Writing, we demonstrate that min-p 𝑝 p improves the coherence and quality of generated text even at high temperatures, while also facilitating more creative and diverse outputs compared to top-p 𝑝 p and other sampling methods. As of writing, min-p 𝑝 p has been adopted by multiple open-source LLM implementations, and have been independently assessed by members of the open-source LLM community, further validating its practical utility and potential 1 1 1 Code, evaluation code and results available at [https://github.com/menhguin/minp_paper/](https://github.com/menhguin/minp_paper/).

Min P Sampling: Balancing Creativity and Coherence at High Temperature

Nguyen Nhat Minh††thanks: Equal Contribution.  Correspondence to minh1228@gmail.com 1, Andrew Baker††footnotemark: 2, Andreas Kirsch 2, Clement Neo††footnotemark: 1,1 Apart Research 2 Independent

## 1 Introduction

Large Language Models (LLMs) have shown a remarkable ability to generate coherent and creative text across various domains. However, the quality and diversity of the generated text depends heavily on the choice of sampling methods (samplers) and hyperparameters, such as thresholds and sampling temperature, during the decoding process, where the model autoregressively samples the next token based on the probability distribution over its vocabulary (Shi et al., [2024](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib15)).

![Image 1: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x1.png)

![Image 2: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x2.png)

![Image 3: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x3.png)

![Image 4: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x4.png)

Figure 1: Effects of top-p 𝑝 p, top-k 𝑘 k, and min-p 𝑝 p sampling on token probability distributions. Min-p 𝑝 p sampling dynamically adjusts its filtering threshold based on the model’s confidence, focusing on high-probability tokens when confident and including diverse but plausible options when uncertain. This helps min-p 𝑝 p balances coherence and diversity more effectively than top-p 𝑝 p and top-k 𝑘 k sampling.

In particular, increasing the sampling temperature can enhance creativity by promoting more diverse token selection—but often at the cost of coherence, as the quality of the generated text tends to degrade quickly at higher temperature with nucleus sampling. This creativity-coherence trade-off is the main reason low conservative temperatures between 0 and 1 are often chosen for sampling. In this work, we will examine whether the creativity-coherence trade-off can be relaxed, that is whether we can achieve higher creativity while preserving coherence.

As of writing, top-p 𝑝 p sampling (Holtzman et al., [2020](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib8)) is the state-of-the-art sampling method that improves coherence by focusing on high-probability tokens and truncating the "unreliable tail" of low-probability tokens that can lead to degenerate text in top-k 𝑘 k sampling. However, top-p 𝑝 p sampling does not work well for higher temperatures: here, tokens from the "unreliable tail" can still enter the sampling pool.

Inspired by this observation, our proposed truncation sampling method, min-p 𝑝 p, dynamically sets a minimum probability threshold for token selection. Min-p 𝑝 p maintains coherence at higher temperatures without sacrificing creativity by eliminating the long tail.

In summary, our objectives for min-p 𝑝 p are to (1) match or outperform the state-of-the-art top-p 𝑝 p sampling across various reasoning and performance benchmarks at standard temperature settings between 0 and 1, (2) better handle the creativity-coherence trade-off at higher temperatures, and (3) provide a simple, effective sampling method without relying on additional techniques like repetition penalties to address the externalities of high-tempature sampling.

To evaluate the performance of min-p 𝑝 p sampling, we conduct experiments comparing it with top-p 𝑝 p and other popular sampling methods on several LLM benchmarks, spanning open-ended question answering, grade school math, and creative writing. The results demonstrate min-p 𝑝 p’s ability to maintain coherence at higher temperatures while outperforming top-p 𝑝 p in terms of output diversity. The practical utility of min-p 𝑝 p is further validated by its adoption in multiple open-source LLM frameworks.

Our key contributions can be summarized as follows:

1.   1.
We introduce min-p 𝑝 p, a dynamic truncation sampling method that balances quality and diversity, leading to more creative and coherent outputs at higher temperature settings.

2.   2.
We experimentally demonstrate min-p 𝑝 p’s advantages over top-p 𝑝 p and other samplers on LLM benchmarks, emphasizing its reduced tradeoffs between creativity and coherence at temperature settings beyond 1.

By achieving these objectives, we establish min-p 𝑝 p sampling as a viable and user-friendly alternative to top-p 𝑝 p sampling, unlocking the benefits of high-temperature settings for enhanced creativity in LLM-generated text without sacrificing coherence.

## 2 Background

### 2.1 Language Modelling

Language models are probabilistic models that assign probabilities to sequences of words or tokens. An autoregressive language model predicts the probability distribution over the vocabulary for the next token, conditioned on the previous tokens, and iteratively samples tokens to generate a sequence. Formally, given a sequence of tokens 𝐱=(x 1,x 2,…,x n)𝐱 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑛\mathbf{x}=(x_{1},x_{2},\dots,x_{n}) and a finite vocabulary 𝒱 𝒱\mathcal{V}, where each token x i∈𝒱 subscript 𝑥 𝑖 𝒱 x_{i}\in\mathcal{V}, an autoregressive language model models the probability distribution P​(x t|x 1,x 2,…,x t−1)𝑃 conditional subscript 𝑥 𝑡 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑡 1 P(x_{t}|x_{1},x_{2},\dots,x_{t-1}), for each token x t subscript 𝑥 𝑡 x_{t} in the sequence. This probability distribution represents the likelihood of each token occurring at position t 𝑡 t given the preceding tokens.

#### Greedy decoding.

A deterministic way to sample tokens is greedy decoding, which selects the token with the highest probability at each step. Given the probability distribution P​(x t|x 1,x 2,…,x t−1)𝑃 conditional subscript 𝑥 𝑡 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑡 1 P(x_{t}|x_{1},x_{2},\dots,x_{t-1}) over the vocabulary 𝒱 𝒱\mathcal{V} at position t 𝑡 t, it chooses the token x^t subscript^𝑥 𝑡\hat{x}_{t} that maximizes this probability:

x^t=arg​max v∈𝒱⁡P​(x t=v|x 1,x 2,…,x t−1).subscript^𝑥 𝑡 subscript arg max 𝑣 𝒱 𝑃 subscript 𝑥 𝑡 conditional 𝑣 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑡 1\hat{x}_{t}=\operatorname*{arg\,max}_{v\in\mathcal{V}}P(x_{t}=v|x_{1},x_{2},\dots,x_{t-1}).(1)

By repeatedly selecting the most probable token at each step, we can generate a sequence of tokens (x^1,x^2,…,x^m)subscript^𝑥 1 subscript^𝑥 2…subscript^𝑥 𝑚(\hat{x}_{1},\hat{x}_{2},\dots,\hat{x}_{m}) of arbitrary length m 𝑚 m. However, this greedy approach often leads to degenerate output, as it always chooses the most likely continuation without considering other plausible alternatives. This deterministic sampling has found to often result in repetitive or generic generated text that lacks diversity and creativity.

#### Stochastic Sampling.

The stochastic alternative to greedy decoding is sampling of tokens according to the probability distribution P​(x t|x 1,x 2,…,x t−1)𝑃 conditional subscript 𝑥 𝑡 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑡 1 P(x_{t}|x_{1},x_{2},\dots,x_{t-1}):

x^t∼P​(x t=x^t|x 1,x 2,…,x t−1).similar-to subscript^𝑥 𝑡 𝑃 subscript 𝑥 𝑡 conditional subscript^𝑥 𝑡 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑡 1\hat{x}_{t}\sim P(x_{t}=\hat{x}_{t}|x_{1},x_{2},\dots,x_{t-1}).(2)

In this case, there are several ways to modify and constrain the sampling distribution to improve the quality of the generated text. We will look at the most commonly used approaches next.

### 2.2 Temperature Scaling

Temperature scaling modifies the sharpness of the token distribution. The term temperature is inspired by thermodynamics and the Boltzmann distribution: higher temperatures correspond to more uniform mixing that more uniform sampling while lower temperatures converge to the argmax Ackley et al. ([1985](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib1)).

Formally, given a probability distribution P​(x t|x 1,x 2,…,x t−1)𝑃 conditional subscript 𝑥 𝑡 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑡 1 P(x_{t}|x_{1},x_{2},\dots,x_{t-1}) over the vocabulary 𝒱 𝒱\mathcal{V} at position t 𝑡 t, temperature sampling first divides the logits (unnormalized log probabilities) by a temperature parameter τ>0 𝜏 0\tau>0 before passing them through the softmax function to obtain a modified probability distribution P τ​(x t=v|x 1,…,x t−1)subscript 𝑃 𝜏 subscript 𝑥 𝑡 conditional 𝑣 subscript 𝑥 1…subscript 𝑥 𝑡 1 P_{\tau}(x_{t}=v|x_{1},\dots,x_{t-1}):

P τ​(x t=v|x 1,…,x t−1)=exp⁡(z v/τ)∑v′∈𝒱 exp⁡(z v′/τ)subscript 𝑃 𝜏 subscript 𝑥 𝑡 conditional 𝑣 subscript 𝑥 1…subscript 𝑥 𝑡 1 subscript 𝑧 𝑣 𝜏 subscript superscript 𝑣′𝒱 subscript 𝑧 superscript 𝑣′𝜏 P_{\tau}(x_{t}=v|x_{1},\dots,x_{t-1})=\frac{\exp(z_{v}/\tau)}{\sum_{v^{\prime}\in\mathcal{V}}\exp(z_{v^{\prime}}/\tau)}(3)

where z v=log⁡P​(x t=v|x 1,x 2,…,x t−1)subscript 𝑧 𝑣 𝑃 subscript 𝑥 𝑡 conditional 𝑣 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑡 1 z_{v}=\log P(x_{t}=v|x_{1},x_{2},\dots,x_{t-1}) is the (unnormalized) log probability of token v 𝑣 v. The next token x^t subscript^𝑥 𝑡\hat{x}_{t} is then randomly sampled from the modified probability distribution:

x^t∼P​τ​(v|x 1,x 2,…,x t−1)similar-to subscript^𝑥 𝑡 𝑃 𝜏 conditional 𝑣 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑡 1\hat{x}_{t}\sim P\tau(v|x_{1},x_{2},\dots,x_{t-1})(4)

The temperature parameter τ 𝜏\tau controls the randomness of the sampling process. Higher values of τ 𝜏\tau (e.g., τ>1 𝜏 1\tau>1) result in a more uniform probability distribution, increasing the chances of sampling lower-probability tokens and generating more diverse output. Lower values of τ 𝜏\tau (e.g., τ<1 𝜏 1\tau<1) make the distribution sharper, favoring higher-probability tokens andmore conservative and deterministic outputs. Setting τ=1 𝜏 1\tau=1 leaves the original probability distribution unchanged.

### 2.3 Top-p 𝑝 p Sampling

Top-p 𝑝 p sampling, also known as nucleus sampling, is a stochastic truncation decoding method that aims to address the limitations of greedy decoding (Holtzman et al., [2020](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib8)). Instead of always selecting the most probable token like in greedy decoding, top-p 𝑝 p sampling introduces stochasticity while still focusing on high-probability tokens.

Given P τ​(x t=v|x 1,x 2,…,x t−1)subscript 𝑃 𝜏 subscript 𝑥 𝑡 conditional 𝑣 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑡 1 P_{\tau}(x_{t}=v|x_{1},x_{2},\dots,x_{t-1}) over the vocabulary 𝒱 𝒱\mathcal{V} at position t 𝑡 t, top-p 𝑝 p sampling first sorts the tokens in descending order of their probabilities. It then selects the smallest set of tokens whose cumulative probability exceeds a predefined threshold p 𝑝 p, where p∈(0,1]𝑝 0 1 p\in(0,1]. Formally, let 𝒱​p⊆𝒱 𝒱 𝑝 𝒱\mathcal{V}p\subseteq\mathcal{V} be the smallest set such that:

∑v∈𝒱​p P τ​(x t=v|x 1,x 2,…,x t−1)≥p subscript 𝑣 𝒱 𝑝 subscript 𝑃 𝜏 subscript 𝑥 𝑡 conditional 𝑣 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑡 1 𝑝\sum_{v\in\mathcal{V}p}P_{\tau}(x_{t}=v|x_{1},x_{2},\dots,x_{t-1})\geq p(5)

The next token x^t subscript^𝑥 𝑡\hat{x}_{t} is then randomly sampled from this reduced set 𝒱 p subscript 𝒱 𝑝\mathcal{V}_{p} according to the renormalized probabilities:

x^t∼P τ​(x t=v|x 1,…,x t−1)∑v′∈𝒱 p P τ​(x t=v′|x 1,…,x t−1)​for​v∈𝒱 p similar-to subscript^𝑥 𝑡 subscript 𝑃 𝜏 subscript 𝑥 𝑡 conditional 𝑣 subscript 𝑥 1…subscript 𝑥 𝑡 1 subscript superscript 𝑣′subscript 𝒱 𝑝 subscript 𝑃 𝜏 subscript 𝑥 𝑡 conditional superscript 𝑣′subscript 𝑥 1…subscript 𝑥 𝑡 1 for 𝑣 subscript 𝒱 𝑝\hat{x}_{t}\sim\frac{P_{\tau}(x_{t}=v|x_{1},\dots,x_{t-1})}{\sum_{v^{\prime}\in\mathcal{V}_{p}}P_{\tau}(x_{t}=v^{\prime}|x_{1},\dots,x_{t-1})}\text{ for }v\in\mathcal{V}_{p}

By restricting the sampling to the nucleus of high-probability tokens, top-p 𝑝 p sampling allows for more diverse and coherent generated text compared to greedy decoding.

However, combining truncation methods like top-p 𝑝 p sampling with temperature scaling can lead to suboptimal results. When using top-p 𝑝 p sampling, it is recommended to adjust either the value of p 𝑝 p or the temperature τ 𝜏\tau, but not both simultaneously (OpenAI API, [2024](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib13)) as they can lead to conflicting effects.

## 3 Min-p 𝑝 p Sampling

We introduce min-p 𝑝 p sampling, a stochastic truncation sampling method that maintains a minimum level of token diversity while still focusing on high-probability tokens. The method uses a relative probability threshold p b​a​s​e∈(0,1]subscript 𝑝 𝑏 𝑎 𝑠 𝑒 0 1 p_{base}\in(0,1] to scales the maximum token probability p m​a​x subscript 𝑝 𝑚 𝑎 𝑥 p_{max} to determine the absolute probability threshold p s​c​a​l​e​d subscript 𝑝 𝑠 𝑐 𝑎 𝑙 𝑒 𝑑 p_{scaled}. Sampling is then performed on tokens with probability greater than or equal to p s​c​a​l​e​d subscript 𝑝 𝑠 𝑐 𝑎 𝑙 𝑒 𝑑 p_{scaled}.

Formally, given the maximum probability over the token distribution p m​a​x=max v∈𝒱⁡P​(v|x 1,…,x t−1)subscript 𝑝 𝑚 𝑎 𝑥 subscript 𝑣 𝒱 𝑃 conditional 𝑣 subscript 𝑥 1…subscript 𝑥 𝑡 1 p_{max}=\max_{v\in\mathcal{V}}P(v|x_{1},\dots,x_{t-1}), the absolute probability threshold p s​c​a​l​e​d subscript 𝑝 𝑠 𝑐 𝑎 𝑙 𝑒 𝑑 p_{scaled} is calculated as:

p s​c​a​l​e​d=p b​a​s​e×p m​a​x subscript 𝑝 𝑠 𝑐 𝑎 𝑙 𝑒 𝑑 subscript 𝑝 𝑏 𝑎 𝑠 𝑒 subscript 𝑝 𝑚 𝑎 𝑥 p_{scaled}=p_{base}\times p_{max}(6)

The sampling pool 𝒱 m​i​n subscript 𝒱 𝑚 𝑖 𝑛\mathcal{V}_{{min}} is then defined as the set of tokens whose probability is greater than or equal to p s​c​a​l​e​d subscript 𝑝 𝑠 𝑐 𝑎 𝑙 𝑒 𝑑 p_{scaled}:

𝒱 m​i​n=v∈𝒱:P​(v|x 1,x 2,…,x t−1)≥p s​c​a​l​e​d:subscript 𝒱 𝑚 𝑖 𝑛 𝑣 𝒱 𝑃 conditional 𝑣 subscript 𝑥 1 subscript 𝑥 2…subscript 𝑥 𝑡 1 subscript 𝑝 𝑠 𝑐 𝑎 𝑙 𝑒 𝑑\mathcal{V}_{min}={v\in\mathcal{V}:P(v|x_{1},x_{2},\dots,x_{t-1})\geq p_{scaled}}(7)

Finally, the next token x^t subscript^𝑥 𝑡\hat{x}_{t} is randomly sampled from the set 𝒱 m​i​n subscript 𝒱 𝑚 𝑖 𝑛\mathcal{V}_{min} according to the normalized probabilities:

x^t∼P​(v|x 1,…,x t−1)∑v′∈𝒱 m​i​n P​(v′|x 1,…,x t−1)​for​v∈𝒱 m​i​n similar-to subscript^𝑥 𝑡 𝑃 conditional 𝑣 subscript 𝑥 1…subscript 𝑥 𝑡 1 subscript superscript 𝑣′subscript 𝒱 𝑚 𝑖 𝑛 𝑃 conditional superscript 𝑣′subscript 𝑥 1…subscript 𝑥 𝑡 1 for 𝑣 subscript 𝒱 𝑚 𝑖 𝑛\hat{x}_{t}\sim\frac{P(v|x_{1},\dots,x_{t-1})}{\sum_{v^{\prime}\in\mathcal{V}_{min}}P(v^{\prime}|x_{1},\dots,x_{t-1})}\text{ for }v\in\mathcal{V}_{min}(8)

## 4 Case Study

In this section, we inspect the behavior of min-p 𝑝 p with top-p 𝑝 p when both methods are used in conjunction with temperature. Briefly:

*   •
High-confidence predictions: When the model assigns high probability to a particular next token, min-p 𝑝 p filters out low-probability alternatives. This preserves coherence by avoiding sampling from the "unreliable tail" that could derail generation.

*   •
Low-confidence predictions: When there is no clear front-runner, min-p 𝑝 p relaxes its filter. This allows the model to sample from a more diverse set of plausible continuations, enabling creativity in open-ended settings.

We illustrate these differences in the following two examples 2 2 2 Interactive demo available at [https://artefact2.github.io/llm-sampling/index.xhtml](https://artefact2.github.io/llm-sampling/index.xhtml). Demo not affliated with authors.. Table [1](http://ar5iv.labs.arxiv.org/html/2407.01082#S4.T1 "Table 1 ‣ 4.2 Case 2: High-Certainty Next Token ‣ 4 Case Study ‣ Min P Sampling: Balancing Creativity and Coherence at High Temperature") shows a case where the next token probabilities are relatively low, while Table [2](http://ar5iv.labs.arxiv.org/html/2407.01082#S4.T2 "Table 2 ‣ 4.2 Case 2: High-Certainty Next Token ‣ 4 Case Study ‣ Min P Sampling: Balancing Creativity and Coherence at High Temperature") shows a case with a clear high probability next token.

### 4.1 Case 1: Low-Certainty Next Token

Table [1](http://ar5iv.labs.arxiv.org/html/2407.01082#S4.T1 "Table 1 ‣ 4.2 Case 2: High-Certainty Next Token ‣ 4 Case Study ‣ Min P Sampling: Balancing Creativity and Coherence at High Temperature") shows the token probabilities for a creative writing prompt where there are many plausible ways to continue the story. At temperature τ=1 𝜏 1\tau=1, the highest probability token "was" only has a 70.3% probability. When the temperature is increased to τ=3 𝜏 3\tau=3, this drops to 11.9% as probability mass shifts to other candidate tokens. In this low-certainty case, applying top-p 𝑝 p and min-p 𝑝 p to the post-temperature distribution yields similar results, as there is no clear top token for min-p 𝑝 p to prioritize.

### 4.2 Case 2: High-Certainty Next Token

In contrast, Table [2](http://ar5iv.labs.arxiv.org/html/2407.01082#S4.T2 "Table 2 ‣ 4.2 Case 2: High-Certainty Next Token ‣ 4 Case Study ‣ Min P Sampling: Balancing Creativity and Coherence at High Temperature") shows a case where using min-p 𝑝 p has a clear impact. The prompt is a factual statement about rainbows, with "light"being the obvious next token with 98.25% probability when temperature τ=1 𝜏 1\tau=1.

Raising the temperature to τ=3 𝜏 3\tau=3 flattens out the probability distribution, but "light" remains dominant at 34.41%. When applying top-p 𝑝 p, several additional tokens like "water", "sunshine", "a" still remain in the sampling pool at ~2-3% probability each. While these are vaguely plausible, they are much lower quality continuations compared to "light".

Min-p 𝑝 p, on the other hand, truncates much more aggressively. Setting a 10% base probability threshold when "light" has 34.41% probability leads min-p 𝑝 p to only include "light" and "sunlight" in its sampling pool, as all other tokens have less than the scaled 3.441 percent probability threshold. This showcases min-p 𝑝 p’s ability to maintain coherence at high temperatures by calibrating its cutoff to the strength of the top candidate.

Table 1: Comparison between temperature sampling, top-p 𝑝 p, min-p 𝑝 p sampling at higher temperatures, for a low-certainty case. In cases where the tokens are relatively low-certainty, min-p 𝑝 p does not differ significantly from top-p 𝑝 p.

Table 2: Comparison between temperature sampling, top-p 𝑝 p, min-p 𝑝 p sampling at higher temperatures, for a high-certainty case. In cases where the tokens are high-certainty, min-p 𝑝 p filters for the high probability token more aggressively than top-p 𝑝 p. In this case, when τ=3 𝜏 3\tau=3, top-p 𝑝 p lets initially low probability tokens (<0.10% probability) into its nucleus (~3% probability), while min-p 𝑝 p filters them out entirely.

### 4.3 Discussion

Our case studies demonstrate that min-p 𝑝 p sampling’s token choices differ most notably from top-p 𝑝 p sampling when selecting high-probability tokens at elevated temperatures. This has important implications for improving the performance of language models in high-temperature settings:

Maintaining accuracy in reasoning tasks. For tasks that require factual and logical reasoning, such as mathematics, science, programming, and recalling specific facts, min-p 𝑝 p significantly reduces the accuracy tradeoff at high temperatures. In the rainbow example (Table [2](http://ar5iv.labs.arxiv.org/html/2407.01082#S4.T2 "Table 2 ‣ 4.2 Case 2: High-Certainty Next Token ‣ 4 Case Study ‣ Min P Sampling: Balancing Creativity and Coherence at High Temperature")), 100% of min-p 𝑝 p’s probability distribution ("light" and "sunlight") can be considered accurate, with the most relevant answer "light" comprising 80.90%. In contrast, only 47.19% of top-p 𝑝 p’s distribution is relevant to light. This suggests that min-p 𝑝 p can enable language models to tackle reasoning tasks at temperature settings previously considered unsuitable. We further evaluate min-p 𝑝 p’s reasoning capabilities in Section [5](http://ar5iv.labs.arxiv.org/html/2407.01082#S5 "5 Experiments ‣ Min P Sampling: Balancing Creativity and Coherence at High Temperature").

Mitigating cascading errors. Language models construct longform outputs by sequentially selecting tokens, with previous choices influencing future decisions. Consequently, erroneous token selections can compound, increasing the likelihood of further inaccurate or incoherent choices. The rainbow prompt illustrates this, as it contains multiple technical terms ("meteorological", "refraction", "dispersion") that require high-accuracy token selections to maintain semantic coherence and factual correctness. Min-p 𝑝 p’s ability to robustly select high-confidence tokens, even at high temperatures, helps prevent such cascading failures.

## 5 Experiments

To establish min-p 𝑝 p sampling as a viable alternative to the state-of-the-art top-p 𝑝 p (nucleus) sampling, we conduct experiments to demonstrate that:

1.   1.
Min-p 𝑝 p achieves equal or better benchmark performance compared to top-p 𝑝 p at standard temperature settings (τ∈[0,1]𝜏 0 1\tau\in[0,1]).

2.   2.
Min-p 𝑝 p handles the creativity-coherence tradeoff well at higher temperatures (τ>1 𝜏 1\tau>1) by achieving more diverse outputs while maintaining coherence, as demonstrated by improved performance on reasoning benchmarks at high temperatures.

### 5.1 Experimental Setup

We evaluate the performance of min-p 𝑝 p sampling against top-p 𝑝 p sampling on three generative language model tasks using a Mistral 7B (Jiang et al., [2023](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib9)) model:

*   •
Graduate-level reasoning: Google-Proof Q&A Benchmark - Main, Generative (GPQA Main) - 5-shot (Rein et al., [2023](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib14))

*   •
Grade school math: GSM8K Chain-of-Thought (GSM8K COT) - 8-shot (Cobbe et al., [2021](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib3))

*   •
Creative writing: AlpacaEval Creative Writing (Li et al., [2023b](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib11))

While 7B parameter models typically achieve less than 50% accuracy on these challenging benchmarks, this is sufficient for comparing the relative performance between truncation sampling methods.

We primarily focus on comparing min-p 𝑝 p values in the range of 0.05 to 0.1 with top-p 𝑝 p values between 0.9 and 0.95. These are common settings preferred by users, although they are not directly comparable. In general, a higher min-p 𝑝 p value or a lower top-p 𝑝 p value results in more selective token choices and a bias towards more likely outputs.

For GPQA and GSM8K, we used the EleutherAI Evaluation Harness (Gao et al., [2023](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib5)).

### 5.2 Graduate-Level Reasoning (GPQA Main)

To evaluate min-p 𝑝 p’s impact on graduate-level reasoning, we employ the Google-Proof Q&A Benchmark (GPQA) (Rein et al., [2023](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib14)), a challenging dataset of 448 multiple-choice questions written by domain experts in biology, physics, and chemistry. GPQA is designed to test difficult, graduate-level domain expertise with minimal dataset leakage, making it particularly suitable for our experiments, as Mistral 7B was released in September 2023, two months before GPQA’s public release.

5-shot prompting. Initial experiments revealed that the baseline Mistral 7B model at temperature 1 with zero-shot prompting was unable to answer any question correctly (0% accuracy). Few-shot prompting proved necessary to obtain statistically significant and meaningful comparisons. After discussions with GPQA’s lead author regarding standard few-shot settings for a 7B parameter model, we opted for 5-shot prompting in this evaluation.

### 5.3 Grade School Math (GSM8K COT)

To evaluate min-p 𝑝 p’s impact on mathematical reasoning, we employ the GS8MK Chain-of-Thought (GSM8K COT) dataset, which consists of 8.5K high-quality, linguistically diverse grade school math word problems. We consider this a rigorous, falsifiable, quantitative test of reasoning that 7B parameter models can somewhat manage, albeit with significant performance degradations at higher temperatures. Our prompting set-up is as follows:

8-shot prompting. Initial experiments revealed that the baseline Mistral 7B model at temperature 1 with zero-shot prompting was unable to answer any question correctly (0% accuracy). Few-shot prompting proved necessary to obtain statistically significant and meaningful comparisons. We chose 8-shot prompting, as it is the recommended baseline on the EleutherAI Evaluations Harness and widely used in reporting GSM8K COT results.

Chain-of-Thought (COT). We utilize Chain-of-Thought prompting for two reasons. First, baseline Mistral 7B scored too low on GSM8K 8-shot for meaningful comparisons (25%), while GSM8K COT 8-shot yielded a more helpful baseline of 38% at temperature 1. Second, COT more accurately simulates real-world environments that require multi-step reasoning.

Exact Match. We primarily report Exact Match scores, in line with standard reporting practices, although Flexible Match scores generally favor min-p 𝑝 p even more than Exact Match scores.

### 5.4 Creative Writing (AlpacaEval Creative Writing)

To evaluate min-p 𝑝 p’s impact on creative writing tasks, we employ the AlpacaEval Creative Writing Benchmark (Li et al., [2023b](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib11)). AlpacaEval is an LLM-based automatic evaluation framework that is fast, cost-effective, replicable, and validated against 20K human annotations. The Creative Writing Benchmark utilizes a frontier LLM evaluator (in this case, Anthropic’s Claude) to select between two outputs generated from creative writing prompts.

We chose this benchmark due to the significant number of users within the open-source community who have qualitatively reported a preference for min-p 𝑝 p sampling on high-temperature creative writing tasks. This preference has contributed to min-p 𝑝 p’s rapid adoption within the open-source language model community. At the time of writing, we do not have access to other creativity or creative writing evaluation datasets, whether automated or human-annotated.

We note that these AlpacaEval Creative Writing results are primarily reproduced with permission from another independent evaluator within the open-source community (Gusev, [2023](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib6)). This independent evaluator is one of many open-source community members who have taken interest in min-p 𝑝 p within the months after its release, conducting their own evaluation which we then reproduced via the same procedure.

## 6 Results

We find that min-p 𝑝 p sampling outperforms top-p 𝑝 p across various temperature settings and benchmarks, maintaining coherence while allowing for increased diversity at higher temperatures (>1).

### 6.1 Graduate-Level Reasoning (GPQA Main)

Figure [3](http://ar5iv.labs.arxiv.org/html/2407.01082#S6.F3 "Figure 3 ‣ 6.2 Grade School Math (GSM8K COT) ‣ 6 Results ‣ Min P Sampling: Balancing Creativity and Coherence at High Temperature") presents the results of the GPQA Main Generative evaluation. We observe that min-p 𝑝 p sampling slightly outperforms top-p 𝑝 p sampling at a temperature of 1.

As the temperature increases, both truncation sampling methods experience a degradation in benchmark performance. However, min-p 𝑝 p’s performance degradation is noticeably lower compared to top-p 𝑝 p, indicating that it more reliably answers graduate-level reasoning questions at higher temperatures.

It is notable that min-p 𝑝 p sampling exhibits a slight improvement in reasoning performance between temperatures 1 and 3. This suggests that the increased diversity in token selection introduced by min-p 𝑝 p at these temperature levels may be beneficial for complex reasoning tasks, as it allows the model to explore a broader range of plausible solutions without significantly sacrificing coherence.

### 6.2 Grade School Math (GSM8K COT)

Figure [2](http://ar5iv.labs.arxiv.org/html/2407.01082#S6.F2 "Figure 2 ‣ 6.2 Grade School Math (GSM8K COT) ‣ 6 Results ‣ Min P Sampling: Balancing Creativity and Coherence at High Temperature") shows the results of the GSM8K Chain-of-Thought evaluation. Similar to the GPQA results, min-p 𝑝 p sampling slightly outperforms top-p 𝑝 p sampling at a temperature of 1. As the temperature increases, both truncation sampling methods experience a decline in benchmark performance. However, min-p 𝑝 p’s performance degradation is noticeably lower compared to top-p 𝑝 p, suggesting that it more reliably derives the correct answer to mathematical word problems at higher temperatures.

![Image 5: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x5.png)

![Image 6: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x6.png)

![Image 7: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x7.png)

![Image 8: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x8.png)

Figure 2: Results of running min-p 𝑝 p vs top-p 𝑝 p on GSM8K. The control method used is pure sampling. A single plot with all results is available in Figure [4](http://ar5iv.labs.arxiv.org/html/2407.01082#A2.F4 "Figure 4 ‣ Appendix B Full Plots for GSM8K/GPQA results ‣ Min P Sampling: Balancing Creativity and Coherence at High Temperature").

![Image 9: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x9.png)

![Image 10: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x10.png)

![Image 11: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x11.png)

![Image 12: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x12.png)

Figure 3: Results of running min-p 𝑝 p vs top-p 𝑝 p on GPQA. The control method used is pure sampling. A single plot with all results is available in Figure [5](http://ar5iv.labs.arxiv.org/html/2407.01082#A2.F5 "Figure 5 ‣ Appendix B Full Plots for GSM8K/GPQA results ‣ Min P Sampling: Balancing Creativity and Coherence at High Temperature").

These results demonstrate min-p 𝑝 p’s ability to maintain higher levels of coherence and accuracy in multi-step reasoning tasks, even when the diversity of token selection is increased through higher temperature settings. This finding aligns with our hypothesis that min-p 𝑝 p sampling can better navigate the creativity-coherence tradeoff in complex reasoning scenarios.

### 6.3 AlpacaEval

Table [3](http://ar5iv.labs.arxiv.org/html/2407.01082#S6.T3 "Table 3 ‣ 6.3 AlpacaEval ‣ 6 Results ‣ Min P Sampling: Balancing Creativity and Coherence at High Temperature") shows that min-p 𝑝 p displays strong performance on the AlpacaEval Creative Writing Benchmark, especially at p=0.1 𝑝 0.1 p=0.1 at τ=1.5 𝜏 1.5\tau=1.5, a temperature where top-p 𝑝 p struggles to produce coherent creative writing.

Temp Constraints Winrate Winrate
(LC)
1.5 min_p=0.1 58.12 56.54
1.0 min_p=0.05 55.07 52.01
0.8 top_p=0.98 54.65 51.29
1.0 min_p=0.1 53.24 50.14
1.0 top_p=0.98 53.00 50.43
1.0 top_p=0.9 52.07 50.07
0.8 top_p=0.95 51.80 50.22
1.0 min_p=0.02 51.62 50.43
1.0 min_p=0.02 51.46 48.85
0.8 min_p=0.05 50.99 47.84
0.8 top_p=0.95 50.76 48.78
1.0 50.0 50.0
0.0 49.90 46.64
1.5 min_p=0.05 48.13 48.57
1.5 min_p=0.02 42.09 44.83
1.0 mirostat_tau=4.0 16.04 16.69
1.0 mirostat_tau=5.0 16.03 16.40
1.5 FAIL FAIL
1.5 top_p=0.98 FAIL FAIL
1.5 top_p=0.95 FAIL FAIL
1.5 top_p=0.9 FAIL FAIL
1.5 top_p=0.8 FAIL FAIL

Table 3: AlpacaEval on creative writing prompts with different sampling parameters. LC-winrate is winrate with length control, which alleviates the length biases of LLM-based judging. Min-p 𝑝 p results are in bold.

## 7 Different Min-p 𝑝 p Configurations

As of June 2024, users of open-source LLM inference engines generally recommend min-p 𝑝 p settings of 0.05-0.1 and temperature 1 for normal usage, temperature 1-1.5 for varied text generation while balancing factual and logical tasks, and min-p 𝑝 p 0.05-0.1 with temperature 2-5 for roleplay and creative writing. Higher values of min-p 𝑝 p base percentage (e.g., min-p 𝑝 p = 0.9) result in significantly reduced degradation for temperature scaling values >20.

Sampling Order. Min-p 𝑝 p can be used with any other sampling method, in any order. Applying min-p 𝑝 p after temperature scaling is recommended for steerability. Applying min-p 𝑝 p before temperature scaling results in the same token pool as temperature 1, with temperature only shifting relative probabilities, leading to higher accuracy for high-certainty tokens but constrained diversity.

Combining Sampling Methods. Combining multiple sampling methods is possible, it has not been thoroughly tested, and no particular benefits have been observed or reported, likely because sampling methods are designed to be used in isolation.

## 8 Related Work

In addition to temperature sampling and top-p 𝑝 p sampling, several alternative sampling methods have been proposed, which Shi et al. ([2024](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib15)) classify as deterministic and stochastic. This section focuses on stochastic sampling methods, as min-p 𝑝 p sampling falls under this category.

Top-k 𝑘 k sampling(Fan et al., [2018](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib4)) is a truncation-based method that restricts the sampling pool to the k 𝑘 k most probable tokens at each step.

Mirostat sampling(Basu et al., [2021](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib2)) builds upon top-k 𝑘 k sampling by dynamically adjusting the value of k 𝑘 k at each generation step to maintain a target perplexity level, enabling the generation of coherent and diverse text without requiring manual tuning of the sampling parameters.

Locally typical sampling(Meister et al., [2023](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib12)) is a sampling method that limits the sampling pool to words with negative log-probability within a certain range from the conditional entropy of the distribution at that time step, which helps to avoid both highly unlikely and overly generic tokens.

Contrastive decoding(Li et al., [2023a](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib10)) uses an auxiliary language model to penalize tokens that are unlikely under the main language model, which guides the selection of higher-quality text while ensuring the generated output remains plausible.

η 𝜂\eta-sampling(Hewitt et al., [2022](http://ar5iv.labs.arxiv.org/html/2407.01082#bib.bib7)) is an entropy-dependent truncation method that sets a probability threshold based on the entropy of the conditional distribution at each step, truncating words below this threshold.

## 9 Conclusion

In this work, we introduced min-p 𝑝 p sampling, a novel dynamic truncation sampling method that aims to balance creativity and coherence in text generation from large language models, particularly at high temperatures. Through experiments on multiple LLM benchmarks, including graduate-level reasoning (GPQA), grade school math (GSM8K), and creative writing (AlpacaEval), we demonstrated that min-p 𝑝 p outperforms the popular top-p 𝑝 p sampling method in maintaining coherence while enabling more diverse outputs at temperatures above 1. The rapid adoption of min-p 𝑝 p by the open-source LLM community further validates its practical utility and potential. By effectively navigating the trade-off between creativity and coherence, min-p 𝑝 p sampling opens up new possibilities for high-quality open-ended text generation.

Further Work. Future research directions for min-p 𝑝 p sampling include investigating its performance on a wider range of NLP tasks, such as dialogue generation, story completion, and language translation. A more rigorous theoretical analysis of min-p 𝑝 p’s behavior may provide valuable insights for developing even more effective sampling strategies.

### 9.1 Limitations

Although our study of min-p 𝑝 p has shown promising results, it is not without limitations. In particular, we focus on a single model architecture (Mistral 7B) and a limited set of benchmarks. To establish the generality of min-p 𝑝 p’s benefits, evaluating its performance across a diverse range of model sizes, architectures, and tasks is important. Furthermore, the AlpacaEval Creative Writing benchmark, while cost-effective and validated against human judgments, may not fully capture all aspects of creativity in text generation. Human evaluation studies could provide additional insights into the quality and creativity of text generated using min-p 𝑝 p compared to other sampling methods using the same models. At the same time, the results position min-p 𝑝 p as a computationally cheap alternative to nucleus sampling, especially when creativity and higher diversity of the generated text are important.

## References

*   Ackley et al. (1985) David H Ackley, Geoffrey E Hinton, and Terrence J Sejnowski. 1985. A learning algorithm for boltzmann machines. _Cognitive science_, 9(1):147–169. 
*   Basu et al. (2021) Sourya Basu, Govardana Sachitanandam Ramachandran, Nitish Shirish Keskar, and Lav R. Varshney. 2021. [Mirostat: A neural text decoding algorithm that directly controls perplexity](https://arxiv.org/abs/2007.14966). _Preprint_, arXiv:2007.14966. 
*   Cobbe et al. (2021) Karl Cobbe, Vineet Kosaraju, Mohammad Bavarian, Mark Chen, Heewoo Jun, Lukasz Kaiser, Matthias Plappert, Jerry Tworek, Jacob Hilton, Reiichiro Nakano, Christopher Hesse, and John Schulman. 2021. [Training verifiers to solve math word problems](https://arxiv.org/abs/2110.14168). _Preprint_, arXiv:2110.14168. 
*   Fan et al. (2018) Angela Fan, Mike Lewis, and Yann Dauphin. 2018. [Hierarchical neural story generation](https://doi.org/10.18653/v1/P18-1082). In _Proceedings of the 56th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_, pages 889–898, Melbourne, Australia. Association for Computational Linguistics. 
*   Gao et al. (2023) Leo Gao, Jonathan Tow, Baber Abbasi, Stella Biderman, Sid Black, Anthony DiPofi, Charles Foster, Laurence Golding, Jeffrey Hsu, Alain Le Noac’h, Haonan Li, Kyle McDonell, Niklas Muennighoff, Chris Ociepa, Jason Phang, Laria Reynolds, Hailey Schoelkopf, Aviya Skowron, Lintang Sutawika, Eric Tang, Anish Thite, Ben Wang, Kevin Wang, and Andy Zou. 2023. [A framework for few-shot language model evaluation](https://doi.org/10.5281/zenodo.10256836). 
*   Gusev (2023) Ilya Gusev. 2023. Quantitative evaluation of modern llm sampling techniques. [https://github.com/IlyaGusev/quest](https://github.com/IlyaGusev/quest). 
*   Hewitt et al. (2022) John Hewitt, Christopher Manning, and Percy Liang. 2022. [Truncation sampling as language model desmoothing](https://doi.org/10.18653/v1/2022.findings-emnlp.249). In _Findings of the Association for Computational Linguistics: EMNLP 2022_, pages 3414–3427, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics. 
*   Holtzman et al. (2020) Ari Holtzman, Jan Buys, Li Du, Maxwell Forbes, and Yejin Choi. 2020. The curious case of neural text degeneration. _ICLR 2020_. 
*   Jiang et al. (2023) Albert Q. Jiang, Alexandre Sablayrolles, Arthur Mensch, Chris Bamford, Devendra Singh Chaplot, Diego de las Casas, Florian Bressand, Gianna Lengyel, Guillaume Lample, Lucile Saulnier, Lélio Renard Lavaud, Marie-Anne Lachaux, Pierre Stock, Teven Le Scao, Thibaut Lavril, Thomas Wang, Timothée Lacroix, and William El Sayed. 2023. [Mistral 7b](https://arxiv.org/abs/2310.06825). _Preprint_, arXiv:2310.06825. 
*   Li et al. (2023a) Xiang Lisa Li, Ari Holtzman, Daniel Fried, Percy Liang, Jason Eisner, Tatsunori Hashimoto, Luke Zettlemoyer, and Mike Lewis. 2023a. [Contrastive decoding: Open-ended text generation as optimization](https://doi.org/10.18653/v1/2023.acl-long.687). In _Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)_, pages 12286–12312, Toronto, Canada. Association for Computational Linguistics. 
*   Li et al. (2023b) Xuechen Li, Tianyi Zhang, Yann Dubois, Rohan Taori, Ishaan Gulrajani, Carlos Guestrin, Percy Liang, and Tatsunori B. Hashimoto. 2023b. Alpacaeval: An automatic evaluator of instruction-following models. [https://github.com/tatsu-lab/alpaca_eval](https://github.com/tatsu-lab/alpaca_eval). 
*   Meister et al. (2023) Clara Meister, Tiago Pimentel, Gian Wiher, and Ryan Cotterell. 2023. [Locally typical sampling](https://doi.org/10.1162/tacl_a_00536). _Transactions of the Association for Computational Linguistics_, 11:102–121. 
*   OpenAI API (2024) OpenAI API. 2024. [Openai api reference - completions](https://platform.openai.com/docs/api-reference/completions/create). Accessed: 2024-06-10. 
*   Rein et al. (2023) David Rein, Betty Li Hou, Asa Cooper Stickland, Jackson Petty, Richard Yuanzhe Pang, Julien Dirani, Julian Michael, and Samuel R. Bowman. 2023. [Gpqa: A graduate-level google-proof q&a benchmark](https://arxiv.org/abs/2311.12022). _Preprint_, arXiv:2311.12022. 
*   Shi et al. (2024) Chufan Shi, Haoran Yang, Deng Cai, Zhisong Zhang, Yifan Wang, Yujiu Yang, and Wai Lam. 2024. A thorough examination of decoding methods in the era of llms. _arXiv preprint arXiv:2402.06925_. 

AI Assistance. AI Assistance was used to check for typos and grammatical errors in writing, as well as propose better phrasings for existing text.

## Appendix A Min-p 𝑝 p Implementation and Documentation

Below is the implementation code for min-p 𝑝 p truncation sampling as detailed in the Huggingface Transformers library, with range exception handling and keeping minimum tokens to prevent errors.

This implementation code, along with other similar implementations in other open-source inference engines, logs of automated evaluations for GPQA, GSM8K Chain-of-Thought and AlpacaEval Creative Writing is available at [https://github.com/menhguin/minp_paper/](https://github.com/menhguin/minp_paper/).

1 class MinPLogitsWarper(LogitsWarper):

2 def __init__ (self,min_p:float,filter_value:float=-float("Inf"),min_tokens_to_keep:int=1):

3 if min_p<0 or min_p>1.0:

4 raise ValueError(f"‘min_p‘has to be a float>=0 and<=1,but is{min_p}")

5 if not isinstance(min_tokens_to_keep,int)or(min_tokens_to_keep<1):

6 raise ValueError(f"‘min_tokens_to_keep‘has to be a positive integer,but is{min_tokens_to_keep}")

7

8 self.min_p=min_p

9 self.filter_value=filter_value

10 self.min_tokens_to_keep=min_tokens_to_keep

11

12 def __call__ (self,input_ids:torch.LongTensor,scores:torch.FloatTensor)->torch.FloatTensor:

13

14 probs=torch.softmax(scores,dim=-1)

15

16 top_probs,_=probs.max(dim=-1,keepdim=True)

17

18 scaled_min_p=self.min_p*top_probs

19

20 tokens_to_remove=probs<scaled_min_p

21

22 sorted_indices=torch.argsort(scores,descending=True,dim=-1)

23 sorted_indices_to_remove=torch.gather(tokens_to_remove,dim=-1,index=sorted_indices)

24

25 sorted_indices_to_remove[...,:self.min_tokens_to_keep]=False

26

27 indices_to_remove=sorted_indices_to_remove.scatter(1,sorted_indices,sorted_indices_to_remove)

28 scores_processed=scores.masked_fill(indices_to_remove,self.filter_value)

29 return scores_processed

## Appendix B Full Plots for GSM8K/GPQA results

![Image 13: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x13.png)

Figure 4: Results for all GSM8K experiments on a single plot.

![Image 14: Refer to caption](https://ar5iv.labs.arxiv.org/html/2407.01082/assets/x14.png)

Figure 5: Results for all GPQA experiments on a single plot.
