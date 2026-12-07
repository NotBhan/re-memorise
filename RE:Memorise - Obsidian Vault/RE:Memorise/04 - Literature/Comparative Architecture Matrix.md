---
title: Comparative Architecture Matrix
tags:
  - literature
  - comparison
  - phase/p00
---

# Comparative Architecture Matrix (`P00.5`)

> [!note] Tripartite Evaluation
> Assessing **State Persistence**, **Continual Adaptation**, and **Non-Autoregressive Latent Inference** independently (`ADR-003`).

| Architecture | Persistence | Continual Adaptation | Latent Inference | Core Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| Standard Transformer | Ephemeral KV window | None at inference | Autoregressive tokens | Softmax attention (`O(N^2)`) |
| [[Bulatov 2022 - Recurrent Memory Transformer]] | Segment memory tokens | Frozen post-BPTT | Token attention | Segment token carry |
| [[Gu & Dao 2023 - Mamba]] | Sequence hidden state | Frozen post-training | Recurrent state step | Input-selective SSM (`S6`) |
| [[Behrouz 2025 - Titans]] (`MAC`/`MAG`/`MAL`/`LMM`) | Long-stream test-time MLP | Test-time surprise + decay | Hybrid Attn (except `LMM`) | Surprise gradient + weight decay |
| [[Behrouz 2025 - Nested Learning & Hope]] | Multi-rate CMS | Self-modifying multi-rate | Tested in AR LM | Nested optimization / CMS |
| [[Assran 2023 - I-JEPA]] | Static offline encoder | None online | Latent predictor | EMA target + masked latent pred |
| [[Widrich & Ramsauer 2020 - Modern Hopfield Networks]] | Static pattern matrix | Offline gradient training | Energy attractor settling | Continuous Hopfield softmax |
| [[Dohare 2024 - Loss of Plasticity]] (`CBP`) | Tracks non-stationary stream | Sustained plasticity | Standard FFN/RL pass | Utility-based unit reinit |
| [[Graves 2016 - Differentiable Neural Computer]] | External RAM matrix | Frozen post-BPTT | Controller read/write | Differentiable RAM addressing |
| [[Kirkpatrick 2017 - Elastic Weight Consolidation]] | Anchored weights | Regularized sequential tasks | Standard pass | Diagonal Fisher penalty |
| [[Littman 2001 - Predictive State Representations]] | Test prediction vector | Trajectory estimation | Rollout over core tests | Linear observable predictions |

Full 10-column formal audit table: `docs/literature/COMPARATIVE_MATRIX.md` and `RPT-005`.
