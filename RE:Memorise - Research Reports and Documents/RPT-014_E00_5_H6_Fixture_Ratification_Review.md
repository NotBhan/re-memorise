# `RPT-014`: `E00.5` `H6` Probe-Fixture Ratification Review & Owner Decision Packet

- **Document ID:** `RPT-014`
- **Date:** 2026-12-09 (`Day 002`, Working Session Day 3 Step 1; `ADR-011` owner rulings applied `2026-12-11` / `Day 004`)
- **Target Reviewed:** [`docs/specifications/e00_5_h6_probe_fixture_spec.md`](../docs/specifications/e00_5_h6_probe_fixture_spec.md)
- **Governance Status:** **OWNER-RATIFIED PER `ADR-011 D1` (`2026-12-11`)** (`Option 1A`, `Option 2A = 128`, `gamma_MPME^H6` unfixed and pilot-calibrated alongside `Delta_1factor` on `seeds 0-4` with `N_eff = 5`; **`Implementation Scope: FROZEN`**; calibration != confirmatory evidence).

---

## 1. Executive Review Summary

An audit of the draft `E00.5 H6` probe-fixture specification against [`ADR-007`](../docs/DECISIONS.md), [`ADR-009`](../docs/DECISIONS.md), [`ADR-010`](../docs/DECISIONS.md), frozen [`HYPOTHESES.md`](../docs/HYPOTHESES.md), [`p00_synthetic_task_schemas.md`](../docs/specifications/p00_synthetic_task_schemas.md), and numerical geometry checks found **four concrete specification flaws** in the initial draft and **three decisions that require explicit project-owner ratification** rather than agent self-approval.

All four mathematical defects have been corrected inside [`e00_5_h6_probe_fixture_spec.md`](../docs/specifications/e00_5_h6_probe_fixture_spec.md) while keeping the four regime boundaries, per-checkpoint counts, and $\gamma_{\text{MPME}}^{H6}$ **strictly unratified** for owner sign-off below.

---

## 2. Five-Axis Verification Audit & Mathematical Findings

### 2.1 Fixture Mathematics & Monte Carlo Geometry Check

| Aspect Audited | Initial Draft Problem Found | Corrected Rule (`e00_5_h6_probe_fixture_spec.md`) | Verified Geometry Evidence |
| :--- | :--- | :--- | :--- |
| **`T_shift` vs. `W_ood` Shortcut** | Draft left `T_shift` stimulus support in `R^47` unspecified; if `T_shift` stayed inside `16d+16d` `W_sig`, `u_perp` inside `7d+8d` `W_ood` could be trivially detected via nonzero energy in unused coordinates. | `T_shift` streams (`t = 21..T_max`) generate stimuli across full rotated Haar bases `Q_A in O(23)` and `Q_B in O(24)` (`47d`), while keeping `u_perp` orthogonal to `span(U_w)`. | Prevents out-of-support coordinate variance from leaking Sub-regime 2b. |
| **`novel_prim_struct` Subspace** | Draft left perturbation vector `eps_in_subspace` ambiguous (`span(U_w)` vs. `W_sig \ span(U_w)`). Random vectors inside `span(U_w)` at `alpha = 0.75` failed `>= 0.25` margin in `13 / 25` random worlds (`min = 0.138`). | Constrain `eps_comp` strictly to the `8d` unused core signal complement (`W_sig \ span(U_w)`) (or intra-class blend). | Deterministic `25 / 25` world pass rate with `min margin = 0.750` at `alpha = 0.75`. |
| **`50%` Mask Margin Threshold** | Requiring global worst-case margin `>= 0.25` across `200` arbitrary `50%` masks over `23d` / `24d` Haar bases rejected over half of worlds (`11 / 25`) even though Bayes nearest-prototype accuracy was `100%`. | Per-probe deterministic mask check with nearest-prototype cosine margin `>= 0.15` (and zero additive noise, `hat_mu_oracle = 1.0`). | Across `50` simulated Haar worlds (`200` masks/world): `50/50` (`23d`) and `49/50` (`24d`) pass `>= 0.15` with `min Bayes accuracy = 1.000`. |
| **Single-Factor Floor (`P_1factor`)** | Under `y(u,v) = 4*f_w(u) + g_w(v)`, chance is `1/16 = 0.0625`, yet a non-compositional learner memorizing only `f_w(u)` achieves `1/4 = 0.25` without knowing `g_w(v)`. | Distinguish theoretical single-factor ceiling (`0.25`), observed accuracy `acc_model(r, t)`, uncertainty around `acc_model`, and `ADR-007` exceedance against an empirical Single-Factor Ablation Control (`N_eff` aligned to `ADR-007`). | Prevents naive `acc > 0.25` comparisons from mistaking sampling fluctuation (e.g., `0.26`) for compositional learning. |

### 2.2 Exposure Boundaries & State Isolation

