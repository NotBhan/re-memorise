# `RPT-025`: Pre-Ratification Technical Specification Packet (`S4-a`, `E1-a`, `E1-b`, `E00.4`, `S2-a`, `S3`)

- **Report ID:** `RPT-025`
- **Date:** `2026-12-20`
- **Document Role:** Standalone pre-ratification decision-support packet (not an accepted ADR, not a `P00` or `P01` edit, and not implementation authorization)
- **Basis:** In-session owner Step 1 rulings following [`RPT-022`](RPT-022_scientific_decision_dossier.md), [`RPT-023`](RPT-023_scientific_resolution_analysis.md), and [`RPT-024`](RPT-024_e1_identifiability_audit.md)
- **Active Engineering Baseline (Unchanged):** `P01 v1.2.1 — ERRATA RECONCILIATION` (`ADR-012`, `7098eda`; historical `v1.2` preserved at `f7966fb`)
- **Governance Posture:** `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`); `docs/DECISIONS.md`, `P00`, `P01`, existing proposals, and `docs/HYPOTHESES.md` (`+3/-0` unstaged) untouched.
- **Evidence Tags:** Every technical item is labeled **`[ESTABLISHED]`** (verified from repo text or closed-form math), **`[PROPOSED SPEC]`** (draft rule awaiting owner approval), **`[UNRESOLVED ASSUMPTION]`** (depends on unmeasured or unstated fact), or **`[OWNER DECISION REQUIRED]`** (cannot close without explicit owner choice).

---

## 1. Executive summary and Step 1 rulings baseline

This packet translates the owner's in-session Step 1 directional rulings into explicit, falsifiable technical specifications and open choices so `ADR-013` can later be ratified with zero hidden defaults. Where evidence cannot close a parameter or design choice, the exact missing evidence is recorded instead of inventing a constant.

**In-session Step 1 rulings carried into this packet (not yet written into `docs/DECISIONS.md`):**
- **`S4-a`:** `Approve A` (unified `16`-class `CE` in `E00.5`; amend `"gradual bit-flip regression"` wording post-ratification).
- **`E1-a`:** `Option 3` (verifier-side nearest-prototype vector readout in `E00.1`-`E00.4`).
- **`E1` math contract:** `M2` (Haar `Q_w` + independent uniform `pi_w` on target indices, equal norms, uniform `p(k)`, shuffled order, exchangeable graphs).
- **`E1-b`:** Random draw from ordinary world `V=16` value codebook for `E00.1` `E_dist` `value_proj`.
- **`E00.3` & `RPT-003`:** Explicit `V=16` with Phase 2/3 separation in `E00.3`; typed `Y` addendum for `RPT-003` (world-local vector for `E00.1`-`E00.4`; `16`-class index for `E00.5`-`E00.6`).
- **`S2-a`:** `Scope A` (`LearningFeedback` only in `E00.5` and `E00.6`; `E00.1`-`E00.4` stay observation-only with `BL-04` parity amendment).
- **`S3.1`-`S3.5`:** Explore fixed `K_sup=3, K_qry=1`; hard session boundary at episode start only; non-leaky `query_selector (7d)` direction; verifier-only multi-band `meta_tags.band` direction; `Hope-CMS` clock ticks on support/adapt steps and freezes on read-only queries (`C=(1,10,50)` not finalized).

---

## 2. Group 1 (`S4-a`): Exact discrete gradual rule/label drift in `E00.5`

