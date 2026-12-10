---
title: Paper-to-Component Provenance Map
date: 2026-12-09
tags:
  - moc
  - provenance
  - phase/p00
aliases:
  - Research Paper Contributions Map
  - Literature to Component Map
status: active
---

# Paper-to-Component, Method & Idea Provenance Map

> [!info] Epistemic Scope & Three-Level Evidence Hierarchy
> Maps every audited reference paper in `04 - Literature` to the RE:Memorise architecture components, equations, ADRs, gaps, baselines, and `E00.1`–`E00.6` designs that originated or were bounded by that work. Citations reflect verified records in `docs/literature/VERIFIED_LITERATURE_LEDGER.md`.
>
> Mapping a paper to a component does **not** mean the paper validates that component in RE:Memorise. Every row carries an explicit **Evidence Level**:
> 1. **Inspiration:** The paper motivated a design axis, risk, or question (`H4`, `RQ-06`, tripartite split), without demonstrating the mechanism directly.
> 2. **Mechanistic Evidence:** The paper proves or measures a bounded property within its own setting (e.g., within-stream `Titans` NIAH, token-based `Hope` CMS, `Dohare` stream plasticity, `JEPA` static latent prediction), without proving cross-session RE:Memorise assumptions.
> 3. **Direct Validation:** Measured inside RE:Memorise under `E00.1`–`E00.6` (`None tested in P00`: experimental validation awaits `P01+` execution).

---

## 1. By Core Mechanism & Idea (What Was Derived From Which Paper)

### A. Tripartite Decomposition (`ADR-003`) & Active State $z_t$ (`RQ-01`, `E00.1`)
| Component / Method / Design Choice | Primary Reference Papers | Evidence Level | Exact Contribution & Boundary Taken | Target Notes / Experiments |
| :--- | :--- | :---: | :--- | :--- |
| **Tripartite separation (`State Persistence` != `Memory Adaptation` != `Latent Inference`)** | [[Gu & Dao 2023 - Mamba]], [[Behrouz 2025 - Titans]], [[Assran 2023 - I-JEPA]] | `1. Inspiration` / `2. Mechanistic Evidence` (within-task only) | `Mamba` shows compressed sequence state $h_t$ (`S6`) does not equal continual consolidation; `Titans` isolates test-time weight adaptation; `JEPA` isolates non-generative latent prediction (`BL-05`). Cross-session unification untested in `P00`. | [[Tripartite Mechanism Model]], [[ADR-003 Tripartite Mechanism Separation]] |
| **Selective state gating ($\Delta(x_t), B(x_t), C(x_t)$)** | [[Gu & Dao 2023 - Mamba]] | `2. Mechanistic Evidence` (within-sequence SSM) / `1. Inspiration` (cross-session `BL-02`) | Linear-time `O(1)` inference step via input-dependent state retention/flushing; anchors recurrent sequence baseline inside `BL-02`, not lifelong consolidation. | [[E00.1 Cross-Session Persistence]], [[GAP-01 Persistent State Substrate]] |
| **Segment-level memory token baseline** | [[Bulatov 2022 - Recurrent Memory Transformer]] | `2. Mechanistic Evidence` (segment BPTT) | Carrying `[M]` tokens across Transformer segments shows cross-episode persistence inside token attention (contrasted against native non-token state). | [[E00.1 Cross-Session Persistence]], [[RQ-07 State vs Context Retrieval]] |
| **Static conditional lookup negative control (`BL-03`)** | [[Cheng 2026 - Engram]] | `2. Mechanistic Evidence` (static lookup vs. inference scaling) | Static `O(1)` N-gram lookup table (`27B`) proves massive storage capacity without test-time writes cannot solve continual adaptation. | [[E00.1 Cross-Session Persistence]], [[ADR-003 Tripartite Mechanism Separation]] |

