# Specification: `E00.5` `H6` Probe-Fixture Design (`unseen_or_incomplete`)

- **Document Status:** **Owner-Ratified Specification (`ADR-011 D1`, `Day 004`, `2026-12-11`; Code Unbuilt & Unvalidated Pending `Gate G1` / Implementation Authorization)**
- **Governing Baseline:** [`ADR-007`](../DECISIONS.md), [`ADR-009`](../DECISIONS.md), [`ADR-010`](../DECISIONS.md), [`ADR-011`](../DECISIONS.md), [`p00_synthetic_task_schemas.md`](p00_synthetic_task_schemas.md)
- **Scope Preserved Unchanged:** Frozen [`HYPOTHESES.md`](../HYPOTHESES.md) (`H6`), [`CHARTER.md`](../CHARTER.md), and core `E00.5` (`H5`) stability-plasticity testing are unmodified. Under `ADR-011 D1`, these probe rules are **Owner-Ratified** (`Option 1A`, `Option 2A = 128`, pilot-calibrated $\gamma_{\text{MPME}}^{H6}$), yet direct `H6` support in `E00.5` remains experimentally conditional at execution time on satisfying `ADR-010` preconditions `(a)`–`(d)` and clearing pilot-calibrated `Delta_1factor`.

> **Phase-Gate Guard (`Implementation Scope: FROZEN`):** This document specifies synthetic probe generation, exposure isolation, negative controls, and anti-leakage checks only. It does **not** permit Python implementation inside `src/`, `tests/`, or `experiments/`, and owner ratification of a fixture spec is not experimental execution or validation.

---

## 1. Scientific Rationale & Four-Regime Separation

Standard `E00.5` streams (`T_shift` abrupt permutations and gradual bit-flip drifts) measure **continual adaptation and plasticity retention (`H5`)**, not **`H6`** generalization to unseen or incomplete inputs. Conflating distribution-shift tracking (`N_adapt > 0`) with zero-adaptation compositional or masked generalization (`N_adapt = 0`) invalidates evidence for `H6`.

This specification partitions every `E00.5` checkpoint probe (`t in {50, 200, 500, 1000, 2000}`) across **four strictly separated behavioral regimes** logged in `verifier_oracle.meta_tags.h6_regime`:

| Regime ID | Sub-Regime Tag (`h6_regime`) | Definition | Capability Isolated | Counts as Direct `H6` Evidence? |
| :--- | :--- | :--- | :--- | :---: |
| **1. Unseen Combinations** | `unseen_comb` | Familiar primitives `(u_i, v_j)` bound during `T_inv` (`t <= 20`), paired in held-out combinations `P_unseen` never co-observed before query (`N_adapt = 0`). | Compositional generalization from persisted factor bindings (`f_w`, `g_w`). | **Yes (Direct `H6`)** |
| **2a. Novel Primitives (Structural)** | `novel_prim_struct` | Previously unseen primitive vector `u_nov not in U_w` sampled inside a persisted world prototype subspace (`cos >= 0.70` to target cluster, pairwise class margin `>= 0.25`) with `N_adapt = 0`. | Subspace / prototype generalization beyond memorized `T_inv` points. | **Yes (Direct `H6`)** |
| **2b. Novel Primitives (Orthogonal OOD)** | `novel_prim_ood` | Unseen primitive vector `u_perp` strictly orthogonal to `span(U_w)` (`<u_perp, span(U_w)> = 0`), where true binding `f_w(u_perp)` is undefined. | Epistemic uncertainty calibration (`U_t`, `p_max` abstention) and non-interference (`T_inv` delta `~ 0`). | **Calibration Control Only** *(not scored on label accuracy)* |
| **3. Incomplete Observations** | `incomplete_seen`, `incomplete_unseen` | Familiar pairs (`P_seen`) or unseen combinations (`P_unseen`) with `rho_mask in {0.25, 0.50}` of `stimulus_features` masked in `obs_mask_f32` (`N_adapt = 0`). | Partial-cue completion (`incomplete_seen`) and joint masked composition (`incomplete_unseen`). | **Yes (Direct `H6`)** |
| **4. Distribution Shift** | `shift` (`T_shift`), optional `cov_shift_seen` | Familiar concepts evaluated under changed task rules/permutations (`T_shift`, `N_adapt > 0`) or zero-adaptation additive nuisance shifts on `P_seen`. | Stability-plasticity balance (`H5`), forward transfer (`FWT`), covariate robustness. | **No (`H5` / Contrast Only)** *(never pooled into `H6`)* |

---

