---
title: Cheng 2026 - Engram
authors: Xin Cheng, Rui Tian, Wangding Zeng, Damai Dai, ..., Wenfeng Liang
venue: arXiv
year: 2026
identifier: arXiv:2601.07372
priority: secondary-core
area: Static Conditional Lookup
persistent_state: Static pretraining table only
continual_updates: None (frozen post-training)
latent_inference: Autoregressive token pass
tags:
  - literature
  - negative-control
status: audited-p00
linked_rqs:
  - "[[RQ-01 Persistent Latent State]]"
  - "[[RQ-07 State vs Context Retrieval]]"
---

# Engram: Conditional Memory via Scalable Lookup (`arXiv:2601.07372`)

- **Link:** [arXiv:2601.07372](https://arxiv.org/abs/2601.07372)
- **Verified Findings:** Static $O(1)$ hashed N-gram lookup table (`27B` params, host DRAM prefetchable) improves MoE reasoning/retrieval (`MMLU +3.4`, `BBH +5.0`, `NIAH 84.2→97.0`) under iso-parameter/FLOP parity.
- **RE:Memorise Role (`Negative Control`):** Demonstrates static semantic lookup without online episodic learning, proving large lookup capacity $\neq$ continual state evolution ([[ADR-003 Tripartite Mechanism Separation]]).
