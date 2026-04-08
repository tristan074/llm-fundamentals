---
title: "Neural Machine Translation of Rare Words with Subword Units"
authors: Sennrich, Haddow, Birch
year: 2016
url: https://arxiv.org/abs/1508.07909
date_fetched: 2026-04-08
type: paper
---

# Neural Machine Translation of Rare Words with Subword Units

**Authors:** Rico Sennrich, Barry Haddow, Alexandra Birch
**Affiliation:** School of Informatics, University of Edinburgh
**Published:** June 10, 2016
**arXiv:** 1508.07909v5

## Abstract

This paper addresses the open-vocabulary problem in neural machine translation by encoding rare and unknown words as sequences of subword units rather than relying on fixed vocabularies and dictionary back-offs. The authors propose using byte pair encoding (BPE), adapted from compression algorithms, to create variable-length character sequences that form a compact vocabulary. Their approach demonstrates improvements of 1.1–1.3 BLEU over back-off dictionary baselines on WMT 15 English→German and English→Russian translation tasks.

## 1. Introduction

Neural machine translation systems typically maintain fixed vocabularies of 30,000–50,000 words, creating challenges for open-vocabulary translation. The paper notes that "translation is an open-vocabulary problem," particularly for languages with productive word formation through compounding and agglutination.

Three main word categories motivate the subword approach:

- **Named entities:** Requiring character copying or transliteration across alphabets
- **Cognates and loanwords:** Sharing common etymological origins with regular character transformations
- **Morphologically complex words:** Translatable through individual morpheme translation

An analysis of 100 rare German tokens revealed 56 compounds, 21 names, 6 loanwords, and 5 transparent affixations, supporting the hypothesis that subword segmentation enables neural networks to learn productive translation patterns.

## 2. Neural Machine Translation Architecture

The work builds on the encoder-decoder framework with attention mechanisms (Bahdanau et al., 2015). The system uses:

- **Encoder:** Bidirectional GRU network processing source sequences
- **Decoder:** RNN generating target sequences with attention-weighted context vectors
- **Training:** Stochastic gradient descent on parallel corpora
- **Decoding:** Beam search with small beam sizes

## 3. Subword Translation

### 3.1 Related Work

Previous research addressed rare word translation in statistical machine translation through:

- Character-based phrase models (effective for closely related languages)
- Morphological segmentation algorithms (compound splitting, Morfessor)
- Transliteration for names across different alphabets

The authors note that SMT segmentation tends toward conservative splitting, whereas their approach requires aggressive segmentation for compact vocabularies without back-off mechanisms.

Character-level continuous vector representations (Luong et al., 2013; Kim et al., 2015) were explored separately but showed limited improvements over word-level models.

### 3.2 Byte Pair Encoding (BPE)

The authors adapt BPE, originally a compression algorithm by Gage (1994), for word segmentation. The algorithm operates iteratively:

1. Initialize vocabulary with individual characters plus end-of-word marker (·)
2. Count all adjacent symbol pairs
3. Replace the most frequent pair with a new merged symbol
4. Repeat until reaching desired merge operations count

Key advantages include:

- **Open vocabulary:** Any character sequence becomes representable through learned merges
- **Variable-length units:** Network attention operates on meaningful subword chunks
- **Efficiency:** Compact representation reduces sequence length versus character-level models
- **Interpretability:** Resulting sequences remain translatable as subword units

**Algorithm 1** demonstrates the Python implementation with a toy example showing merges for {'low', 'lowest', 'newer', 'wider'} dictionary.

The paper compares two BPE variants:

- **Independent BPE:** Separate encodings for source and target vocabularies (compact but potentially inconsistent)
- **Joint BPE:** Learning from concatenated source-target data (improves cross-lingual consistency)

For English→Russian, the authors transliterate Russian text to Latin characters (ISO-9) before learning joint BPE, then reverse-transliterate the learned operations.

## 4. Evaluation

### 4.1 Experimental Setup

