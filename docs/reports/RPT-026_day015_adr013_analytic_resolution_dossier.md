# `RPT-026`: Day 015 `ADR-013` §C/§E Analytic Resolution and Owner Decision Dossier

- **Report ID:** `RPT-026`
- **Date:** `2026-12-22` (Calendar Day `015` on `2026-12-07 = Day 000` clock; Working Session Day `11`)
- **Document Role:** Standalone scientific analysis and owner decision-support dossier only (not an accepted ADR, not an amendment to `ADR-013`, not a `P00` or `P01` specification edit, and not implementation authorization)
- **Active Engineering Baseline (Unchanged):** `P01 v1.2.1 — ERRATA RECONCILIATION` (`ADR-012` Renewed Owner Approval, `2026-12-16`, commit `7098eda`; historical `P01 v1.2` preserved at `f7966fb`)
- **Governing Checkpoint:** `main` at `dcbeee70c17d48eb49b4162ca9dc1040f92ec595` (`HEAD == origin/main`)
- **Governance Posture:** `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`); `docs/DECISIONS.md`, `P00` specs, `P01 v1.2.1`, `ADR-014`/`ADR-015` proposals, `docs/HYPOTHESES.md` (`+3/-0` unstaged), logs, and Obsidian Vault untouched.
- **Path Note:** Written in `docs/reports/` alongside `RPT-022` through `RPT-025` (placement consolidation against `RE:Memorise - Research Reports and Documents/` `RPT-000` through `RPT-021` remains open per `ADR-013 §F`, [`docs/DECISIONS.md:276`](../DECISIONS.md#L276)).
- **Status Labels Used:** `Analytically closed`, `Specification closed`, `Owner decision required`, `Compute-bound`, `Deferred`. A defensible recommendation is never treated as an owner ruling.

> **Non-Authorization Notice:** This report does **not** authorize software implementation, virtual-environment creation, package installation, synthetic generator coding, baseline construction, calibration sweeps, `Gate G1` execution, or reads of confirmatory `worlds 125-149`. It also does **not** modify `ADR-013`, frozen `P00` specifications, or active `P01 v1.2.1`.

---

## 1. Executive Summary

This dossier analyzes the six remaining analytic and specification-level items in `ADR-013 §C` and `§E` ([`docs/DECISIONS.md:252-270`](../DECISIONS.md#L252-L270)): `S3-D1`, `S3-D2`, `S3-D4`, `S4-D2`, `E1a-D1`, and `E004-D1`. Each workstream separates frozen `P00` requirements, ratified `ADR-013` rulings, unaccepted `ADR-014`/`ADR-015` proposals, prior report analyses (`RPT-021` through `RPT-025`), and new derivations produced in this session.

| Workstream | Decision ID | Mathematical Status | Specification Status | Owner Decision Required? | Compute-Bound Dependencies |
| :---: | :---: | :--- | :--- | :---: | :--- |
| **A** | **`S3-D1`** | Under-specified (`factor -> target_class` map absent; `3` samples cannot identify `S_16`, arbitrary `f,g`, or unstratified `S_4 x S_4`) | **Not closed** (`K_sup=3, K_qry=1` remains provisional) | **Yes** (mapping family + support policy) | `2,400`-step CPU wall-clock vs. `< 5 min/seed` |
| **B** | **`S3-D2`** | Leakage properties established (query-only `0_7` avoids future-query and switch-boundary leakage) | Candidate rule complete (`QS-B` already ratified) | **Yes** (support-step `is_query=0` contents) | None |
| **C** | **`S3-D4`** | Period definitions and FLOP ratios established (`(1,30,150)` vs. `(3,30,150)` vs. `(3,60,300)` and `C_eq` confounds) | **Not closed** (depends on `S3-D1` `K_sup`) | **Yes** (`C^(l)` periods + `C_eq` definition) | Empirical rate sensitivity & wall-clock cost |
| **D** | **`S4-D2`** | Algebraic closure proved (`2/16` swap cannot live in `S_4 x S_4`; `S_16` is closed under swaps) | Abrupt rule ready for ruling; `(K_abrupt, K_grad)` open | **Yes** (`S_16` vs. `(f_t, g_t)` redraw) | Exact `(K_abrupt, K_grad)` (and `S4-D3` `N_adapt`) |
| **E** | **`E1a-D1`** | Convexity, separability divergence (`tau -> +inf`), binomial bin SE, and `M2` tie-break expectation established | Procedure ready; numerical bracket and `M` open | **Yes** (`[tau_min, tau_max]`, `M`, `tie_flag` scope) | Empirical `tau_b^*` fit & bin sparsity on pilot |
| **F** | **`E004-D1`** | Welch bounds, `kappa < 0.25` step minima (`17 / 65 / 257`), simple vs. multi-rel DAG counts, and `20d` Haar mask std (`+7.1%` to `+9.2%`) established | `E004-D2` already closed (`2,048` bits/step in `ADR-013`); `(E, R)` open | **Yes** (`(E, R)` + simple vs. rel-labeled DAG) | `E004-D3` `m_mask^{E00.4}` (`50 x 200` Haar check) |

No numerical constant is silently frozen in this report. `S3-D1` cannot be finalized without defining the `E00.6` mapping family; `S4-D2` `(K_abrupt, K_grad)`, `S4-D3` `N_adapt`, `E004-D3` `m_mask^{E00.4}`, and `E00.6` CPU timing stay compute-bound.

---

## 2. Verified Source Baseline

### 2.1 Starting-state verification (`2026-12-22`)

| Check | Verified Result |
| :--- | :--- |
| Branch | `main` |
| `HEAD` | `dcbeee70c17d48eb49b4162ca9dc1040f92ec595` |
| `origin/main` | `dcbeee70c17d48eb49b4162ca9dc1040f92ec595` (`HEAD == origin/main`) |
| `git status --short` | ` M docs/HYPOTHESES.md` only |
| `docs/HYPOTHESES.md` diff | Exact `+3/-0` unstaged (blank line + `>` formatting on lines `23, 27, 29`) |
| Staged files | `0` |
| `.py` files in `src/`, `tests/`, `experiments/` | `0` |

### 2.2 Exact authoritative source paths used

Three prompt path labels differ from the repository layout; actual verified paths are recorded below:

| Prompt Reference | Verified Repository Path | Authority Tier |
| :--- | :--- | :--- |
| `docs/p00_synthetic_task_schemas.md` | [`docs/specifications/p00_synthetic_task_schemas.md`](../specifications/p00_synthetic_task_schemas.md) | Frozen/Ratified `P00` (`ADR-011`) |
| `docs/p00_baseline_and_evaluation_spec.md` | [`docs/specifications/p00_baseline_and_evaluation_spec.md`](../specifications/p00_baseline_and_evaluation_spec.md) | Frozen/Ratified `P00` |
| `docs/p01_engineering_specification.md` | [`docs/specifications/p01_software_architecture_and_interface_spec.md`](../specifications/p01_software_architecture_and_interface_spec.md) | Active `P01 v1.2.1` (`ADR-012`) |
| `docs/CHARTER.md` | [`docs/CHARTER.md`](../CHARTER.md) | Frozen `v1.0` (`ADR-009`) |
| `docs/DECISIONS.md` | [`docs/DECISIONS.md`](../DECISIONS.md) | Ratified `ADR-000` through `ADR-013` |
| Additional specs read | [`p00_metric_operationalization.md`](../specifications/p00_metric_operationalization.md), [`p00_baseline_operational_parity_spec.md`](../specifications/p00_baseline_operational_parity_spec.md), [`e00_5_h6_probe_fixture_spec.md`](../specifications/e00_5_h6_probe_fixture_spec.md) | Frozen/Ratified `P00` (`ADR-009`, `ADR-011`) |
| Child protocols read | [`E00_2`](../../Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/E00_2_sequential_incorporation_protocol.md), [`E00_4`](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/E00_4_compressed_inference_protocol.md), [`E00_5`](../../Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/E00_5_distribution_shift_protocol.md), [`E00_6`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md) | Frozen/Ratified `P00` (`ADR-011`) |
| Unaccepted proposals read | [`ADR-014`](../proposals/ADR-014_p01_environment_verification_interface_reconciliation.md), [`ADR-015`](../proposals/ADR-015_wave1_implementation_proposal.md) | `PROPOSED` (not accepted) |
| Primary-source audit notes read | [`RPT-011`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-011_Deep_Reading_Verification_Titans_Hope_CL_PC.md), [`nested_learning_hope_2025.md`](../literature/papers/nested_learning_hope_2025.md), [`RPT-006`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-006_Research_Gaps_and_Experimental_Agenda.md) | Literature & `P00` reports |
| Prior dossiers read | [`RPT-021`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md), [`RPT-022`](RPT-022_scientific_decision_dossier.md), [`RPT-023`](RPT-023_scientific_resolution_analysis.md), [`RPT-024`](RPT-024_e1_identifiability_audit.md), [`RPT-025`](RPT-025_pre_ratification_technical_specification_packet.md) | Decision-support reports (not protocol amendments) |

*(Note: `docs/reports/RPT-023` was read through byte 46,080 covering `§§1-7.3` lines 1-300+, which contains all `S1`-`S4` and `E1` technical sections used here; `RPT-022` and `RPT-024` were read across `§§1-4` lines 1-120 for exact framing and assumption tables.)*

---

## 3. Governance and Scope

1. **Frozen/immutable material preserved untouched:** `ADR-000` through `ADR-013`, `CHARTER.md`, `RESEARCH_QUESTIONS.md`, `HYPOTHESES.md` (with its unstaged `+3/-0` diff), `p00_metric_operationalization.md`, `p00_synthetic_task_schemas.md`, `e00_5_h6_probe_fixture_spec.md`, `p00_baseline_operational_parity_spec.md`, `E00.1`-`E00.6` child protocols, and `P01 v1.2.1`.
2. **Evidence separation:** Every claim distinguishes `(a)` frozen `P00` specification text, `(b)` ratified `ADR-013` rulings, `(c)` unaccepted proposals (`ADR-014`/`ADR-015`), `(d)` prior analysis (`RPT-021` through `RPT-025`), and `(e)` closed-form derivations computed in this session.
3. **Implementation freeze:** Zero `.py` files created or edited, zero `uv`/virtual-env/package operations, zero model training or sweeps, zero simulations of synthetic worlds, zero confirmatory-world (`125-149`) access, and zero staging, committing, or pushing.

---

## 4. Workstream A: `S3-D1` (`E00.6` Factor-to-Target Mapping and Identifiability)

### 4.1 Exact generative structure recovered from frozen sources

From [`p00_synthetic_task_schemas.md §3.6:187-195`](../specifications/p00_synthetic_task_schemas.md#L187-L195), [`E00_6_multitimescale_protocol.md:5-18`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L5-L18), [`P01 §2.3:115`](../specifications/p01_software_architecture_and_interface_spec.md#L115), and ratified [`ADR-013 §A #6, §C`](../DECISIONS.md#L227-L253):

- **Defined in frozen `P00`:**
  - `T = 600` sequential episodes (`p00 §3.6:191`, `E00_6:5`).
  - Three orthogonal latent factor slices summing to `56d`: `[fast (20d); med (20d); slow (16d)]` (`20 + 20 + 16 = 56`, `p00 §3.6:192`, `E00_6:9`).
  - Time constants: `tau_fast = 1` ("Session-local ephemeral bindings changing every episode"), `tau_med = 20` ("Contingent context rules persisting for 20 episodes before shifting"; `30` blocks), `tau_slow = 600` ("Global invariant generative rules fixed across the entire run") (`E00_6:6-8`).
  - Per-world fixed `56 x 56` Haar-orthogonal mixing matrix `Q_mix` (`ADR-011 D3-6`, `P01 §2.3:115`: `float64 <= 1e-12`, `float32 <= 1e-5`), producing `mixed_obs_56d = Q_mix @ [z_fast; z_med; z_slow]`.
  - Observation layout (`d_obs = 64`): `[mixed_obs_56d (56d), query_selector (7d), is_query (1d)]` (`56 + 7 + 1 = 64`, `p00 §3.6:193`).
  - Output label: `target_class in {0..15}` (`4` bits nominal per label, `p00 §3.6:193`).
  - Known ground-truth Bayes ceiling `hat_mu_bayes_opt` referenced (`p00 §3.6:191`, `E00_6:9`), with no numerical value or noise level given.
- **Defined in ratified `ADR-013`:** Multi-step support-then-query episode structure; hard `session_boundary_before` at episode start only; `QS-B` `7`-way one-hot `query_selector`; verifier-only `band_set`; support-step `Hope-CMS` clock (`ADR-013 §A #6, §B #13`). `K_sup = 3, K_qry = 1` is **provisional only** (`ADR-013 §C:253`).
- **Missing from frozen `P00` and `ADR-013` (under-specification):**
  1. Exact target-generating map `g(z_fast, z_med, z_slow; theta_w, phi_t, psi_e) -> y in {0..15}`.
  2. Whether `z_fast`, `z_med`, `z_slow` are continuous covariates (features) or discrete codes embedded in `R^20`, `R^20`, `R^16`.
  3. Which mapping parameters are fixed globally across `worlds 0-99` and `100-149`, fixed per `world_id` (`tau = 600`), fixed per `20`-episode block (`tau = 20`), or redrawn per episode (`tau = 1`).
  4. Support-step distribution (whether support inputs share the same `(z_fast, z_med, z_slow)` or vary `z_fast` / `z_med` across the `K_sup` steps).
  5. Whether label noise exists (`hat_mu_bayes_opt < 1.0`) or `y` is deterministic (`hat_mu_bayes_opt = 1.0`).
  6. Whether `query_selector` exposes the band subset on support steps (`S3-D2`, Workstream B).

### 4.2 Formal identifiability model

For world $w$, episode $e \in \{1, \dots, 600\}$, and medium block $b = \lfloor (e-1)/20 \rfloor$:

- Latent factor vector: $\mathbf{z}_{e,j} = (\mathbf{z}_{e,j}^{(F)}, \mathbf{z}_{e,j}^{(M)}, \mathbf{z}_{e,j}^{(S)}) \in \mathbb{R}^{20} \times \mathbb{R}^{20} \times \mathbb{R}^{16}$ for step $j \in \{1, \dots, K_{\text{sup}} + K_{\text{qry}}\}$.
- Observation transform: $\mathbf{x}_{e,j} = Q_{\text{mix}}^{(w)} \mathbf{z}_{e,j} \in \mathbb{R}^{56}$ (with $Q_{\text{mix}}^{(w)} \in O(56)$ having $\dim SO(56) = 56 \times 55 / 2 = 1{,}540$ continuous degrees of freedom, fixed across all `600` episodes of world $w$).
- Support set: $\mathcal{D}_e^{\text{sup}} = \{(\mathbf{x}_{e,j}, \mathbf{s}_{e,j}, y_{e,j})\}_{j=1}^{K_{\text{sup}}}$ with `is_query = 0` and $y_{e,j} \in \{0, \dots, 15\}$.
- Query input: $(\mathbf{x}_{e,q}, \mathbf{s}_{e,q})$ with `is_query = 1`, unknown target $y_{e,q} = h_{\omega_e}(\mathbf{z}_{e,q}; \psi_w, \phi_b)$, where $\omega_e \in \Omega$ denotes the unknown ephemeral episode-local parameter (while $\psi_w$ is accumulated across `600` episodes and $\phi_b$ across `20`-episode blocks).
- **Prior assumption required for any cross-episode recovery:** `Q_mix^(w)` and slow rule $\psi_w$ remain constant across `e = 1..600`, and $\phi_b$ remains constant across `20` episodes, so only the episode-local ephemeral binding $\omega_e$ must be identified solely from $\mathcal{D}_e^{\text{sup}}$ (conditional on prior estimates of $Q_{\text{mix}}^{(w)}, \psi_w, \phi_b$).

Five mapping regimes show sharply different parameter counts and identifiability requirements:

| Case | Ephemeral Mapping Family $\Omega$ | Unknown DoF / Cardinality $|\Omega|$ | Information Lower Bound $\log_2 |\Omega|$ | Deterministic Worst-Case $K_{\text{sup}}$ | Identifiable at $K_{\text{sup}}=3$? |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **1** | Arbitrary permutation $\pi_e \in S_{16}$ over `16` classes | $16! \approx 2.092 \times 10^{13}$ | `44.2501` bits | `15` distinct labeled inputs (16th forced) | **No** (residual entropy $\ge 32.25$ bits) |
| **2a** | Arbitrary factorized pair $f,g: \{0..3\} \to \{0..3\}$, $y = 4f(a)+g(b)$ | $4^4 \times 4^4 = 65{,}536$ | `16.0` bits | `4` distinct $a$ and `4` distinct $b$ | **No** ($\ge 1$ value each of $a, b$ unseen; $\ge 16$ completions) |
| **2b** | Bijective factorized pair $f,g \in S_4$, $y = 4f(a)+g(b)$ | $(4!)^2 = 576$ | `9.1699` bits | `3` distinct $a$ **and** `3` distinct $b$ (4th forced) | **Conditional only** (fails on any collision; i.i.d. prob `0.1406`) |
| **3** | Known base rule + `4`-bit ephemeral offset ($y = (y_0(\mathbf{z}) + s_e) \bmod 16$ or $y_0 \oplus b_e$) | `16` | `4.0` bits | `1` labeled input (assuming $y_0$ known) | **Yes** (`3x` redundancy if $y_0$ known) |
| **4** | Unknown world-local linear readout $W \in \mathbb{R}^{16 \times 56}$ (or $W_F \in \mathbb{R}^{4 \times 20}$) | `896` (or `80`) floats | Unbounded continuous (finite precision) | `56` (or `20`) linearly independent inputs | **No** within 1 episode (`Q_mix` needs $\ge 56$ obs across episodes) |
| **5** | Query-conditioned: $\mathbf{x}_{e,q}$ reveals the same latent vector $\mathbf{z}^{(F)}$ bound to $y_{e,j}$ | Depends on prior on $\Omega$; `Q_mix` still constant per world | `0` new bits *only* if $\psi_w, \phi_b, Q_{\text{mix}}$ already known and $h$ is fixed | `0` if fixed rule; `1` if ephemeral scalar code | **Only if** `fast` is a directly observed key/value code under known $h$ |

### 4.3 Audit of the 12-bit argument

$$3 \log_2(16) = 12.0 \text{ bits}$$

1. **What `12` bits actually is:** It is a **nominal Shannon upper bound** on the information carried by three `16`-class support labels *given* fixed support inputs $(\mathbf{x}_{e,1}, \mathbf{x}_{e,2}, \mathbf{x}_{e,3})$. It is **not** a lower bound and **not** a proof of deterministic identifiability.
2. **Independence and collisions:** Under uniform i.i.d. sampling over `16` classes, the probability of a label collision inside `3` draws is $1 - \frac{16 \times 15 \times 14}{16^3} = 0.1797$ (`18.0%`). Over `4` discrete factor levels, the probability that `3` i.i.d. draws yield `3` distinct values is $\frac{4 \times 3 \times 2}{4^3} = 0.375$ (`62.5%` chance of collision), and the probability that *both* `a` and `b` show `3` distinct values simultaneously is $0.375^2 = 0.140625$ (`14.1%`).
3. **Shannon vs. deterministic gap (`Case 1` and `Case 2b`):** For $S_{16}$, even the Shannon lower bound requires $\lceil 44.2501 / 4 \rceil = 12$ examples, whereas worst-case deterministic identification needs `15` (and coupon-collector expected draws to observe all `16` classes is `54.09`). For $S_4 \times S_4$ (`9.17 < 12` bits), `12` nominal bits exceed `log2(576)` yet i.i.d. `K_sup = 3` fails `85.9%` of the time.
4. **Explicit counterexample (`Case 2a` and `Case 2b`):** Suppose $y = 4f(a) + g(b)$ with $a, b \in \{0,1,2,3\}$. Observe `K_sup = 3` support points: `((0,0) -> y_1)`, `((1,1) -> y_2)`, `((2,2) -> y_3)`. Under **Case 2a**, $f(3)$ and $g(3)$ are completely unconstrained, yielding $4 \times 4 = 16$ distinct valid labels on query `(3, 3)`. Even under **Case 2b** ($f, g \in S_4$), if one support point repeats `a = 0`, say `(0,0), (0,1), (1,2)`, then `a in {2, 3}` are both unseen, leaving `2! = 2` indistinguishable completions for `f(2)` and `f(3)`.
5. **Constructive example where `K_sup = 3` succeeds (`Case 3`, or stratified `Case 2b`):**
   - *Under a 3-band shift/keyed model (`Case 3`):* Let world $w$ fix base maps $f_0^{(S)}: \mathbb{R}^{16} \to \mathbb{Z}_{16}$ (`tau = 600`), block $b$ fix $f_b^{(M)}: \mathbb{R}^{20} \to \mathbb{Z}_{16}$ (`tau = 20`), and episode $e$ draw a single ephemeral `4`-bit offset $s_e \in \mathbb{Z}_{16}$ (`tau = 1`) with target $y_{e,j} = (f_0^{(S)}(\mathbf{z}^{(S)}) + f_b^{(M)}(\mathbf{z}^{(M)}) + s_e) \bmod 16$ (or `fast` acts as a directly observed `4`-bit code paired with $M$ and $S$ via a known global combiner). Once $f_0^{(S)}, f_b^{(M)}$ are learned across episodes, **1** deterministic support example fixes $s_e$ uniquely (`4` bits for `4` bits), and `K_sup = 3` provides `3x` redundancy (e.g., for denoising or verifying stability across varied `(M, S)` inputs). Note: a model must still genuinely retain `tau = 20` and `tau = 600` rules to achieve joint accuracy above `1/16`!
   - *Under Case 2b (`f, g in S_4`, 2-factor only):* Stratified sampling guaranteeing `3` distinct `a` and `3` distinct `b` determines `f(a*)` and `g(b*)` uniquely, **but** only covers 2 factors (`4 x 4`), leaving the 3rd band unspecified unless encoded as a `2`-bit/1-bit factor or block parameter.
6. **Query observation contribution:** Because $\mathbf{x}_{e,q} = Q_{\text{mix}}^{(w)} \mathbf{z}_{e,q}$ reveals the query's *input* factors (not its label), $\mathbf{x}_{e,q}$ supplies identifying information about $y_{e,q}$ **only** when the mapping from $\mathbf{z}_{e,q}$ to $y_{e,q}$ is already constrained by prior episodes (`Q_mix`, `slow`, `med`) and/or `D_e^sup` (`Case 3` or `Case 5`).

### 4.4 Alternatives comparison (`S3-D1`)

| Alt | Description | Identifiable? | Frozen `E00.6` Compat | Leakage Risk | Changes Scientific Meaning? | Needs Owner Amendment? | Analytically Closable? |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **A** | Keep `K_sup=3, K_qry=1`; define explicit low-DoF 3-band mapping (e.g., `Case 3`: `y = (h_S(z_S) + h_M(z_M) + s_F) mod 16` or stratified `Case 2b`) | **Yes** under `Case 3` (`K_sup=1` suffices deterministically; `3` adds redundancy) | High (preserves `tau=(1,20,600)`, `56d` `Q_mix`, `16` classes) | Low if `s_F` is unobserved in `obs_vec` and `Q_mix` hides slices | Minor (fixes the unstated mapping; keeps H3 multi-timescale test) | **Yes** (adds missing `E00.6` mapping rule) | **Yes** (CPU timing stays compute-bound) |
| **B** | Keep arbitrary `S_16` mapping; increase `K_sup >= 15` | **Yes** deterministically at `K_sup >= 15` distinct inputs | Medium (inflates steps to `>= 9,600`, `16x` single-step) | Low | High (turns episode into in-context codebook dump; stresses `< 5 min/seed`) | **Yes** | Partially (CPU cost compute-bound) |
| **C** | Preserve `K_sup=3`; rely on query-conditioned inference over `x_q` with no low-DoF mapping | **No** for arbitrary `S_16` or unlearned `W` | Low (contradicts `tau=1` ephemeral binding if `h` is fixed globally!) | High if `z_F` leaks target directly in a fixed global map | High (collapses `tau=1` to stateless readout if no support update needed!) | **Yes** | **No** |
| **D** | Constrained mapping family with bounded DoF `<= 12` bits + explicit stratified support sampling | **Yes** when `K_sup` covers every DoF deterministically (not i.i.d.) | High | Low | Low-Medium (must verify all `3` bands remain necessary!) | **Yes** | **Yes** |
| **E** | Declare `E00.6` mapping under-specified; keep `K_sup=3, K_qry=1` provisional and defer mapping | N/A (deferred) | Exact (no change) | None | None | No (blocks `ADR-014` `E00.6` closure) | No (blocks `S3-D4`) |

**Recommended direction (not ratified):** **Alternative A / D** (define an explicit low-DoF 3-band target mapping such that every band `F, M, S` contributes non-trivially to `y in {0..15}` and ephemeral `F` parameters require `<= 4` bits per episode, as in `Case 3`, keeping `tau_fast = 1` strictly unsolvable at `K_sup = 0` while deterministically identifiable at `K_sup = 3`, while keeping `2,400`-step CPU wall-clock `UNMEASURED`). **Do not finalize `K_sup=3, K_qry=1` until the owner selects a mapping family.**

**Unresolved dependencies:** Exact mapping formula `h(z_F, z_M, z_S)`, noise/Bayes ceiling `hat_mu_bayes_opt`, support-step input sampling distribution, and post-unlock `2,400`-step CPU wall-clock measurement.

---

## 5. Workstream B: `S3-D2` (Support-Step `query_selector (7d)`)

### 5.1 Ratified `QS-B` index table

`ADR-013 §B #13` ([`docs/DECISIONS.md:248-250`](../DECISIONS.md#L248-L250)) ratified **`QS-B`**: a `7`-way one-hot encoding of the `2^3 - 1 = 7` non-empty subsets of `{fast, med, slow}` occupying slots `56..62` of `obs_vec_f32 (64d)` (`p00 §3.6:193`), leaving `Q_mix` strictly on slots `0..55` and `is_query` on slot `63`:

| Vector (`query_selector[0..6]`) | Active Subset | `band_set` (`BE-B`, verifier-only) | Meaning on `is_query = 1` |
| :--- | :---: | :---: | :--- |
| `[0, 0, 0, 0, 0, 0, 0]` | Empty (support sentinel) | N/A (not a query) | Disallowed on `is_query = 1` (reserved for `is_query = 0` if Option 1 chosen) |
| `[1, 0, 0, 0, 0, 0, 0]` | `{fast}` | `("fast",)` | Query fast-band factor only |
| `[0, 1, 0, 0, 0, 0, 0]` | `{med}` | `("med",)` | Query medium-band factor only |
| `[0, 0, 1, 0, 0, 0, 0]` | `{slow}` | `("slow",)` | Query slow-band factor only |
| `[0, 0, 0, 1, 0, 0, 0]` | `{fast, med}` | `("fast", "med")` | Query combined fast + medium factors |
| `[0, 0, 0, 0, 1, 0, 0]` | `{fast, slow}` | `("fast", "slow")` | Query combined fast + slow factors |
| `[0, 0, 0, 0, 0, 1, 0]` | `{med, slow}` | `("med", "slow")` | Query combined medium + slow factors |
| `[0, 0, 0, 0, 0, 0, 1]` | `{fast, med, slow}` | `("fast", "med", "slow")` | Joint 3-band query (`E00_6:9`) |

*(Note: Ordering of indices `0..6` above is a proposed canonical enumeration matching `RPT-025 §7.2:211`; freeze exact index order in `ADR-014`.)*

### 5.2 Support-step (`is_query = 0`) semantics evaluation

| Interpretation (`is_query = 0`) | Future-Query Leakage? | Target Leakage? | Shortcut / Boundary Leak? | Same Encoding Rule Support & Query? | `E00.6` Purpose Compat | Interaction With `Q_mix` |
| :--- | :---: | :---: | :--- | :---: | :---: | :--- |
| **1. All zeros `0_7` (query-only selector)** | **No** | **No** | **No** (constant across all support steps) | Yes (one uniform rule: `0_7` iff `is_query=0`, one-hot iff `is_query=1`) | **High** (forces learner to bind all 3 bands from obs + feedback) | Independent (`QS-B` sits outside `Q_mix`) |
| **2. Current support example's target band subset** | No | No | **Conditional risk:** safe only if support subset schedule is uniform and uncorrelated with `tau=20` switches; **leaks switch boundary** if set to `{med}` only on switch episodes! | Yes (matches active label dependency) | Medium (only meaningful if support steps include single-band targets; redundant = `e_6` if all support is joint!) | Independent |
| **3. Episode's future query subset** | **Yes (direct leak)** | No | **Yes** (model ignores unqueried bands during support encoding, inflating effective `C_byte`) | Same vector, asymmetric information | **Violates** joint consolidation test (`E00_6:9`) | Independent |
| **4. Support-step task descriptor (e.g. phase/band-active tag)** | Possible if predicts query | No | **Yes** (risks telegraphing `tau=20` switch episodes or role) | Different semantics from query | Violates non-leaky observation principle (`p00 §2.2`) | Independent |
| **5. Independently sampled random selector** | No | No | No, **but** corrupts semantics (selector contradicts actual support label unless target depends on it) | Same alphabet, broken meaning | Low (confounds `H3` with spurious selector noise) | Independent |

**Effect of `Q_mix`:** `Q_mix` multiplies only the `56d` latent factor vector `[fast(20); med(20); slow(16)]` (`p00 §3.6:192-193`); slots `56..62` (`query_selector`) are unmixed. Therefore `QS-B` remains perfectly legible as an explicit question specification while still forcing the model to demix `56d` latent factors through `Q_mix` rather than coordinate slicing (`ADR-011 D3-6`).

**Recommended rule (not ratified):** **Option 1 (`0_7` on all `is_query = 0` support steps)** when all support examples use the joint 3-band rule, because it prevents future-query leakage, prevents `tau=20` switch-boundary leakage, and keeps `query_selector` semantics unambiguous. If `S3-D1` later introduces standalone single-band support examples, Option 2 becomes viable **only** with a uniform switch-independent sampling schedule.

**Open dependencies:** `S3-D1` (whether support examples are strictly joint or mix single-band subsets) and exact canonical index order `0..6` in `ADR-014`.

---

## 6. Workstream C: `S3-D4` (`Hope-CMS` `C^(l)` and Rate-Equalized `C_eq`)

### 6.1 Exact source definitions recovered

- **Primary literature (`Nested Learning / Hope`, `arXiv:2512.24695`, §7 Eqs. 70-74, via [`RPT-011 §2:26-30`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-011_Deep_Reading_Verification_Titans_Hope_CL_PC.md#L26-L30) and [`nested_learning_hope_2025.md:9-11`](../literature/papers/nested_learning_hope_2025.md#L9-L11)):**
  - `C^(l)` is a positive integer **update period (interval in clock ticks `i`)** for CMS block `l`, **not** an update count and **not** a learning rate.
  - Exact update rule:
    $$\boldsymbol{\theta}_{i+1}^{(f_\ell)} = \boldsymbol{\theta}_i^{(f_\ell)} - \begin{cases} \sum_{t=i-C^{(\ell)}}^{i} \eta_t^{(\ell)} f(\boldsymbol{\theta}_t^{(f_\ell)}; \bm{x}_t) & \text{if } i \equiv 0 \pmod{C^{(\ell)}} \\ 0 & \text{otherwise} \end{cases}$$
  - **Source notation caveat:** Writing $t = i - C^{(\ell)}$ to $i$ inclusively contains $C^{(\ell)} + 1$ terms (overlapping boundary tick); any implementation in `ADR-014`/`ADR-016` must explicitly specify non-overlapping `C^(l)`-step accumulation windows (`t = i - C^(l) + 1 .. i` for `1`-indexed `i`).
  - Original clock index `i` counts **sequence/token steps** in autoregressive language modeling (`760M/1.3B` FineWeb-Edu).
- **Frozen `P00` definitions:**
  - [`E00_6:12,14`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L12-L14): `Hope`-style CMS with `C^(1), C^(2), C^(3)` and Rate-Equalized Control `C^(1) = C^(2) = C^(3)` ("set all update frequencies/learning rates equal"). Clock unit not stated.
  - [`p00_baseline_operational_parity_spec.md §2.1:63`](../specifications/p00_baseline_operational_parity_spec.md#L63): `d_cms = 182`, `3` bottleneck bands (`182->64->182+LN`), `p_band = 23,906f` (`71,718f = 280.15 KiB`), `C = (1, 10, 50)` vs. `(1, 1, 1)`, amortized update FLOPs `105,468` (implying `f_single = 105,468 / 1.12 = 94,167.86` FLOPs/band-update, `3.9391 * p_band`).
  - [`timescale_separation_models.md:5-11`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/timescale_separation_models.md#L5-L11): conceptual ordering $C^{(1)} < C^{(2)} < C^{(3)}$ without numeric periods.
- **Ratified `ADR-013 §A #6` ([`docs/DECISIONS.md:227`](../DECISIONS.md#L227)):**
  - **Support-step clock equation:** Initialize $i = 0$ at run start. For each incoming step $s$ with `is_query == False` (support/adapt step), increment $i \leftarrow i + 1$ and trigger band $\ell \in \{1, 2, 3\}$ iff $i \equiv 0 \pmod{C^{(\ell)}}$ (using non-overlapping buffer since prior trigger of band $\ell$).
  - **Query-step freeze rule:** For each step with `is_query == True`, leave $i$ unchanged ($i \leftarrow i$) and perform zero gradient accumulation and zero CMS parameter writes (`0` update triggers, preserving `bundle_sha256` on read-only evaluation). Apply the identical clock rule to the Rate-Equalized control.
  - **Rejected:** Unscaled `C = (1, 10, 50)` on the support-step clock (`16.67`-ep slow period collapses below `tau_med = 20` ep).

### 6.2 Candidate comparison (`T = 600` episodes, provisional `K_sup = 3` -> `N_ticks = 1,800`)

Over `1`-indexed ticks $i \in \{1, \dots, 1800\}$, band $\ell$ executes $\lfloor 1800 / C^{(\ell)} \rfloor$ updates (note `0`-indexed `i = 0` adds 1 degenerate zero-history update unless skipped):

| Candidate `C = (C1, C2, C3)` | Updates `(F, M, S)` over `1,800` ticks | Effective Period (Episodes) | Alignment vs. `tau = (1, 20, 600)` | $\sum_\ell 1/C^{(\ell)}$ | Amort. FLOPs / Support Tick | Matched Uniform `C_eq_f` (`3/sum`) | `(1,1,1)` FLOP Ratio |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| **`(1, 10, 50)`** *(REJECTED, `ADR-013`)* | `(1800, 180, 36)` | `(0.33, 3.33, 16.67)` | Broken (`16.67 < 20`) | `1.1200` | `105,468.0` | `2.6786` | `2.68x` |
| **`(1, 30, 150)`** *(ep-count preserved)* | `(1800, 60, 12)` | `(0.33, 10.0, 50.0)` | Ordered; `M` updates `2x` per block; `S` `2.5x` slower than `tau_med` | `1.0400` | `97,934.6` | `2.8846` | `2.88x` |
| **`(3, 30, 150)`** | `(600, 60, 12)` | `(1.0, 10.0, 50.0)` | Fast = `1` ep; `M` = `2x`/block; `S` = `12` updates | `0.3733` | `35,156.0` | `8.0357` | `8.04x` |
| **`(3, 60, 300)`** | `(600, 30, 6)` | `(1.0, 20.0, 100.0)` | Fast = `1` ep; `M` = `1` block; `S` = `6` updates (`5x` slower than `M`) | `0.3533` | `33,272.6` | `8.4906` | `8.49x` |
| **`(1, 60, 1800)`** | `(1800, 30, 1)` | `(0.33, 20.0, 600.0)` | Slow updates **once** at tick `1800` (degenerate: unusable during eps `1..599`) | `1.0172` | `95,789.6` | `2.9492` | `2.95x` |
| **`(1, 1, 1)`** *(freq-matched Rate-Eq)* | `(1800, 1800, 1800)` | `(0.33, 0.33, 0.33)` | All bands at fast rate (**confounds update budget!**) | `3.0000` | `282,503.6` | `1.0000` | `1.00x` |
| **`(3, 3, 3)`** *(near-budget Rate-Eq for `(1,30,150)`)* | `(600, 600, 600)` | `(1.0, 1.0, 1.0)` | Matches `(1,30,150)` FLOPs within `-3.85%` (`1.00` vs `1.04`) | `1.0000` | `94,167.9` | `3.0000` | `3.00x` |

### 6.3 Rate-Equalized `C_eq` confound & selection methodology

1. **Critical compute confound:** Using `C_eq = (1, 1, 1)` against `(1, 30, 150)` gives the control **`2.88x` more band-update FLOPs** (`8.49x` against `(3, 60, 300)`), confounding timescale separation with total optimization budget and gradient-accumulation variance.
2. **Two valid `C_eq` constructions (owner policy choice):**
   - *Compute-matched uniform rate (`C_eq = (c, c, c)` closest to `3 / sum(1/C)`):* For `(1, 30, 150)`, `C_eq = (3, 3, 3)` matches amortized update FLOPs within `-3.85%` (`94,168` vs. `97,935` FLOPs/tick), isolating hierarchy at nearly equal compute. *(Exact integer compute parity holds whenever `C_1 < C_2 < C_3` has an integer harmonic mean `c = 3 / (1/C_1 + 1/C_2 + 1/C_3)`.)*
   - *Fast-rate-only `(1, 1, 1)` (unmatched compute):* Tests whether slower bands outperform giving all bands maximum update frequency (stricter upper-frequency ablation, *not* compute-matched; must be labeled as unmatched update FLOPs in `ADR-004` telemetry!).
   - *Both controls together:* Report `(c, c, c)` as the primary compute-matched Rate-Equalized control and `(1, 1, 1)` as an optional secondary frequency ablation (doubles `Hope-CMS` pilot runtime).
3. **Selection methodology (generalized in `K_sup`):** Do **not** lock integers before `S3-D1` fixes `K_sup`. Define periods as multiples of `K_sup` (`C^(l) = K_sup * c_ep^(l)`, or `C^(1) = 1` with `C^(2) = K_sup * c_ep^(2)`, `C^(3) = K_sup * c_ep^(3)`), enforcing:
   - Strict hierarchy: `C^(1) < C^(2) < C^(3)`.
   - Medium responsiveness: `C^(2) / K_sup <= tau_med = 20` episodes.
   - Slow separation: `C^(3) / K_sup > tau_med = 20` episodes (reject `(1,10,50)`).
   - Non-degenerate slow updates: `floor(T / (C^(3) / K_sup)) >= 6` updates across `T = 600` episodes (reject `(1,60,1800)`).

**Note:** `p00_baseline_operational_parity_spec.md §2.1:63` and `E00_6:14` still cite `(1,10,50)` vs `(1,1,1)` verbatim; update only after `S3-D4` owner ruling.

---

## 7. Workstream D: `S4-D2` (`E00.5` Abrupt Redraw Rule)

### 7.1 Source rules and ratified `ADR-013` constraints

- **Frozen `E00.5` (`e00_5_h6 §2.1:40-47`):**
  - `T_inv` (`t = 1..20`): `Q_A in O(23)`, `Q_B in O(24)`, `U_w` (`8` primitives), `V_w` (`8` primitives), balanced `f_w: U_w -> {0..3}` and `g_w: V_w -> {0..3}` (`2` primitives per factor value), invariant target `y(u, v) = 4 f_w(u) + g_w(v) in {0..15}` (`64` pairs, `4` pairs per class, exact `1/16` balance).
  - `T_shift` (`t = 21..T_max`): stimuli draw across the **full `47d` rotated bases `Q_A, Q_B`** (`ADR-011 D1a`, `e00_5_h6 §2.1:44`); context vectors `c_shift(t, w) in S^15` satisfy `|<c_inv, c_shift>| <= 0.45` (`e00_5_h6 §2.1:40`), independent of the label redraw.
  - Note: Frozen `E00_5:10` says `"Abrupt permutation/rule shifts every K_abrupt steps"` without choosing `S_16` vs. `(f_t, g_t)` or stating whether repeat maps are excluded.
- **Ratified `ADR-013 §B #7` ([`docs/DECISIONS.md:230-232`](../DECISIONS.md#L230-L232)):**
  - Unified `16`-class `CE` across `T_inv`, `T_shift`, `BL-04`, and `Fresh-Init`.
  - Alternating abrupt/gradual schedule (`S4-D2` mode).
  - Each gradual event **swaps `2` class outputs inside the `16`-class table** (`2/16 = 12.5%` changed, preserving exact `1/16` balance). **Recorded factorization note:** swapping `2` arbitrary outputs departs from strict `4 f_t(u) + g_t(v)` factorizability on `T_shift` gradual steps.

### 7.2 Formal abrupt-transition definitions and factorization proof

- **Candidate A (`S_16` permutation redraw):** At each abrupt shift tick `t`, draw $\pi_t \sim \operatorname{Unif}(S_{16})$ (optionally rejecting $\pi_t = \pi_{t-1}$, probability $1/16! \approx 4.78 \times 10^{-14}$) and set $y_t(u, v) = \pi_t(y_{\text{base}}(u, v))$. Total states: $16! \approx 2.092 \times 10^{13}$ (`44.25` bits). Expected fixed points: `1`; expected outputs changed: `15/16 = 93.75%`.
- **Candidate B (`(f_t, g_t)` factor redraw):** At each abrupt shift tick `t`, redraw balanced `f_t: U_t -> {0..3}` and `g_t: V_t -> {0..3}` (`2` primitives per value; `8! / (2!)^4 = 2,520` maps each, `2,520^2 = 6,350,400` pairs = `22.60` bits) or permutations `(f_t, g_t) in S_4 x S_4` over abstract factor values (`24^2 = 576` = `9.17` bits; note repeat probability `1/576 = 0.17%`, warranting `!= previous` rejection!). Expected outputs changed on fixed `(u, v)`: `1 - (1/4)(1/4) = 15/16 = 93.75%`.

**Proposition (Impossibility of factorizing a `2/16` swap):**
No pair of maps $(\phi_1, \phi_2)$ on $\{0, 1, 2, 3\}^2$ agrees with the identity on exactly `14` of `16` cells (Hamming distance `2`).
*Proof:* Each row $a \in \{0..3\}$ contains `4` cells; swapping `2` cells alters at most `2` cells per row, so every row retains at least `2` unchanged cells, forcing $\phi_1(a) = a$ for all $a \in \{0..3\}$. By symmetry across columns, $\phi_2(b) = b$ for all $b \in \{0..3\}$. Hence $(\phi_1, \phi_2) = \text{id}$ (Hamming distance `0`), contradiction. The minimum nonzero Hamming distance in $S_4 \times S_4$ is `8` cells (`50%` of classes: one row/column factor swap). Reassigning one primitive `u: f(u) -> a'` changes `8/64 = 12.5%` of pairs but breaks exact `2`-per-value balance (`1` vs. `3`). Swapping two primitives `f(u_1) <-> f(u_2)` with `f(u_1) != f(u_2)` preserves both balance and factorization, but changes `16/64 = 25%` of pairs (not `12.5%`). $\square$

### 7.3 Comparison table

| Criterion | Candidate A: Permutation Redraw ($\pi_t \sim S_{16}$) | Candidate B: Factor Redraw ($(f_t, g_t)$) |
| :--- | :--- | :--- |
| Exact class balance (`1/16`) | Yes (bijection on `{0..15}`) | Yes (balanced `2`-per-value or `S_4 x S_4`) |
| Compatibility with unified `16`-class `CE` | Exact | Exact |
| **Compatibility with gradual `2/16` swap** | **Closed in `S_16`:** abrupt draws and gradual transpositions live in the identical group `S_16` | **Not closed:** the first `2/16` gradual swap immediately leaves the factored space (`min dist = 8 != 2`) |
| Mapping complexity | `44.25` bits (`16!`) | `22.60` bits (balanced `U_8, V_8`) or `9.17` bits (`S_4 x S_4`) |
| Relation to original `E00.5` task | Matches `"Abrupt permutation"` (`E00_5:10`); diverges from `T_inv`'s factored algebra | Matches `T_inv`'s `4 f + g` structure (`e00_5_h6:46`) on abrupt steps only |
| Identifiability (`N_adapt` learning) | Same as `S_16` arbitrary table (every class must be seen during `N_adapt` to learn all `16` outputs) | Fewer DoF (`22.6` or `9.17` bits): a learner exploiting factored structure could generalize across unseen `(u, v)` pairs during `N_adapt` |
| Distributional shift magnitude | `E[changed] = 15/16 = 93.75%` | `E[changed] = 15/16 = 93.75%` (on fixed primitives) |
| Potential shortcut | None (`!= previous` trivial; no shared factor reuse across shifts) | Under `S_4 x S_4` only `576` rules exist (`0.17%` exact repeat if unguarded; finite rule pool across `T = 2000` shifts!) |
| Implementation complexity | Minimal (one `16`-element permutation table per abrupt tick) | Moderate (requires maintaining `(f_t, g_t)` for abrupt + separate non-factored `16`-class table after gradual swaps) |

*(Note: Candidate A also requires specifying whether `T_shift` stimuli use fixed `(U_t, V_t)` + `pi_t` vs. newly sampled `47d` pairs; in both cases `c_shift` satisfies `|<c_inv, c_shift>| <= 0.45`.)*

**Recommended direction (not ratified):** **Candidate A (`pi_t ~ Unif(S_16)`, rejecting `pi_t == pi_{t-1}`)** because `ADR-013 §B #7` already locked the `2/16` gradual transposition swap, making `S_16` the unique single mapping space containing both abrupt and gradual `T_shift` transitions (with `T_inv` keeping its separate `4 f_w(u) + g_w(v)` factored algebra for `H6`!). Record `K_abrupt`, `K_grad`, and `S4-D3` `N_adapt` explicitly **compute-bound** pending pilot `T = 200` feasibility checks.

---

## 8. Workstream E: `E1a-D1` (Temperature Bracket, `ECE` Bins `M`, and Tie Handling)

### 8.1 Already ratified baseline (unchanged, `ADR-013 §B #8`)

Preserved from [`docs/DECISIONS.md:233-238`](../DECISIONS.md#L233-L238): Option 3 verifier-side vector readout `out[0:d_val]`, `M2` symmetry (`Q_w` + independent uniform `pi_w`), unit-norm prototypes, uniform prior `p(k) = 1/V`, cosine scoring $s_j(\hat{\mathbf{v}}) = \langle \hat{\mathbf{v}}, \mathbf{v}_j^{(w)} \rangle / (\|\hat{\mathbf{v}}\|_2 \|\mathbf{v}_j^{(w)}\|_2)$, logits $\ell_j(\tau) = \tau s_j(\hat{\mathbf{v}})$, **`T1`** per-baseline-family pilot-fitted $\tau_b^*$ on `seeds 0-4` / `worlds 100-124` (`ADR-007`), norm-collapse guard at $\epsilon_{\text{norm}} = 10^{-6}$ (`float32`) or `NaN`/`Inf` emitting uniform $p_j = 1/V$, `is_correct = False`, `norm_collapse_flag = True`, raw `pred_norm_l2` (zero silent denominator epsilon), `MSE` unit-sphere vector loss, and separate `ECE` streams (`Option 3` vs. `16`-class `CE`, `ADR-004`).

### 8.2 Temperature calibration objective, bracket policy, and boundary handling

- **Objective (`pilot seeds 0-4`, `worlds 100-124` only):**
  $$\tau_b^* = \arg\min_{\tau \in [\tau_{\min}, \tau_{\max}]} \left[-\frac{1}{|Q_{\text{pilot}, b}|} \sum_{i \in Q_{\text{pilot}, b}} \log \frac{\exp(\tau s_{i, y_i})}{\sum_{j=0}^{V-1} \exp(\tau s_{i, j})}\right]$$
  excluding norm-collapsed samples (`norm_collapse_flag == True`) from the fit (since their probability is fixed at `1/V` independently of $\tau$; log excluded count separately!).
- **Convexity and divergence proof:** For fixed cosine vectors $\mathbf{s}_i$, the second derivative of the NLL with respect to $\tau$ is $\frac{1}{|Q|}\sum_i \operatorname{Var}_{p_i(\tau)}(s_{i, \cdot}) \ge 0$, so the objective is globally **convex** on $\tau > 0$ (strictly convex whenever at least one query has non-constant scores across classes). However, if every pilot query is correctly top-1 ranked (`s_{i, y_i} > max_{j != y_i} s_{i, j}` for all $i$), the unconstrained minimizer diverges to **`+inf`**! Conversely, for an orthogonal codebook (`s_true = 1, s_other = 0`, `V = 16`):
  - `tau = 1.0`: `p_max = 0.1534`, `NLL = 1.8746`
  - `tau = 5.0`: `p_max = 0.9082`, `NLL = 0.0963`
  - `tau = 10.0`: `p_max = 0.9993`, `NLL = 0.000681`
  - `tau = 20.0`: `p_max = 1.000000` (`NLL < 1e-6` in float64)
  *(For `V = 24`, `tau = 10.0` gives `p_max = 0.9990`, `NLL = 0.001044`.)*
- **Bracket-selection policy (`0 < tau_min < tau_max < +inf`, shared identically across all families `b`):**
  - Do not hard-code `[tau_min, tau_max]` without owner approval. Because `s_j in [-1, 1]` bounds score spread to `<= 2.0`, a log-spaced search over finite bounds (for example, `tau_min <= 0.1` so poorly aligned baselines can flatten near `1/V`, and finite `tau_max` calibrated to avoid float32 `exp` overflow: `exp(88.72)` overflows `float32`, so `tau_max <= 50` keeps logits in `[-50, 50]` safely inside `float32` after max-shift stability) is numerically well-posed.
  - **Exact boundary handling:**
    - If $\tau_b^* = \tau_{\max}$ (linearly separable pilot): keep finite $\tau_{\max}$, log `tau_boundary_hit = "upper"`, and report uncalibrated top-1 cosine margin `s_(1) - s_(2)` alongside `ECE`/`NLL`.
    - If $\tau_b^* = \tau_{\min}$ (chance-level or anti-correlated scores): keep $\tau_{\min}$, log `tau_boundary_hit = "lower"` (signals uninformative cosine direction; note `tau > 0` preserves `argmax` ranking!).
    - If objective is identically flat (`Var_p(s) == 0` for all pilot queries): set `tau_b^* = 1.0`, log `tau_degenerate_flag = True` (prevents arbitrary optimizer tie choice).
    - Freeze `(tau_b^*, tau_boundary_hit, tau_degenerate_flag, n_collapsed_excluded)` in `pilot_calibration_manifest.json` prior to `worlds 125-149`.

### 8.3 `ECE` definition and bin policy

From [`p00_metric_operationalization.md §2.7:75`](../specifications/p00_metric_operationalization.md#L75):
$$\text{ECE}_M = \sum_{m=1}^{M} \frac{|B_m|}{N} \big|\operatorname{acc}(B_m) - \operatorname{conf}(B_m)\big|$$
where `conf = p_max = max_j p_j(tau_b^*)`, `acc = is_correct` (`False` on norm collapse), and equal-width bins partition `[0, 1]` as $B_1 = [0, 1/M]$ and $B_m = ((m-1)/M, m/M]$ for $m = 2, \dots, M$ (deterministic boundary rule placing exact `p_max = 1.0` inside $B_M$ and `p_max = 0.0` inside $B_1$; empty bins $|B_m| = 0$ contribute `0`).

**Pilot sample-count analysis (pooled across `5` seeds × `25` worlds = `125` cells; independent units = `5` seeds / `25` worlds!):**

| Experiment | Queries per `(s, w)` | Total Pilot Queries (`125` cells) | Avg / Bin (`M = 10`) | Avg / Bin (`M = 15`) |
| :--- | :---: | :---: | :---: | :---: |
| `E00.1` (`N_facts = 24`) | `24` | `3,000` | `300.0` (worst-case bin SE `0.0289`) | `200.0` (SE `0.0354`) |
| `E00.3` Phase 3 (`8+16+8`) | `32` | `4,000` | `400.0` (SE `0.0250`) | `266.7` (SE `0.0306`) |
| `E00.5` `H6` (`112`/ckpt × `3` pilot ckpts) | `336` | `42,000` | `4,200.0` | `2,800.0` |

**Caveat:** Average bin counts overstate precision because (1) queries share `5` seeds / `25` worlds, and (2) after temperature scaling, `p_max` clusters tightly near `1/V` or `1.0`, leaving middle bins sparse (`n_bin = 10 ->` worst-case binomial SE `0.1581`; `n_bin = 25 ->` `0.1000`). **Recommended policy (owner decision required):** pre-register one primary equal-width **`M`** (e.g., `M = 10` or `M = 15`) inside `pilot_calibration_manifest.json` *before* confirmatory runs, report bin occupancy histogram `|B_m|` per run, and log a secondary fixed sensitivity check at `M in {10, 15, 20}` (never used to re-pick primary `M` after seeing `worlds 125-149`).

### 8.4 Exact tie handling (`tie_flag`)

- **Rule:** Select $\hat{k} = \min \{j \in \{0..V-1\} : s_j = s_{\max}\}$ strictly on exact `float32` equality (`==`). Near-ties ($0 < s_{(1)} - s_{(2)} < \epsilon$) are **never** coerced to exact ties; log raw margin $s_{(1)} - s_{(2)}$ separately.
- **Unbiasedness under `M2`:** For any fixed index ordering, smallest-index favors smaller `j`. Under `M2` uniform random permutation $\pi_w$, conditional on an exact max-score tie of size $r \ge 2$ containing the true class, $P(\hat{k} = k \mid \text{tie of size } r) = 1/r$, so smallest-index selection is unbiased **in expectation across worlds**.
- **Exact `tie_flag` scope (proposed clarification):** Define `tie_flag = (|{j : s_j == s_max}| >= 2)` (max-score ties affecting `argmax` only, plus integer `tie_count`), **not** arbitrary low-score ties (`0.0 == 0.0`). On norm collapse (`||v_hat||_2 < 1e-6` or `NaN`/`Inf`), set `is_correct = False`, `norm_collapse_flag = True`, `p_j = 1/V`, and `tie_flag = False` (no `argmax` executed; prevents collapse from scoring accidental `1/V` hits).

**Compute-bound dependencies:** Actual `tau_b^*` values, boundary-hit rates, and bin occupancy histograms require pilot execution on `seeds 0-4` / `worlds 100-124`.

---

## 9. Workstream F: `E004-D1` (Select `(E, R)` Under `kappa < 0.25`)

### 9.1 Exact encoding and denominator recovered

- **Frozen `p00_synthetic_task_schemas.md §3.4:171-174`:** `obs_vec_f32 (64d)` = `[src_entity_proj (20d), dst_entity_proj (20d), rel_hop1 (6d), rel_hop2 (6d), rel_hop3 (6d), hop_count_onehot (4d), partial_flag (1d), is_query (1d)]` (`20 + 20 + 6 + 6 + 6 + 4 + 1 + 1 = 64`). Entity count `E` and relation count `R` are **absent** from both `p00 §3.4` and `E00_4` (`RPT-021 §2:56` cited `0..23` without a `P00` source).
- **Ratified `ADR-013 §B #11` ([`docs/DECISIONS.md:243`](../DECISIONS.md#L243)):** Sets `bits(X_{1:t})` using **`64d` `obs_vec_f32` only (`64 x 32 = 2,048` bits/step)**, excluding `obs_mask_f32` (`4,096` bits if included), and keeps `rel_hop1..3` unmasked when `partial_flag = 1`.
- **Compression metric formula:**
  $$\kappa(t) = \frac{8 \cdot B_{\text{persistent\_payload}}(t)}{2{,}048 \cdot t_{\text{obs}}} < 0.25$$
  - **Numerator (`bits(z_t, M_t)`):** Runtime mutable persistent state `8 * B_persistent_payload(t)` (`B_tensor + B_metadata + B_nonTensor`, `P01 §5:177`). Frozen outer weights $(\theta, \phi, \psi)$, read-only world codebooks (`E x 20` / `R x 6`), and `REMST01` header framing are **excluded** from `B_persistent_payload` (`P01 §5:172-175`). Note the numerator-vs.-codebook boundary gap: if a future reviewer counts entity codebooks inside the numerator, `E = 24` alone adds `24 * 20 * 32 = 15,360` bits (`1.875 KB`). Keeping codebooks outside matches `P01 §5` consistently across all `E00` suites.
  - **Denominator:** Total `obs_vec_f32` bits across the $t_{\text{obs}}$ atomic edge-encoding steps observed prior to query time (`2,048 * t_obs` bits).

### 9.2 Exact feasibility bounds (`kappa < 0.25`, Welch, DAG edges, and `20d` masking)

**Minimum atomic encoding steps $T_{\text{atomic}}$ strictly needed for `kappa < 0.25` at `C_byte`:**
- `0.25 KB` (`2,048` bits): `T_atomic > 4.0` (`>= 5` steps)
- `1 KB` (`8,192` bits): `T_atomic > 16.0` (`>= 17` steps)
- `4 KB` (`32,768` bits): `T_atomic > 64.0` (`>= 65` steps)
- `16 KB` (`131,072` bits): `T_atomic > 256.0` (`>= 257` steps)
*(For reference only: if `128d` `obs_vec + obs_mask` were counted instead of ratified `ADR-013` `64d`, thresholds would halve to `>= 3, 9, 33, 129`.)*

**Geometric bounds (Welch bound $\mu_{\text{Welch}}(N, d) = \sqrt{\frac{N - d}{d(N - 1)}}$ for $N > d$, else `0`):**

| `E` in `R^20` | $\mu_{\text{Welch}}(E, 20)$ | Orthonormal? | Max Simple DAG Edges ($E(E-1)/2$) | Max Rel-Labeled DAG Edges ($R=3$) | Max Rel-Labeled DAG Edges ($R=6$) | Clears `16 KB` (`>= 257`)? |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`20`** | `0.0000` | Yes | `190` | `570` | `1,140` | **No** (simple DAG); **Yes** (rel-labeled `R >= 2`) |
| **`24`** | `0.0933` | No (`M2` $\pi_w$ req.) | `276` | `828` | `1,656` | Barely (simple DAG); **Yes** (rel-labeled) |
| **`32`** | `0.1391` | No (`M2` $\pi_w$ req.) | `496` | `1,488` | `2,976` | **Yes** (both simple & rel-labeled) |

| `R` in `R^6` | $\mu_{\text{Welch}}(R, 6)$ | Orthonormal? |
| :---: | :---: | :---: |
| **`3`** *(matches `E00.2`)* | `0.0000` | Yes |
| **`4`** | `0.0000` | Yes |
| **`6`** | `0.0000` | Yes |
| **`8`** | `0.2182` | No |

*(Cross-check with `d_out = 24` in `parity §1:17` and `ADR-014:54`: Under ratified `ADR-013` `Option 3` vector readout, the learner emits a `20d` vector `out[0:20]`, so `E = 32` fits cleanly inside `d_out = 24`. However, `E = 32` conflicts with any legacy schema comment asserting `target_class in 0..23` [`RPT-021 §2:56`, `ADR-014:54`].)*

**Exact `50%` masked variance coupling to `E004-D3` (`m_mask^{E00.4}`):**
Using exact fourth moments on $O(d)$ ($\mathbb{E}[u_{ic}^4] = \frac{3}{d(d+2)}$, $\mathbb{E}[u_{ic}^2 u_{jc}^2] = \frac{1}{d(d+2)}$, $\mathbb{E}[u_{ic} u_{jc} u_{ic'} u_{jc'}] = -\frac{1}{d(d-1)(d+2)}$ for $c \neq c'$), checked analytically to `0` at $m = d$:
- `(d=20, m=10)` (`E00.4`): $\sigma_{\text{self}} = 0.1508$, $\sigma_{\text{cross}} = 0.1094$, $(d/m)\sigma_{\text{cross}} = 0.2187$.
- `(d=23, m=11)` (`E00.5` `prim_A`): $\sigma_{\text{self}} = 0.1413$, $\sigma_{\text{cross}} = 0.1022$ (`(20,10)` is **`+7.07%` higher**).
- `(d=24, m=12)` (`E00.5` `prim_B`): $\sigma_{\text{self}} = 0.1387$, $\sigma_{\text{cross}} = 0.1002$ (`(20,10)` is **`+9.19%` higher**).
Larger `E` raises the maximum cross-dot over `E - 1` competitors and adds non-zero baseline coherence $\mu_{\text{Welch}} > 0$ for `E > 20`. Exact rejection rate of `m_mask^{E00.4}` cannot be measured while `Implementation Scope: FROZEN`.

### 9.3 Candidate `(E, R)` pairs

| Candidate | `(E, R)` | Graph Type Needed for `16 KB` (`>= 257` edges) | Geometric Profile | Key Trade-off |
| :---: | :---: | :--- | :--- | :--- |
| **C1** | `(20, 3)` | **Rel-labeled multi-edge DAG** (`max = 570`, fails simple DAG `190 < 257`) | Exact orthonormal `E` and `R` (`Welch = 0.0`) | Cleanest `20d` masking margin; needs parallel relation-typed edges |
| **C2** | `(24, 3)` | Either simple (`276`, tight for multi-branch) or rel-labeled (`828`) | `Welch(E) = 0.0933`, orthonormal `R` | Matches legacy `0..23` (`RPT-021`, `ADR-014`); slight coherence cost |
| **C3** | `(24, 6)` | Either simple (`276`) or rel-labeled (`1,656`) | `Welch(E) = 0.0933`, orthonormal `R` | Maximum relation branching inside `6d` without losing orthogonality |
| **C4** | `(32, 3)` | Simple (`496`) or rel-labeled (`1,488`) | `Welch(E) = 0.1391`, orthonormal `R` | Most graph headroom for `ADR-011 D3-4` multi-branching; hardest `50%` masking + breaks legacy `0..23` note |

**Note:** `C1 (20, 3)` (if rel-labeled DAG is permitted) preserves exact orthogonality on both entities and relations and maximizes `50%` masking margin; `C2 (24, 3)` matches `RPT-021`/`ADR-014` `0..23` comments; `C4 (32, 3)` gives comfortable headroom if simple DAG is required. **`E004-D3` (`m_mask^{E00.4}`) stays compute-bound** (`50` worlds × `200` masks post-unlock).

---

## 10. Cross-Decision Consistency Audit

| # | Check | Source Locations | Conflict / Tension Identified | Scientific Consequence | Class | Required Approval Path |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `S3-D1` vs. `S3-D2` | `ADR-013 §B #13`, `§C`, `p00 §3.6:193` | If support steps are joint 3-band examples, `QS-B` Option 2 (`e_6`) is redundant while Option 3 leaks future query | Option 3 compromises `C_byte` fairness and multi-band consolidation | Missing spec | Owner ruling on `S3-D1` + `S3-D2` |
| **2** | `S3-D1` vs. `12`-bit bound | `ADR-013 §C:253`, `p00 §3.6:191-193` | `12` nominal bits fail `S_16` (`44.25` bits), arbitrary `f,g` (`16` bits), and i.i.d. `S_4 x S_4` (`14.1%` success) | Keeping `K_sup=3` without a low-DoF map makes `E00.6` unidentifiable | Missing spec | Owner ruling on `S3-D1` mapping family |
| **3** | `S3-D2` vs. `Q_mix` | `p00 §3.6:192-193`, `ADR-011 D3-6` | None: `QS-B` occupies slots `56..62`, outside `56 x 56` `Q_mix` | Preserves anti-slicing while allowing explicit query specification | Consistent | None |
| **4** | `S3-D4` vs. support-step clock | `RPT-011 §2:28-29`, `ADR-013 §A #6`, `parity §2.1:63`, `E00_6:14` | `RPT-011` Eq. 70 inclusive bounds give `C^(l)+1` terms; `parity §2.1` & `E00_6` still show rejected `C=(1,10,50)` | Overlapping windows double-count boundary steps; stale `(1,10,50)` breaks `tau_med = 20` | Doc issue + missing spec | Non-overlapping window in `ADR-014`; update `parity §2.1` & `E00_6` post-`S3-D4` |
| **5** | `S3-D4` vs. Rate-Equalized `C_eq` | `E00_6:14`, `parity §2.1:63` | `(1,1,1)` uses `2.88x` FLOPs of `(1,30,150)` and `8.49x` of `(3,60,300)` | Confounds timescale hierarchy with total update compute | Genuine protocol design choice | Owner ruling on `S3-D4` (`(c,c,c)` vs. `(1,1,1)` vs. both) |
| **6** | `S4-D2` vs. `2/16` gradual swap | `ADR-013 §B #7:231`, `e00_5_h6:46` | Proven impossible to factorize a `2/16` swap in `4 x 4` grid (`min dist = 8 != 2`) | Candidate B (`(f_t, g_t)`) mixes two incompatible mapping spaces; Candidate A (`S_16`) stays closed | Genuine protocol choice | Owner ruling on `S4-D2` (`S_16` vs. `(f_t, g_t)`) |
| **7** | `E1a` temp fitting vs. `ADR-007` | `ADR-013 §B #8:235`, `metric §1:7-17` | Consistent (pilot `0-4` / `100-124` only); divergence at `acc=1` needs explicit `tau_boundary_hit` | Unbounded NLL minimization diverges to `+inf` on separable pilots | Missing detail | Add bracket + boundary flags in `ADR-014` |
| **8** | `E1a` `ECE` vs. `ADR-004` | `ADR-013 §B #8:238`, `metric §2.7:75` | Consistent (`Option 3` `ECE` separate from `16`-class `CE` `ECE`); `M` absent from `metric §2.7` | Post-hoc `M` choice would risk p-hacking | Missing spec | Pre-register `M` + sensitivity check |
| **9** | `E1a` vector readout vs. `M2` | `ADR-013 §A #3-4, §B #8` | Consistent (`cosine`, `MSE` are $O(d)$-equivariant & `pi_w`-invariant); `tie_flag` scope unspecified | Unscoped `tie_flag` fires spuriously on irrelevant low-score ties | Minor missing detail | Clarify max-score-only `tie_flag` |
| **10** | `E004-D1` vs. `E004-D3` / `ADR-014` | `p00 §3.4:173`, `ADR-014:54`, `parity §1:17` | `E = 32` conflicts with legacy `0..23` comment in `ADR-014:54` (though fits `Option 3` `20d` vector); `E > 20` adds `Welch > 0` | Affects `m_mask^{E00.4}` feasibility in `20d` (`+7.1%` to `+9.2%` higher std than `E00.5`) | Doc mismatch + coupled spec | Align `ADR-014:54` after `E004-D1`; test `E004-D3` post-unlock |
| **11** | Proposed rules vs. frozen `P00` | `E00_5:10`, `p00_baseline_and_evaluation_spec.md:37`, `RPT-006:38`, `p00 §2.2:74,76`, `p00 §3.4`, `p00 §3.6`, `E00_6:14` | Stale `"regression"` wording (`ADR-013 §B #7`), `"fast|med|slow"` vs. `BE-B`, integer `target_class` vs. `Option 3`, missing `E,R`, missing `E00.6` map, stale `C=(1,10,50)` | Active `P00` docs cannot be read literally without `ADR-013` + future amendments | Queued amendments + missing specs | Owner-approved amendment pass / `ADR-014` (`P01 v1.2.2`) |
| **12** | Proposed rules vs. ratified `ADR-013` | `docs/DECISIONS.md:214-279` | **Zero contradictions.** Note `ADR-013 §B #7` adopted the `2/16` swap (not `RPT-025`'s `4/16` alternative) and `§B #11` already closed `E004-D2` (`2,048` bits/step) | Preserves `ADR-013` integrity verbatim | Consistent | None |

---

## 11. Owner Decision Ballot

*(No option below is preselected or approved.)*

### 11.1 Analytically decidable (structural closure once chosen; no compute required)

| ID | Exact Question | Proposed Option | Alternatives | Technical Consequences | Frozen-Source Compat | Amendment Required? | Computable Without Code? |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **`S3-D1`** | Define `E00.6` `factor -> target_class in {0..15}` mapping & support policy | **Alt A/D:** Explicit low-DoF 3-band map (e.g., `Case 3`: `y = (h_S(z_S)+h_M(z_M)+s_F) mod 16`, `s_F` `4`-bit ephemeral, `K_sup=3` gives `3x` redundancy) | Alt B (`K_sup >= 15` for `S_16`); Alt C (query-conditioned); Alt E (defer) | Makes `E00.6` identifiably solvable and unblocks `S3-D4` | Fills gap in `p00 §3.6` / `E00_6` | **Yes** (`E00.6` addendum) | **Yes** (timing stays compute-bound) |
| **`S3-D2`** | `QS-B` contents on `is_query = 0` support steps (+ index order `0..6`) | **Opt 1:** All zeros `0_7` on support steps; canonical Table §5.1 order `0..6` | Opt 2 (active subset, switch-independent only); Opt 3 (reject: leaks query); Opt 4/5 (reject) | Eliminates future-query and `tau=20` switch-boundary leakage | Fills gap in `p00 §3.6:193` | **Yes** (refines `ADR-013 §B #13`) | **Yes** |
| **`S4-D2` (rule)** | Abrupt shift redraw rule in `E00.5` `T_shift` | **Cand A:** $\pi_t \sim \operatorname{Unif}(S_{16})$ (reject $\pi_t = \pi_{t-1}$) | Cand B: balanced `(f_t, g_t)` or `S_4 x S_4` redraw | Keeps abrupt & `2/16` gradual shifts closed inside `S_16` (`min dist` mismatch avoided) | Matches `E00_5:10` `"permutation"` & `ADR-013 §B #7` | Minor spec detail | **Yes** (`K_abrupt/K_grad` compute-bound) |
| **`E004-D1`** | Explicit `(E, R)` and simple vs. rel-labeled DAG in `E00.4` | **C1 `(20, 3)`** rel-labeled multi-edge DAG (or **C2 `(24, 3)`** if legacy `0..23` kept) | **C3 `(24, 6)`**; **C4 `(32, 3)`** simple DAG | Clears `kappa < 0.25` (`>= 257` edges at `16 KB`); `C1` gives exact orthogonality & cleanest `20d` mask margin | Fills gap in `p00 §3.4`; note `C4` updates `ADR-014:54` `0..23` | **Yes** (`E00.4` addendum) | **Yes** (`m_mask` compute-bound) |

### 11.2 Owner-policy decisions (between defensible alternatives)

| ID | Exact Question | Proposed Option | Alternatives | Technical Consequences | Frozen-Source Compat | Amendment Required? | Computable Without Code? |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **`S3-D4`** | `Hope-CMS` `C^(l)` periods (as function of `K_sup`) & Rate-Equalized `C_eq` | Scale `C` with `K_sup` (`(1, 30, 150)` or `(3, 60, 300)` at `K_sup=3`) + **compute-matched `(c,c,c)`** (plus optional `(1,1,1)` ablation); non-overlapping `C^(l)` window | Fast-rate `(1,1,1)` only (unmatched `2.88x`-`8.49x` FLOPs); `(3,30,150)` | Preserves `tau=(1,20,600)` ordering without compute confound | Replaces rejected `(1,10,50)` in `parity §2.1:63` & `E00_6:14` | **Yes** | **Yes** (wall-clock / sensitivity compute-bound) |
| **`E1a-D1` (bracket & `M` & `tie_flag`)** | Finite `[tau_min, tau_max]`, primary `ECE` bin count `M`, and `tie_flag` scope | Shared finite `[tau_min, tau_max]` (e.g., `<= 50` float32-safe), boundary/degenerate flags, `M in {10, 15}` primary + `{10,15,20}` sensitivity, max-score-only `tie_flag` | Per-family bracket; adaptive equal-mass `ECE` bins; any-pair `tie_flag` | Prevents `inf` divergence, post-hoc `M` tuning, and spurious tie flags | Extends `metric §2.7:75` & `ADR-013 §B #8` | Minor spec detail | **Yes** (`tau_b^*` values compute-bound) |

### 11.3 Compute-bound items (do not close before authorized post-unlock execution)

1. **`S3-D1` CPU feasibility:** Wall-clock time of `2,400` steps/episode (`K_sup=3, K_qry=1`) vs. `ADR-002` `< 5 min/seed`.
2. **`S4-D2` schedule integers:** Exact `(K_abrupt, K_grad)` fitting pilot `T = 200` and confirmatory `{500, 1000, 2000}`.
3. **`S4-D3` adaptation budget:** Exact `N_adapt` steps per task `t` (identical across `T_shift` and `Fresh-Init`, sized inside `< 5 min/seed`).
4. **`E1a-D1` pilot outputs:** Exact fitted `tau_b^*` values, boundary-hit rates, `tau_degenerate_flag`, and bin occupancy histograms on `seeds 0-4` / `worlds 100-124`.
5. **`E004-D3` mask margin:** Exact `m_mask^{E00.4}` constant (`50` worlds × `200` masks in `20d` once `(E, R)` is locked).

---

## 12. Deferred Items Outside This Dossier

Per `ADR-013 §F` ([`docs/DECISIONS.md:272-276`](../DECISIONS.md#L272-L276)):
- `ADR-014` (`P01 v1.2.2`): `I1` (agent API + `SupervisionPolicy`), `I2` (per-protocol `None`/enum/`item_id` closure, reconciling `ADR-014:54` `0..23` if `E=32`), `A1` (`ByteAuditor` `.nbytes()`/`.storage_offset()`, `Optimizer.state`, `mutable_slots()`, `__slots__`, nested mutation, dtype/`.grad`, canonical JSON), `E2` (`16 -> 17+` test groups, Wave 2 oracle/join/disk-read isolation, `Gate G1` `B4`/`A5`/`D2`/`D5`).
- `ADR-015` (`Wave 1`, `A2`): Path/test re-verification against `P01 v1.2.2` and read-only `Python 3.14.10` CPU `torch` wheel check under `uv 0.5.9`.
- `ADR-016` (`Wave 2`): Explicitly deferred.
- Queued wording amendments from `ADR-013 §B #7` (`E00_5:10`, `p00_baseline_and_evaluation_spec.md:37`, `RPT-006:38`), `RPT-003` target-space `Y` addendum, and `docs/reports/` vs. `RE:Memorise - Research Reports and Documents/` placement decision.

---

## 13. Validation Summary & Key Source Line Index

- **Closed-form arithmetic independently executed read-only via Python (`math` module only; `0` simulations, `0` package installs):** Shannon/factorial/binomial bounds (`S3-D1`), `Hope-CMS` band FLOPs (`p_band = 23,906`, `f_single = 94,167.86`, ratios `2.68x / 2.88x / 8.04x / 8.49x`), `S_16` vs. balanced `f,g` (`2,520^2`) vs. `S_4 x S_4` (`576`) cardinalities and `min dist = 8` proof (`S4-D2`), softmax `p_max`/NLL at `tau in {1,5,10,20,50}` & binomial bin SE (`E1a-D1`), Welch bounds, `kappa < 0.25` step minima (`5 / 17 / 65 / 257`), DAG edge capacities, and exact `O(d)` fourth-moment `50%` mask variance (`sig_cross = 0.1094` vs `0.1022` / `0.1002`, identity verified `0` at `m = d`) (`E004-D1`).
- **Key primary line citations:** `docs/DECISIONS.md` (`ADR-002:28-33`, `ADR-003:37-45`, `ADR-004:49-54`, `ADR-007:76-82`, `ADR-009:97-103`, `ADR-011:125-150`, `ADR-012:155-209`, `ADR-013:214-279`); `p00_synthetic_task_schemas.md` (`§2.2:47-81`, `§3.4:167-174`, `§3.5:177-186`, `§3.6:187-195`); `p00_metric_operationalization.md` (`§1:7-17`, `§2.2:32-37`, `§2.7:73-79`); `p00_baseline_operational_parity_spec.md` (`§1:17`, `§2.1:63`); `e00_5_h6_probe_fixture_spec.md` (`§2.1:40-47`); `p01_software_architecture_and_interface_spec.md` (`§2.3:115`, `§5:168-187`); `E00_6:5-14`; `E00_5:10`; `E00_4:5-8`; `RPT-011 §2:26-30`; `RPT-021 §2:56`; `RPT-025 §7.2:211`; `ADR-014:54`.
- **Non-authorization restated:** Creating `RPT-026` does **not** alter `ADR-013`, `P00`, `P01 v1.2.1`, `ADR-014`, `ADR-015`, `docs/HYPOTHESES.md`, or `Implementation Scope: FROZEN`.
