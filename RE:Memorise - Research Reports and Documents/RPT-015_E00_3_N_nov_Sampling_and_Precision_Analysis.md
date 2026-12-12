# `RPT-015`: `E00.3` `N_nov` Sampling Hierarchy, Negative Hardness & AUROC Precision Analysis

- **Document ID:** `RPT-015`
- **Date:** 2026-12-09 (`Day 002`, Working Session Day 3 Step 2; `ADR-011` owner rulings applied `2026-12-11` / `Day 004`)
- **Target Specification:** [`docs/specifications/p00_synthetic_task_schemas.md §3.3`](../docs/specifications/p00_synthetic_task_schemas.md#L145-L162) & [`E00_3_contradiction_retention_protocol.md`](../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/E00_3_contradiction_retention_protocol.md)
- **Governance Status:** **`ADR-011 D2` RATIFIED (`2026-12-11`): Shared `A_w` Approved & `N_nov` Kept Symbolic in `[8, 16]` with Permitted `{8, 12, 16}` Pilot Sweep:** Replacing legacy `(a, b, c)` group tags with shared world pool `A_w` (`|A_w| = 4`) is approved; `N_nov` stays symbolic within `[8, 16]` under a permitted parameterized `P01` pilot sweep (`{8, 12, 16}`) on pilot `worlds 100-124` (`seeds 0-4`) prior to `Gate G1` freeze; **`Implementation Scope: FROZEN`**.

---

## 1. Independent Sampling Unit & Four-Level Dependence Hierarchy

Evaluating `N_nov` starts with establishing what constitutes an independent statistical unit. Pooling individual Phase-2/Phase-3 observations (`N_seeds x N_worlds x N_nov`) would severely overstate effective sample size because `E00.3` generates data across four nested, correlated levels:

| Level | Count in `E00.3` Design | Correlation Mechanism & Dependence Scope | Role in Statistical Estimation |
| :--- | :--- | :--- | :--- |
| **1. Observation / Query Item** | `8` contradictions (`E_A`), `16` confirmations (`E_B`), `N_nov` novel (`E_C`) per episode | All items inside an episode pass through one evolving model state `(z_t, M_t)`, Phase-1 history, and arrival permutation (`ICC_ep > 0`). | Determines **within-episode discrimination resolution** (`1 / (8 * N_nov)` discrete grid) and Hanley-McNeil single-episode SE. |
| **2. World / Episode (`world_id`)** | `25` pilot (`100-124`), `25` confirmatory (`125-149`), disjoint from `0-99` outer train | Distinct per-world entity codebooks `(E_A, E_B, E_C)` and attribute bindings; independent world sampling modulo shared frozen outer weights $(\theta, \phi, \psi)$. | **Primary aggregate precision unit across held-out worlds** (`N_worlds = 25`, paired across models per world; between-world std $\tau_w > 0$). |
| **3. Run Seed (`seed_id`)** | `5` pilot (`0-4`), `10` confirmatory (`5-14`) per `ADR-009` / `ADR-010` | Multiple seeds re-run across the same `25` world codebooks with fresh init and Phase-1/Phase-2 order permutations (`ICC_world > 0`). | Governs **within-world Monte Carlo variance** and provides seed-level replication (`N_seeds = 5` in `ADR-007` Eq. 1). |
| **4. Repeated Phase Measurements** | Phase-2 online surprise scores vs. Phase-3 query accuracy | Both phases probe the identical triple `(g_k, c, u_k)` inside the same episode; Phase-2 and Phase-3 are paired longitudinal readouts, not independent samples. | Analyzed as paired within-episode outcomes (`(detected_novel_P2, recalled_P3)` contingency / joint conditional retention given detection); **never** pooled into `N_eff`. |

**Critical Implication:** Because `N_worlds = 25` held-out worlds (`125-149`) and fixed positive count `n_+ = N_A = 8` cap cross-world statistical precision, increasing `N_nov` inside one episode yields sharply diminishing returns once single-episode Mann-Whitney noise drops well below between-world heterogeneity $\tau_w$. Phase-2 classification (`AUROC_contra`) and Phase-3 acquisition accuracy (`Acc(u_k)`) must be reported jointly at the paired `(world, seed, item)` level inside telemetry without inflating denominator counts across phases.

---

## 2. Independent Novelty Definition & Negative-Hardness Audit

### 2.1 Operational Definition of an Independent Novelty Example

An observation `(g_k, c_k, u_k)` in `E00.3` Phase 2 qualifies as a valid novel negative contrast item iff:
1. **Entity Disjointness:** `g_k in E_C`, where `E_C` is strictly disjoint from revised pool `E_A` (`|E_A| = 8`) and confirmed pool `E_B` (`|E_B| = 16`).
2. **Zero Prior Exposure:** `g_k` receives `0` presentations in Phase 1 entrenchment sweeps (`K_rep in {3, 5}`).
3. **Single High-Uncertainty Arrival:** `(g_k, c_k, u_k)` arrives once during Phase 2 under true high prior epistemic uncertainty ($U_{t-1}$), interleaved in shuffled stream order without exposing `perturbation` labels in `model_input`.

### 2.2 Critical Hardness Vulnerability Caught (`a, b, c` Attribute Disjointness)

In [`E00_3_contradiction_retention_protocol.md §3`](../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/E00_3_contradiction_retention_protocol.md), Phase 1 writes `(e_i, a, v_i^(1))` for `E_A` and `(f_j, b, w_j)` for `E_B`, while Phase 2 introduces novelty `(g_k, c, u_k)`:

- **Attribute-Shortcut Vulnerability:** If entity groups bind exclusively to fixed attributes (`E_A -> a`, `E_B -> b`, `E_C -> c`), a stateless or outer-trained classifier can inspect `attr_proj (8d)` alone (`c` vs. `a` vs. `b`) and reach `AUROC_contra = 1.0` without tracking memory surprise or prior uncertainty!
- **Required Harder Negative Construction:** Draw each triple's attribute randomly from a **shared world attribute pool `A_w`** (`|A_w| = 4`, identical support across `E_A`, `E_B`, and `E_C`), and sample all `24 + N_nov` entity projections (`E_A U E_B U E_C`) uniformly from the **same equiangular `R^24` world entity codebook (`max |<e_i, e_j>| <= 0.35`)**. This forces `AUROC_contra` to depend strictly on persistent memory state `(z_t, M_t)` and prior uncertainty $U_{t-1}$ rather than surface projection geometry or unseen attributes.

---

## 3. AUROC Precision, Capacity Interference & CPU Cost Sensitivity

### 3.1 Prevalence Independence and Dual AUROC Bottleneck

`AUROC = P(S_contra > S_neg)` is **prevalence-independent**; equalizing `N_nov` to `N_A = 8` or `N_B = 16` is not a statistical requirement and must never guide fixture selection.

Two distinct discrimination quantities govern `E00.3` precision:
- **Overall `AUROC_contra`:** Positive contradictions (`n_+ = 8`) vs. all non-contradictions (`n_- = 16 + N_nov`). Confirmations (`E_B`) typically have low surprise $\varsigma_t$, making them easy negatives.
- **Bottleneck `AUROC_{contra vs nov}`:** Positive contradictions (`n_+ = 8`) vs. novel items (`n_- = N_nov`) alone. Both contradictions and novelty elicit **high predictive surprise $\varsigma_t$**, so prior uncertainty $U_{t-1}$ carries all separation here. This bottleneck determines how `N_nov` limits estimator precision.

### 3.2 Exact Sensitivity Matrix (`n_+ = 8`, Hanley-McNeil Floor & Illustrative World-Clustered SE)

Exact discrete grid resolution (`1 / (8 * N_nov)`), Hanley-McNeil observation-level SE (`SE_ep`, an optimistic lower bound assuming independent within-episode item scores; true single-episode SE scales up by $\sqrt{\text{DEFF}_{\text{ep}}}$ under `ICC_ep > 0`), illustrative `25`-world random-effects cluster SE:

$$\text{SE}_{\text{cluster}} = \sqrt{\frac{\text{SE}_{\text{ep}}^2 + \tau_w^2}{M_w}}, \qquad M_w = 25 \text{ confirmatory worlds}$$

total active stored triples (`24 + N_nov`), and episode steps (`120` Phase-1 + `2*(24 + N_nov)` at `K_rep = 5`) across `N_nov in {4, 8, 12, 16, 24, 32}`:

*(Assumption Note: **$\tau_w \in \{0.05, 0.10\}$ is an illustrative between-world heterogeneity sensitivity parameter, NOT an empirically measured constant**, because `P00` prohibits code execution. Its exact empirical value must be verified on pilot `seeds 0-4` / `worlds 100-124` in `P01`.)*

| Candidate `N_nov` | Pair Grid `1/(8*N_nov)` | `SE_ep` (`AUC=0.70 / 0.80 / 0.90`, `contra vs nov`) | `25`-World Cluster SE (`AUC=0.80`, $\tau_w=0.05 / 0.10$) | Combined Negative `SE_ep` (`n_- = 16 + N_nov`, `AUC=0.80`) | Total Stored Facts (`24 + N_nov`) | Total Episode Steps (`K_rep=5`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`4`** | `0.0312` | `0.1590 / 0.1323 / 0.0927` | `0.0283 / 0.0332` | `0.1030` | `28` | `176` (`+4.8%`) |
| **`8`** | `0.0156` | `0.1343 / 0.1149 / 0.0835` | `0.0251 / 0.0305` | `0.1016` | `32` | `184` (`+9.5%`) |
| **`12`** | `0.0104` | `0.1250 / 0.1084 / 0.0801` | `0.0239 / 0.0295` | `0.1006` | `36` | `192` (`+14.3%`) |
| **`16`** | `0.0078` | `0.1201 / 0.1051 / 0.0784` | `0.0233 / 0.0290` | `0.0998` | `40` | `200` (`+19.0%`) |
| **`24`** | `0.0052` | `0.1150 / 0.1016 / 0.0766` | `0.0226 / 0.0285` | `0.0987` | `48` | `216` (`+28.6%`) |
| **`32`** | `0.0039` | `0.1123 / 0.0998 / 0.0757` | `0.0223 / 0.0282` | `0.0980` | `56` | `232` (`+38.1%`) |

*(Note: Because `n_+ = 8` caps asymptotic single-episode `SE_ep` at `0.095` even as `N_nov -> infinity`, raising `N_nov` from `16` to `32` reduces `25`-world SE by `< 0.001` while adding `16` extra stored facts.)*

### 3.3 Competing Design Constraints on Candidate Range

1. **Lower Floor (`N_nov <= 4` Disfavored):** Coarse `1/32 = 0.0312` AUROC grid and `+/- 25%` single-item quantization on Phase-3 novel recall make individual episodes too noisy (`SE_ep = 0.1323` at `AUC=0.80`).
2. **Raw Fact-Count Capacity-Pressure Warning (`N_nov >= 24` Risk, Not Proof of Saturation):** In raw float32 input geometry (`[entity (24d), attr (8d), value (24d)] = 56` float32 dims = `224` bytes per raw triple), `24 + N_nov` active Phase-3 triples span `7.17 KB` (`32` facts at `N_nov = 8`), `8.96 KB` (`40` facts at `N_nov = 16`), vs. `12.54 KB` (`56` facts at `N_nov = 32`) compared with `E00.1`'s `1.79 KB–5.38 KB` (`8–24` facts) before metadata headers or compressed slot encodings (`0.25 KB–16 KB` cap in `ADR-002`). Because actual saturation depends on concrete `P01` representation compression and KV/slot metadata overhead, this difference (`48–56` facts vs. `24` in `E00.1`) is flagged strictly as a **capacity-pressure warning** against confounding collateral `B` retention with tight persistent byte caps, not a proof of saturation.
3. **CPU Budget (`AMD Ryzen 7 5800H`, `ADR-002`):** Across `10` confirmatory seeds x `25` worlds x `2` repetition settings (`K_rep in {3, 5}`) = `500` episodes per model, staying inside **`8 <= N_nov <= 16`** limits incremental step overhead to `+9.5%..+19.0%` (`184..200` total steps per episode, well inside CPU minutes).

---

## 4. Analytical Conclusion & Ratified `ADR-011 D2` Policy

Under [`ADR-011`](../docs/DECISIONS.md) (`2026-12-11`), owner rulings `D2a` and `D2b` close the `E00.3` specification design while keeping `N_nov` unfixed prior to pilot measurement:

- **Defensible Range Preserved (`8 <= N_nov <= 16`):** Avoids the `N_nov <= 4` quantization/SE cliff, avoids `N_nov >= 24` persistent-capacity overload (`48+` facts vs. `24` in `E00.1`), and captures over `80%` of the asymptotic AUROC precision gain bounded by `n_+ = 8`.
- **Two Ratified `ADR-011 D2` Rules (`2026-12-11`):**
  1. **Attribute Pool Anti-Shortcut Rule (`D2a Option A` -- Ratified):** Replaces disjoint attributes `(a, b, c)` in `E00.3` with shared world attributes drawn from `A_w` (`|A_w| = 4`) uniformly across `E_A`, `E_B`, and `E_C` (§2.2).
  2. **Symbolic `N_nov` & Parameterized Pilot Sweep (`D2b` -- Ratified):** Keep `N_nov` symbolic within `[8, 16]` in `P00`, and permit a parameterized `P01` pilot sweep over `{8, 12, 16}` (`32`, `36`, or `40` stored facts) strictly on pilot `worlds 100-124` (`seeds 0-4`) to estimate empirical between-world heterogeneity `tau_w` and capacity pressure. The `N_nov` selection rule must be documented prior to confirmatory evaluation, confirmatory `worlds 125-149` must never be used for tuning, and the selected integer count must be frozen prior to `Gate G1` execution. None of these rules rely on AUROC class-count balancing.