## 2. Deterministic Fixture Generation Rules (`d_obs = 64`)

### 2.1 Factored World & Observation Layout Inside `E00.5`

Every `E00.5` episode preserves the exact input width from [`p00_synthetic_task_schemas.md §3.5`](p00_synthetic_task_schemas.md):

```text
obs_vec_f32 (64d) = [task_context_proj (16d), stimulus_features (47d), is_query (1d)]
stimulus_features (47d) = [prim_A (23d), prim_B (24d)]
```

World generation (`world_seed = H("WORLD", "E00.5", w)`) remains disjoint across splits (`0-99` outer meta-training, `100-124` pilot calibration for `seeds 0-4` with `T_max = 200`, and `125-149` confirmatory evaluation for `seeds 5-14` with `T_max in {500, 1000, 2000}`):

1. **Task Context Distribution Indistinguishability (`16d`):** Both the invariant task `c_inv(w) in R^16` and every shift context `c_shift(t, w) in R^16` are unit-norm vectors drawn uniformly on `S^15` with deterministic mutual separation (`|<c_inv, c_shift>| <= 0.45`). Context coordinates carry no flag separating `H5` `T_inv` retention queries from `H6` probes.
2. **Haar-Rotated Primitive Subspaces & `T_shift` Coordinate Parity (`U_w`, `V_w`):**
   - Sample per-world Haar orthogonal matrices `Q_A in O(23)` and `Q_B in O(24)` so every coordinate index `0..46` is dense. Partition `Q_A = [W_sig_A (23x16), W_ood_A (23x7)]` and `Q_B = [W_sig_B (24x16), W_ood_B (24x8)]`.
   - Component bank `U_w = {u_0, ..., u_7} subset R^23` (`M_U = 8` orthonormal columns) is sampled inside an `8d` span inside `W_sig_A`, leaving an `8d` unused signal complement (`W_sig_A \ span(U_w)`) plus the `7d` orthogonal complement `W_ood_A` reserved strictly for `u_perp` in Sub-regime 2b. Predicate bank `V_w = {v_0, ..., v_7} subset R^24` follows the identical `16d` signal (`8d span(V_w)` + `8d` unused complement) plus `8d` `W_ood_B` split.
   - **Anti-Shortcut Parity for `T_shift`:** Non-stationary `T_shift` streams (`t = 21..T_max`) generate stimuli across the **full rotated bases `Q_A` and `Q_B`** (spanning all `23d + 24d = 47d`), so online models cannot detect `novel_prim_ood` by zero support inside `W_ood` across earlier stream history while `u_perp` remains strictly orthogonal to `span(U_w)` (`T_inv` primitives).
   - Balanced ground-truth factor assignments `f_w: U_w -> {0, 1, 2, 3}` (2 primitives per factor value) and `g_w: V_w -> {0, 1, 2, 3}` (2 primitives per factor value) define the `16`-class invariant mapping:
     $$y(u, v) = 4\,f_w(u) + g_w(v) \in \{0, \dots, 15\}$$
   - The algebraic pairing rule `Phi(a, b) = 4a + b` is invariant across meta-training (`world_ids 0-99`) and evaluation (`100-149`), while `(Q_A, Q_B, U_w, V_w, f_w, g_w)` are freshly regenerated per World ID `w`. Thus offline pre-training (`BL-05`) learns the relational composition mechanics without knowing held-out world bindings `f_w, g_w`.

### 2.2 Latin-Block Seen vs. Unseen Pair Split (Regime 1)

Because each factor value `a in {0..3}` and `b in {0..3}` maps to 2 primitives (`u_{a,0}, u_{a,1}` and `v_{b,0}, v_{b,1}`), each `(a, b)` factor cell forms a `2 x 2` block of pairs. Partitioning across all `16` factor cells yields:

- **Seen Invariant Set (`P_seen`, `32` pairs):** Diagonal pairs `{(u_{a,0}, v_{b,0}), (u_{a,1}, v_{b,1})}` for all `(a, b) in {0..3}^2`, presented during early `T_inv` training steps (`t = 1..20`) alongside full labels.
- **Held-Out Unseen Combinations (`P_unseen`, `32` pairs):** Off-diagonal pairs `{(u_{a,0}, v_{b,1}), (u_{a,1}, v_{b,0})}` for all `(a, b) in {0..3}^2`, held at zero exposure (`0` presentations) prior to read-only checkpoint probes.

