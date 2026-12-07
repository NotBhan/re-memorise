---
title: Gu & Dao 2023 - Mamba
authors: Albert Gu, Tri Dao
venue: arXiv / ICLR 2024
year: 2023
identifier: arXiv:2312.00752
priority: priority
area: State-Space Models
persistent_state: Within-sequence state h_t
continual_updates: Frozen at inference
latent_inference: Recurrent state step
tags:
  - literature
  - state-space
status: audited-p00
linked_rqs:
  - "[[RQ-01 Persistent Latent State]]"
  - "[[RQ-02 Experience Incorporation]]"
  - "[[RQ-08 Computational Trade-offs]]"
---

# Mamba: Linear-Time Sequence Modeling with Selective State Spaces

- **Links:** [arXiv:2312.00752](https://arxiv.org/abs/2312.00752)
- **Verified Findings:** Input-dependent $(\Delta, B, C)$ enables selective retention/flushing (`S6`), solving selective copy & induction heads with $O(N)$ scaling and $4\text{--}5\times$ inference throughput vs. equal-size Transformers.
- **RE:Memorise Relevance:** Canonical example of [[ADR-003 Tripartite Mechanism Separation]]: recurrent hidden state carries sequence history, *not* continual lifelong adaptation (`BL-02`).