### B. Memory Adaptation $G_\phi(M_{t-1}, z_t, x_t)$ & Replay-Free Updates (`RQ-02`, `RQ-03`, `E00.2`, `E00.6`)
| Component / Method / Design Choice | Primary Reference Papers | Evidence Level | Exact Contribution & Boundary Taken | Target Notes / Experiments |
| :--- | :--- | :---: | :--- | :--- |
| **Fast associative weight matrices (`Weight-As-Memory`)** | [[Ba 2016 - Fast Weights]] | `2. Mechanistic Evidence` (short episodes) / `1. Inspiration` (continual learning) | Decaying outer-product memory $A_t = \lambda A_{t-1} + \eta h_t h_t^\top$ bridges short-term activations (ms) and slow weights within episodes; cross-session stability untested. | [[RQ-02 Experience Incorporation]], [[E00.2 Sequential Observation Incorporation]] |
| **Delta-rule error-correcting erasure (`BL-02` parity)** | [[Yang 2024 - DeltaNet]] | `2. Mechanistic Evidence` (within-sequence matrix scan) | Householder delta update $\mathbf{S}_{t+1} = \mathbf{S}_t(I - \theta_t k_t k_t^\top) + \theta_t v_t k_t^\top$ shows erasure prevents rank-1 outer-product saturation; `Titans App C` proves linear `LMM` ($\eta_t=0$) reduces to Gated DeltaNet. | [[E00.2 Sequential Observation Incorporation]], [[RQ-02 Experience Incorporation]] |
| **Surprise-gated momentum + adaptive forgetting ($\mathcal{M}_t$)** | [[Behrouz 2025 - Titans]] | `2. Mechanistic Evidence` (single-stream NIAH / LM) / `1. Inspiration` (cross-session CL & contradiction) | Updates deep memory weights via $\mathcal{M}_t = (1-\alpha_t)\mathcal{M}_{t-1} + S_t$ and $S_t = \eta_t S_{t-1} - \theta_t \nabla \ell(\mathcal{M}_{t-1}; x_t)$ (`App C`, `Table 4` ablations); cross-session contradiction (`E00.3`) & plasticity (`E00.5`) untested. | [[GAP-02 Unified Memory and Inference]], [[E00.3 Contradiction and Retention]] |
| **Linear-attention equivalence bar (`TTT-KV` constraint)** | [[Liu 2026 - TTT-KV Linear Attention]] | `2. Mechanistic Evidence` (formal equivalence proof) | Proves KV-binding TTT reduces mathematically to learned linear attention, raising the test bar for `E00.2` & `E00.3` beyond linear attention. | [[E00.2 Sequential Observation Incorporation]], [[RQ-02 Experience Incorporation]] |
| **Chunked large-scale TTT fast weights scope** | [[Zhang 2025 & Ororbia - LaCT, GLM-5.4 & CogNGen]] | `2. Mechanistic Evidence` (within-run SwiGLU + `Muon`) | `LaCT` (`arXiv:2505.23884`, full HTML audited `RPT-019`) motivates chunked nonlinear fast weights + `App I` non-reducible conditions while proving fast weights still discard state across sessions. | [[RQ-01 Persistent Latent State]], [[GAP-01 Persistent State Substrate]] |
| **Multi-timescale Continuum Memory Systems (`CMS`) & nested optimization** | [[Behrouz 2025 - Nested Learning & Hope]] | `2. Mechanistic Evidence` (AR language tasks) / `1. Inspiration` (non-token `E00.6`) | Frequency-scheduled modules ($C^{(1)} \dots C^{(K)}$) and optimizer-as-associative-memory framing (`§§7-9`) anchor `E00.6` multi-band evaluation & set the `GAP-03` novelty caveat. | [[E00.6 Multi-Timescale State Evolution]], [[GAP-03 Multi-Timescale State Evolution]], [[ADR-006 Three-Form Learning & RQ-09]] |
| **Small-world hyperdimensional predictive cognitive architecture** | [[Zhang 2025 & Ororbia - LaCT, GLM-5.4 & CogNGen]] | `2. Mechanistic Evidence` (Mini-GridWorld mazes) / `1. Inspiration` (non-AR multi-hop) | `CogNGen` (`arXiv:2204.00619`, full PDF audited `RPT-019`) provides CPU-feasible precedent (`ADR-002`) combining `NGC` predictive coding (`Eq. 18`) with dual MINERVA 2 episodic/procedural stores on `512`-unit mazes. | [[ADR-002 CPU-First Experimental Discipline]], [[RQ-03 Multi-Timescale Consolidation]] |
| **Differentiable external RAM contrast (`BL-03`)** | [[Graves 2016 - Differentiable Neural Computer]] | `2. Mechanistic Evidence` (algorithmic RAM tasks) | Decoupled controller + read/write slot matrix motivates testing unified latent state against external slot-addressed storage under equal byte caps. | [[Baseline Families Control Matrix]], [[GAP-02 Unified Memory and Inference]] |