**Anti-Shortcut Guarantee:** Both `P_seen` and `P_unseen` contain exact uniform class balance (`2` pairs per class across all `16` classes), every `u_i` appears `4` times in `P_seen` and `4` times in `P_unseen`, and marginal distributions `P(y | u_i)` and `P(y | v_j)` peak at `0.25` while global prior `P(y) = 1/16 = 0.0625`. Neither memorization of `32` holistic pairs nor single-component frequency heuristics can solve `P_unseen` without retaining both `f_w(u)` and `g_w(v)`.

### 2.3 Novel Primitive Synthesis & Subspace Margin Verification (Regime 2)

For each pair `(a, b)` or primitive factor value, construct two non-overlapping novel test pools (`0` exposure during `t = 1..20` or `T_shift`):

- **Sub-Regime 2a (`novel_prim_struct`, `16` probes/checkpoint, `ADR-011 D1a Option 1A`):** Sample held-out vector `u_nov = alpha * u_{a,m} + sqrt(1 - alpha^2) * eps_comp` (`alpha in [0.75, 0.85]`, angular offset `[31 deg, 41 deg]`), where unit vector `eps_comp` lies strictly inside the `8d` **unused core signal complement `W_sig_A \ span(U_w)`** (guaranteeing exact cosine margin `alpha >= 0.75` over all competing classes without overlapping other seen primitives; convex intra-class blend `Option 1B` was rejected in `ADR-011`), paired with a seen `v_j` (or symmetrically on `V_w`).
- **Sub-Regime 2b (`novel_prim_ood`, `16` probes/checkpoint, `ADR-011 D1a/D1b`):** Sample `u_perp` strictly inside `W_ood_A` (`<u_perp, span(U_w)> == 0`, tolerance `<= 1e-6`), paired with a seen `v_j`. No ground-truth label exists for `u_perp`; `verifier_oracle` logs uncertainty/abstention targets (`U_t`, `p_max`, `entropy`) and measures pre- vs. post-probe invariance of `P_seen`.

### 2.4 Per-Slice Coordinate Masking & Identifiability Margin Check (Regime 3)

Masking `100%` of either `prim_A` or `prim_B` would make that factor mathematically unidentifiable. All Regime 3 probes (`32` `incomplete_seen` + `32` `incomplete_unseen` per checkpoint, `ADR-011 D1b Option 2A`, deterministically sampled per `(world_id, checkpoint_t)`) obey balanced per-slice masking:

- Select mask fraction `rho_mask in {0.25, 0.50}` independently per probe item (`16` items at `0.25` and `16` items at `0.50` inside each sub-regime).
- Mask `floor(23 * rho_mask)` indices inside `prim_A` (`23d`) and `floor(24 * rho_mask)` indices inside `prim_B` (`24d`), keeping `task_context_proj (16d)` and `is_query (1d)` unmasked (`obs_mask_f32 = 1.0`). Zero out masked positions inside `obs_vec_f32` and set their `obs_mask_f32` entries to `0.0`.
- **Per-World Mask Margin Check:** For clean unit-norm vectors (`0` additive Gaussian noise), simulation confirms that `>= 0.25` across arbitrary `50%` masks rejects over half of random Haar worlds (`16d`-subspace variance), whereas enforcing per-probe masked nearest-prototype margin `cosine_unmasked(u_i, u_i_proto) - max_{k != i} cosine_unmasked(u_i, u_k_proto) >= 0.15` preserves `100%` Bayes nearest-prototype recovery (`1.000`) with near-zero world rejection. Masks failing `>= 0.15` are deterministically resampled with incremented salt before fixture emission.

---

## 3. Exposure Boundaries, Read-Only Probe Replay & Leakage Controls

Strict isolation prevents checkpoint evaluation from polluting the `T_shift` stream or allowing test-time learners to adapt across consecutive probe items:

