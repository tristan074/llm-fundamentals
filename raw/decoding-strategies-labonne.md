---
title: "Decoding Strategies in Large Language Models"
author: Maxime Labonne
url: https://huggingface.co/blog/mlabonne/decoding-strategies
date_fetched: 2026-04-08
type: blog
---

# Decoding Strategies in Large Language Models

## Overview

This article explores how Large Language Models generate text through various decoding strategies. The piece explains that LLMs don't directly produce text; instead, they calculate logits—scores for every possible token—which are converted to probabilities.

## Key Decoding Methods

**Greedy Search**: This approach selects "the most probable token at each step" without considering broader sequence quality. While computationally efficient, it can miss superior sequences that emerge from slightly less probable initial choices.

**Beam Search**: Rather than choosing a single token, this method evaluates multiple candidate sequences simultaneously. The algorithm maintains the n most likely token paths and ultimately selects "the sequence with the highest overall score."

**Top-k Sampling**: This technique randomly selects tokens "from the k most likely options," introducing controlled randomness. Temperature adjustment further influences probability distributions, allowing creators to balance predictability versus creativity.

**Nucleus Sampling**: Also called top-p sampling, this approach selects tokens until "the sum of the probabilities of the selected tokens exceeds p." Unlike top-k, the number of included tokens varies dynamically per step.

## Practical Insights

The article demonstrates these methods using GPT-2 with the prompt "I have a dream." Different strategies produce notably different outputs:
- Greedy search: "of being a doctor"
- Beam search: "I have a dream"
- Top-k sampling: "job and I want to"
- Nucleus sampling: "I'm going to"

The author emphasizes that higher probability scores don't necessarily correlate with more realistic or meaningful sequences, making sampling techniques valuable for generating natural-sounding text.
