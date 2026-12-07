---
title: Ba 2016 - Fast Weights
authors: Jimmy Ba, Geoffrey Hinton, Volodymyr Mnih, Joel Z. Leibo, Catalin Ionescu
venue: NeurIPS 2016
year: 2016
identifier: arXiv:1610.06258
priority: foundational
area: Fast Weights & Neural Memory
persistent_state: Fast associative matrix
continual_updates: Outer-product fast weights
latent_inference: Iterative settling
tags:
  - literature
  - neural-memory
status: audited-p00
linked_rqs:
  - "[[RQ-02 Experience Incorporation]]"
  - "[[RQ-03 Multi-Timescale Consolidation]]"
---

# Using Fast Weights to Attend to the Recent Past (Ba et al., NeurIPS 2016)

- **Link:** [arXiv:1610.06258](https://arxiv.org/abs/1610.06258)
- **Core Idea:** Bridges fast neural activations and slow gradient-trained weights using decaying outer-product fast weights that implicitly attend over recent experience.
- **RE:Memorise Relevance:** Historical precursor to linear attention, `Titans`, and two-timescale state updates ([[RQ-02 Experience Incorporation]], [[RQ-03 Multi-Timescale Consolidation]]).
