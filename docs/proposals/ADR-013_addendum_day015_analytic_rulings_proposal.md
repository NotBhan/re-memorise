# Proposed `ADR-013` Addendum: Day 015 Analytic Rulings (`S3-D1`, `S3-D2`, `S3-D4`, `S4-D2`, `E1a-D1`, `E004-D1`)

- **Date:** `2026-12-22` (Calendar Day `015` on `2026-12-07 = Day 000` clock; Working Session Day `11`)
- **Revision:** Revision 4 (`§2.1.5` `H_{<e}` history-model clarification and block-orthogonal invariance qualifier; prior Rev 3 SHA-256 `4f808721365de5ed97fffb277f5c312b76e5577f67f7e8f8229feb1151a91332`; prior Rev 2 SHA-256 `970f3ea635d023849b1f37a6236dc895252350474bdb259a353302e59a4d3c1b`; prior Rev 1 SHA-256 `84b001656236099b33a5fde5d29ac5b9b701a366835bdb6188bfdbaa3edf4f69`)
- **Status:** **`PROPOSED — AWAITING OWNER APPROVAL`** *(Not formally ratified; NOT appended to [`docs/DECISIONS.md`](../DECISIONS.md); does NOT modify ratified [`ADR-013`](../DECISIONS.md#L214-L279), [`ADR-012`](../DECISIONS.md#L155-L209), frozen `P00` specs, or active [`P01 v1.2.1 — ERRATA RECONCILIATION`](../specifications/p01_software_architecture_and_interface_spec.md); **`Implementation Scope: FROZEN`**)*
- **Source Basis:** [`RPT-026`](../reports/RPT-026_day015_adr013_analytic_resolution_dossier.md) (`SHA-256: b5cf560a7665a7140b3a019fa23907a0cc7c089deaa823346fb62f9f686bc97b`) and owner in-session ballots dated `2026-12-22` (`§1.1-1.6`: `approve-corrections`; `§2.1`: Option 1 discrete prototype banks + `z_F` nuisance carrier; `§2.2`: `TB-3` conditional selection only)
- **Dependency Position:** Sits strictly between ratified `ADR-013` (`2026-12-21`) and unaccepted proposal [`ADR-014`](ADR-014_p01_environment_verification_interface_reconciliation.md) (`P01 v1.2.2`). Revising `ADR-014` requires formal ratification of this addendum first (after closing §2 and §5 open obligations); [`ADR-015`](ADR-015_wave1_implementation_proposal.md) (Wave 1) stays unaccepted and `ADR-016` (Wave 2) stays deferred.

> **Non-Authorization Notice:** This proposal records in-session owner selections and unresolved technical closure obligations for review only. It does **not** constitute formal ratification, authorize edits to `DECISIONS.md`, `P00`, or `P01 v1.2.1`, assert empirical validation, satisfy compute-bound checks, establish execution readiness, or lift `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`).

---

## 1. Six In-Session Owner Rulings (`approve-corrections`, `2026-12-22`)

Owner ruling on `§1.1-1.6`: **`approve-corrections`** (in-session approval subject to the technical corrections documented below; **not** formal ratification). No selected direction is weakened or silently altered.

### 1.1 `S3-D1`: `E00.6` Mapping Family, Support-Query Separation, and Determinism
- **Selected Direction (`Alt A/D (Case 3)`):**
  - Target class follows the low-DoF 3-band additive modular family:
    $$y_{e,j} = \big(h_S(\mathbf{z}_{e,j}^{(S)}) + h_M(\mathbf{z}_{e,j}^{(M)}) + s_{F,e}\big) \bmod 16 \in \{0, \dots, 15\}$$
    where $s_{F,e} \in \mathbb{Z}_{16}$ (`4` bits) is an unobserved episode-local ephemeral offset redrawn every episode (`tau_fast = 1`), $h_M$ persists across `20`-episode blocks (`tau_med = 20`), and $h_S$ persists across all `600` episodes of a world (`tau_slow = 600`).
  - Keep `K_sup = 3, K_qry = 1` (`600 x 4 = 2,400` total steps/run) as the selected structural cadence, **subject to post-unlock CPU wall-clock verification** vs. `ADR-002` `< 5 min/seed`.
  - **Anti-copy-shortcut constraint:** Support steps and the query step within episode `e` MUST draw **distinct `(z_F, z_M, z_S)` inputs** while sharing the identical `(s_{F,e}, h_M, h_S)` mapping, blocking the trivial `y_q = y_sup` copy shortcut. *(Distinct inputs do not automatically imply distinct target labels; see §2.1.4.)*
  - **Noise policy:** Deterministic targets (`label noise = 0`; `hat_mu_bayes_opt = 1.0` retained strictly as an **unverified design assertion** pending a predictive-identifiability proof, see §2.1.5).
- **Sub-Specifications Selected In-Session:** `§2.1` records **Option 1 (Discrete Prototype Banks)** and **`z_F` = Nuisance Carrier**, while preserving all remaining parametric, sampling, and identifiability obligations explicitly open.

### 1.2 `S3-D2`: `QS-B` Support-Step Contents and Canonical Index Order
- **Support steps (`is_query = 0`):** **Option 1**: set `query_selector (7d)` identically to all zeros `[0, 0, 0, 0, 0, 0, 0]` on every `is_query = 0` support step (query-only selector). Eliminates future-query leakage and `tau = 20` switch-boundary leakage while aligning with `S3-D1` uniform joint 3-band support steps.
- **Canonical `QS-B` index ordering (`slots 56..62` of `obs_vec_f32`):**
  - `0`: `{fast}` (`("fast",)`)
  - `1`: `{med}` (`("med",)`)
  - `2`: `{slow}` (`("slow",)`)
  - `3`: `{fast, med}` (`("fast", "med")`)
  - `4`: `{fast, slow}` (`("fast", "slow")`)
  - `5`: `{med, slow}` (`("med", "slow")`)
  - `6`: `{fast, med, slow}` (`("fast", "med", "slow")`, joint 3-band query)
- **Disallowed:** `[0, 0, 0, 0, 0, 0, 0]` is prohibited on `is_query = 1` query steps. `QS-B` remains outside `Q_mix` (`slots 0..55`).

### 1.3 `S3-D4`: `Hope-CMS` Support-Step Schedule and Rate-Equalized `C_eq`
- **Selected schedule (at `K_sup = 3`, `1,800` support ticks across `T = 600` episodes):**
  - **`C = (1, 30, 150)`** (`1`-indexed support-step clock `i` incrementing strictly on `is_query = 0` and frozen on `is_query = 1`).
  - Nominal update counts: `(1800, 60, 12)` (`eff_ep = (0.33, 10.0, 50.0)` episodes), preserving strict hierarchy `C^(1) < C^(2) < C^(3)`, `med <= 20` ep, `slow > 20` ep, and `>= 6` slow updates.
  - **Window rule:** Use **non-overlapping** `C^(l)`-step accumulation windows `t = i - C^(l) + 1 .. i` whenever `i ≡ 0 (mod C^(l))` (resolving the inclusive `C^(l) + 1` notation ambiguity noted in [`RPT-011 §2:28-29`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-011_Deep_Reading_Verification_Titans_Hope_CL_PC.md#L28-L29)).
- **Rate-Equalized control (`C_eq`):**
  - **Primary (compute-matched):** **`C_eq = (3, 3, 3)`** (`sum(1/C) = 1.00` vs. `1.04` for `(1, 30, 150)`, `-3.85%` amortized update FLOPs: `94,167.9` vs. `97,934.6` FLOPs/support-tick), isolating timescale hierarchy at near-matched compute.
  - **Optional secondary ablation (unmatched compute):** **`C_eq_fast = (1, 1, 1)`** (`282,503.6` FLOPs/tick, `2.88x` update FLOPs of `(1, 30, 150)`), explicitly tagged as unmatched update FLOPs in `ADR-004` telemetry whenever executed.
- **Unresolved / Coupling:** Conditional on `S3-D1` keeping `K_sup = 3` after CPU timing checks. Empirical runtime and sensitivity remain unmeasured (§3). Rejected `C = (1, 10, 50)` remains documented verbatim inside [`p00_baseline_operational_parity_spec.md §2.1:63`](../specifications/p00_baseline_operational_parity_spec.md#L63) and [`E00_6:14`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L14) pending post-ratification amendment (§4).

### 1.4 `S4-D2`: `E00.5` `T_shift` Abrupt Redraw Rule
- **Selected rule (`Candidate A`):** At each abrupt shift tick `t`, draw $\pi_t \sim \operatorname{Unif}(S_{16})$ rejecting $\pi_t = \pi_{t-1}$ (`|S_16| = 16! ≈ 2.092e13`, repeat probability `4.78e-14`, expected changed outputs `15/16 = 93.75%`).
- **Algebraic consistency:** Abrupt redraws (`S_16`) and the ratified `ADR-013 §B #7` gradual `2/16` transposition swaps both act inside the single closed group `S_16`, avoiding the `min Hamming distance = 8 != 2` factorization mismatch proved in [`RPT-026 §7.2`](../reports/RPT-026_day015_adr013_analytic_resolution_dossier.md). `T_inv` (`t = 1..20`) retains its separate factored rule `4 f_w(u) + g_w(v)` unchanged for `H6`.
- **Conditional Base Construction:** `§2.2` records **`TB-3`** as **conditional selection only** (not mathematically closed or execution-ready). Exact `(K_abrupt, K_grad)` and `S4-D3` `N_adapt` stay compute-bound (§3).

### 1.5 `E1a-D1`: Verifier Temperature Bracket, `ECE` Bins, and `tie_flag` Scope
- **Temperature search (`T1`, per-baseline-family $\tau_b^*$ on pilot `seeds 0-4` / `worlds 100-124`):**
  - Shared finite bracket **`[0.1, 50.0]`** across all families `b` (`exp(88.72)` overflows `float32`; `<= 50.0` maintains safe logit range after max-shift stability).
  - Log-spaced convex NLL search excluding `norm_collapse_flag == True` items.
  - Mandatory manifest fields per family in `pilot_calibration_manifest.json`: `tau_b_star`, `tau_boundary_hit` (`"none" | "lower" | "upper"`), `tau_degenerate_flag` (`bool`; fallback `tau_b_star = 1.0` if `Var_p(s) == 0` identically), and `n_collapsed_excluded` (`int`). Uncalibrated top-1 cosine margin `s_(1) - s_(2)` stays reported alongside calibrated `NLL`/`ECE`.
- **`ECE` policy (`Option 3` `ECE` kept strictly separate from `16`-class `CE` `ECE` per `ADR-004`):**
  - Primary equal-width bin count: **`M = 10`** (`B_1 = [0, 0.1]`, `B_m = ((m-1)/10, m/10]` for `m = 2..10`; empty bins contribute `0`).
  - Pre-registered fixed sensitivity audit logged at **`M in {10, 15, 20}`** plus per-bin occupancy histogram `|B_m|` (never used to re-select primary `M` after inspecting `worlds 125-149`).
- **`tie_flag` scope:**
  - Flag **max-score exact `float32` ties only**: `tie_flag = (|{j : s_j == s_max}| >= 2)` paired with integer `tie_count`. Near-ties (`0 < s_(1) - s_(2) < eps`) are never coerced to exact ties. On norm collapse (`||v_hat||_2 < 1e-6` or `NaN`/`Inf`), set `is_correct = False`, `norm_collapse_flag = True`, `p_j = 1/V`, and `tie_flag = False`.
- **Unresolved / Compute-Bound:** Fitted numerical `tau_b^*` values, boundary-hit rates, `tau_degenerate_flag` counts, and bin occupancy histograms on pilot data (§3).

### 1.6 `E004-D1`: `E00.4` Cardinalities `(E, R)`, DAG Type, and `E00.2`/`E00.4` Relation Audit
- **Selected geometry (`C1`):** **`E = 20` entities** (exact orthonormal basis available in $\mathbb{R}^{20}$, $\mu_{\text{Welch}} = 0.0$) and **`R = 3` relation types** (exact orthonormal basis available in $\mathbb{R}^6$, $\mu_{\text{Welch}} = 0.0$) over a **relation-labeled multi-edge DAG** (`max = 3 x 20 x 19 / 2 = 570` acyclic edges, clearing the `>= 257`-edge `16 KB` `kappa < 0.25` minimum at `2,048` bits/step with `2.22x` edge headroom).
- **Four-way distinction for relation representation (do not conflate):**
  1. *Relation cardinality (`R`):* `E00.2` defines `R = 3` ([`p00_synthetic_task_schemas.md §3.2:141`](../specifications/p00_synthetic_task_schemas.md#L141), [`E00_2:5`](../../Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/E00_2_sequential_incorporation_protocol.md#L5)). Frozen `E00.4` omits `R` ([`p00 §3.4:171-173`](../specifications/p00_synthetic_task_schemas.md#L171-L173), [`E00_4:5-6`](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/E00_4_compressed_inference_protocol.md#L5-L6)); `R = 3` is an owner choice in `E004-D1`.
  2. *Relation codebook dimensionality:* Neither `p00 §3.2` nor `p00 §3.4` explicitly states the codebook construction rule (orthonormal frame vs. one-hot vs. Haar-rotated) or prototype norm for relation vectors.
  3. *Relation projection dimensionality in the observation encoder:* `E00.2` allocates **`7d` per relation slot** (`rel1_proj (7d)`, `rel2_proj (7d)`, `24+7+24+7+1+1 = 64d`, `p00 §3.2:143`). `E00.4` allocates **`6d` per relation slot** (`rel_hop1 (6d)`, `rel_hop2 (6d)`, `rel_hop3 (6d)`, `20+20+6+6+6+4+1+1 = 64d`, `p00 §3.4:173`).
  4. *Relation identity vs. encoded vector:* Having `R = 3` in both experiments establishes equal cardinality only, not shared relation semantics or shared vectors.
- **Explicit source-grounded `E00.2` vs. `E00.4` compatibility answers:**
  - *Does `E00.4` reuse `E00.2` relation vectors?* **No.** [`P01 §2.1:66`](../specifications/p01_software_architecture_and_interface_spec.md#L66) hashes `bframe(exp_id)` into `world_seed`, making `E00.2` and `E00.4` world codebooks independent, and the observation slots differ in width (`7d` vs. `6d`).
  - *Does `E00.4` reuse the same three abstract relation identities?* **Unresolved / not established by source.** `E00_2:5` and `E00_4:5` refer only to abstract labeled edges `(u, r, v)` without defining shared semantic relation names across protocols.
  - *Is a projection defined between `7d` and `6d` representations?* **No.** No projection matrix or embedding map exists in `P00` or `P01`.
  - *Does the `E00.4` relation layout satisfy observation-width and anti-shortcut constraints?* **Width: yes** (`64d <= 64d`, `p00 §1.2:30`). `rel_hop1..3` stay unmasked when `partial_flag = 1` (`ADR-013 §B #11`, [`docs/DECISIONS.md:243`](../DECISIONS.md#L243)). **Anti-shortcut codebook rule: unresolved** until the `6d` vector construction rule (e.g., Haar-rotated `O(6)` orthonormal columns vs. axis-aligned one-hot in `slots 0..2` leaving `3` zero dims) is explicitly defined.
- **Compatibility note:** `E = 20` fits inside legacy `0..23` integer notes ([`RPT-021 §2:56`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L56), [`ADR-014:54`](ADR-014_p01_environment_verification_interface_reconciliation.md#L54)) as well as ratified `Option 3` `20d` vector readout.
- **Constructive DAG verification (unimplemented and unverified):** Generator must verify `>= 257` rel-labeled acyclic edges on `(E = 20, R = 3)`, multi-branching per `ADR-011 D3-4`, and absence of prohibited shortcut topologies. `E004-D3` `m_mask^{E00.4}` stays compute-bound (§3).

---

## 2. Selected Sub-Specifications and Remaining Design Obligations

### 2.1 `S3-D1` Selected Direction: Option 1 (Discrete Prototype Banks) and `z_F` Nuisance Carrier

**In-session owner selections (`2026-12-22`):**
- Mapping family: **Option 1 — Discrete Prototype Banks** (replaces prior Option 1 vs. Option 2 ballot).
- `z_F (20d)` role: **Nuisance Carrier** (replaces prior nuisance vs. key/modulation ballot).

*(Historical correction on superseded Option 2: Revision 1 of this draft stated that a random-projection sign hash achieves "exact `1/16` balance on i.i.d. isotropic Gaussian inputs." That claim is **false** for general random matrices `W in R^{4 x d}`. By symmetry `z -> -z`, each individual sign bit has exact marginal probability `1/2`; however, by Sheppard's formula, any two rows with cosine similarity $\rho = \cos(\mathbf{w}_i, \mathbf{w}_j)$ satisfy $P(b_i = b_j) = \frac{1}{2} + \frac{1}{\pi}\arcsin(\rho)$ (for example, $\rho = 0.25$ yields $P(b_i = b_j) = 0.5804$ and unequal 2-bit cells `0.2902` vs. `0.2098`, not `0.25`). Exact `1/16` joint balance over all `16` outcomes holds for isotropic Gaussian inputs **only** when the `4` rows of `W` are mutually orthogonal; arbitrary random projections yield approximate balance only. Option 2 is not selected.)*

**Remaining unresolved design obligations for Option 1 (do not invent values):**

#### 2.1.1 Prototype banks (`C_S`, `C_M`)
- Required objects: `C_S` holding `16` slow prototypes in $\mathbb{R}^{16}$, and `C_M` holding `16` medium prototypes in $\mathbb{R}^{20}$.
- **Open:** Whether exact orthonormality (`O(16)` frame for `C_S`, `16`-column orthonormal frame in `R^20` for `C_M`, both achieving $\mu_{\text{Welch}} = 0.0$) is mandated or whether equiangular frames are permitted; explicit Euclidean norm constraint (`||c||_2 = 1.0` vs. other); minimum pairwise separation/coherence bound; and explicit separation between prototype geometry (rotation `Q_S`, `Q_M` under `world_seed`) and label-index assignment (`h_S`, `h_M` maps). Do not claim orthogonality or unit norm is finalized until specified.

#### 2.1.2 Mapping functions (`h_S`, `h_M`)
- Retained signatures: `h_S: R^16 -> Z_16` (world-level, `tau = 600`, evaluated on `C_S`) and `h_M: R^20 -> Z_16` (block-level, `tau = 20`, evaluated on `C_M`).
- **Open:** Exact parametric realization and sampling distribution of `h_S` and `h_M` (for example, whether each block redraws `h_M` independently rejecting immediate repeats, and how input vectors outside `C_S`/`C_M`, if any, map to `Z_16`).
- **Bijection not silently imposed:** Existing sources do not establish whether `h_S` and `h_M` must be bijections/permutations (`S_16`) over prototype indices or may be many-to-one maps `C -> Z_16` (balanced or unbalanced). Requiring bijections guarantees uniform marginal output values over uniform prototype draws, whereas arbitrary maps risk class skew. Owner decision required.

#### 2.1.3 `z_F (20d)` nuisance carrier
- `z_F` occupies the `20d` fast input slice prior to mixing by `Q_mix` (`20 + 20 + 16 = 56d`) and is **not** a target-generating key.
- Constraints:
  - Must carry zero mutual information with `s_{F,e}` or target `y_{e,j}` (no target-label shortcut).
  - Must **not** be silently set to zero, which would render `20` of `56` latent coordinates degenerate before mixing.
- **Open:** Exact distribution (e.g., uniform on $S^{19}$ vs. isotropic Gaussian vs. finite nuisance bank), Euclidean norm relative to `C_S` and `C_M` (so `z_F` does not trivially separate by norm after `Q_mix`!), statistical independence from `(z_M, z_S, s_{F,e})` across steps, and exact mixing interaction with `Q_mix`.

#### 2.1.4 Input sampling and support/query distinctness
- Retained structure: `K_sup = 3`, `K_qry = 1`, distinct `(z_F, z_M, z_S)` input triples across all `4` steps of an episode, sharing episode-local `s_{F,e}`, world-level `h_S`, and block-level `h_M`.
- **Distinct inputs do not imply distinct labels:** Even when `(c_S, c_M)` differ across steps, `(h_S(c_S) + h_M(c_M) + s_{F,e}) mod 16` can collide on the same `y in {0..15}`.
- **Open:** Prototype sampling distribution over `C_S` and `C_M` (i.i.d. uniform vs. stratified/round-robin block scheduling), whether distinctness requires distinct `(c_S, c_M)` pairs or merely distinct `(z_F, z_M, z_S)` triples (warning: differing only in nuisance `z_F` while keeping `(c_S, c_M)` identical would re-enable the `y_q = y_sup` copy shortcut!), and collision policy for repeated target labels inside an episode.

#### 2.1.5 Predictive Identifiability and Bayes-Optimal Accuracy Qualification (`hat_mu_bayes_opt = 1.0`)
- Retained owner target: zero label noise (deterministic target generation), with **`hat_mu_bayes_opt = 1.0` preserved strictly as an unverified design assertion**, not a proved theorem. Three distinct concepts must be separated:

1. **Parameter identifiability (hidden generative parameters):** Whether hidden objects (`Q_mix`, `C_S`, `C_M`, `h_S`, `h_M`, `s_{F,e}`) can be recovered uniquely from permitted observations. Under the current `Case 3` form, full individual recovery is impossible even in principle without gauge fixing, due to two exact observational symmetries:
   - *Block-orthogonal latent gauge:* Assuming the allowed parameter spaces for `Q_mix`, the prototype banks (`C_S`, `C_M`), and the nuisance carrier (`z_F`) remain invariant under block-orthogonal rotations (an assumption that must be re-verified once prototype geometry and `z_F` are fixed in §2.1.1 and §2.1.3), for any $G = \operatorname{diag}(G_F, G_M, G_S) \in O(20) \times O(20) \times O(16)$, transforming $(Q_{\text{mix}}, C_S, C_M, \mathbf{z}_F) \mapsto (Q_{\text{mix}} G^\top, G_S C_S, G_M C_M, G_F \mathbf{z}_F)$ with $h_S'(G_S \mathbf{z}_S) = h_S(\mathbf{z}_S)$ and $h_M'(G_M \mathbf{z}_M) = h_M(\mathbf{z}_M)$ leaves every `56d` mixed observation $\mathbf{x} = Q_{\text{mix}}\mathbf{z}$ and every target label identical.
   - *Additive modular gauge:* For any world constant $c_S \in \mathbb{Z}_{16}$ and block constants $c_{M,b} \in \mathbb{Z}_{16}$, shifting $h_S \mapsto (h_S + c_S) \bmod 16$, $h_{M,b} \mapsto (h_{M,b} + c_{M,b}) \bmod 16$, and $s_{F,e} \mapsto (s_{F,e} - c_S - c_{M,b}) \bmod 16$ (for every episode $e$ in block $b$) leaves every label $y_{e,j}$ invariant.
   Non-identifiability up to these equivalence classes does **not** prevent perfect query prediction when all observationally equivalent configurations predict the same label.

2. **Predictive identifiability (query label given permitted observables):** Define the permitted observable information available when answering query $q$ of episode $e$ as:
   $$O_{e,q} = \Big(\{(\mathbf{x}_{e,j}, \mathbf{s}_{e,j}, y_{e,j})\}_{j=1}^{K_{\text{sup}}},\; (\mathbf{x}_{e,q}, \mathbf{s}_{e,q}),\; \mathcal{H}_{<e}\Big)$$
   where `x` is `mixed_obs_56d`, `s` is `query_selector (7d)` (`0_7` on support per `S3-D2`, one-hot on query), `y_{e,j}` are the `K_sup = 3` permitted support labels (`LearningFeedback`, `ADR-013`), and $\mathcal{H}_{<e}$ denotes the prior-episode history from episodes $1, \dots, e-1$ of the same run (always excluding hidden `Q_mix`, `C_S`, `C_M`, `h_S`, `h_M`, `s_{F,e}`, verifier-only tags, prior query labels, and future episodes $> e$). **Unresolved history policy:** Authoritative sources do not specify which of the two non-equivalent definitions below governs $\mathcal{H}_{<e}$ (choosing one changes the observable information and can change $P(Y_q \mid O_{e,q})$, because unlabeled query inputs expose additional samples of `Q_mix`, `C_S`, `C_M`, and support-to-query structure):
   - *All-observation history ($\mathcal{H}_{<e}^{\text{all}}$):* prior support observations, support selectors, support labels, and prior query observations/selectors, excluding prior query labels.
   - *Support-only history ($\mathcal{H}_{<e}^{\text{sup}}$):* prior support observations, support selectors, and support labels only, excluding prior query observations/selectors and prior query labels.
   Neither policy is selected here. Once a history policy, prior, and data-generating distribution are specified, predictive identifiability holds for history $O_{e,q}$ iff no two latent configurations consistent with $O_{e,q}$ (in the support of the posterior) produce different query labels $Y_q$.

3. **Bayes-optimal query accuracy:** Over the conditional label distribution induced by the observation model and prior (for an unrestricted predictor with full access to $O_{e,q}$, separate from any finite `C_byte` memory constraint):
   $$\mu_{\text{Bayes}} = \mathbb{E}_{O_{e,q}}\!\left[\max_{y \in \{0, \dots, 15\}} P(Y_q = y \mid O_{e,q})\right]$$
   Achieving $\mu_{\text{Bayes}} = 1.0$ requires:
   $$P\big(Y_q = y^*(O_{e,q}) \mid O_{e,q}\big) = 1 \quad \text{almost surely.}$$
   Zero label noise ensures $Y_q$ is a deterministic function of latent variables; it does **not** establish that $P(Y_q = y^*(O_{e,q}) \mid O_{e,q}) = 1$ almost surely. *(Note: `O_{e,q}` itself depends on how prior meta-training worlds `0-99` inform the population prior; that prior is not yet formally specified in `P00`.)*

- **Reassessment of the four prior conditions (replacing Rev 2's over-strong "all of" list):**

| Former Rev 2 Condition | Corrected Classification | Mathematical Rationale |
| :--- | :--- | :--- |
| **1. Full recovery of `Q_mix` (`1,540` DoF) and `h_S`** | **Parameter identifiability only; sufficient (with `h_M`, `s_{F,e}`), NOT necessary; not established by sources** | Both are unidentifiable individually due to block-orthogonal (`O(20) x O(20) x O(16)`) and additive modular (`Z_16`) gauges. Prediction needs only the composite map on queried inputs (not the `20d` nuisance slice of `Q_mix`). |
| **2. Recovery of `h_M` on queried prototype `c_{M,q}` prior to query `e`** | **Sufficient (up to gauge, with `h_S`, `s_{F,e}`), NOT necessary in general; not established by sources** | Gauge-shifted `h_M` cannot be recovered uniquely. Even without prior block observation of `c_{M,q}`, if `c_{M,q} = c_{M,j}` for some episode support step `j` (with `c_{S,q} != c_{S,j}`), then `h_M(c_{M,q}) + s_{F,e}` cancels in $y_{e,q} \equiv y_{e,j} + h_S(c_{S,q}) - h_S(c_{S,j}) \pmod{16}$. Unspecified structural constraints (such as bijections) could also force unseen entries by elimination. |
| **3. Recovery of `s_{F,e}` from `1` support label (given exact `h_S`, `h_M`)** | **Sufficient (up to gauge, given `h_S`, `h_M` on relevant inputs), NOT necessary in general** | `s_{F,e}` is never unique without gauge fixing. If query matches a support step on `c_{M,q} = c_{M,j}` (or `c_{S,q} = c_{S,j}`), `s_{F,e}` cancels out in $y_{e,q} - y_{e,j} \pmod{16}$. Recovery up to gauge becomes necessary only when the episode-local offset does not cancel between query and support. |
| **4. Unique distinguishability of `C_S` and `C_M` after `Q_mix` with no norm/nuisance ambiguity or duplicate `(c_S, c_M)`** | **Compound: (a) non-collision of conflicting labels is necessary for predictive identifiability; (b) individual prototype-ID recovery is parameter identifiability / sufficient, NOT necessary; (c) barring duplicate `(c_S, c_M)` is experimental design (anti-copy-shortcut); overall not established by sources** | If two inputs produce the same mixed `x` (via `z_F` overlap) yet different labels, predictive identifiability fails. Distinct prototypes sharing the same `h_S` or `h_M` value do not harm prediction. Forbidding duplicate `(c_S, c_M)` across support and query prevents a trivial copy shortcut (§1.1, §2.1.4); it is not required for $\mu_{\text{Bayes}} = 1.0$. |

- **Closed-form coupon-collector calculation and limited scope:** Using exact inclusion-exclusion over `K = 16` prototypes under `3` **uniform i.i.d. draws per episode** (counting labeled support draws only, ignoring unlabeled query vectors and assuming zero structural elimination across prototypes):
  - After `10` episodes (`n = 30` draws): `P(all 16 seen) = 0.046290`, `P(at least 1 unseen) = 0.953710` (`~0.9537`), `E[unseen] = 2.308119` (`~2.31`).
  - After a full `20`-episode block (`n = 60` draws): `P(all 16 seen) = 0.704698`, `P(at least 1 unseen) = 0.295302` (`~0.2953`), `E[unseen] = 0.332963` (`~0.33`).
  - *(Reference: `E[T]` to observe all `16` prototypes is `2436559/45045 ≈ 54.0917` uniform i.i.d. draws.)*
  - **Limited interpretation:** This establishes incomplete prototype coverage **under uniform i.i.d. sampling only**. It does **not**, by itself, prove $\mu_{\text{Bayes}} < 1.0$, because: (i) the sources do not establish uniform i.i.d. sampling over `C_M` for support or query steps, (ii) `c_{M,q}` is not established as independently drawn from the same distribution, (iii) support-query cancellation (`c_{M,q} = c_{M,j}`) or future structural constraints on `h_M` could yield $P(Y_q \mid O_{e,q}) = 1$ despite an unseen block entry, and (iv) query-label entropy on early episodes depends on the unspecified prior and observation history.

- **Unresolved proof obligations required before upgrading `hat_mu_bayes_opt = 1.0` from assertion to established value:**
  1. Exact permitted observation set $O_{e,q}$, including selecting between $\mathcal{H}_{<e}^{\text{all}}$ (all-observation history) and $\mathcal{H}_{<e}^{\text{sup}}$ (support-only history) and specifying how meta-training worlds `0-99` define prior knowledge.
  2. Joint distribution / prior over `(Q_mix, C_S, C_M, h_S, h_M, s_{F,e}, z_F)` (none fully specified in current sources).
  3. Exact support and query sampling distributions over `C_S`, `C_M`, and `z_F` (including whether query prototypes share the support distribution).
  4. Whether `K_sup = 3` support labels supply sufficient information about the episode-local offset `s_{F,e}` (or cancel it) relative to query `q`.
  5. Whether query-relevant composite mappings (not necessarily full hidden parameters) can be inferred from observable history $\mathcal{H}_{<e}$ plus episode-$e$ support.
  6. Whether two latent configurations observationally equivalent under $O_{e,q}$ (inside the posterior support) can produce different query labels $Y_q$ (including mixed-vector collisions under `z_F`).
  7. Whether the induced conditional query-label distribution satisfies $P(Y_q = y^*(O_{e,q}) \mid O_{e,q}) = 1$ almost surely across the evaluation horizon (note: no prior, burn-in window, or stratified sampling scheme is proposed or assumed here).

---

### 2.2 `S4-D2` Conditional Selection: `TB-3` (Continuous `47d` Hash Base Partition)

**In-session owner selection (`2026-12-22`):** **`TB-3` — CONDITIONAL SELECTION ONLY.** `TB-3` is **not** mathematically closed, **not** execution-ready, and must **not** be propagated as a finalized generator until every open definition below is closed. `TB-1` and `TB-2` remain unselected.

**Two independent properties that must not be conflated:**
1. *Full-dimensional input coverage in the `47d` rotated basis `[Q_A (23d), Q_B (24d)]`* (preventing `W_ood` support shortcuts per `ADR-011 D1a`, [`e00_5_h6_probe_fixture_spec.md §2.1:44`](../specifications/e00_5_h6_probe_fixture_spec.md#L44)).
2. *Exact or approximate uniformity over the `16` output classes `{0..15}`.*
Neither property implies the other: an input distribution can span all `47d` while concentrating output labels on a subset of classes, and a `16`-way balanced partition can depend on a low-dimensional subspace without spanning `47d`.

#### 2.2.1 Required open definitions for `TB-3` (none guessed here)
1. Exact `47d` input domain (e.g., `S^22 x S^23`, `S^46`, `R^47`, or bounded box).
2. Exact input distribution on that domain (e.g., isotropic Gaussian, uniform on product of spheres, or structured mixture).
3. Exact `16`-way base partition function `b: Domain -> {0..15}`.
4. Scope of the base partition: deterministic global function, world-fixed (`world_seed`), or task-local (redrawn per abrupt shift or task).
5. Constructive algorithm producing the partition.
6. How class balance is guaranteed analytically or measured empirically.
7. Whether **exact** `1/16` marginal/population class balance is mathematically guaranteed or only approximated.
8. How full-`47d` input coverage is established (analytical support vs. empirical verification).
9. Per-task matrix rank / covariance / `W_ood`-projection coverage checks (confirming no single task collapses below `47d` effective support).
10. How `pi_t in S_16` composes with the base partition (`y_t(x) = pi_t(b(x))`).
11. How gradual `2/16` transposition swaps operate on the resulting `16` class labels (preserving `S_16` closure on the fixed base partition `b`).
12. Verification that `c_shift(t, w) in S^15` preserves `|<c_inv, c_shift>| <= 0.45` ([`e00_5_h6_probe_fixture_spec.md §2.1:40`](../specifications/e00_5_h6_probe_fixture_spec.md#L40)) independently of `b` and `pi_t`.

#### 2.2.2 Dimensional corrections for unselected `TB-1` and `TB-2`
- **`TB-1` (world-fixed `8+8` discrete grid, unselected):** A single bank of `8` `U` vectors and `8` `V` vectors contains at most `16` linearly independent vectors; its linear span cannot exceed `16d` inside the `47d` stimulus space (`16 < 47`), so it cannot achieve full `47d` coverage.
- **`TB-2` (task-local `8+8` discrete pairs, unselected):** Drawing fresh `8+8` banks across tasks may improve *aggregate* coverage across many tasks, but each individual task still spans at most `16d`, so `TB-2` does **not** establish full-`47d` per-task coverage without an additional construction and proof.

#### 2.2.3 Balance qualification for sign/hash partitions (correcting unsupported exact-balance wording)
Do **not** claim that a generic random-projection sign hash automatically produces exact joint `1/16` class balance. Distinguish four separate properties:
- *Marginal balance of one sign bit:* `P(b_k = 1) = 1/2` holds for any symmetric zero-mean input distribution and any nonzero hyperplane normal `w_k`.
- *Joint distribution of all `4` output bits:* Dependent on pairwise angles between hyperplane normals. By Sheppard's formula for isotropic Gaussian inputs, $P(b_i = b_j) = \frac{1}{2} + \frac{1}{\pi}\arcsin(\cos(\mathbf{w}_i, \mathbf{w}_j))$, which deviates from `1/2` whenever $\langle \mathbf{w}_i, \mathbf{w}_j \rangle \neq 0$ (e.g., $\rho = 0.50 \implies P(b_i = b_j) = 0.6667$, 2-bit cells `0.3333` vs. `0.1667`).
- *Exact joint `1/16` class balance:* Requires additional structure such as `4` **mutually orthogonal** hyperplane normals under an orthogonally invariant distribution (e.g., isotropic Gaussian or Haar sphere), or an explicit equal-measure cell construction.
- *Approximate empirical balance:* Finite-sample balance inside one task of size `N_adapt` fluctuates even when population probabilities equal `1/16`.

---

## 3. Compute-Bound Items (Preserved Open; Zero Values Invented)

None of the items below can be closed while `Implementation Scope: FROZEN` (`0` `.py` files, `0` measurements):

1. **`S3-D1` CPU feasibility:** Wall-clock time of `E00.6` `2,400` steps/run (`600 x (3 + 1)`) vs. `ADR-002` `< 5 min/seed`.
2. **`S3-D4` empirical runtime & sensitivity:** Actual cost and stability of `C = (1, 30, 150)` vs. `C_eq = (3, 3, 3)` (and optional unmatched `(1, 1, 1)`).
3. **`S4-D2` schedule integers:** Exact `(K_abrupt, K_grad)` fitting pilot `T = 200` and confirmatory `T in {500, 1000, 2000}`.
4. **`S4-D3` adaptation budget:** Exact `N_adapt` steps per task `t` (identical across `T_shift` and `Fresh-Init Single-Task`, sized inside `< 5 min/seed`).
5. **`E1a-D1` pilot outputs:** Exact fitted `tau_b^*` values, `tau_boundary_hit` rates, `tau_degenerate_flag` counts, and `ECE` bin occupancy histograms on pilot `seeds 0-4` / `worlds 100-124`.
6. **`E004-D3` mask margin:** Exact `m_mask^{E00.4}` constant checked across `50` worlds x `200` masks in `20d` on `(E = 20, R = 3)`.
7. **`E004-D1` constructive DAG verification:** Generator-level check confirming `>= 257` rel-labeled acyclic edges on `(20, 3)` satisfy `ADR-011 D3-4` multi-branching without prohibited shortcuts (Wave 1 unit test post-unlock).

---

## 4. Queued Post-Ratification Propagations (NOT Applied Yet)

Propagation into authoritative documents happens **only after** §2 and §5 closure requirements are resolved and the owner formally ratifies this addendum:
- **`docs/DECISIONS.md`:** Append ratified `ADR-013` Addendum (leaving `ADR-000` through `ADR-013` verbatim untouched).
- **`E00_6_multitimescale_protocol.md` & `p00_synthetic_task_schemas.md §3.6`:** Record `Case 3` map, Option 1 (`C_S`, `C_M`, `h_S`, `h_M`), `z_F` nuisance carrier, distinct support-vs-query inputs, zero noise / qualified Bayes target, `QS-B` `0_7` + canonical `0..6`, `C = (1, 30, 150)`, non-overlapping window, and `C_eq = (3, 3, 3)` (+ optional unmatched `(1, 1, 1)`).
- **`p00_baseline_operational_parity_spec.md §2.1:63`:** Replace stale `C = (1, 10, 50)` vs. `(1, 1, 1)` entry with `C = (1, 30, 150)` (`97,934.6` FLOPs/support-tick) vs. `C_eq = (3, 3, 3)` (`94,167.9`, `-3.85%`) and optional unmatched `(1, 1, 1)` (`282,503.6`, `2.88x`).
- **`p00_synthetic_task_schemas.md §3.4` & `E00_4`:** Record `(E = 20, R = 3)` rel-labeled multi-edge DAG (`>= 257` edges for `16 KB` `kappa < 0.25`), explicit `R^6` relation codebook rule, and `E00.2`/`E00.4` non-reuse qualification.
- **`p00_synthetic_task_schemas.md §3.5` & `E00_5`:** Record `Candidate A` (`S_16` abrupt redraw rejecting repeat) + finalized `TB-3` specification alongside the previously queued `ADR-013 §B #7` `"regression"` wording amendment (`E00_5:10`, `p00_baseline_and_evaluation_spec.md:37`, `RPT-006:38`).
- **`p00_metric_operationalization.md §2.7`:** Record `E1a-D1` `[0.1, 50.0]` bracket/flags, primary `M = 10` (`+ {10, 15, 20}` sensitivity + occupancy), and max-score-only `tie_flag`.
- **Downstream proposal:** Revise [`ADR-014`](ADR-014_p01_environment_verification_interface_reconciliation.md) (`P01 v1.2.2`: `I1`, `I2`, `A1`, `E2`) only **after** formal addendum ratification.

---

## 5. Completed In-Session Ballot Record & Unresolved Closure Requirements

### 5.1 Completed In-Session Ballot (`2026-12-22`; Do Not Re-Vote)

| Ballot Item | Owner Selection (In-Session) | Current Status |
| :--- | :--- | :--- |
| **`§1.1-1.6`** (`S3-D1`, `S3-D2`, `S3-D4`, `S4-D2`, `E1a-D1`, `E004-D1`) | **`approve-corrections`** | Selected in-session subject to documented corrections (not formally ratified) |
| **`§2.1` Mapping family** | **Option 1 — Discrete Prototype Banks** | Selected in-session (detailed parameters open below) |
| **`§2.1` `z_F (20d)` role** | **Nuisance Carrier** | Selected in-session (distribution/norm/independence open below) |
| **`§2.2` `T_shift` base construction** | **`TB-3` — Continuous `47d` Hash Base Partition** | **Conditional selection only** (not closed, not execution-ready) |

### 5.2 Unresolved Technical Closure Requirements (Before Formal Ratification)

1. **`S3-D1` Option 1 completion (§2.1.1-2.1.5):** Fix `C_S`/`C_M` orthogonality vs. equiangularity, norm, and separation; fix `h_S`/`h_M` parametric form, redraw rule, and bijection vs. non-bijection choice; fix `z_F` distribution, norm, independence, and `Q_mix` interaction; fix prototype sampling, distinctness `(c_S, c_M)` vs. `(z_F, z_M, z_S)`, and label collision policy; and discharge the seven §2.1.5 predictive-identifiability proof obligations before upgrading `hat_mu_bayes_opt = 1.0` from unverified design assertion to an established value.
2. **`TB-3` mathematical closure (§2.2.1):** Specify all 12 open items (domain, distribution, partition function, scope, construction, balance guarantee/measurement, exact vs. approximate `1/16`, full-`47d` coverage proof, per-task rank/coverage checks, `pi_t` composition, gradual `2/16` swap rule, and `c_shift` `<= 0.45` preservation).
3. **`E00.4` relation encoding closure (§1.6):** Specify `6d` relation codebook construction rule (orthonormal/Haar `O(6)` vs. other) and confirm whether `E00.4` relation identities carry distinct protocol-local meanings from `E00.2` (`7d`).
4. **Compute-bound items (§3 #1-#7):** Remain explicitly open until separate post-unlock authorization permits execution.

### 5.3 Non-Escalation & Governance Status

- This document is **not** formal ratification and **not** authorization to propagate into [`docs/DECISIONS.md`](../DECISIONS.md).
- `P00` specifications and ratified `ADR-013` remain unchanged.
- `P01 v1.2.1 — ERRATA RECONCILIATION` remains the active engineering baseline.
- `ADR-014` (`P01 v1.2.2`), `ADR-015` (Wave 1), and `ADR-016` (Wave 2, deferred) remain untouched.
- `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`).
- No empirical validation, runtime feasibility, or Haar-check passage is claimed.