### C. Direct Latent Inference $H_\psi(z_t, M_t, q_t)$ & Predictive Sufficiency (`RQ-04`, `H4`, `H6`, `E00.4`)
| Component / Method / Design Choice | Primary Reference Papers | Evidence Level | Exact Contribution & Boundary Taken | Target Notes / Experiments |
| :--- | :--- | :---: | :--- | :--- |
| **Predictive Sufficiency vs. raw input reconstruction (`GAP-05`, $\Delta_{\text{suff}}$)** | [[Assran 2023 - I-JEPA]], [[LeCun 2022 - Path Towards Autonomous Machine Intelligence]], [[Littman 2001 - Predictive State Representations]] | `2. Mechanistic Evidence` (offline JEPA / finite-rank PSRs) / `1. Inspiration` (continual latent sufficiency) | `I-JEPA` & LeCun EBM/JEPA predict latent target embeddings via EMA encoders rather than pixels/tokens; `PSR` formalizes state via future test predictions without lossless replay. Neither proves continual multi-session state updates. | [[Predictive Sufficiency vs Reconstruction]], [[E00.4 Compressed Latent Inference]], `BL-05` |
| **Attractor energy settling (`K_iter > 1` iterative latent inference)** | [[Widrich & Ramsauer 2020 - Modern Hopfield Networks]] | `2. Mechanistic Evidence` (static associative retrieval) / `1. Inspiration` (continual latent inference) | Continuous Hopfield energy $E(\xi)$ and $\xi^{\text{new}} = X\text{softmax}(\beta X^\top \xi)$ yield exponential storage and multi-step metastable attractor convergence; online eviction/revision untested here. | [[E00.4 Compressed Latent Inference]], [[H4 Non-Autoregressive Latent Inference]] |
| **Hierarchical error settling & fast-vs-slow separation** | [[Rao & Millidge - Predictive Coding]], [[Salvatori 2023 - Predictive Coding Survey]] | `1. Inspiration` & `2. Mechanistic Evidence` (local BP approximation) | Iterative inference loops $\dot{r}_l \propto -\partial F / \partial r_l$ guide multi-step settling (`K_iter`), while sensory reconstruction is separated from latent-only `JEPA` inference (*Neural Networks* 2026 DOI). | [[H4 Non-Autoregressive Latent Inference]], [[RQ-09 Three-Form Learning Separation]] |
| **Depth-only iterative control (zero cross-session memory)** | [[Dehghani 2019 - Universal Transformer]], [[Zhang 2025 & Ororbia - LaCT, GLM-5.4 & CogNGen]] | `2. Mechanistic Evidence` (`UT`) / `1. Inspiration` (`GLM-5.4` provisional vendor docs) | `Universal Transformer` (`arXiv:1807.03819`) weight-tied recurrence (and vendor-provisional `GLM-5.4` 2-pass loop) isolates intra-query iterative compute depth from persistent cross-session state in `E00.4`. | [[E00.4 Compressed Latent Inference]], [[GAP-02 Unified Memory and Inference]] |
| **Token-centric sparse-attention / CoT upper reference** | [[DeepSeek & GLM 2025-2026 - Sparse MoE Baselines]] | `2. Mechanistic Evidence` (frozen token scaling) | `DeepSeek-V3.2` (`DSA`), `V4` (`CSA`/`HCA`), `DeepSeek-R1`, and `GLM-4.5/4.6` define token-window/CoT efficiency ceilings without cross-session continual memory (`RQ-07`/`RQ-08`). | [[RQ-07 State vs Context Retrieval]], [[RQ-08 Computational Trade-offs]] |