- **Checkpoint Snapshot Protocol:** At each `t in {50, 200, 500, 1000, 2000}`, `T_shift` pauses and serializes `state_ckpt` verified against `bytes_persistent(t)`. Every individual probe query runs in a **freshly reloaded model instance** holding `(frozen_outer_weights, state_ckpt)` (`N_adapt = 0`).
- **Write Prevention Check:** P01 conformance tests must assert `max |persistent_state_out - state_ckpt| == 0` for `is_query == true`. Inter-probe adaptation across the `128` queries inside a checkpoint sweep is physically impossible when each query reloads from immutable `state_ckpt`.
- **Leakage Boundary:** `split_tag = "unseen_or_incomplete"` and `meta_tags.h6_regime` live exclusively inside `verifier_oracle` and output telemetry logs; `model_input` carries identical keys and uniform `S^15` `task_context_proj` structure across `P_seen`, `unseen_comb`, `novel_prim_struct`, and `novel_prim_ood`.

### 2.3 Checkpoint Probe Counts (`128` vs. `96`: Coverage, Estimand & Cost)

Every probe count traces deterministically to the world factorial design (`M_U = 8`, `M_V = 8`, `4 x 4 = 16` factor cells):
- `32` `unseen_comb`: full off-diagonal pass across `P_unseen` (`2` items per class across `16` classes).
- `16` `novel_prim_struct` & `16` `novel_prim_ood`: `1` item per `(a, b) in {0..3}^2` factor cell.
- `32` `incomplete_seen` & `32` `incomplete_unseen`: full sweeps of `P_seen` and `P_unseen`, split evenly (`16` at `rho_mask = 0.25`, `16` at `rho_mask = 0.50`).
- **Total Forward Queries (`Option 2A = 128/ckpt`):** `128` read-only queries per checkpoint (`640` across 5 checkpoints, `768` including `t = 0` sanity baseline), adding zero backward updates under the `< 5 min/seed` CPU budget on `AMD Ryzen 7 5800H`.
- **Coverage vs. Subsampling (`128` vs. `96`):** Choosing `128` evaluates the **complete deterministic pair sets** `P_seen` and `P_unseen` under masking without pair-selection variance, preserving the exact full-partition estimand across every checkpoint. By contrast, **`Option 2B = 96/ckpt`** (`16` `incomplete_seen` + `16` `incomplete_unseen`, `8` per mask fraction) reduces forward query count by `25%` (`32` fewer queries per checkpoint) at the cost of subsampling one pair per class `(a, b)`, introducing mask-to-pair pairing variance into the partial-cue estimator. Subject to verifying checkpoint accounting alongside `E00.3` in the combined Gate `#9` review, `128` stays provisionally favored because its forward-only CPU cost is negligible while preserving exact partition coverage.

### 2.4 `ADR-007` Calibration Derivation Check (`0.25` Floor, Dependence Hierarchy & `gamma_MPME^H6`)

