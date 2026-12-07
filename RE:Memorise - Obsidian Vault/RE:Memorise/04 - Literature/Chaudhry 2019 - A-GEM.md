---
title: Chaudhry 2019 - A-GEM
authors: Arslan Chaudhry, Marc'Aurelio Ranzato, Marcus Rohrbach, Mohamed Elhoseiny
venue: ICLR 2019
year: 2019
identifier: arXiv:1812.00420
priority: secondary-core
area: Continual Learning (Gradient Projection)
persistent_state: Episodic sample buffer M
continual_updates: Constrained SGD projection
latent_inference: Standard forward pass
tags:
  - literature
  - continual-learning
status: audited-p00
linked_rqs:
  - "[[RQ-02 Experience Incorporation]]"
  - "[[RQ-05 Stability-Plasticity Balance]]"
---

# Efficient Lifelong Learning with A-GEM (ICLR 2019)

- **Link:** [arXiv:1812.00420](https://arxiv.org/abs/1812.00420)
- **Equation:** $\tilde{g} = g - \frac{g^\top g_{\text{ref}}}{\|g_{\text{ref}}\|_2^2}g_{\text{ref}}$ when $g^\top g_{\text{ref}} < 0$.
- **RE:Memorise Relevance:** Efficient single-constraint gradient projection control inside `BL-04` for [[E00.5 Distribution Shift Continual Learning]], though still reliant on raw episodic sample storage.