### D. Stability-Plasticity, Contradiction Calibration & Evaluation Metrics (`RQ-05`, `RQ-06`, `ADR-004`, `E00.3`, `E00.5`)
| Component / Method / Design Choice | Primary Reference Papers | Evidence Level | Exact Contribution & Boundary Taken | Target Notes / Experiments |
| :--- | :--- | :---: | :--- | :--- |
| **Gradual bit-flip shift, dead units, feature rank & `CBP` baseline (`E00.5`)** | [[Dohare 2024 - Loss of Plasticity]] | `2. Mechanistic Evidence` (plasticity loss & `CBP` renewal; retention untested) | Proves deep networks lose late-stream plasticity under Adam/SGD; provides dead-unit/rank diagnostics, slowly changing regression tasks, and Continual Backpropagation (`CBP`) baseline (`BL-04`/`E00.5` tension with retention). | [[E00.5 Distribution Shift Continual Learning]], [[Loss of Plasticity vs Catastrophic Forgetting]] |
| **Representation drift, parameter overlap & unbundled CL metrics (`ADR-004`)** | [[Yang 2026 - Continual Learning Systematic Review]], `Wang et al. (TPAMI 2024)` | `2. Mechanistic Evidence` (189-paper PRISMA synthesis) / `1. Inspiration` (`ADR-004`) | 189-paper SLR formalizes structural drift + functional stability-plasticity imbalance and supports avoiding composite scores in `ADR-004`. | [[Evaluation Metrics Framework]], [[GAP-04 State Plasticity]] |
| **`BWT`, `FWT`, Fisher stiffness, path integrals & constrained/distilled replay (`BL-04`, `E00.5`)** | [[Kirkpatrick 2017 - Elastic Weight Consolidation]], [[Chaudhry 2019 - A-GEM]], [[Lopez-Paz, Buzzega & Zenke - GEM, DER++, SI]] | `2. Mechanistic Evidence` (task-level CL baselines; replay conflicts with `H2`) | `GEM` (`BWT`/`FWT` & QP constraint), `A-GEM` (projected reference gradient), `EWC` (diagonal Fisher stiffness), `SI` (online path integral), and `DER++` (replay + logit distillation) populate `BL-04` and stiffness/plasticity controls. | [[E00.5 Distribution Shift Continual Learning]], [[Baseline Families Control Matrix]] |
| **Internal surprise $\varsigma_t$ & contradiction vs. novelty detection (`RQ-06`, `E00.3`)** | [[Behrouz 2025 - Titans]], [[LeCun 2022 - Path Towards Autonomous Machine Intelligence]], [[Rao & Millidge - Predictive Coding]] | `1. Inspiration` (surprise != contradiction; separation untested in source papers) | Gradient loss surprise (`Titans`), EBM discrepancy (`LeCun`), and precision-weighted prediction error (`PC`) motivate separating low-uncertainty contradictions from high-uncertainty novel inputs (`AUROC_contra`, `ECE`); **none tested `E00.3` contradiction distinction directly**. | [[E00.3 Contradiction and Retention]], [[RQ-06 Uncertainty and Contradiction]] |

*(Notice: Under column `Evidence Level`, **`3. Direct RE:Memorise Validation` stays `None Tested (P00 Frozen)` across every row** until `P01+` executes `E00.1`–`E00.6` under pre-registered controls.)*

---

## 2. Reverse Lookup: By Experiment (`E00.1`–`E00.6`)
- **[[E00.1 Cross-Session Persistence]]:** [[Gu & Dao 2023 - Mamba]], [[Bulatov 2022 - Recurrent Memory Transformer]], [[Behrouz 2025 - Titans]], [[Yang 2024 - DeltaNet]], [[Cheng 2026 - Engram]] (`BL-03` static negative control), [[Assran 2023 - I-JEPA]] (`BL-05`).
- **[[E00.2 Sequential Observation Incorporation]]:** [[Behrouz 2025 - Titans]], [[Ba 2016 - Fast Weights]], [[Yang 2024 - DeltaNet]], [[Liu 2026 - TTT-KV Linear Attention]], [[Gu & Dao 2023 - Mamba]].
- **[[E00.3 Contradiction and Retention]]:** [[Behrouz 2025 - Titans]], [[LeCun 2022 - Path Towards Autonomous Machine Intelligence]], [[Rao & Millidge - Predictive Coding]], [[Yang 2026 - Continual Learning Systematic Review]], [[Kirkpatrick 2017 - Elastic Weight Consolidation]], [[Chaudhry 2019 - A-GEM]].
- **[[E00.4 Compressed Latent Inference]]:** [[Assran 2023 - I-JEPA]], [[LeCun 2022 - Path Towards Autonomous Machine Intelligence]], [[Littman 2001 - Predictive State Representations]], [[Widrich & Ramsauer 2020 - Modern Hopfield Networks]], [[Rao & Millidge - Predictive Coding]], [[Salvatori 2023 - Predictive Coding Survey]], [[Dehghani 2019 - Universal Transformer]].
- **[[E00.5 Distribution Shift Continual Learning]]:** [[Dohare 2024 - Loss of Plasticity]], [[Yang 2026 - Continual Learning Systematic Review]], [[Kirkpatrick 2017 - Elastic Weight Consolidation]], [[Chaudhry 2019 - A-GEM]], [[Lopez-Paz, Buzzega & Zenke - GEM, DER++, SI]], [[Behrouz 2025 - Titans]] (plus `BL-01`/`BL-05` `H6` controls from [[Assran 2023 - I-JEPA]] & [[Littman 2001 - Predictive State Representations]]).
- **[[E00.6 Multi-Timescale State Evolution]]:** [[Behrouz 2025 - Nested Learning & Hope]], [[Ba 2016 - Fast Weights]], [[Zhang 2025 & Ororbia - LaCT, GLM-5.4 & CogNGen]].

See also [[Literature Synthesis MOC]] and [[Comparative Architecture Matrix]].