Comparing `e00_5_h6_probe_fixture_spec.md §5.2` directly against frozen [`p00_metric_operationalization.md §1`](../docs/specifications/p00_metric_operationalization.md#L13-L16) (`ADR-007`):

$$\text{Threshold}_{\text{ADR-007}} = \max\!\Big(k_\alpha\,\frac{\hat{\sigma}_{\text{null}}}{\sqrt{N_{\text{seeds}}}},\; \gamma_{\text{MPME}}\cdot(\hat{\mu}_{\text{oracle}} - \hat{\mu}_{\text{null}})\Big)$$

1. **Dependence Hierarchy (`Seed -> World -> Checkpoint -> Probe`) and Exact Scope of `N_eff`:**
   Experimental observations in `E00.5` follow a four-level nested hierarchy:
   - **Seeds (`0-4` pilot = `5`, `5-14` confirmatory = `10`):** Independent initialization/order replications sharing outer-trained $(\theta, \phi, \psi)$ architectures.
   - **Worlds (`100-124` pilot = `25`, `125-149` confirmatory = `25`):** Nested evaluations within a seed that share the same outer parameters $(\theta, \phi, \psi)$ and candidate state dynamics.
   - **Checkpoints (`t in {50, 200, 500, 1000, 2000}`):** Repeated temporal probes along the **same** continual trajectory `state_ckpt(t)`.
   - **Probe items (`128` queries per checkpoint):** Repeated queries sharing the **same** world codebook `(U_w, V_w)` and snapshot `state_ckpt(t)`.
   **Precise Scope of `N_eff = N_seeds = 5`:** Because checkpoints and probes within worlds, and worlds within a run, exhibit within-cluster correlation, pooling across `5 x 25 x 5 x 128` would severely overstate effective sample size. Under `ADR-007 §1`, **`N_eff = N_seeds = 5` applies strictly when `hat_sigma_ctrl(r)` is the sample standard deviation of the `5` seed-level summary scores** (each seed summary computed first by averaging across its `25` pilot worlds at fixed checkpoint `t` or pre-registered checkpoint subset). By contrast, any world-clustered estimator over the `25` worlds must explicitly account for within-world correlation and must **never** divide cross-seed standard deviation by `sqrt(25)`.
2. **Uncertainty Treatment Around the `0.25` Single-Factor Floor (Without Invented Thresholds):**
   An observed accuracy of `0.26` lies inside finite sampling noise around `0.25`. Instead of comparing raw point estimates against a hard `0.25` scalar cutoff or inventing an arbitrary p-value, apply `ADR-007`'s pre-registered two-term rule against a matched **Single-Factor Ablation Control** (`mu_1factor ~ 0.25`, obtained by masking `prim_B` / scrambling `g_w` on identical pilot runs):
   $$\Delta_{\text{1factor}}(r, t) = \text{acc}_{\text{model}}(r, t) - \hat{\mu}_{\text{1factor}}(r, t) > \max\!\Big(k_\alpha\,\frac{\hat{\sigma}_{\text{1factor}}(r, t)}{\sqrt{N_{\text{seeds}}}},\; \gamma_{\text{MPME}}^{\text{1factor}}\cdot(\hat{\mu}_{\text{oracle}} - \hat{\mu}_{\text{1factor}})\Big)$$
   where `hat_mu_1factor` and `hat_sigma_1factor` are seed-level pilot `seeds 0-4` statistics of the single-factor control, distinguishing theoretical floor (`0.25`), observed accuracy, empirical uncertainty (`sigma_1factor / sqrt(N_seeds)`), and the required separation margin under `ADR-007`.
3. **Numeric Floor Comparison Across Candidate $\gamma_{\text{MPME}}^{H6}$ Values:** Assuming chance null mean $\hat{\mu}_{\text{ctrl}} = 1/16 = 0.0625$ and clean nearest-prototype oracle $\hat{\mu}_{\text{oracle}} = 1.0$ (span $= 0.9375$):

| Candidate $\gamma_{\text{MPME}}^{H6}$ | Implied Margin $\delta_{H6}$ | Minimum Passing Accuracy | Relation to Single-Factor Floor (`25.0%`) | Frozen Peer Analog (`ADR-009`) |
| :---: | :---: | :---: | :--- | :--- |
| **`0.25`** | `0.2344` | **`29.69%`** | Only `+4.69` pts above non-compositional single-factor guessing | Matches `E00.1` (`H1`) & `E00.3` (`H5`) `0.25` |
| **`0.35`** | `0.3281` | **`39.06%`** | Clears `25%` single-factor floor by `+14.06` pts | Stricter midpoint candidate |
| **`0.50`** | `0.4688` | **`53.13%`** | Clears half the null-to-oracle span (`> 2x` single-factor floor) | Strong compositional margin above `25%` |

*(Per `ADR-011 D1c` [`2026-12-11`], **`gamma_MPME^H6` is NOT fixed in `P00`**. It is calibrated during the `P01` pilot on `seeds 0-4` / `worlds 100-124` alongside `Delta_1factor`, preserving `N_eff = N_seeds = 5` strictly for seed-level summary means before confirmatory `seeds 5-14`. Pilot calibration remains calibration, not confirmatory evidence.)*

---

## 3. Owner Decision Record (`ADR-011 D1` Applied `2026-12-11`)

The project owner ratified the following `D1` decisions inside [`ADR-011`](../docs/DECISIONS.md):

1. **Four-Regime Specification (`D1a` = `Option 1A`):** Approved four separated probe regimes retaining the unused core signal complement construction `W_sig \ span(U_w)` (`Option 1B` intra-class blend and `Option 1C` dropping `H6` rejected).
2. **Checkpoint Probe Counts (`D1b` = `Option 2A`):** Approved **`128`** deterministic read-only queries per checkpoint (`32 + 16 + 16 + 32 + 32`), rejecting `96` (`Option 2B`).
3. **$\gamma_{\text{MPME}}^{H6}$ Calibration & `N_eff` Rule (`D1c`):** Confirmed keeping numerical $\gamma_{\text{MPME}}^{H6}$ unfixed in `P00`; it will be calibrated during the `P01` pilot (`seeds 0-4`, `worlds 100-124`) alongside `Delta_1factor`, preserving **`N_eff = N_seeds = 5`** strictly for seed-level summaries (probes, checkpoints, and worlds are never treated as independent seed-level units).
4. **Governance Posture:** Ratifying [`e00_5_h6_probe_fixture_spec.md`](../docs/specifications/e00_5_h6_probe_fixture_spec.md) establishes `Owner-Ratified` specification readiness (not execution readiness or experimental validation). **`Implementation Scope: FROZEN`** remains strictly in force (`0` `.py` files in `src/`, `tests/`, `experiments/`).
