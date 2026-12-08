# `E00.5` Protocol — Continual Learning Under Distribution Changes

> **Priority Note:** `E00.5` tests whether persistent memory systems maintain *both* **Retention** (`Yang et al., 2026`) and **Plasticity** (`Dohare et al., Nature 2024`) over extended non-stationary horizons (`RQ-05`).

1. **Research Objective:** Evaluate catastrophic forgetting and secular loss of plasticity simultaneously across long streams ($500$–$2000$ tasks) with abrupt and gradual distribution shifts.
2. **Hypothesis Mapping:** Tests **`H5`** (Retention–adaptation balance); **`H6`** (`Generalization`) is **`Conditional` per `ADR-010`** and requires all four preconditions: (a) explicit unseen combinations, structural novel primitives, or masked/incomplete cue probes (`obs_mask_f32`) bound to invariant rule $\mathcal{T}_{\text{inv}}$, (b) matched nonpersistent `BL-01`/`BL-05` controls on those probes, (c) zero `N_adapt` training exposure via isolated checkpoint-snapshot replay, and (d) isolated `unseen_or_incomplete` `ADR-004` telemetry reporting with sub-regime separation (never conflating `T_shift` with `H6`). See draft fixture specification [`e00_5_h6_probe_fixture_spec.md`](../../docs/specifications/e00_5_h6_probe_fixture_spec.md). Informs **`RQ-05`**, **`RQ-08`**.
3. **Synthetic Task Specification:**
   - **Stream Structure ($T_{\max} \in \{500, 1000, 2000\}$ tasks):**
     1. *Core Invariant Subset ($\mathcal{T}_{\text{inv}}$):* Fixed relational/classification rules introduced early ($t \le 20$) and probed periodically at $t \in \{50, 200, 500, 1000, 2000\}$ without re-training.
     2. *Non-Stationary Shifting Subset ($\mathcal{T}_{\text{shift}}$):* Abrupt permutation/rule shifts every $K_{\text{abrupt}}$ steps + gradual bit-flip regression (adapted from Dohare et al. 2024 slowly-changing regression).
4. **Data Generation Procedure:** Deterministic stream generator with reproducible shift schedule; target complexity exceeds learner width slightly (as in Dohare et al.) so continual tracking is genuinely required.
5. **Training & Evaluation Separation:** Hyperparameters and MPME thresholds calibrated on short pilot streams ($T=200$, `seeds 0–4`); confirmatory long-stream runs ($T \in \{500, 1000, 2000\}$, `seeds 5–14`) run untouched.
6. **Baselines:** `BL-02` (Standard online SGD/Adam), `EWC` (Kirkpatrick et al. 2017), `A-GEM` (Chaudhry et al. 2019 inside `BL-04`), `CBP` (Continual Backprop, Dohare et al. 2024), `BL-04` (Bounded Replay); plus parameter- and budget-matched `BL-01` and `BL-05` when running conditional `H6` probes (`e00_5_h6_probe_fixture_spec.md §4`).
7. **Negative Controls:**
   - **Frozen-Weights Control:** Freeze parameters after $t=20$ (maximizes retention on $\mathcal{T}_{\text{inv}}$, fails completely on $\mathcal{T}_{\text{shift}}$).
   - **Full-Reset Control:** Reinitialize learner on every shift (maximizes plasticity on $\mathcal{T}_{\text{shift}}$, zero retention on $\mathcal{T}_{\text{inv}}$).
   *(Validates that no candidate "cheats" by collapsing to either extreme!)*
8. **Random Seeds:** Pilot `seeds 0–4`; confirmatory `seeds 5–14`.
9. **Metrics:** Unbundled (`ADR-004`): Retention $R_T$, Forgetting Measure $F_T$, Backward Transfer $\text{BWT}$, Forward Transfer $\text{FWT}$, Plasticity Trajectory ($P_{\text{early}}, P_{\text{late}}, \Delta_{\text{plast}}$), Dead-Unit Fraction, Effective Feature Rank, Update Efficiency $\eta_{\text{upd}}$.
10. **Falsification Criteria:** `H5` is falsified if every candidate mechanism either (a) degrades late-stream plasticity $\Delta_{\text{plast}}$ like standard SGD/EWC, or (b) loses $\mathcal{T}_{\text{inv}}$ retention like `CBP`/Full-Reset.
11. **Reproducibility Requirements:** Full trajectory CSV/JSON logs at every checkpoint $t$, dead-unit diagnostics, seeds, and CPU timing manifests.