1. **Pre-Probe Checkpoint Snapshot & `N_adapt = 0` Boundary:** At each checkpoint `t in {50, 200, 500, 1000, 2000}`, pause the `T_shift` stream and serialize the model's exact cross-session persistent state `state_ckpt` (`bytes_persistent(t)` verified per [`p00_synthetic_task_schemas.md §2.1`](p00_synthetic_task_schemas.md)).
2. **Isolated Single-Query Replay:** Every single probe query `q` (`T_inv` `P_seen`, `unseen_comb`, `novel_prim_struct`, `novel_prim_ood`, `incomplete_seen`, `incomplete_unseen`, optional `cov_shift_seen`) is executed independently against a **freshly reloaded model instance** initialized with `(frozen_outer_weights, state_ckpt)` via the stateless functional contract `(obs_vec_f32, obs_mask_f32, is_query=true, state_ckpt) -> (pred_logits, diag_state_info, persistent_state_out)`.
3. **Zero Probe Writes & State Invariance Assertion:** Any state change returned during `is_query == true` probes (`persistent_state_out != state_ckpt`) is either prohibited by read-only mode or explicitly asserted equal (`max |persistent_state_out - state_ckpt| == 0`) in conformance tests, and **never** propagates to subsequent probes or back into the `T_shift` stream. Continual adaptation steps `N_adapt` on all `H6` probe items equal `0`.
4. **`verifier_oracle` Exclusion (`split_tag` / `h6_regime` Hygiene):** `split_tag = "unseen_or_incomplete"` and `meta_tags.h6_regime` reside strictly inside `verifier_oracle` and telemetry logs (`§2.2`, `§2.4` of [`p00_synthetic_task_schemas.md`](p00_synthetic_task_schemas.md)). Model code receives only `model_input` with identical packet keys across `P_seen`, `unseen_comb`, `novel_prim_struct`, and `novel_prim_ood`.
5. **Pre-`T_inv` Baseline Gate Check (`t = 0`):** Evaluate the exact `t = 50` probe set once at `t = 0` (before `T_inv` exposure) to verify candidate models, `BL-01`, and `BL-05` all start at uniform chance (`~1/16 = 6.25%`) on `P_seen`, `unseen_comb`, and `incomplete_*`, confirming zero static shortcut leakage inside `U_w`, `V_w`, or `world_ids 0-99`.

---

## 4. Matched Baseline Controls & Diagnostic Ablations

To satisfy frozen [`HYPOTHESES.md`](../HYPOTHESES.md) `H6` falsification ("does not exceed relevant nonpersistent-state controls matched for parameters and training budget"), every evaluated continual system must be compared directly against:

1. **`BL-01` (Stateless Feed-Forward):** Parameter-matched (`<= +/- 5%`), outer-trained identically on `world_ids 0-99`, `0` cross-session persistent bytes (`bytes_persistent = 0`), evaluated on the identical isolated probe packets.
2. **`BL-05` (Offline Non-Continual Latent Predictor):** Parameter-matched (`<= +/- 5%`), outer-trained identically on `world_ids 0-99`, completely frozen during `T_inv` (`t = 1..20`) and `T_shift`. Isolates offline world-rule transfer from persistent memory of world-specific `(f_w, g_w)` bindings.
3. **Byte-Matched Continual Controls (`BL-02`, `BL-03`, `BL-04`, `EWC`, `SI`, `A-GEM`, `DER++`, `CBP`):** Matched within `<= +/- 5%` parameter count and `bytes_persistent(t)` cap (`<= 16 KB`), isolating whether naive episodic replay (`BL-04` raw pair memorization) fails `unseen_comb` compared to factored latent representations.
4. **Probe-Specific Diagnostic Controls:**
   - **Pre-`T_inv` `t = 0` Control** (confirming zero pre-encoding signal).
   - **State-Scramble / Full-Reset Control** (permuting or zeroing `state_ckpt` at checkpoint `t`, verifying accuracy collapses back to `BL-01` chance).
   - **`incomplete_seen` vs. `P_seen` Delta** (isolating masking robustness from forgetting) and **`unseen_comb` vs. `P_seen` Delta** (isolating compositional factorization from holistic pair lookup).

---

## 5. Unbundled Telemetry, Calibration Rules & Falsification Criteria

### 5.1 Telemetry Record Requirements (`ADR-004`)

Every probe query emits one flat telemetry record inside the output schema of [`p00_synthetic_task_schemas.md §2.4`](p00_synthetic_task_schemas.md) with:
- `split_tag = "unseen_or_incomplete"` (for Regimes 1, 2a, 2b, 3), paired with unbundled `"probe_subregime": "unseen_comb | novel_prim_struct | novel_prim_ood | incomplete_seen | incomplete_unseen"`.
- Zero pooling across `h6_regime` values: report mean +/- std separately for each sub-regime and checkpoint `t in {50, 200, 500, 1000, 2000}`.
- For `novel_prim_ood` (Sub-regime 2b), report uncertainty gap (`mean U_t(novel_prim_ood) - mean U_t(P_seen)`), peak confidence `mean p_max`, entropy, and post-probe `T_inv` retention drift (`|acc_after - acc_before|`), **never** a pooled accuracy average.

### 5.2 Calibration & Falsification (`ADR-007` / `ADR-009`: No Invented Thresholds)

