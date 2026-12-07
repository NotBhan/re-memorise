---
title: Predictive Sufficiency vs Reconstruction
tags:
  - concept
  - predictive-learning
  - phase/p00
---

# Predictive Sufficiency vs. Raw Observation Reconstruction

- Reconstructing every historical input wastes finite state capacity on uninformative noise.
- Grounded in [[Littman 2001 - Predictive State Representations]] and [[Assran 2023 - I-JEPA]] / [[LeCun 2022 - Path Towards Autonomous Machine Intelligence]]: $(z_t, M_t)$ only needs to preserve statistics **sufficient to support future inference queries** $\mathcal{Q}_{\ge t}$ (`Property 5`).
- Connects directly to [[GAP-05 Predictive Information Sufficiency]], [[RQ-01 Persistent Latent State]], and [[RQ-04 Direct Latent Inference]].
