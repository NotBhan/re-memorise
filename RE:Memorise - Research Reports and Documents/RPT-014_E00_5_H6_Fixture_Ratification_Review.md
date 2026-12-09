# `RPT-014`: `E00.5` `H6` Probe-Fixture Ratification Review & Owner Decision Packet

- **Document ID:** `RPT-014`
- **Date:** 2026-12-09 (`Day 002`, Working Session Day 3 Step 1)
- **Target Reviewed:** [`docs/specifications/e00_5_h6_probe_fixture_spec.md`](../docs/specifications/e00_5_h6_probe_fixture_spec.md)
- **Governance Status:** **PENDING OWNER RATIFICATION** (Nothing pre-frozen; Gate `#9` stays `Partial: Not Execution-Ready`; Gate `#12` stays `UNACCEPTED`; `P01` locked; `Implementation Scope: FROZEN`)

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
| **Single-Factor Floor (`P_1factor`)** | Under `y(u,v) = 4*f_w(u) + g_w(v)`, chance is `1/16 = 0.0625`, yet a non-compositional learner memorizing only `f_w(u)` achieves `1/4 = 0.25` without knowing `g_w(v)`. | Explicit single-factor sanity bar (`acc > 0.25` required alongside `BL-01`/`BL-05` margins + Latin-block uniform class balance). | Prevents single-factor partial predictors from claiming compositional generalization. |

### 2.2 Exposure Boundaries & State Isolation

- **Checkpoint Snapshot Protocol:** At each `t in {50, 200, 500, 1000, 2000}`, `T_shift` pauses and serializes `state_ckpt` verified against `bytes_persistent(t)`. Every individual probe query runs in a **freshly reloaded model instance** holding `(frozen_outer_weights, state_ckpt)` (`N_adapt = 0`).
- **Write Prevention Check:** P01 conformance tests must assert `max |persistent_state_out - state_ckpt| == 0` for `is_query == true`. Inter-probe adaptation across the `128` queries inside a checkpoint sweep is physically impossible when each query reloads from immutable `state_ckpt`.
- **Leakage Boundary:** `split_tag = "unseen_or_incomplete"` and `meta_tags.h6_regime` live exclusively inside `verifier_oracle` and output telemetry logs; `model_input` carries identical keys and uniform `S^15` `task_context_proj` structure across `P_seen`, `unseen_comb`, `novel_prim_struct`, and `novel_prim_ood`.

### 2.3 Checkpoint Probe Counts (`32 / 16 / 16 / 32 / 32`)

Every probe count traces deterministically to the world factorial design (`M_U = 8`, `M_V = 8`, `4 x 4 = 16` factor cells):
- `32` `unseen_comb`: full off-diagonal pass across `P_unseen` (`2` items per class across `16` classes).
- `16` `novel_prim_struct` & `16` `novel_prim_ood`: `1` item per `(a, b) in {0..3}^2` factor cell.
- `32` `incomplete_seen` & `32` `incomplete_unseen`: full sweeps of `P_seen` and `P_unseen`, split evenly (`16` at `rho_mask = 0.25`, `16` at `rho_mask = 0.50`).
- **Total Forward Queries:** `128` read-only queries per checkpoint (`640` across 5 checkpoints, `768` including `t = 0` sanity baseline), adding zero backward updates under the `< 5 min/seed` CPU budget on `AMD Ryzen 7 5800H`.
- *Alternative Lighter Option:* Sampling half of `incomplete_*` (`16` + `16`, `8` per mask level) cuts per-checkpoint probes to `96`, still covering all `16` classes once per sub-regime. Both options await owner selection.

### 2.4 `ADR-007` Calibration Derivation Check (`gamma_MPME^H6`)

