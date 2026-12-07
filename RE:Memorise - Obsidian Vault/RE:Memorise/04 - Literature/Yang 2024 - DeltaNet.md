---
title: Yang 2024 - DeltaNet
authors: Songlin Yang, Bailin Wang, Yu Zhang, Yikang Shen, Yoon Kim; Imanol Schlag, Kazuki Irie, Jürgen Schmidhuber
venue: ICML 2021 / NeurIPS 2024
year: 2024
identifier: arXiv:2406.06484
priority: secondary-core
area: Fast Weights & Delta-Rule Recurrence
persistent_state: Matrix state S_t
continual_updates: Within-sequence delta rule
latent_inference: Linear matrix query
tags:
  - literature
  - neural-memory
status: audited-p00
linked_rqs:
  - "[[RQ-01 Persistent Latent State]]"
  - "[[RQ-02 Experience Incorporation]]"
  - "[[RQ-09 Three-Form Learning Separation]]"
---

# DeltaNet & Fast Weight Programmers (`Schlag 2021` / `Yang NeurIPS 2024`)

- **Links:** [arXiv:2102.11174](https://arxiv.org/abs/2102.11174) · [arXiv:2406.06484](https://arxiv.org/abs/2406.06484)
- **Equation:** $\mathbf{S}_{t+1} = \mathbf{S}_t(\mathbf{I} - \theta_t \mathbf{k}_t \mathbf{k}_t^\top) + \theta_t \mathbf{v}_t \mathbf{k}_t^\top$.
- **RE:Memorise Relevance:** [[Behrouz 2025 - Titans]] Appendix C proves linear `LMM` with $\eta_t=0$ reduces to Gated DeltaNet. Bridges fast weights and test-time memory.
