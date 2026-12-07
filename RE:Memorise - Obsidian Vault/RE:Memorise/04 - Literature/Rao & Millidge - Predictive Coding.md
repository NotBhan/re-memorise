---
title: Rao & Millidge - Predictive Coding
authors: Rajesh P. N. Rao, Dana H. Ballard; Beren Millidge, Anil Seth, Christopher L. Buckley
venue: Nature Neuroscience 1999 / arXiv 2021
year: 2021
identifier: arXiv:2107.12979
priority: secondary-core
area: Predictive Coding & Latent Settling
persistent_state: Hierarchical activities r_l
continual_updates: Local error-weighted updates
latent_inference: Iterative energy minimization
tags:
  - literature
  - predictive-learning
status: audited-p00
linked_rqs:
  - "[[RQ-04 Direct Latent Inference]]"
  - "[[RQ-06 Uncertainty and Contradiction]]"
  - "[[RQ-09 Three-Form Learning Separation]]"
---

# Predictive Coding (`Rao & Ballard 1999` / `Millidge et al. 2021`)

- **Link:** [arXiv:2107.12979](https://arxiv.org/abs/2107.12979)
- **Key Distinction:** Classical predictive coding minimizes sensory reconstruction errors ($r_0 = x$), whereas `JEPA` ([[Assran 2023 - I-JEPA]], [[LeCun 2022 - Path Towards Autonomous Machine Intelligence]]) predicts abstract latent representations without reconstructing raw inputs.
- **RE:Memorise Relevance:** Informs iterative settling ([[H4 Non-Autoregressive Latent Inference]]) and separates fast activity settling from slow structural weight updates ([[RQ-09 Three-Form Learning Separation]]).
