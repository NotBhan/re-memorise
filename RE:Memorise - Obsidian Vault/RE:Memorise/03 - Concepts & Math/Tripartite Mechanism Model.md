---
title: Tripartite Mechanism Model
tags:
  - concept
  - phase/p00
aliases:
  - State Persistence vs Adaptation vs Inference
---

# Tripartite Mechanism Model (`ADR-003`)

> [!important] Core Principle
> RE:Memorise **must not equate memory with a hidden state**, nor equate test-time weight updates with long-term consolidation.

| Mechanism | Axis | Core Question | Testbed |
| :--- | :--- | :--- | :--- |
| **1. State Persistence** | Representation | Survives session boundaries? | [[E00.1 Cross-Session Persistence]] |
| **2. Memory Adaptation** | Learning | Incorporates new info without losing plasticity or old facts? | [[E00.2 Sequential Observation Incorporation]], [[E00.5 Distribution Shift Continual Learning]] |
| **3. Latent Inference** | Computation | Computes novel conclusions directly inside latent space? | [[E00.4 Compressed Latent Inference]] |

See [[CRQ - Persistent Non-Autoregressive Computation]], [[ADR-003 Tripartite Mechanism Separation]], and [[Paper-to-Component Provenance Map]].