**Data:** WMT 2015 shared task
- English→German: 4.2M sentence pairs (~100M tokens)
- English→Russian: 2.6M sentence pairs (~50M tokens)

**Network Configuration:**
- Hidden layer size: 1000
- Embedding size: 620
- Vocabulary shortlist: 30,000 words
- Training: 7 days followed by 12-hour fine-tuning with frozen embeddings
- Beam search: Size 12 with length normalization

**Metrics:**
- BLEU (mteval-v13a.pl)
- CHRF3 (character n-gram F-score)
- Unigram F1 (clipped precision/recall) for rare and out-of-vocabulary words

### 4.2 Subword Statistics (Table 1)

Comparison of segmentation approaches on German training data:

| Technique | Tokens | Types | Unknown |
|-----------|--------|-------|---------|
| None (words) | 100M | 1.75M | 1,079 |
| Characters | 550M | 3K | 0 |
| Char bigrams | 306M | 20K | 34 |
| Char trigrams | 214M | 120K | 59 |
| Compound splitting | 102M | 1.1M | 643 |
| Morfessor | 109M | 544K | 237 |
| Hyphenation | 186M | 404K | 230 |
| BPE (59.5K ops) | 112M | 63K | 0 |
| BPE joint (89.5K ops) | 111M | 82K | 32 |

BPE achieves the best balance between vocabulary size and sequence length while maintaining true open-vocabulary capability.

### 4.3 Translation Results

**English→German (Table 2):**

| System | BLEU | CHRF3 | Unigram F1 |
|--------|------|-------|-----------|
| WUnk baseline | 20.6 | 47.2 | 56.7% |
| WDict (back-off) | 22.0 | 50.5 | 58.1% |
| C2-50k (char bigrams) | 22.8 | 51.9 | 58.4% |
| BPE-60k | 21.5 | 52.0 | 58.4% |
| BPE-J90k (joint) | 22.8 | 51.7 | 58.5% |

For rare words not in the top 50,000: improvement from 36.8% (WDict) to 41.8% (BPE-J90k).

**English→Russian (Table 3):**

| System | BLEU | CHRF3 | Unigram F1 |
|--------|------|-------|-----------|
| WUnk baseline | 18.8 | 46.5 | 54.2% |
| WDict (back-off) | 19.1 | 47.5 | 54.8% |
| C2-50k (char bigrams) | 20.9 | 49.0 | 55.2% |
| BPE-60k | 20.5 | 49.8 | 55.3% |
| BPE-J90k (joint) | 20.4 | 49.7 | 55.8% |

For rare words: improvement from 26.5% (WDict) to 29.7% (BPE-J90k).
For out-of-vocabulary words: 6.6% (WDict) to 18.3% (BPE-J90k).

## 5. Analysis

### 5.1 Unigram Accuracy by Frequency

Figures 2 and 3 plot unigram F1 scores across training frequency ranks. Key findings:

- **Back-off dictionary spike:** Shows high precision on OOVs (mostly names copied directly) but limited recall
- **Vocabulary size effect:** Character bigrams with 500K target vocabulary degrade heavily between frequency ranks 50K–500K, whereas subword models maintain stability
- **Sparsity advantage:** Subword units, being less sparse than individual words, perform better on low-frequency items

For English→German:
- WDict: 60.6% precision, 26.5% recall on OOVs
- BPE-J90k: 38.6% precision, 29.8% recall on OOVs

For English→Russian (alphabets differ):
- WDict: 9.2% precision, 5.2% recall on OOVs
- BPE-J90k: 21.9% precision, 15.6% recall on OOVs

### 5.2 Manual Analysis

**English→German examples:**

Health research institutes:
- WDict: Produces UNK
- BPE-60k: "Gesundheits|forsch|ungsinstitu|ten" (correct despite imperfect segmentation)
- BPE-J90k: "Gesundheits|forsch|ungsin|stitute" (optimal segmentation)

The systems demonstrate learning of compositional translation even with oversplitting or non-morpheme-aligned boundaries.

