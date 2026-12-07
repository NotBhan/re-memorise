---
title: LeCun 2022 - Path Towards Autonomous Machine Intelligence
authors: Yann LeCun
venue: OpenReview Position Paper
year: 2022
identifier: OpenReview:BZ5a1r-kVsf
priority: foundational
area: Predictive Learning & EBM
persistent_state: World-model state s_t
continual_updates: Conceptual
latent_inference: Energy minimization
tags:
  - literature
  - predictive-learning
status: audited-p00
linked_rqs:
  - "[[RQ-04 Direct Latent Inference]]"
  - "[[RQ-06 Uncertainty and Contradiction]]"
---

# A Path Towards Autonomous Machine Intelligence (LeCun, 2022)

- **Link:** [OpenReview](https://openreview.net/forum?id=BZ5a1r-kVsf)
- **Core Idea:** Joint-Embedding Predictive Architectures (JEPA) minimize latent compatibility energy $F(x, y) = \| s_y - \text{Pred}(s_x, z) \|^2$ while avoiding collapse via regularizers (e.g., VICReg) rather than reconstructing raw sensory pixels/tokens.
- **RE:Memorise Relevance:** Direct mathematical inspiration for latent discrepancy surprise ([[RQ-06 Uncertainty and Contradiction]]) and [[Predictive Sufficiency vs Reconstruction]].
