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
| [[Zhang 2025 & Ororbia - LaCT, GLM-5.4 & CogNGen]] (`LaCT`) | Architecture (`Abstract Only`) | Fast weights (per run only) | Large-chunk `Muon` TTT | Sequence / multi-D pass | Chunked test-time fast weights |
| [[Zhang 2025 & Ororbia - LaCT, GLM-5.4 & CogNGen]] (`CogNGen`) | Cognitive Architecture (`Abstract Only`) | Episodic VSA + NGC | Local NGC + single-trial | Latent/VSA maze control | Predictive coding + VSA/HDC |
| [[Gu & Dao 2023 - Mamba]] | Sequence Architecture (`Full Text + Eqns`) | Sequence hidden state | Frozen post-training | Recurrent state step | Input-selective SSM (`S6`) |
| [[Yang 2024 - DeltaNet]] | Sequence Recurrence (`Partial Eqns`) | Sequence matrix `S_t` | Within-stream delta rule | Linear matrix query | Error-correcting delta scan |
| [[Liu 2026 - TTT-KV Linear Attention]] (`TTT-KV`) | Sequence Layer (`Partial Eqns`) | Equivalent linear state | Reparameterized linear attn | Sequence layer | Linear-attention equivalent |
| [[Bulatov 2022 - Recurrent Memory Transformer]] | Memory Transformer (`Partial Eqns`) | Segment memory tokens | Frozen post-BPTT | Token attention | Segment token carry |
| [[Graves 2016 - Differentiable Neural Computer]] | External-RAM Arch (`Partial Eqns`) | External RAM matrix | Frozen post-BPTT | Controller read/write | Differentiable RAM addressing |
| [[DeepSeek & GLM 2025-2026 - Sparse MoE Baselines]] | Token-Scaling Arch (`Partial Eqns`) | Ephemeral KV cache only | None at inference | AR tokens / CoT | MoE + `DSA` / `CSA`+`HCA` |
| [[Assran 2023 - I-JEPA]] (`JEPA`) | Latent Predictive Control (`Partial Eqns`) | Static offline encoder | None online | Latent predictor | EMA target + masked latent pred |
| [[Widrich & Ramsauer 2020 - Modern Hopfield Networks]] | Associative Attractor (`Partial Eqns`) | Static pattern matrix | Offline gradient training | Energy attractor settling | Continuous Hopfield softmax |
| [[Rao & Millidge - Predictive Coding]] | Hierarchical Energy (`Partial Eqns`) | Hierarchical activities `r_l` | Slow local error plasticity | Iterative energy settling | Sensory/hierarchical error minimization |
| [[Littman 2001 - Predictive State Representations]] | Observable Test State (`Partial Eqns`) | Test prediction vector | Trajectory estimation | Rollout over core tests | Linear observable predictions |
| [[Dehghani 2019 - Universal Transformer]] | Depth-Loop Control (`Partial Eqns`) | Resets per forward pass | None at inference | Tied-depth refinement | Weight-tied self-attention loop |
| Standard Transformer (Control) | Token-Window Control (`Reference`) | Ephemeral KV window | None at inference | Autoregressive tokens | Softmax attention (`O(N^2)`) |
| [[Cheng 2026 - Engram]] | Static Lookup Control (`Partial Eqns`) | Static pretraining table | Frozen post-training | AR token pass | Hashed `O(1)` N-gram lookup |
| [[Dohare 2024 - Loss of Plasticity]] (`CBP`) | CL Plasticity Method (`Full Text + Eqns`) | Tracks non-stationary stream | Sustained unit renewal | Standard FFN/RL pass | Utility-based reinitialization |
| [[Kirkpatrick 2017 - Elastic Weight Consolidation]] | CL Stiffness Method (`Partial Eqns`) | Anchored weights | Fisher-penalized SGD | Standard pass | Diagonal Fisher penalty |
| [[Chaudhry 2019 - A-GEM]] | CL Projection Method (`Abstract + Eqns`) | Consolidated weights | Constrained ref SGD | Standard pass | Reference-gradient projection |
| [[Lopez-Paz, Buzzega & Zenke - GEM, DER++, SI]] | CL Methods (`Partial Eqns`, `RPT-011`) | Consolidated / buffered | QP / Logit-replay / Online `SI` | Standard pass | Replay distillation & path stiffness |

> [!warning] Excluded Provisional Entry (`No Primary Paper`)
> `GLM-5.4` (described in vendor announcements inside [[Zhang 2025 & Ororbia - LaCT, GLM-5.4 & CogNGen]]) remains **Provisional** (`no primary technical paper`) and is excluded from the `21`-system verified inventory above.

Full 10-column formal audit table: `docs/literature/COMPARATIVE_MATRIX.md`, `ARCHITECTURE_CLASSIFICATION.md`, and `RPT-017`.