**English→Russian transliteration:**

Mirzayeva (name):
- WDict: Copies source unchanged (fails without transliteration)
- C2-50k: "Mi|rz|ay|ev|a" → "Ми|рз|ае|ва" (character-level copying)
- BPE-60k: "Mirz|ayeva" → "Мир|за|ева" (segmentation-induced error)
- BPE-J90k: "Mir|za|yeva" → "Мир|за|ева" (consistent segmentation enables correct transliteration)

Rakfisk (food item):
- BPE-60k: "rak|f|isk" → "пра|ф|иск" (spurious character insertion from training inconsistencies)
- BPE-J90k: "rak|f|isk" → "рак|ф|иска" (correct with consistent joint segmentation)

## 6. Conclusion

The paper demonstrates that neural machine translation achieves open-vocabulary translation through subword representations, eliminating the need for large vocabularies or back-off dictionaries. Key contributions:

- Evidence that open-vocabulary NMT is achievable through subword encoding, with superior accuracy for rare words compared to back-off approaches
- Adaptation of byte pair encoding for word segmentation, enabling variable-length representation of open vocabularies within fixed-size symbol sets
- Empirical validation that network architectures learn compounding and transliteration productively from subword units

The authors note that vocabulary size selection remains somewhat arbitrary and suggest automatic optimization for specific language pairs as future work. They also propose that bilingually-informed segmentation algorithms could create more alignable subword units, though such approaches cannot depend on target text at runtime.

## References

Bahdanau, D., Cho, K., & Bengio, Y. (2015). Neural Machine Translation by Jointly Learning to Align and Translate. In *Proceedings of ICLR*.

Bazzi, I. Z., & Glass, J. R. (2000). Modeling out-of-vocabulary words for robust speech recognition. In *INTERSPEECH 2000*, 401–404.

Botha, J. A., & Blunsum, P. (2014). Compositional Morphology for Word Representations and Language Modelling. In *Proceedings of ICML*.

Chitnis, R., & DeNero, J. (2015). Variable-Length Word Encodings for Neural Translation Models. In *Proceedings of EMNLP*.

Cho, K., Van Merriënboer, B., Gulcehre, C., Bahdanau, D., Bougares, F., Schwenk, H., & Bengio, Y. (2014). Learning Phrase Representations using RNN Encoder–Decoder for Statistical Machine Translation. In *Proceedings of EMNLP*, 1724–1734.

Creutz, M., & Lagus, K. (2002). Unsupervised Discovery of Morphemes. In *ACL-02 Workshop on Morphological and Phonological Learning*, 21–30.

Durrani, N., Sajjad, H., Hoang, H., & Koehn, P. (2014). Integrating an Unsupervised Transliteration Model into Statistical Machine Translation. In *EACL 2014*, 148–153.

Dyer, C., Chahuneau, V., & Smith, N. A. (2013). A Simple, Fast, and Effective Reparameterization of IBM Model 2. In *Proceedings of NAACL-HLT*, 644–648.

Gage, P. (1994). A New Algorithm for Data Compression. *C Users Journal*, 12(2), 23–38.

Haddow, B., Huck, M., Birch, A., Bogoychev, N., & Koehn, P. (2015). The Edinburgh/JHU Phrase-based Machine Translation Systems for WMT 2015. In *Proceedings of WMT 15*, 126–133.

Jean, S., Cho, K., Memisevic, R., & Bengio, Y. (2015). On Using Very Large Target Vocabulary for Neural Machine Translation. In *Proceedings of ACL/IJCNLP*, 1–10.

Kalchbrenner, N., & Blunsum, P. (2013). Recurrent Continuous Translation Models. In *Proceedings of EMNLP*.

Kim, Y., Jernite, Y., Sontag, D., & Rush, A. M. (2015). Character-Aware Neural Language Models. *arXiv preprint* abs/1508.06615.

Koehn, P., & Knight, K. (2003). Empirical Methods for Compound Splitting. In *EACL '03*, 187–193.