Comparing `e00_5_h6_probe_fixture_spec.md §5.2` directly against frozen [`p00_metric_operationalization.md §1`](../docs/specifications/p00_metric_operationalization.md#L13-L16) (`ADR-007`):

$$\text{Threshold}_{\text{ADR-007}} = \max\!\Big(k_\alpha\,\frac{\hat{\sigma}_{\text{null}}}{\sqrt{N_{\text{seeds}}}},\; \gamma_{\text{MPME}}\cdot(\hat{\mu}_{\text{oracle}} - \hat{\mu}_{\text{null}})\Big)$$

1. **Variance Denominator Check (`N_seeds` vs. `N_unit`):** Initial draft §5.2 wrote `sqrt(N_unit)` while citing "world-level evaluation units." Under `ADR-007`, if `hat_sigma_ctrl(r)` is the sample standard deviation across the `5` pilot seed accuracies (`seeds 0-4`, each averaging across `25` pilot worlds `100-124`), the exact matching denominator is `sqrt(N_seeds) = sqrt(5)` (whereas using cross-world standard deviation over `25` worlds would match a world-level effective `N_eff`, provided correlations from shared outer weights and sequential streams are respected). `N_eff` must match how `hat_sigma_ctrl` is computed; **never** divide cross-seed standard deviation by `sqrt(25)`.
2. **Numeric Floor Comparison Across Candidate $\gamma_{\text{MPME}}^{H6}$ Values:** Assuming chance null mean $\hat{\mu}_{\text{ctrl}} = 1/16 = 0.0625$ and clean nearest-prototype oracle $\hat{\mu}_{\text{oracle}} = 1.0$ (span $= 0.9375$), and recalling that single-factor memorization yields `P_1factor = 0.25`:

| Candidate $\gamma_{\text{MPME}}^{H6}$ | Implied Margin $\delta_{H6}$ | Minimum Passing Accuracy | Relation to Single-Factor Floor (`25.0%`) | Frozen Peer Analog (`ADR-009`) |
| :---: | :---: | :---: | :--- | :--- |
| **`0.25`** | `0.2344` | **`29.69%`** | Only `+4.69` pts above non-compositional single-factor guessing | Matches `E00.1` (`H1`) & `E00.3` (`H5`) `0.25` |
| **`0.35`** | `0.3281` | **`39.06%`** | Clears `25%` single-factor floor by `+14.06` pts | Stricter midpoint candidate |
| **`0.50`** | `0.4688` | **`53.13%`** | Clears half the null-to-oracle span (`> 2x` single-factor floor) | Strong compositional margin above `25%` |

*(No numeric $\gamma_{\text{MPME}}^{H6}$ is ratified here. Pilot runs must also verify $k_\alpha \hat{\sigma}_{\text{ctrl}} / \sqrt{N_{\text{eff}}}$ on `seeds 0-4`.)*

---

## 3. Explicit Owner Decision Packet (Action Required for Ratification)

Please confirm your decision on each unratified item below (none are pre-frozen):

1. **Four-Regime Specification (`e00_5_h6_probe_fixture_spec.md` §1–§4):**
   - *Option 1A (Approve Draft Spec With Fixes):* Accept the updated 4-regime definitions (`unseen_comb`, `novel_prim_struct` using unused `8d` signal complement `W_sig \ span(U_w)`, `novel_prim_ood` calibration-only control with `T_shift` spanning full `Q_A`/`Q_B`, `incomplete_seen`/`incomplete_unseen` at `margin >= 0.15`, and `shift` excluded from `H6`).
   - *Option 1B (Modify):* Request using intra-class convex interpolation `(u_{a,0}+u_{a,1})/sqrt(2)` instead of orthogonal nuisance noise for `novel_prim_struct`, or adjust masking fractions (`rho_mask`).
2. **Checkpoint Probe Counts:**
   - *Option 2A (`32 / 16 / 16 / 32 / 32 = 128` queries/checkpoint):* Full coverage of every `P_seen` and `P_unseen` pair at every checkpoint.
   - *Option 2B (`32 / 16 / 16 / 16 / 16 = 96` queries/checkpoint):* Half-sample `incomplete_*` evenly stratified across `16` classes and `{0.25, 0.50}` masks.
3. **$\gamma_{\text{MPME}}^{H6}$ Calibration Fraction & `N_eff` Rule:**
   - Choose **`0.25`** (`29.7%` min accuracy, paired with mandatory `acc > 0.25` single-factor gate), **`0.35`** (`39.1%`), or **`0.50`** (`53.1%`), and confirm **`N_eff = N_seeds = 5`** on seed-level means per `ADR-007` Eq. 1.
4. **Governance Posture After Decision:**
   - Even if Decisions 1–3 are approved, **`P00` Gate `#12` stays UNACCEPTED**, **`P01` stays LOCKED**, and **`Implementation Scope: FROZEN`** until Step 2 (`E00.3 N_nov` analysis) and Step 3 (`RPT-008` substance audit) finish.
