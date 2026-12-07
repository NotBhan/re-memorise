---
title: Bulatov 2022 - Recurrent Memory Transformer
authors: Aydar Bulatov, Yury Kuratov, Mikhail S. Burtsev
venue: NeurIPS 2022
year: 2022
identifier: arXiv:2207.06881
priority: priority
area: Segment-Level Memory
persistent_state: Segment memory tokens
continual_updates: Frozen post-BPTT
latent_inference: Token attention
tags:
  - literature
  - neural-memory
status: audited-p00
linked_rqs:
  - "[[RQ-01 Persistent Latent State]]"
  - "[[RQ-07 State vs Context Retrieval]]"
---

# Recurrent Memory Transformer (NeurIPS 2022)

- **Links:** [NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/47e288629a6996a17ce50b90a056a0e1-Abstract.html) · [arXiv:2207.06881](https://arxiv.org/abs/2207.06881)
- **Verified Findings:** Carries special memory tokens across Transformer segments, outperforming Transformer-XL on long algorithmic copy/reverse/associative retrieval tasks.
- **RE:Memorise Relevance:** Token-centric segment memory control for [[RQ-07 State vs Context Retrieval]] and [[GAP-01 Persistent State Substrate]].
