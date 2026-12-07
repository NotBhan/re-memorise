---
title: Conceptual Distinctions
tags:
  - concept
  - phase/p00
---

# Six Mandatory Conceptual Distinctions

1. **Persistent State:** $(z_t, M_t)$ carried across episode gaps — does not automatically provide continual learning.
2. **Continual Parameter Adaptation:** Modifying weights at test time ([[Behrouz 2025 - Titans]]) — does not automatically protect long-term consolidation.
3. **Episodic Memory:** Specific event/context-bound traces.
4. **Semantic Memory:** Slow, compressed cross-episode structural abstractions ([[RQ-03 Multi-Timescale Consolidation]]).
5. **Latent-State Inference:** Iterative internal computation $H_\psi$ without intermediate token chains ([[H4 Non-Autoregressive Latent Inference]]).
6. **Predictive State Representation (PSR):** State defined via predictions of future observation-action outcomes ([[Littman 2001 - Predictive State Representations]], [[Assran 2023 - I-JEPA]]).
