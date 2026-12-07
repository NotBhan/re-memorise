---
title: ADR-003 Tripartite Mechanism Separation
date: 2026-12-07
tags:
  - decision
  - concept
status: accepted
---

# ADR-003: Tripartite Mechanism Separation

- **Decision:** Never conflate sequence hidden states with continual learning, or test-time weight updates with long-term consolidation. Independently evaluate:
  1. **State Persistence** ([[RQ-01 Persistent Latent State]])
  2. **Memory Adaptation** ([[RQ-02 Experience Incorporation]], [[RQ-05 Stability-Plasticity Balance]])
  3. **Latent Inference** ([[RQ-04 Direct Latent Inference]])
- See [[Tripartite Mechanism Model]].
