---
title: RE:Memorise — Living Research Command Center
date: 2026-12-08
tags:
  - moc
  - phase/p00
  - refined-engine
aliases:
  - RE:Memorise Home
  - Research Dashboard
status: active
phase: P00-Foundation
---

# RE:Memorise — Living Research Knowledge Graph

> [!abstract] Project Mission
> **RE:Memorise** (*Refined Engine*) investigates whether a neural computational system can continuously learn from observations, maintain persistent latent representations, and perform inference directly through internal state evolution—without depending on autoregressive token prediction as its primary computational substrate.

> [!warning] Active Phase Gate (`P00: Scientific Foundation`, Day 4 Spec Closure)
> **P00 Gate: UNACCEPTED (`HOLD` Recommended via `RPT-018` + `RPT-019` + `RPT-020`; `10 / 12` Criteria Closed/Spec-Verified) | P01: LOCKED | Implementation Scope: FROZEN (`ADR-000`):** Criteria `#4` (`RPT-019`) and `#8` (`RPT-020`) are closed in spec form with `0` `.py` files written. Complete critical owner decisions `D1`..`D3` (`RPT-014`, `RPT-015` `N_nov`/`A_w`, `#9` draft controls) & `D6` in `RPT-018` and [[P00 Completion Gate]] before `P01` unlocks; `src/` remains separately frozen even after `P01` transition.
> **200-Day Goal (`2026-12-07` → `2027-06-25`):** Cover **≥ 4 of 8 Research Questions** rigorously on CPU (`AMD Ryzen 7 5800H`, 14 GiB RAM). See [[200-Day Research Plan]].

---

## Core Architecture & Tripartite Thesis

```mermaid
flowchart LR
    Obs["Observations X_1:t"] --> Persist["1. State Persistence (z_t, M_t)"]
    Persist --> Adapt["2. Memory Adaptation (F_theta, G_phi)"]
    Adapt --> Persist
    Query["Query q_t"] --> Infer["3. Latent Inference H_psi"]
    Persist --> Infer
    Infer --> Out["Prediction / Decision y_hat_t"]

    class Persist internal-link;
    class Adapt internal-link;
    class Infer internal-link;
```

See [[Tripartite Mechanism Model]] and [[Mathematical Formulation]] for formal equations, and open [[RE-Memorise Architecture Map.canvas]] for the visual system map.

---

## Quick Navigation

### Governance & Strategy
- [[Research Charter]] · [[200-Day Research Plan]] · [[P00 Completion Gate]]
- ADRs: [[ADR-000 P00 Foundation Freeze]] · [[ADR-001 Dual Repo & Obsidian Workflow]] · [[ADR-002 CPU-First Experimental Discipline]] · [[ADR-003 Tripartite Mechanism Separation]] · [[ADR-004 Unbundled Evaluation Metrics]] · [[ADR-006 Three-Form Learning & RQ-09]] · [[ADR-007 Pilot-Calibrated Thresholds]] · [[ADR-008 Reconciliation & Scope Containment]] · [[ADR-009 Charter & Calibration Freeze]] · [[ADR-010 Day 001 Owner Decision Record]]

### Research Questions (`CRQ` & `RQ-01` – `RQ-08`, plus Deferred `RQ-09`)
- **Central Question:** [[CRQ - Persistent Non-Autoregressive Computation]]
- **Tier 1 (Core 200-Day Targets — ≥ 4/8 Covered):**
  - [[RQ-01 Persistent Latent State]] (`E00.1`, `H1`, `H6`)
  - [[RQ-02 Experience Incorporation]] (`E00.2`, `H2`)
  - [[RQ-04 Direct Latent Inference]] (`E00.4`, `H4`, `H6`)
  - [[RQ-05 Stability-Plasticity Balance]] (`E00.5`, `H5`, `H6` Conditional per [[ADR-010 Day 001 Owner Decision Record]])
- **Tier 2 (Active Stretch):**
  - [[RQ-03 Multi-Timescale Consolidation]] (`E00.6`, `H3`)
  - [[RQ-06 Uncertainty and Contradiction]] (`E00.3`, `H5` per [[ADR-010 Day 001 Owner Decision Record]])
- **Tier 3 (Cross-Cutting Synthesis):**
  - [[RQ-07 State vs Context Retrieval]]
  - [[RQ-08 Computational Trade-offs]]
- **Deferred (`ADR-008`):** [[RQ-09 Three-Form Learning Separation]] (subsumed into `RQ-02`, `RQ-03`, `RQ-05`)

### Hypotheses, Gaps & Concepts
- **Hypotheses:** [[H1 Cross-Session Persistence]] · [[H2 Sequential Update Without Replay]] · [[H3 Multi-Timescale Continual Advantage]] · [[H4 Non-Autoregressive Latent Inference]] · [[H5 Retention-Adaptation Balance]] · [[H6 Generalization to Unseen Incomplete Inputs]]
- **Research Gaps:** [[GAP-01 Persistent State Substrate]] · [[GAP-02 Unified Memory and Inference]] · [[GAP-03 Multi-Timescale State Evolution]] · [[GAP-04 State Plasticity]] · [[GAP-05 Predictive Information Sufficiency]]
- **Foundations:** [[Tripartite Mechanism Model]] · [[Mathematical Formulation]] · [[Conceptual Distinctions]] · [[Loss of Plasticity vs Catastrophic Forgetting]] · [[Predictive Sufficiency vs Reconstruction]]

### Literature & Experiments
- [[Literature Synthesis MOC]] · [[Paper-to-Component Provenance Map]] · [[Comparative Architecture Matrix]]
- [[E00 Experimental Suite Overview]] · [[Evaluation Metrics Framework]] · [[Baseline Families Control Matrix]]
- **Latest Journal:** [[2026-12-10 - Day 003 - Baseline Equation Audits and Operational Parity Spec]] (prev: [[2026-12-09 - Day 002 - E00.5 H6 Ratification Review and Provenance Map]])

---

## Live Interactive Trackers (Bases)

![[Research Questions Tracker.base]]

![[Hypotheses & Falsification Tracker.base]]
