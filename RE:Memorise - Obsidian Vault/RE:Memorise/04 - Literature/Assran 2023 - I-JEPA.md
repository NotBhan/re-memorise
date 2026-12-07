---
title: Assran 2023 - I-JEPA
authors: Mahmoud Assran, Quentin Duval, Ishan Misra, Piotr Bojanowski, Pascal Vincent, Michael Rabbat, Yann LeCun, Nicolas Ballas
venue: CVPR 2023
year: 2023
identifier: arXiv:2301.08243
priority: priority
area: Latent Predictive Learning
persistent_state: Static encoder
continual_updates: No
latent_inference: Latent-space prediction
tags:
  - literature
  - predictive-learning
status: audited-p00
linked_rqs:
  - "[[RQ-01 Persistent Latent State]]"
  - "[[RQ-04 Direct Latent Inference]]"
---

# Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture (I-JEPA)

- **Links:** [arXiv:2301.08243](https://arxiv.org/abs/2301.08243) · [Meta Research](https://ai.meta.com/research/publications/self-supervised-learning-from-images-with-a-joint-embedding-predictive-architecture/)
- **Verified Findings:** Predicts target block representations directly in latent space using an EMA stop-gradient target encoder + multi-block masking, avoiding pixel reconstruction and view-invariance augmentations.
- **RE:Memorise Relevance:** Anchors [[Predictive Sufficiency vs Reconstruction]], [[GAP-05 Predictive Information Sufficiency]], and [[E00.4 Compressed Latent Inference]].
