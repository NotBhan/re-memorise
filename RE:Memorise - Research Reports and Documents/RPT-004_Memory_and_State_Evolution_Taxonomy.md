# `RPT-004`: Memory Architectures, State Dynamics & Multi-Timescale Consolidation Taxonomy

- **Document ID:** `RPT-004`
- **Work Package:** `P00.4`
- **Date:** 2026-12-07
- **Status:** Draft for P00 Review
- **Primary RQs:** `RQ-01`, `RQ-02`, `RQ-03`, `RQ-04`

---

## 1. Design Space Taxonomy

Synthesizing `docs/foundations/neural_memory.md`, `state_dynamics.md`, and `associative_memory.md`, candidate mechanisms for $(z_t, M_t)$ fall along five orthogonal architectural axes that `P00` keeps open prior to `E00` evidence:

### Axis 1: Memory Substrate Topology
- **Single Recurrent Vector ($z_t \in \mathbb{R}^d$):** E.g., GRU / Mamba hidden state. Minimal footprint, fast $O(d)$ updates, high risk of interference and capacity collapse over long lifespans.
- **Fast-Weight / Test-Time Neural Module ($\mathcal{M}_t$ weights):** E.g., Ba et al. (2016), Titans `LMM`. Stores nonlinear associations inside adaptable weight tensors; richer capacity than a single vector, yet vulnerable to interference without decay/forgetting ($\alpha_t$).
- **Multi-Rate Continuum Hierarchy ($M_t = \{m^{(1)}_t, \dots, m^{(K)}_t\}$):** E.g., Nested Learning / `Hope` CMS. Stratifies representations by update period $C^{(1)} < C^{(2)} < \dots < C^{(K)}$ (`RQ-03`).
- **Continuous Associative Attractor Field / Pattern Matrix ($\mathbf{X}_t$):** E.g., Modern Hopfield (`Ramsauer et al., 2020`). Supports exponential pattern capacity and iterative energy-minimizing retrieval, requiring explicit write/merge/eviction governance.

### Axis 2: Update Triggering Schedule (`RQ-02`)
- **Continuous Uniform Update:** Every input $x_t$ triggers $G_\phi$ (standard RNN/SSM). Wastes capacity and induces drift on uninformative observations.
- **Surprise-Modulated Update:** Step magnitude $\theta_t$ scales with momentary + momentum surprise (`Titans`), concentrating adaptation on unexpected inputs.
- **Event / Boundary Consolidation:** Fast state $z_t$ updates every step, while slow memory $m^{\text{slow}}_t$ updates only on session/episode boundaries or confidence thresholds.

### Axis 3: State Transition Determinism (`P00 Central Problem`)
- **Deterministic:** Simple, fast CPU execution, requires auxiliary metrics for uncertainty (`RQ-06`).
- **Probabilistic:** Tracks state mean + variance/precision explicitly (Bayesian filtering / variational state), naturally quantifying confidence vs. contradiction (`RQ-06`) at extra compute cost.
- **Hybrid:** Deterministic core trajectory paired with an uncertainty/energy head or latent stochastic perturbation (`z` in JEPA).

### Axis 4: Collapse & Saturation Safeguards (`RQ-01`, `RQ-05`)
- **Spectral / Contractive Decay:** Selective gating $\Delta(x_t)$ (Mamba) and adaptive weight decay $(1-\alpha_t)$ (Titans) prevent unbounded blow-up.
- **Anti-Collapse Regularization:** EMA target asymmetry (I-JEPA) or variance-covariance penalties (VICReg) prevent trivial constant latent collapse.
- **Plasticity Renewal:** Utility-tracked reinitialization (`Continual Backpropagation`, Dohare et al., 2024) prevents dead-unit accumulation over long horizons.

### Axis 5: Latent Inference Readout (`RQ-04`)
- **Single-Pass Projection:** Fast linear/MLP readout; often insufficient for multi-hop relational composition (`H4`).
- **Iterative Latent Refinement / Attractor Settling:** Repeated contraction $u^{(r+1)} = \mathcal{T}_\psi(u^{(r)}, M_t, q_t)$ (Hopfield energy minimization, predictive-coding settling, or recursive latent refinement) without emitting intermediate tokens.
