---
title: Comparative Architecture Matrix
tags:
  - literature
  - comparison
  - phase/p00
---

# Comparative Architecture Matrix (`P00.5` & Step 3.5 Unified `21`-System Inventory)

> [!note] Tripartite Evaluation & Evidence Discipline
> Assessing **State Persistence**, **Continual Adaptation**, and **Non-Autoregressive Latent Inference** independently (`ADR-003`). Matches the unified `21`-system verified inventory in `docs/literature/COMPARATIVE_MATRIX.md` and `ARCHITECTURE_CLASSIFICATION.md` (`excludes surveys, subsumed theory precursors, and vendor-only provisional GLM-5.4`). None of these rows has direct cross-session RE:Memorise test validation yet (`P00` code freeze).

| Architecture / System | Role & Evidence Tier | Persistence | Continual Adaptation | Latent Inference | Core Mechanism |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [[Behrouz 2025 - Titans]] (`MAC`/`MAG`/`MAL`/`LMM`) | Architecture (`Full Text + Eqns`) | Long-stream test-time MLP | Test-time surprise + decay | Hybrid Attn (except `LMM`) | Surprise gradient + weight decay |
| [[Behrouz 2025 - Nested Learning & Hope]] | Architecture (`Full Text + Eqns`) | Multi-rate CMS | Self-modifying multi-rate | Tested in AR LM | Nested optimization / CMS |
| [[Zhang 2025 & Ororbia - LaCT, GLM-5.4 & CogNGen]] (`LaCT`) | Architecture (`Full Text + Eqns`) | Fast weights (per run only) | Large-chunk `Muon` TTT | Sequence / multi-D pass | Chunked SwiGLU fast weights |
| [[Zhang 2025 & Ororbia - LaCT, GLM-5.4 & CogNGen]] (`CogNGen`) | Cognitive Architecture (`Full Text + Eqns`) | Episodic VSA + NGC | Local NGC + single-trial | Latent/VSA maze control | Predictive coding + MINERVA 2 |
| [[Gu & Dao 2023 - Mamba]] | Sequence Architecture (`Full Text + Eqns`) | Sequence hidden state | Frozen post-training | Recurrent state step | Input-selective SSM (`S6`) |
| [[Yang 2024 - DeltaNet]] | Sequence Recurrence (`Full Text + Eqns`) | Sequence matrix `S_t` | Within-stream delta rule | Linear matrix query | Error-correcting delta WY scan |
| [[Liu 2026 - TTT-KV Linear Attention]] (`TTT-KV`) | Sequence Layer (`Full Text + Eqns`) | Equivalent linear state | Reparameterized linear attn | Sequence layer | Linear-attention equivalent |
| [[Bulatov 2022 - Recurrent Memory Transformer]] | Memory Transformer (`Full Text + Eqns`) | Segment memory tokens | Frozen post-BPTT | Token attention | Segment read/write token carry |
| [[Graves 2016 - Differentiable Neural Computer]] | External-RAM Arch (`Core Eqns`) | External RAM matrix | Frozen post-BPTT | Controller read/write | Usage + temporal linkage RAM |
| [[DeepSeek & GLM 2025-2026 - Sparse MoE Baselines]] | Token-Scaling Arch (`Partial Eqns`) | Ephemeral KV cache only | None at inference | AR tokens / CoT | MoE + `DSA` / `CSA`+`HCA` |
| [[Assran 2023 - I-JEPA]] (`JEPA`) | Latent Predictive Control (`Full Text + Eqns`) | Static offline encoder | None online | Latent predictor | EMA target + narrow pred |
| [[Widrich & Ramsauer 2020 - Modern Hopfield Networks]] | Associative Attractor (`Full Text + Eqns`) | Static pattern matrix | Offline gradient training | Energy attractor settling | Continuous Hopfield softmax |
| [[Rao & Millidge - Predictive Coding]] | Hierarchical Energy (`Full Text + Eqns`) | Hierarchical activities `r_l` | Slow local error plasticity | Iterative energy settling | Variational free-energy settling |
| [[Littman 2001 - Predictive State Representations]] | Observable Test State (`Core Eqns`) | Test prediction vector | Trajectory estimation | Rollout over core tests | Linear observable predictions |
| [[Dehghani 2019 - Universal Transformer]] | Depth-Loop Control (`Full Text + Eqns`) | Resets per forward pass | None at inference | Tied-depth refinement | Weight-tied attention + ACT |
| Standard Transformer (Control) | Token-Window Control (`Reference`) | Ephemeral KV window | None at inference | Autoregressive tokens | Softmax attention (`O(N^2)`) |
| [[Cheng 2026 - Engram]] | Static Lookup Control (`Full Text + Eqns`) | Static pretraining table | Frozen post-training | AR token pass | Hashed N-gram + RMSNorm gate |
| [[Dohare 2024 - Loss of Plasticity]] (`CBP`) | CL Plasticity Method (`Full Text + Eqns`) | Tracks non-stationary stream | Sustained unit renewal | Standard FFN/RL pass | Utility-based reinitialization |
| [[Kirkpatrick 2017 - Elastic Weight Consolidation]] | CL Stiffness Method (`Full Text + Eqns`) | Anchored weights (`3x`) | Fisher-penalized SGD | Standard pass | Diagonal Fisher penalty |
| [[Chaudhry 2019 - A-GEM]] | CL Projection Method (`Full Text + Eqns`) | Consolidated weights | Constrained ref SGD | Standard pass | Single-constraint ref gradient |
| [[Lopez-Paz, Buzzega & Zenke - GEM, DER++, SI]] | CL Methods (`Full Text + Eqns`) | Consolidated / buffered | QP / Logit-replay / Online `SI` | Standard pass | Replay distillation & path stiffness |

> [!warning] Excluded Provisional Entry (`No Primary Paper`)
> `GLM-5.4` (described in vendor announcements inside [[Zhang 2025 & Ororbia - LaCT, GLM-5.4 & CogNGen]]) remains **Provisional** (`no primary technical paper`) and is excluded from the `21`-system verified inventory above.

Full 10-column formal audit table: `docs/literature/COMPARATIVE_MATRIX.md`, `ARCHITECTURE_CLASSIFICATION.md`, and `RPT-017`.