Koehn, P., Hoang, H., Birch, A., Callison-Burch, C., Federico, M., Bertoldi, N., et al. (2007). Moses: Open Source Toolkit for Statistical Machine Translation. In *ACL-2007 Demo and Poster Sessions*, 177–180.

Liang, F. M. (1983). *Word hyphenation by computer* [Doctoral dissertation]. Stanford University.

Ling, W., Dyer, C., Black, A. W., Trancoso, I., Fermandez, R., Amir, S., et al. (2015a). Finding Function in Form: Compositional Character Models for Open Vocabulary Word Representation. In *Proceedings of EMNLP*, 1520–1530.

Ling, W., Trancoso, I., Dyer, C., & Black, A. W. (2015b). Character-based Neural Machine Translation. *arXiv preprint*, November 2015.

Luong, M., Socher, R., & Manning, C. D. (2013). Better Word Representations with Recursive Neural Networks for Morphology. In *CoNLL 2013*, 104–113.

Luong, M. T., Pham, H., & Manning, C. D. (2015a). Effective Approaches to Attention-based Neural Machine Translation. In *Proceedings of EMNLP*, 1412–1421.

Luong, M. T., Pham, H., & Manning, C. D. (2015b). Addressing the Rare Word Problem in Neural Machine Translation. In *Proceedings of ACL/IJCNLP*, 11–19.

Mikolov, T., Sutskever, I., Deoras, A., Le, H., Kombrink, S., & Cernocký, J. (2012). Subword Language Modeling with Neural Networks. *Unpublished*.

Neubig, T., Watanabe, T., Mori, S., & Kawahara, T. (2012). Machine Translation without Words through Substring Alignment. In *ACL 2012*, 165–174.

Nießen, S., & Ney, H. (2000). Improving SMT quality with morpho-syntactic analysis. In *COLING 2000*, 1081–1085.

Pascanu, R., Mikolov, T., & Bengio, Y. (2013). On the difficulty of training recurrent neural networks. In *Proceedings of ICML 2013*, 1310–1318.

Popović, M. (2015). chrF: character n-gram F-score for automatic MT evaluation. In *Proceedings of WMT 15*, 392–395.

Sennrich, R., & Haddow, B. (2015). A Joint Dependency Model of Morphological and Syntactic Structure for Statistical Machine Translation. In *Proceedings of EMNLP*, 2081–2087.

Snyder, B., & Barzilay, R. (2008). Unsupervised Multilingual Learning for Morphological Segmentation. In *ACL-08: HLT*, 737–745.

Stallard, D., Devlin, J., Kayser, M., Lee, Y. K., & Barzilay, R. (2012). Unsupervised Morphology Rivals Supervised Morphology for Arabic MT. In *ACL 2012 Volume 2*, 322–327.

Stanojević, M., Kamran, A., Koehn, P., & Bojar, O. (2015). Results of the WMT15 Metrics Shared Task. In *Proceedings of WMT 15*, 256–273.

Sutskever, I., Vinyals, O., & Le, Q. V. (2014). Sequence to Sequence Learning with Neural Networks. In *NIPS 2014*, 3104–3112.

Tiedemann, J. (2009). Character-based PSMT for Closely Related Languages. In *EAMT-09*, 12–19.

Tiedemann, J. (2012). Character-Based Pivot Translation for Under-Resourced Languages and Domains. In *EACL 2012*, 141–151.

Vilar, D., Peter, J.-T., & Ney, H. (2007). Can We Translate Letters? In *Second Workshop on Statistical Machine Translation*, 33–39.

Virpioja, S., Värynen, A., Creutz, M., & Lagus, K. (2007). Morphology-Aware Statistical Machine Translation Based on Morphs Induced in an Unsupervised Manner. In *Machine Translation Summit XI*, 491–498.

Zeiler, M. D. (2012). ADADELTA: An Adaptive Learning Rate Method. *arXiv preprint* abs/1212.5701.