### 2.1 Established constraints `[ESTABLISHED]`
- `T_inv` (`t = 1..20`) uses `Q_A in O(23)`, `Q_B in O(24)`, `U_w` (`8` primitives), `V_w` (`8` primitives), `f_w: U_w -> {0..3}`, `g_w: V_w -> {0..3}`, and `16`-class label `y(u, v) = 4 f_w(u) + g_w(v) in {0..15}` ([`e00_5_h6 §2.1`](../specifications/e00_5_h6_probe_fixture_spec.md#L41-L47)).
- `T_shift` (`t = 21..T_max`, `T_max = 200` pilot; `{500, 1000, 2000}` confirmatory) must draw stimuli across the **full rotated `47d` bases `Q_A, Q_B`** so `W_ood` carries zero out-of-support shortcut (`ADR-011 D1a`, [`e00_5_h6 §2.1 L44`](../specifications/e00_5_h6_probe_fixture_spec.md#L44)).
- Context vectors `c_shift(t, w) in S^15` must stay within `|<c_inv, c_shift>| <= 0.45` ([`e00_5_h6 §2.1 L40`](../specifications/e00_5_h6_probe_fixture_spec.md#L40)).
- Unified `16`-class `CE` applies across `T_inv`, `T_shift`, `BL-04`, and `Fresh-Init Single-Task` (`S4-a = Approve A`). This is a **discrete non-stationary drift adaptation** inspired by Dohare et al. (2024), **not** a replication of Dohare's real-valued scalar `MSE` Slowly-Changing Regression benchmark ([`RPT-023 §3.1`](RPT-023_scientific_resolution_analysis.md)).

### 2.2 Candidate discrete drift constructions `[PROPOSED SPEC]`

Both candidates preserve uniform `1/16` class balance per task `t`, full `47d` stimulus support, and single `16`-class `CE` loss:

| Component | Candidate `S4-C1`: Factored Table Gradual Drift | Candidate `S4-C2`: Discrete `L_bits` State-Flip Drift |
| :--- | :--- | :--- |
| **Stimulus generation** | Full `Q_A` (`23d`) + `Q_B` (`24d`) basis pairs `(u, v)` with identical norm distribution to `T_inv` (task-local `U_t, V_t` or full `Q_A, Q_B` discrete codebook). | Binary latent vector $\mathbf{b}_t \in \{0, 1\}^{L_{\text{bits}}}$ embedded orthogonally inside `47d` `Q_A, Q_B`, plus random nuisance bits. |
| **Abrupt shift (every `K_abrupt` tasks)** | Redraw independent class permutation $\pi_t \sim \operatorname{Unif}(S_{16})$ (or redraw full `f_t, g_t` tables); reassigns `15/16` labels in expectation. | Redraw all $L_{\text{bits}}$ bits / rule map uniformly. |
| **Gradual drift (every `K_grad` tasks)** | Apply exactly one elementary change: either swap two class outputs in the `16`-class table (affecting `2/16` classes = `12.5%`), or reassign one primitive's factor `f_t(u) -> (f_t(u) + 1) mod 4` (affecting `4/16` = `25%` of pairs). | Flip exactly `1` bit of $\mathbf{b}_t$ selected uniformly at random without immediate reversal, updating the discrete class lookup `y = h(b_t, stim) mod 16`. |
| **Uniform `1/16` balance** | Exact (bijection on `{0..15}` preserves uniform prior). | Requires explicit parity/XOR balance check in `h`. |
| **Alignment with `T_inv` / `e00_5_h6`** | Direct (uses identical `(f_t, g_t)` `4 x 4` factor algebra and full `47d` Haar `Q_A, Q_B`). | Weaker (re-introduces binary-bit input structure different from `T_inv` Haar primitives). |

### 2.3 Required wording amendments (deferred until post-ratification) `[PROPOSED SPEC]`
1. [`E00_5_distribution_shift_protocol.md L10`](../../Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/E00_5_distribution_shift_protocol.md#L10): replace `"gradual bit-flip regression (adapted from Dohare et al. 2024 slowly-changing regression)"` with `"gradual discrete rule/label drift (inspired by Dohare et al. 2024 non-stationary drift motif; evaluated under unified 16-class CE, not scalar MSE regression)"`.
2. [`p00_baseline_and_evaluation_spec.md §2 L37`](../specifications/p00_baseline_and_evaluation_spec.md#L37) and [`RPT-006 L38`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-006_Research_Gaps_and_Experimental_Agenda.md#L38): align to discrete non-stationary `16`-class drift.

### 2.4 Missing evidence and owner decisions required `[OWNER DECISION REQUIRED]`
- **`S4-D1`:** Choose **`S4-C1`** (factored table swap / single-primitive shift) vs. **`S4-C2`** (binary `L_bits` bit-flip rule).
- **`S4-D2`:** Fix exact schedule cadences **`K_abrupt`** and **`K_grad`** (relative to `T_max = 200` pilot so both abrupt and gradual shifts occur inside pilot calibration, and `T_max in {500, 1000, 2000}` confirmatory), plus `shift_type` interleaving rule (`alternating` vs. `sequential` vs. `mixed`). None are defined in `P00`; do not invent constants.
- **`S4-D3`:** Confirm **`N_adapt`** steps per task `t` (currently symbolic in `p00 §3.5 L182` and `P01 §2.3 L114`).

---

## 3. Group 2 (`E1-a`): Verifier-side nearest-prototype readout specification

### 3.1 Established contract constraints `[ESTABLISHED]`
- Outer readout width remains `d_out = 24` (`parity §1 L17`, zero parameter-count change across all `21` registered topologies in `[99,320, 100,111]`).
- Under `M2`, all world prototypes satisfy $\|\mathbf{v}_j^{(w)}\|_2 = 1$ for $j \in \{0, \dots, V-1\}$ (`V=16` in `E00.1`/`E00.3`, `V=24` in `E00.2`, `d_val=20` in `E00.4` with `E` pending §5).
- Learner never receives world codebook $B_w$ or global index `k`; verifier retains $B_w$ exclusively inside `src/verification/`.
- `E00.3` Phase 2 `AUROC_contra` stays computed from internal pre-update surprise $\varsigma_t$ and prior uncertainty $U_{t-1}$ (independent of verifier temperature $\tau$).

### 3.2 Proposed verifier scoring math `[PROPOSED SPEC]`
1. **Vector slice:** Take $\hat{\mathbf{v}} = \text{out}[0:d_{\text{val}}] \in \mathbb{R}^{d_{\text{val}}}$ (`d_val = 24` for `E00.1`-`E00.3`; `d_val = 20` for `E00.4`, ignoring trailing `4` dims consistently across all models).
2. **Similarity metric (cosine similarity):**
   $$s_j(\hat{\mathbf{v}}) = \frac{\langle \hat{\mathbf{v}},\, \mathbf{v}_j^{(w)} \rangle}{\|\hat{\mathbf{v}}\|_2 \, \|\mathbf{v}_j^{(w)}\|_2}, \qquad j \in \{0, \dots, V-1\}$$
   Predicted prototype index: $\hat{k} = \arg\max_j s_j(\hat{\mathbf{v}})$ (ties broken deterministically by smallest index $j$ only if exact float32 equality occurs; log `tie_flag = True`). Under unit-norm $\hat{\mathbf{v}}$ and $\mathbf{v}_j^{(w)}$, $\arg\max_j s_j$ equals $\arg\min_j \|\hat{\mathbf{v}} - \mathbf{v}_j^{(w)}\|_2^2$.
3. **Temperature / logit scaling (`ADR-007` compliant, zero arbitrary constants):**
   $$\ell_j(\tau) = \tau \cdot s_j(\hat{\mathbf{v}}), \qquad p_j(\tau) = \frac{\exp(\tau \cdot s_j(\hat{\mathbf{v}}))}{\sum_{m=0}^{V-1} \exp(\tau \cdot s_m(\hat{\mathbf{v}}))}, \qquad \tau > 0$$
   - Fit $\tau^* = \arg\min_{\tau \in [\tau_{\min}, \tau_{\max}]} \text{NLL}_{\text{pilot}}(\tau)$ strictly on **pilot `seeds 0-4` / `worlds 100-124`** (1-parameter convex scalar objective in $\tau$ for fixed $s_j$). Freeze $\tau^*$ in `pilot_calibration_manifest.json` before confirmatory `worlds 125-149`.
   - **Per-model vs. global $\tau^*$ trade-off:**
     - *Option `T1` (per-baseline-family $\tau_b^*$):* Standard post-hoc temperature scaling; isolates calibration sharpness per architecture without changing `argmax` accuracy, preventing an uncalibrated baseline from looking worse on `ECE` purely from raw output norm/margin scale.
     - *Option `T2` (single shared $\tau_{\text{shared}}^*$ per experiment):* Directly compares raw cosine-margin sharpness across architectures, though a model with narrower cosine spread may suffer elevated `ECE` even when perfectly rank-ordered.
     - Reporting **uncalibrated margin metrics** (top-1 cosine margin $s_{(1)} - s_{(2)}$, accuracy) *alongside* $\tau^*$-calibrated `NLL` and `ECE` preserves `ADR-004` unbundling.
4. **`ECE` definition:** Equal-width binned Expected Calibration Error over $p_{\max} = \max_j p_j(\tau^*)$ vs. $\mathbb{I}[\hat{k} = k]$ (`p00_metric_operationalization.md §2.7 L75`). **Gap found `[ESTABLISHED]`:** `p00_metric_operationalization.md §2.7` does **not** fix bin count $M$ (common values `10` or `15`); `M` must be fixed by owner ruling pre-ratification rather than invented here.
5. **Norm-collapse guard (fail-closed, zero silent epsilon hiding):**
   - If $\|\hat{\mathbf{v}}\|_2 < \epsilon_{\text{norm}}$ (proposed candidate: $\epsilon_{\text{norm}} = 10^{-6}$ in `float32`, matching near-underflow float32 magnitude) **or** any element is `NaN`/`Inf`:
     - Do **not** add $\epsilon$ to the denominator (which silently maps near-zero noise vectors to arbitrary unit directions!).
     - Set $p_j = 1/V$ (uniform abstention probability), set `is_correct = False`, and emit `norm_collapse_flag = True` plus raw `pred_norm_l2` in `QueryEventRecord` (`ADR-004`).
   - Log mean/min/fraction-collapsed of `pred_norm_l2` per run so norm collapse cannot hide behind chance-level `ECE = 0`.
6. **Vector-space training objective (meta-train `worlds 0-99`):** Under `Option 3`, `E00.1`-`E00.4` cannot train against fixed class index `k` via `Head CE` during `worlds 0-99`. Candidate losses are: (a) cosine loss $1 - \cos(\hat{\mathbf{v}}, \mathbf{v}_{\text{target}}^{(w)})$ (risks norm drift unless paired with norm guard), (b) `MSE` $\|\hat{\mathbf{v}} - \mathbf{v}_{\text{target}}^{(w)}\|_2^2$ (anchors $\|\hat{\mathbf{v}}\|_2 \to 1$ automatically when targets lie on $S^{d-1}$!), or (c) `MSE` + explicit unit-norm penalty. Note `MSE` on unit-sphere targets avoids pure-cosine scale degeneracy while staying strictly $O(d)$-equivariant and independent of `k`.

### 3.3 Missing evidence and owner decisions required `[OWNER DECISION REQUIRED]`
- **`E1a-D1`:** Per-baseline-family $\tau_b^*$ (`T1`) vs. shared global $\tau_{\text{shared}}^*$ (`T2`), plus exact pilot search bracket $[\tau_{\min}, \tau_{\max}]$ and verifier `ECE` bin count **`M`**.
- **`E1a-D2`:** Exact `norm_collapse_flag` threshold $\epsilon_{\text{norm}}$ (approve $10^{-6}$ or specify alternative) and confirm `is_correct = False` + uniform $p_j = 1/V$ handling.
- **`E1a-D3`:** Exact meta-train / observation-only vector loss (`MSE` vs. cosine vs. `MSE` + norm term) across `E00.1`-`E00.4` (coupled with `S2-a` §6).
- **`E1a-D4`:** Acknowledge whether `Option 3` preserves `E00.1`-`E00.4` comparability with `E00.5`-`E00.6` (`16`-class `CE` `ECE`), noting `ADR-004` forbids pooling them anyway.

---

## 4. Group 3 (`E1-b`): `E00.1` `E_dist` sampling, replacement, collision, and rejection rules

### 4.1 Established constraints `[ESTABLISHED]`
- `E00.1`: $E=32$ world entities $\mathcal{E}$, $A=4$ attributes, $V=16$ values $\mathcal{V}_w$, disjoint $|\mathcal{E}_{\text{dist}}|=32$, `N_facts in {8, 16, 24}`, `G in {0, 5, 20, 50}` ([`p00 §3.1 L128-131`](../specifications/p00_synthetic_task_schemas.md#L128-L131)).
- Step `G` values `20` and `50` strictly exceed `V = 16` (`20 > 16`, `50 > 16`) and `G = 50` exceeds `|E_dist| = 32` (`50 > 32`). By the pigeonhole principle, **sampling distractors without replacement across `G` is mathematically impossible for both `v_dist` (`G >= 20`) and `e_dist` (`G = 50`)**.
- In-session ruling `E1-b` specifies drawing `v_dist` uniformly from the ordinary world value codebook $\mathcal{V}_w$ (`V=16`, same norm and subspace as `S_1`).
- Dedicated RNG stream `distractor_sampling` exists under `episode_root_seed` ([`P01 §2.1 L85`](../specifications/p01_software_architecture_and_interface_spec.md#L85)) so changing `G` does not perturb `world_geometry`, `codebook`, or `presentation_order`.

### 4.2 Proposed deterministic sampling rules `[PROPOSED SPEC]`
1. **Entity draw (`e_dist`):** Sample uniformly from $\mathcal{E}_{\text{dist}}$ (`32` entities, strictly disjoint from $\mathcal{E}$) with replacement (forced by `G = 50 > 32`).
2. **Attribute draw (`a_dist`):** Sample uniformly from the exact same `A = 4` world attributes used in `S_1`.
3. **Value draw (`v_dist`):** Sample uniformly from $\mathcal{V}_w$ (`V=16`) **with replacement** (forced by `G in {20, 50} > 16`). Uniform $p(v_{\text{dist}}) = 1/16$ preserves `M2` assumption `A-6` (distractors carry zero marginal class-frequency skew!).
4. **Collision policy (two choices; owner ruling needed):**
   - *Cross-pool collision (`S_1` vs. `E_dist`):* **Impossible** (`E` and `E_dist` are disjoint entity pools; `(e_dist, a_j)` can never overwrite or contradict an `S_1` `(e_i, a_j)` key).
   - *Within-`E_dist` `(e_dist, a_dist)` collision:* Maximum distinct distractor `(e_dist, a_dist)` pairs is $32 \times 4 = 128 \ge 50$. Two coherent policies exist:
     - **`D-C1` (i.i.d. with replacement on `(e_dist, a_dist)`):** Allows repeated distractor keys with same or different `v_dist` (simplest; tests arbitrary stream interference).
     - **`D-C2` (conflict-free unique `(e_dist, a_dist)` pairs):** Reject/resample repeated `(e_dist, a_dist)` pairs so distractors match `S_1`'s `"conflict-free unique-pair triples"` property ([`p00 §3.1 L130`](../specifications/p00_synthetic_task_schemas.md#L130)), preventing an intra-distractor contradiction rate difference from acting as a subtle statistical distractor cue (`128 >= 50` guarantees finite termination).
5. **Rejection / validation guards:**
   - Reject any `v_dist` with `| ||v_dist||_2 - 1.0 | > 1e-5` (or `v_dist == 0`) with `SpecViolationError`.
   - Confirm `E_dist` uses the exact same `cue_mask (7d)` format and `is_query = 0.0` as `S_1` (no `cue_mask` difference acting as a flag!).
   - Verify `Distractor-Only` negative control (`S_1` omitted) yields `S_probe` accuracy at chance `1/16`.
6. **Note on `E_dist` entity codebook (`RPT-024` check):** `|E| + |E_dist| = 64` vectors in $\mathbb{R}^{24}$ (`max |<u_i, u_j>| <= 0.35`, `ADR-011 D3-2` currently checked on `E=32`; confirm whether `E_dist` shares the same `<= 0.35` pairwise margin check across all `64` vectors so distractor entities do not sit at distinct angles to `S_1` entities!).

### 4.3 Owner decisions required `[OWNER DECISION REQUIRED]`
- **`E1b-D1`:** Choose **`D-C1`** (i.i.d. with replacement on `(e_dist, a_dist)`) vs. **`D-C2`** (conflict-free unique `(e_dist, a_dist)` pairs matching `S_1`).
- **`E1b-D2`:** Confirm whether `ADR-011 D3-2` `max |<u_i, u_j>| <= 0.35` spans `E union E_dist` (`64` vectors in $\mathbb{R}^{24}$) or only `E` (`32`), noting `E_dist` cue-mask format parity with `S_1`. *(Welch bound for `64` vectors in `24d`: $\sqrt{(64-24)/(24 \times 63)} \approx 0.1627 \ll 0.35$, mathematically feasible.)*

---

## 5. Group 4 (`E00.4`): Entity cardinality `E` and `50%` masked nearest-prototype margin

### 5.1 Established mathematical facts `[ESTABLISHED]`
- `p00 §3.4 L173` sets `src_entity_proj (20d)` and `dst_entity_proj (20d)` (`d_ent = 20`), `rel_hop1..3 (6d each)`, `hop_count_onehot (4d)`, `partial_flag (1d)`, `is_query (1d)`. Entity count **`E`** and relation count **`R`** are **absent** from `p00 §3.4` and `E00_4` (`RPT-021 §2 L56` cited `0..23` without a `P00` source).
- **Exact spectral / Welch bounds in $\mathbb{R}^{20}$:**
  - `E <= 20`: exact orthonormal basis $G_0 = I_{20}$ exists ($\mu = 0.0$).
  - `E = 24` (matching `RPT-021 L56` `0..23`): overcomplete; Welch bound $\mu_{\text{Welch}}(24, 20) = \sqrt{4/(20 \times 23)} \approx 0.0933$; since $24 > d+1 = 21$, no distinct $S_{24}$-symmetric Gram matrix exists in $\mathbb{R}^{20}$ (`M2` $\pi_w$ mandatory per `RPT-024 §5.2`).
  - `E = 32`: $\mu_{\text{Welch}}(32, 20) = \sqrt{12/(20 \times 31)} \approx 0.1391$.
- **Exact closed-form variance of `50%` coordinate masking on Haar-rotated orthonormal vectors:**
  Let $u_i, u_j$ ($i \neq j$) be two distinct orthonormal columns of $Q_w \sim \operatorname{Haar}(O(d))$, and keep $m$ uniformly sampled coordinates $S \subset \{1, \dots, d\}$. Using exact fourth-moment identities on the orthogonal group ($\mathbb{E}[u_{ic}^4] = \frac{3}{d(d+2)}$, $\mathbb{E}[u_{ic}^2 u_{jc}^2] = \frac{1}{d(d+2)}$, $\mathbb{E}[u_{ic} u_{jc} u_{ic'} u_{jc'}] = -\frac{1}{d(d-1)(d+2)}$ for $c \neq c'$):
  - Self-dot: $\mathbb{E}[\|u_i|_S\|_2^2] = m/d$, $\sigma_{\text{self}}(20, 10) = 0.1508$ (vs. `0.1413` for `(23, 11)` and `0.1387` for `(24, 12)` in `E00.5`).
  - Cross-dot: $\mathbb{E}[\langle u_i|_S, u_j|_S \rangle] = 0$, $\sigma_{\text{cross}}(20, 10) = 0.1094$ (vs. `0.1022` for `(23, 11)` and `0.1002` for `(24, 12)` in `E00.5`, **`+7.0%` to `+9.2%` higher variance**).
  - First-order masked cosine std: $\sigma_{\cos} \approx (d/m)\,\sigma_{\text{cross}}$ gives **`0.2187`** for `(20, 10)` (vs. `0.2136` for `(23, 11)`, `0.2003` for `(24, 12)`).
  - **Why `RPT-014`'s `0.15` cannot be copied blindly:** In [`RPT-014 §2.1`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-014_E00_5_H6_Fixture_Ratification_Review.md#L22), `>= 0.15` was validated numerically on **`M_U = 8` primitives in `23d`/`24d`**, whereas `E00.4` operates in **`20d`** (`+7%` to `+9%` higher pairwise cross-dot std) with **unknown `E`** (likely `16`-`32`, so the max over $E - 1$ competitors is strictly larger than over `7` competitors, and any $E > 20$ adds non-zero baseline coherence $\mu \ge \mu_{\text{Welch}}$!).
- **Critical `kappa < 0.25` coupling discovered `[ESTABLISHED]`:**
  At `64` float32 dims = `2,048` bits per raw observation (`obs_vec_f32`; **`4,096` bits** if `obs_mask_f32` is counted; denominator unstated in `p00 §3.4 L171`):
  - `C_byte = 1 KB` (`8,192` bits) requires **`> 16` raw `64d` steps** (`> 8` if `128d` counted).
  - `C_byte = 4 KB` (`32,768` bits) requires **`> 64` raw `64d` steps** (`> 32` if `128d` counted).
  - `C_byte = 16 KB` (`131,072` bits) requires **`> 256` raw `64d` steps** (`> 128` if `128d` counted).
  A small graph with only `12-36` atomic edges **cannot satisfy `kappa < 0.25` at `4 KB` or `16 KB`**! `E` and `R` (or total atomic edge count) must be large enough to clear `kappa < 0.25` across all evaluated `C_byte in {1, 4, 16} KB`.

### 5.2 Proposed formal margin criterion `[PROPOSED SPEC]`
For every `50%`-masked query (`partial_flag = 1`, `m = 10` unmasked coords in `src_entity_proj (20d)`):
$$\cos_S(u_i, u_i) - \max_{j \neq i,\, j \in \mathcal{E}} \cos_S(u_i, u_j) \ge m_{\text{mask}}^{E00.4}, \qquad m_{\text{mask}}^{E00.4} > 0$$
Resample masked index subset $S$ deterministically (incrementing salt inside `task_specific_randomness`) until satisfied; abort with `SpecViolationError` after bounded attempts. Also keep `rel_hop1..3 (6d)` unmasked during `50%` entity masking so relation paths stay identifiable (confirm explicitly!).

### 5.3 Missing evidence and owner decisions required `[UNRESOLVED ASSUMPTION + OWNER DECISION REQUIRED]`
- **Missing evidence:** No numerical Haar geometry simulation can be run while `Implementation Scope: FROZEN` (and `RPT-024` / `RPT-025` prohibit simulations). Exact rejection rate of `m_mask^{E00.4} = 0.15` vs. `0.10` vs. `0.20` for chosen `E` in `20d` is **`UNMEASURED`**.
- **`E004-D1`:** Set explicit entity cardinality **`E`** (`20` orthonormal vs. `24` equiangular matching `RPT-021 L56` vs. `32` or larger to satisfy `kappa < 0.25` at `16 KB`) and explicit relation count **`R`**.
- **`E004-D2`:** Define exact `bits(X_{1:t})` denominator in `kappa = bits(z_t, M_t) / bits(X_{1:t}) < 0.25` (`64d` `obs_vec_f32` = `2,048` bits/step vs. `128d` incl. mask = `4,096` bits/step) and minimum atomic-edge count `|E_atomic|` per `C_byte in {1, 4, 16} KB`.
- **`E004-D3`:** Keep **`m_mask^{E00.4}` symbolic** pending a post-unlock Haar geometry check (`50` worlds × `200` masks, matching `RPT-014` discipline) before locking `m_mask^{E00.4}` in `Gate G1`. Confirm whether `rel_hop1..3` stay unmasked when `partial_flag = 1`.

---

## 6. Group 5 (`S2-a`): `BL-04` observation-only amendments (`E00.1`-`E00.3`) and `E00.4` parity reconciliation

### 6.1 Established context `[ESTABLISHED]`
- Under `S2-a = Scope A` + `E1-a = Option 3`, `E00.1`-`E00.4` carry **zero external `LearningFeedback` labels `y_f32(24)`**.
- [`parity §3 L76-91`](../specifications/p00_baseline_operational_parity_spec.md#L76-L91) currently bills `BL-04` replay tuples as `[x_f32(128), y_f32(24)]` = `152f` (`ER`/`A-GEM`) and `+logits(24)` = `176f` (`DER++`), with `Head CE`. Feeding `y_f32(24)` to `BL-04` on `E00.1`-`E00.4` would violate [`HYPOTHESES.md §2 #4`](../HYPOTHESES.md#L33).
- Notice [`parity §3 L78-90`](../specifications/p00_baseline_operational_parity_spec.md#L78-L90) item counts did **not** subtract the mandatory `2 x 8 B = 16 B = 4f` reservoir counters (`n_seen`, `write_idx`) later added by [`P01 §5 #4 L185`](../specifications/p01_software_architecture_and_interface_spec.md#L185). *(Checked: subtracting `4f` preserves `ER` `4/24` and `2/22`, `DER++` `3/20` and `1/19`, `A-GEM` `1/21` at `152f`/`176f`.)*

### 6.2 Proposed observation-only `BL-04` tuple packing and objectives (`E00.1`-`E00.3`, optional `E00.4`) `[PROPOSED SPEC]`
- **Stored tuple (zero external `y_f32`!):**
  - `ER` / `A-GEM`: `[x_f32(128)]` = **`128` floats (`512 B`)** (contains `[obs_vec_f32(64), obs_mask_f32(64)]`; target vector `value_proj` / `dst_*_proj` already lives inside `obs_vec_f32`).
  - `DER++`: `[x_f32(128), pred_vec_f32(24)]` = **`152` floats (`608 B`)** (dark predicted-vector distillation, zero external `y_f32`; uses `24f` slot matching `d_out = 24`).
- **Self-supervised masked replay objective (prevents copy shortcut!):** On replay of a stored `is_query = 0` packet, the harness zeroes the target slice (`value_proj` / `dst_node_proj` / `dst_entity_proj`) inside the **input** fed to `BL-04`'s forward pass, sets `is_query = 1.0`, and uses the stored slice as the **`MSE` vector target** $\mathcal{L}_{\text{obs}} = \|\hat{\mathbf{v}} - \mathbf{v}_{\text{stored}}\|_2^2$ (plus $\alpha \|\hat{\mathbf{v}} - \hat{\mathbf{v}}_{\text{dark}}\|_2^2$ for `DER++`; $\beta = 1$ on $\mathcal{L}_{\text{obs}}$; **zero** `Head CE`, **zero** external labels).
- **Exact joint byte packing including `4f` (`16 B`) reservoir counters (`P_adapt`: `head=408f`, `adp+head=712f`):**

| Method | Plastic Scope | `0.25 / 1 KB` | `4 KB` (`1,024f`) | `16 KB` (`4,096f`) |
| :--- | :--- | :---: | :--- | :--- |
| **`ER` (`128f`)** | `head` (`408f+4f`) | Infeasible | **`4` items** (`924f = 3,696 B`) | **`28` items** (`3,996f = 15,984 B`) |
| **`ER` (`128f`)** | `adp+head` (`712f+4f`) | Infeasible | **`2` items** (`972f = 3,888 B`) | **`26` items** (`4,044f = 16,176 B`) |
| **`DER++` (`152f`)** | `head` (`408f+4f`) | Infeasible | **`4` items** (`1,020f = 4,080 B`) | **`24` items** (`4,060f = 16,240 B`) |
| **`DER++` (`152f`)** | `adp+head` (`712f+4f`) | Infeasible | **`2` items** (`1,020f = 4,080 B`) | **`22` items** (`4,060f = 16,240 B`) |
| **`A-GEM` (`128f`)** | `head` (`816f+4f`) | Infeasible | **`1` item** (`948f = 3,792 B`) | **`25` items** (`4,020f = 16,080 B`) |
| **`A-GEM` (`128f`)** | `adp+head` (`1,424f+4f`) | Infeasible | **Infeasible** | **`20` items** (`3,988f = 15,952 B`) |

*(Note: `EWC`, `SI`, and `CBP` keep their existing `P_adapt` footprints from `parity §3 L86-90`, swapping `Head CE` for $\mathcal{L}_{\text{obs}}$ `MSE` on `E00.1`-`E00.3` and keeping `Head CE` on `E00.5`-`E00.6`! Also note `BL-04` `E00.3` Phase 2 must compute pre-update `U`/`varsigma` **before** inserting into replay or updating weights, matching `E00_3 L12`.)*

*(Alternative note: If `E00.1` `E_dist` distractors are stored in `BL-04`'s reservoir buffer because `BL-04` sees zero distractor flag, replay mixes `S_1` and `E_dist` identically, preserving fairness with zero leakage!)*

### 6.3 `E00.4` parity reconciliation `[ESTABLISHED + OWNER DECISION REQUIRED]`
- [`E00_4 L8`](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/E00_4_compressed_inference_protocol.md#L8) and [`p00 §3.4 L174`](../specifications/p00_synthetic_task_schemas.md#L174) require **`BL-04 Oracle`** (uncompressed history $R^*(X_{1:t})$ for $\Delta_{\text{suff}}$).
- [`parity §4 L104`](../specifications/p00_baseline_operational_parity_spec.md#L104) lists `BL-01`, `BL-02a/b`, `BL-03a`, `BL-05`, `BL-05-UT`, **omitting byte-capped `BL-04`**.
- **Two clean resolutions (`owner decision required`):** **`P4-A`** keep `BL-04 Oracle` mandatory and explicitly exclude byte-capped `BL-04` from `E00.4` (matches `parity §4 L104`, cleanly separating `H4` inference depth from replay); or **`P4-B`** add observation-only `128f` `BL-04` (`ER`/`DER++`) at `4/16 KB` alongside `BL-04 Oracle`.
- **Secondary reconciliation note (`[ESTABLISHED]`):** [`derpp_2020.md L19`](../literature/papers/derpp_2020.md#L19) lists pre-joint `1/5/23` counts superseded by `parity §3` (`E00.5`/`E00.6` supervised `152f`/`176f`) and §6.2 above (`E00.1`-`E00.3` obs-only `128f`/`152f`).

### 6.4 Owner decisions required `[OWNER DECISION REQUIRED]`
- **`S2a-D1`:** Approve the observation-only masked-target `MSE` objective and `128f`/`152f` replay table (incl. `4f` counters) for `BL-04` on `E00.1`-`E00.3` (vs. removing `BL-04` from `E00.1`-`E00.3`).
- **`S2a-D2`:** Choose **`P4-A`** vs. **`P4-B`** for `E00.4` byte-capped `BL-04` (keeping `BL-04 Oracle` mandatory for $\Delta_{\text{suff}}$).
- **`S2a-D3`:** Confirm `BL-04` reservoir update on `E00.1` includes `E_dist` packets symmetrically (no hidden distractor filtering).

---

## 7. Group 6 (`S3`): `E00.6` protocol details and `RPT-020` discrepancy

### 7.1 `S3.1`: `K_sup = 3, K_qry = 1` identifiability and CPU feasibility `[ESTABLISHED + UNRESOLVED ASSUMPTION]`
- **Identifiability (pure math; no assumed rule hidden inside `E00.6`):**
  - Total episodes: `T = 600`; `56d` factors `[fast(20d); med(20d); slow(16d)]` mixed via fixed per-world $Q_{\text{mix}} \in O(56)$ (`ADR-011 D3-6`, [`p00 §3.6 L191-193`](../specifications/p00_synthetic_task_schemas.md#L191-L193)); `target_class in {0..15}` (`4` bits).
  - *If `fast` is a directly observed `20d` ephemeral vector* (with `med`/`slow` inferable from prior episodes across `tau=20, 600`), `K_sup >= 1` exposes that vector up to `Q_mix`, so `K_sup = 3` gives `3x` observation redundancy.
  - *If `fast` is an unknown discrete `4`-bit ephemeral binding/class rule* revealed through `LearningFeedback`, `K_sup = 3` labelled support steps carry at most $3 \log_2 16 = 12$ bits: **mathematically sufficient** for a `4`-bit factor identity ($\le 16$ states) when queried on the same ephemeral state, and **mathematically insufficient** to uniquely determine an arbitrary unknown `16`-class permutation ($\log_2(16!) \approx 44.25$ bits) or arbitrary `20d` linear map!
  - Because `p00 §3.6` does **not** define the exact `factor -> target_class in {0..15}` mapping, **`K_sup = 3, K_qry = 1` identifiability cannot be closed unconditionally** until the generative mapping is specified!
- **CPU feasibility (`[UNRESOLVED ASSUMPTION]`):** `600 * (3 + 1) = 2,400` total steps per run (`4x` forward steps and `3x` support/update steps relative to `600`-step single-step baseline). Actual wall-clock time vs. the `ADR-002` `< 5 min/seed` budget (`AMD Ryzen 7 5800H`, `W = 1`) is **`UNMEASURED`** under `Implementation Scope: FROZEN` (`P01 §8 L264-269`).

### 7.2 `S3.3`: Candidate `7d` `query_selector` layouts `[PROPOSED SPEC]`
Both candidates keep identical format on support and query steps, use zero target/switch-boundary bits, and preserve `d_obs = 64` (`56 + 7 + 1`):
- **`QS-A` (Structured Band Mask + Query Mode):** `[is_fast, is_med, is_slow, is_joint, sub_q0, sub_q1, sub_q2]` in `{0.0, 1.0}` (`3` single-band indicators + `1` joint indicator + `3` reserved `0.0` or factor-slot selectors). Support steps set `[0, 0, 0, 0, 0, 0, 0]` (or match active band).
- **`QS-B` (7-way One-Hot Query Mode):** Exact one-hot over `7` non-empty subsets of `{fast, med, slow}` (`2^3 - 1 = 7`!! Notice **`{F}`, `{M}`, `{S}`, `{F,M}`, `{F,S}`, `{M,S}`, `{F,M,S}`** = literally **`7` subsets**, filling all `7d` with zero wasted dimensions and clean uniform support semantics!).
*(Note: `QS-B` uses every dimension of `7d` for the non-empty power set of `{fast, med, slow}`, still tagged strictly `[PROPOSED SPEC]` and never assumed without owner approval. Also confirm `query_selector` values on `is_query = 0` support steps: all zeros vs. matching subset.)*

### 7.3 `S3.4`: Verifier-only `meta_tags.band` representation `[PROPOSED SPEC]`
`p00 §2.2 L76` currently lists `"fast | med | slow"`, which cannot represent joint `E00.6` queries or non-`E00.6` protocols. Two clean verifier-only options (`band` stays strictly excluded from `ModelInputPacket` and `LearningFeedback`):
- **`BE-A` (Closed 5-value enum):** `band: Literal["fast", "med", "slow", "joint", "none"]` (simple flat JSON; matches `ADR-013` draft proposal style).
- **`BE-B` (Multi-label tuple):** `band_set: tuple[Literal["fast", "med", "slow"], ...]` where `()` = non-`E00.6`, `("fast",)` = single-band fast, `("fast", "med", "slow")` = joint 3-band query (exact support for `QS-B` 2-band subsets like `("fast", "med")` without inventing `"joint"` strings!).

### 7.4 `S3.5`: `Hope-CMS` clock-period reconciliation (`K_sup = 3` support-step clock) `[ESTABLISHED + PROPOSED SPEC]`
Under Step 1 ruling `S3.5`, the CMS clock ticks on **support/adapt steps** (matching `Nested Learning / Hope` `arXiv:2512.24695 §7` sequence-step indexing, [`RPT-011 §2`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-011_Deep_Reading_Verification_Titans_Hope_CL_PC.md#L28-L29)) and freezes on read-only query steps. Across `T = 600` episodes at `K_sup = 3` -> **`1,800` total clock ticks**:

| Candidate `C = (C^(1), C^(2), C^(3))` | Total Updates Over `1,800` Ticks | Effective Period (Episodes) | Alignment With `tau = (1, 20, 600)` |
| :--- | :---: | :---: | :--- |
| **Unscaled `C = (1, 10, 50)`** *(do NOT keep!)* | `(1800, 180, 36)` | `(0.33, 3.33, 16.67)` ep | **Broken:** slow band (`16.67` ep) updates *faster* than `tau_med = 20` ep! |
| **Episode-preserved `C = (1, 30, 150)`** (`K_sup`-scaled) | `(1800, 60, 12)` | `(0.33, 10.0, 50.0)` ep | Matches episode-clock update count `(600->1800 fast, 60 med, 12 slow)`. |
| **Exact `tau`-matched `C = (1, 60, 1800)`** | `(1800, 30, 1)` | `(0.33, 20.0, 600.0)` ep | Slow band updates once (`1` tick at end; degenerate unless initialized/trained mid-stream!). |
| **Balanced candidate `C = (3, 30, 150)` or `(3, 60, 300)`** | `(600, 60, 12)` or `(600, 30, 6)` | `(1, 10, 50)` or `(1, 20, 100)` ep | Aligns fast=1 ep; keeps slow band active (`6`-`12` updates) across `600` ep. |

*(Rate-Equalized Control note: Using the identical support-step clock, `C_eq = (1, 1, 1)` executes `3 * 1,800 = 5,400` band updates, which is **`2.68x`** more FLOPs than `(1, 10, 50)` and **`2.88x`** more than `(1, 30, 150)` (`3.00 / (1 + 1/30 + 1/150) = 2.8846x`, exact!). Owner must also choose whether Rate-Equalized sets `C_eq = (1, 1, 1)` [unmatched update FLOPs] or adds a compute-matched uniform rate `C_eq = (c, c, c)` where `3/c = 1/C1 + 1/C2 + 1/C3`!)*

### 7.5 `RPT-020 L33` multiplier discrepancy resolved `[ESTABLISHED]`
Exact verification of [`p00_baseline_operational_parity_spec.md §2.1 L63`](../specifications/p00_baseline_operational_parity_spec.md#L63) and [`RPT-020 L33`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-020_Day003_Baseline_Operational_Parity_Spec.md#L33):
- Single-band parameters: `(182 * 64 + 64) + (64 * 182 + 182) + 2 * 182 = 23,906` floats (`3 * 23,906 = 71,718f = 286,872 B = 280.15 KiB`, exact match to `parity §2.1 L63`).
- Amortized update FLOPs at `C = (1, 10, 50)`: `105,468` FLOPs/step.
- Implied single-band update cost: `105,468 / (1 + 1/10 + 1/50) = 105,468 / 1.12 = 94,167.86` FLOPs (`~3.94 * p_band`, matching one `182->64->182+LN` fwd+bwd pass).
- Rate-Equalized `C = (1, 1, 1)` amortized update FLOPs: `3.00 * 94,167.86 = 282,504` FLOPs/step.
- **Exact ratio of `(1, 1, 1)` to `(1, 10, 50)`:** `3.00 / 1.12 =` **`2.6786x` (`2.68x`)**, **not `3.00x`**.
- **Origin of discrepancy:** `RPT-020 L33` wrote `"amortized vs 3.00x (1,1,1)"`, conflating the `(1, 1, 1)` **single-band multiplier (`3.00`)** with the ratio against **`105,468` (`2.68x`)**. Record this erratum for post-ratification `RPT-020` / `parity §2.1` cleanup (no file edited here).

### 7.6 Owner decisions required for Group 6 (`S3`) `[OWNER DECISION REQUIRED]`
- **`S3-D1`:** Define exact `E00.6` `factor -> target_class in {0..15}` mapping so `K_sup = 3` identifiability can be verified mathematically (and confirm `(K_sup, K_qry) = (3, 1)` provisionally pending post-unlock CPU dry-run).
- **`S3-D2`:** Select `query_selector (7d)` layout (**`QS-A`** vs. **`QS-B`**, plus support-step contents).
- **`S3-D3`:** Select verifier-only band representation (**`BE-A`** 5-value enum vs. **`BE-B`** multi-label tuple).
- **`S3-D4`:** Select exact `Hope-CMS` periods `C = (C^(1), C^(2), C^(3))` on the `K_sup = 3` support-step clock (do not retain `(1, 10, 50)` unscaled!) and specify Rate-Equalized `C_eq` (frequency-only `(1, 1, 1)` vs. compute-matched uniform `C_eq`).

---

## 8. Consolidated owner sign-off ballot (required before `ADR-013` ratification)

| Ballot ID | Group | Decision Required | Status |
| :---: | :---: | :--- | :---: |
| **`S4-D1`** | `S4-a` | `S4-C1` (factored table swap / single-primitive drift) vs. `S4-C2` (`L_bits` binary flip) | **OPEN** |
| **`S4-D2`** | `S4-a` | Exact `K_abrupt`, `K_grad`, and shift interleaving schedule (pilot `T=200` + confirmatory `500/1000/2000`) | **OPEN** |
| **`S4-D3`** | `S4-a` | Exact `N_adapt` adaptation steps per task `t` in `E00.5` | **OPEN** |
| **`E1a-D1`** | `E1-a` | `T1` (per-family $\tau_b^*$) vs. `T2` (global $\tau_{\text{shared}}^*$), bracket $[\tau_{\min}, \tau_{\max}]$, and `ECE` bin count `M` | **OPEN** |
| **`E1a-D2`** | `E1-a` | Collapse threshold $\epsilon_{\text{norm}}$ (proposed `1e-6`) + `is_correct=False` / uniform $1/V$ rule | **OPEN** |
| **`E1a-D3`** | `E1-a` | Meta-train / obs-only vector loss (`MSE` vs. cosine vs. `MSE` + norm term) | **OPEN** |
| **`E1b-D1`** | `E1-b` | `D-C1` (i.i.d. `(e_dist, a_dist)`) vs. `D-C2` (conflict-free unique `(e_dist, a_dist)`) | **OPEN** |
| **`E1b-D2`** | `E1-b` | Extend `ADR-011 D3-2` `<= 0.35` check across `E union E_dist` (`64` vectors) vs. `E` (`32`) only | **OPEN** |
| **`E004-D1`** | `E00.4` | Explicit entity count `E` (`20` vs. `24` vs. `>= 32`) and relation count `R` | **OPEN** |
| **`E004-D2`** | `E00.4` | `bits(X_{1:t})` denominator (`64d` = `2,048` vs. `128d` = `4,096` bits/step) & min atomic edges for `kappa < 0.25` | **OPEN** |
| **`E004-D3`** | `E00.4` | Keep `m_mask^{E00.4}` symbolic pending post-unlock Haar check; confirm `rel_hop1..3` unmasked | **OPEN** |
| **`S2a-D1`** | `S2-a` | Approve `BL-04` obs-only masked-target `MSE` + `128f`/`152f` replay table (incl. `4f` counters) for `E00.1`-`E00.3` | **OPEN** |
| **`S2a-D2`** | `S2-a` | `E00.4` byte-capped `BL-04`: `P4-A` (exclude, keep Oracle) vs. `P4-B` (add `128f` obs-only) | **OPEN** |
| **`S2a-D3`** | `S2-a` | Confirm `BL-04` stores `E_dist` packets symmetrically on `E00.1` (zero distractor filtering) | **OPEN** |
| **`S3-D1`** | `S3` | Exact `E00.6` `factor -> target_class` map (closing `K_sup=3` identifiability) + provisional `(3, 1)` pending CPU dry-run | **OPEN** |
| **`S3-D2`** | `S3` | `query_selector (7d)`: `QS-A` vs. `QS-B` (+ support-step contents) | **OPEN** |
| **`S3-D3`** | `S3` | Verifier-only band field: `BE-A` (`5`-value enum) vs. `BE-B` (multi-label tuple) | **OPEN** |
| **`S3-D4`** | `S3` | `Hope-CMS` `C^(l)` periods on `K_sup=3` support-step clock + Rate-Equalized `C_eq` definition | **OPEN** |

*(Downstream governance items remaining separate after Ballot closure: `R-1` formal `ADR-013` append + atomic reverse-order renumbering `ADR-014 -> ADR-015`, `ADR-013 -> ADR-014`; `I1`, `I2`, `E2`, `A1` inside `ADR-014` [`P01 v1.2.2`]; `A2` Wave 1 unlock [`ADR-015`]; `ADR-016` Wave 2 deferred; repo map/logs/Obsidian sync for `8050ff6` onward.)*

---

## 9. Governance and protected-state verification

- **Pre-run state verified:** Branch `main`, `HEAD = 8050ff664af2eb30b05f7b64e23781f789007004`; `git status --short` = ` M docs/HYPOTHESES.md`; `git diff --cached` empty; `docs/HYPOTHESES.md` exact `+3/-0` unstaged; `src/`/`tests/`/`experiments/` contain `0` `.py` files.
- **Pre-run checksums:**
  - `RPT-022`: `2886c7003d8305873feaa628ee44d8c5c2930cba49a338e3f72cd5a77fc623ac`
  - `RPT-023`: `72ab9ea76ecf9e8d09d2126180037154e688c4cc4b011b8b130017d0ba61567b`
  - `RPT-024`: `bbf97afb8bddcccb7c64ecf31b64d816b8e1451a58dd8e40e3aebba360dc0c2b`
- **Scope respected:** Created **only** `docs/reports/RPT-025_pre_ratification_technical_specification_packet.md`. Zero edits to `DECISIONS.md`, `P00`, `P01`, existing ADRs/proposals, `RPT-022`/`023`/`024`, `docs/HYPOTHESES.md`, logs, or Obsidian Vault. Zero `.py` files, installs, tests, training, baseline builds, calibration sweeps, or confirmatory-world (`125-149`) reads.
- **Hard stop:** Decision-support packet only; awaiting owner rulings on §8 before `ADR-013` ratification or any specification propagation.