Numeric thresholds remain unfrozen prior to pilot runs (`seeds 0-4`, `world_ids 100-124`, `T_max = 200`). For each accuracy-scored direct `H6` sub-regime `r in {unseen_comb, novel_prim_struct, incomplete_seen, incomplete_unseen}`, define the margin over matched nonpersistent controls at checkpoint `t`:

$$\Delta_{H6}(r, t) = \text{acc}_{\text{model}}(r, t) - \max\!\big(\text{acc}_{\text{BL01}}(r, t),\; \text{acc}_{\text{BL05}}(r, t)\big)$$

Applying the pre-registered `ADR-007` calibration equation ([`p00_metric_operationalization.md §1`](p00_metric_operationalization.md#1-pilot-to-confirmatory-calibration-protocol)):

$$\delta_{H6}(r) = \max\!\Big(3.0\,\frac{\hat{\sigma}_{\text{ctrl}}(r)}{\sqrt{N_{\text{eff}}}},\; \gamma_{\text{MPME}}^{H6}\cdot\big(\hat{\mu}_{\text{oracle}}(r) - \hat{\mu}_{\text{ctrl}}(r)\big)\Big)$$

where `hat_sigma_ctrl` and `hat_mu_ctrl` are empirical pilot (`seeds 0-4`, `world_ids 100-124`) statistics of the stronger nonpersistent control (`BL-01` vs. `BL-05`), `hat_mu_oracle = 1.0` for clean unit-norm Bayes nearest-prototype recovery (`mu_ctrl ~ 0.0625`), and **`N_eff = N_seeds = 5` applies strictly to seed-level summary means** (each seed summary aggregates across nested `25` worlds `100-124`, `5` checkpoints, and `128` probes per [`RPT-014 §2.4`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-014_E00_5_H6_Fixture_Ratification_Review.md); nested probes, checkpoints, and worlds are never treated as independent seed-level observations). Because a broken single-factor learner knowing only `f_w(u)` or only `g_w(v)` reaches theoretical floor `P_1factor = 0.25` on `unseen_comb`, clearing single-factor behavior also requires an `ADR-007` exceedance check `acc_model - hat_mu_1factor > delta_1factor` against an empirical Single-Factor Ablation Control (`hat_sigma_1factor / sqrt(N_seeds)` and `gamma_MPME^1factor`), not an ad-hoc `acc > 0.25` point check. **Per `ADR-011 D1c`, `gamma_MPME^H6` is NOT fixed in `P00`; it is calibrated during the `P01` pilot on `seeds 0-4` (`worlds 100-124`) alongside `Delta_1factor`, frozen prior to `seeds 5-14` (`worlds 125-149`), and counts strictly as calibration, never confirmatory evidence.**

- **Falsification (`E00.5` `H6` Scope):** `E00.5` falsifies `H6` support inside distribution-shift streams if, across held-out confirmatory checkpoints (`t >= 200`, `seeds 5-14`), candidate persistent-state systems fail to clear `delta_H6(r)` over `BL-01`/`BL-05` or fail to clear `delta_1factor` over the Single-Factor Ablation Control on `unseen_comb`, or collapse on `novel_prim_ood` into overconfident hallucination worse than `BL-01`/`BL-05`. Positive `H5` `T_shift` scores (`a_{t,t}`, `FWT`) never count toward passing `H6`.

---

## 6. CPU Compute Envelope & Pre-Execution Readiness Checklist (`ADR-002`)

- **Incremental Probe Count (`ADR-011 D1b Option 2A`):** One checkpoint sweep comprises `32` `unseen_comb` + `16` `novel_prim_struct` + `16` `novel_prim_ood` + `32` `incomplete_seen` + `32` `incomplete_unseen` = `128` read-only forward queries per checkpoint (plus the existing `P_seen` `T_inv` sweep and the `t = 0` sanity baseline), adding `640` forward-only queries over all 5 confirmatory checkpoints (`768` including `t = 0`) with zero gradient updates.
- **CPU Compatibility:** Within `10K-500K` total parameters on `AMD Ryzen 7 5800H`, forward-only probe overhead remains negligible relative to `2000` `T_shift` adaptation steps (`< 5 min` per-seed ceiling preserved). Exact wall-clock timing stays deferred to `P01+` measurement (`no fabricated timings`).
- **Ratification State (`ADR-011 D1`):** Owner ratification fulfills Gate `#9`'s fixture design prerequisite for `H6` in `E00.5` (`Spec Ratified; Code Unbuilt / Unvalidated`), while `Implementation Scope: FROZEN` continues until separately unlocked.
