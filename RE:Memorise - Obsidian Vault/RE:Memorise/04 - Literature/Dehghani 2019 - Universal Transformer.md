---
title: Dehghani 2019 - Universal Transformer
authors: Mostafa Dehghani, Stephan Gouws, Oriol Vinyals, Jakob Uszkoreit, Łukasz Kaiser
venue: ICLR 2019
year: 2019
identifier: arXiv:1807.03819
priority: reference-control
area: Recurrent-Depth Computation
persistent_state: Resets per forward pass
continual_updates: None at inference
latent_inference: Iterative depth refinement
tags:
  - literature
  - inference-baseline
status: audited-p00
linked_rqs:
  - "[[RQ-04 Direct Latent Inference]]"
---

# Universal Transformers (`arXiv:1807.03819`, ICLR 2019)

- **Link:** [arXiv:1807.03819](https://arxiv.org/abs/1807.03819)
- **RE:Memorise Role (`Inference Baseline Control`):** Weight-tied self-attention repeated across depth with ACT halting. Separates iterative refinement compute per query ([[E00.4 Compressed Latent Inference]]) from cross-session persistent state ([[RQ-01 Persistent Latent State]]).
