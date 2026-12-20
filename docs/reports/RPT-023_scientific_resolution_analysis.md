# `RPT-023`: Day 014 Scientific Decision Resolution Analysis (`S1`-`S4`, `E1`, and Proposed `ADR-013`)

- **Report ID:** `RPT-023`
- **Date:** `2026-12-20` (Calendar Day 014 governance continuation following `RPT-022`; same calendar date, new research-decision session)
- **Document Role:** Source-backed scientific resolution analysis only (not an accepted ADR, not a `P01` specification edit, and not implementation authorization)
- **Predecessor Dossiers:** [`RPT-021`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md), [`RPT-022`](RPT-022_scientific_decision_dossier.md)
- **Active Engineering Baseline (Unchanged):** `P01 v1.2.1 — ERRATA RECONCILIATION` (`ADR-012` Renewed Owner Approval, `2026-12-16`, commit `7098eda`; historical `P01 v1.2` preserved at `f7966fb`)
- **Implementation Posture:** `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`)
- **Epistemic Tagging:** Throughout this report, claims separate **`[SOURCE FACT]`** (directly verified in repo text), **`[EXTERNAL SUMMARY]`** (web lookup of `PMC11338828`, no local PDF), **`[MATH DEDUCTION]`** (entailed by stated definitions), and **`[OWNER DECISION NEEDED]`** (underdetermined in sources).

---

## 1. Executive summary

This analysis resolves the evidence base behind the open scientific items left by [`RPT-022`](RPT-022_scientific_decision_dossier.md) without editing any frozen `P00` specification, active `P01 v1.2.1`, `docs/DECISIONS.md`, or existing proposal file. Every conclusion rests on direct inspection of repository documents, local paper audits, and mathematical identifiability checks.

Key conclusions:

1. **`S4` (`E00.5 T_shift` objective):** **Neither option is sufficiently specified; owner decision required.** While Unified `16`-class `CE` aligns closely with `P00`/`P01` operational schemas (`target_class`, `is_correct`, `a_{t,t}`, `Head CE`, `d_out=24`, `e00_5_h6`), literal `"gradual bit-flip regression"` prose in `E00_5` L10 conflicts with it. Dual `CE + MSE` has zero defined scalar target, binary input structure, units, range, or `MSE` metric in frozen `P00`. External summary of Dohare et al. (2024, `PMC11338828`) confirms the original slowly-changing regression benchmark uses real-valued targets, squared loss (`MSE`), and `(m+1)`-bit binary inputs, none of which exist in `E00.5`.
2. **`E1` (`E00.1`-`E00.4` value basis & `E00.1` `E_dist`):** Under independent per-world Haar rotations $Q_w \in O(d)$ with no labels, mutual information between a held-out prototype vector $\mathbf{v}_k^{(w)}$ and its fixed integer class index $k$ is **zero**, forcing fixed-head classification to uniform chance $1/V$. Naive `world-shared` output bases conflict with `p00 §1.2` (`"world-remapped"`) and break source-destination symmetry in `E00.2` and `E00.4`; `world-remapped` + labels depends on unratified `S2` Scope B and introduces a `value_proj -> y` input-copy shortcut. An additional analytical candidate (verifier-side nearest-prototype vector readout) preserves both `Q_w` remapping and symmetry without labels, though it would revise `P00`/`P01` logit-based classification assumptions. `E00.1` `E_dist` `value_proj` is completely unspecified in `P00`: zeroing it leaks a deterministic distractor flag, while populating it with random values alters memory-write pressure. Owner decision remains required.
3. **`S2` (`E00.1`-`E00.6` supervision scope):** **`CONDITIONAL — NOT RATIFIED`.** Only `E00.5` and `E00.6` mathematically require external learning feedback; `E00.1`-`E00.4` embed target vectors inside `obs_vec_f32`. Baseline parity (`HYPOTHESES.md §2 #4`) can be satisfied under Scope A *if* `BL-04` is amended on `E00.1`-`E00.4` to use observation-only updates (or removed from `E00.1`-`E00.3` in `parity §4`) and `E1` makes fixed-head decoding identifiable without labels. Scope B adds a new supervised experimental condition not defined in `P00 §§3.1-3.4`. Neither scope is selected here.
4. **`S3` (`E00.6` details):** **`DIRECTION APPROVED — DETAILS PENDING`.** All five items (`K_sup`/`K_qry`, `session_boundary_before`, `query_selector (7d)`, joint `meta_tags.band`, and `Hope-CMS` clock unit) lack authoritative values in `P00`/`P01` and require explicit owner rulings. Notably, local `RPT-011 §2` shows `Nested Learning / Hope` (`arXiv:2512.24695`, §7 Eqs. 70-74) indexes $C^{(\ell)}$ by **token/sequence step $i$**, whereas `E00_6` defines `T=600` **episodes** and `parity §2.1 L63` writes `FLOPs/Step`.
5. **`S1` (`LearningFeedback` conceptual contract):** **`APPROVED`** channel separation is formalized below across four independent information domains, with trust boundaries, delivery authorization, visibility/state/parity/audit rules, and a Mermaid diagram. Concrete Python types and method signatures remain deferred to `ADR-014` (`I1`/`I2`).

---

## 2. Current governance state (verified before drafting)

| Protected Check | Verified Value (`2026-12-20`) | Status |
| :--- | :--- | :---: |
| Branch & `HEAD` | `main` at `f91ca1642798df58d8d78a8d35b59f7b171e6000` | Verified |
| `git status --short` (before `RPT-023`) | ` M docs/HYPOTHESES.md` and `?? docs/reports/` (`RPT-022` only) | Verified |
| `git diff --cached --name-only` | Empty (`0` staged files) | Verified |
| `docs/HYPOTHESES.md` diff | `3` insertions, `0` deletions (exact pre-existing blank-line / `>` formatting diff) | Verified |
| `RPT-022` SHA-256 (before `RPT-023`) | `2886c7003d8305873feaa628ee44d8c5c2930cba49a338e3f72cd5a77fc623ac` | Verified |
| `ADR-012` / `docs/DECISIONS.md` | Unmodified (`P01 v1.2` preserved at `f7966fb`; `P01 v1.2.1` active from `7098eda`) | Verified |
| Existing proposals | `docs/proposals/ADR-013_...md` and `ADR-014_...md` unmodified (`PROPOSED`) | Verified |
| `Implementation Scope` | **`FROZEN`** (`0` `.py` files in `src/`, `tests/`, `experiments/`) | Verified |
| Confirmatory worlds `125-149` | Untouched (`0` code, `0` runs, `0` calibration sweeps) | Verified |

---

## 3. `S4`: `E00.5 T_shift` objective analysis

**Owner ruling:** `APPROVED` (directional; exact objective pending clarification).

### 3.1 Original Dohare et al. (2024) objective vs. frozen `E00.5`

- **Local repository source status `[SOURCE FACT]`:** No PDF of Dohare et al. (*Nature* 632, pp. 768-774, Aug 2024, `DOI:10.1038/s41586-024-07711-7`, `PMC11338828`, `arXiv:2306.13812`) is stored in the repository (`find . -maxdepth 4 -name "*.pdf"` returned empty). The local audit file [`docs/literature/papers/loss_of_plasticity_2024.md`](../literature/papers/loss_of_plasticity_2024.md#L1-L18) documents Continual ImageNet binary classification (`~89% -> ~77%` by task 2000), class-incremental CIFAR-100 dead units, and RL/PPO tasks; it does **not** record the equations of the slowly-changing regression benchmark. [`RPT-002 §3`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-002_Continual_Learning_and_Plasticity_Foundations.md#L40-L47) and [`continual_learning.md §2B`](../foundations/continual_learning.md#L32-L36) reflect the same ImageNet/CIFAR-100 summary.
- **Original paper slowly-changing regression objective `[EXTERNAL SUMMARY — PMC11338828 via web lookup, no local PDF]`:** Dohare et al.'s Slowly-Changing Regression benchmark uses real-valued scalar labels trained under **squared loss (mean squared error, MSE)** on binary input vectors of dimension $m+1$ consisting of $f$ slow-changing bits (one randomly chosen bit flipped every $T$ examples), $m-f$ i.i.d. random bits, and `1` constant bias bit.
- **Frozen `E00.5` protocol text `[SOURCE FACT]`:**
  - [`E00_5_distribution_shift_protocol.md L10`](../../Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/E00_5_distribution_shift_protocol.md#L10): `"Abrupt permutation/rule shifts every K_abrupt steps + gradual bit-flip regression (adapted from Dohare et al. 2024 slowly-changing regression)."`
  - [`p00_baseline_and_evaluation_spec.md §2 L37`](../specifications/p00_baseline_and_evaluation_spec.md#L37): `"inspired by Dohare et al. 2024 slowly-changing regression / shifting relational rules"`.
  - [`RPT-006 L38`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-006_Research_Gaps_and_Experimental_Agenda.md#L38): `"extending Dohare et al.'s slowly-changing regression motif"`.
  - [`p00_synthetic_task_schemas.md §3.5 L181`](../specifications/p00_synthetic_task_schemas.md#L181): `"abrupt permutations every K_abrupt tasks + Dohare-style gradual bit-flip drift"` (says `"drift"`, not `"regression"`).
  - [`e00_5_h6_probe_fixture_spec.md §2.1 L41-46`](../specifications/e00_5_h6_probe_fixture_spec.md#L41-L46): defines dense Haar-rotated continuous stimuli `[prim_A(23d), prim_B(24d)]` (`47d`, spanning full `Q_A in O(23)` and `Q_B in O(24)` on `T_shift`) and `16`-class `y(u,v) = 4 f_w(u) + g_w(v) in {0..15}`.

### 3.2 Five-point frozen-spec audit for a scalar regression target in `E00.5`

| Property Required for Regression | Present in Frozen `E00.5` / `P00` / `P01`? | Source Verification `[SOURCE FACT]` |
| :--- | :---: | :--- |
| 1. Scalar target field | **No** | `p00 §2.2 L74`, `§2.4 L101-103`, and `P01 §3 L125, L129` define integer `target_class` and `is_correct` only. |
| 2. Mathematical meaning (`f(x) -> y_real`) | **No** | `E00_5 L10` cites Dohare regression conceptually; no target-generating function (linear, threshold, LTU, or parity) is written anywhere in `P00`. |
| 3. Units and range | **No** | No output bound, noise variance, or scaling constant exists. `d_out = 24` (`parity §1 L17`) maps class/entity logits. |
| 4. Availability to learning mechanism | **No** | `obs_vec_f32 (64d)` holds zero target dims (`[c(16), stim(47), is_query(1)]`); `ModelInputPacket` holds no scalar target; `LearningFeedback` is unratified. |
| 5. Evaluation metric | **No** | [`p00_metric_operationalization.md §2.5 L58-61`](../specifications/p00_metric_operationalization.md#L58-L61) defines `a_{t,t}` as `"instantaneous adaptation accuracy"`, `P_late`, and `Delta_plast`. `§3 L104` defines zero `MSE` threshold. *(Generic mentions in `§2.6` and `p00_baseline_and_evaluation_spec.md §3 L55` are not scoped to `E00.5` `§2.5`.)* |

Adding scalar regression `MSE` would **introduce a brand-new target, binary/continuous task generator, loss branch, telemetry schema, and metric calibration rule** not defined in `P00`. Note also that [`p00_baseline_operational_parity_spec.md §3 L82`](../specifications/p00_baseline_operational_parity_spec.md#L82) uses `MSE` in `DER++` solely for **dark logit distillation** against stored `24d` pre-softmax logits (`alpha = 0.5`), not for a scalar regression ground-truth target.

### 3.3 Comparison table: Alternative A vs. Alternative B

| Criterion | Alternative A: Unified `16`-class `CE` | Alternative B: Dual `16`-class `CE` + scalar regression `MSE` |
| :--- | :--- | :--- |
| **Scientific interpretation** | Measures retention and plasticity (`H5`) over shifting discrete relational/classification rules (`abrupt` permutations and `gradual` bit/rule drift) on a uniform `16`-class task space. | Mirrors Dohare et al. (2024) continuous regression on gradual `T_shift` segments alongside `16`-class `T_inv` and abrupt `T_shift` segments. |
| **Required supervision** | Single integer class label `y in {0..15}` (or `24d` one-hot) during `T_inv`, `T_shift` `N_adapt`, and `Fresh-Init`. | Both integer class labels (`T_inv`/abrupt) and continuous real scalars (`gradual T_shift`), requiring task-type loss switching. |
| **Target availability** | Matches `e00_5_h6` (`P_seen`), `p00 §2.2` (`target_class`), and `parity §3` (`y_f32(24)`). Needs `S1` `LearningFeedback` channel at runtime. | **Missing.** No scalar target exists in `P00`; `gradual` stimuli currently use dense `47d` Haar bases (`e00_5_h6 §2.1`), not Dohare's `(m+1)`-bit binary vector. |
| **Objective definition** | Single Cross-Entropy loss across `T_inv`, `T_shift`, `BL-04`, and `Fresh-Init`. | `CE` on `T_inv`/abrupt + `MSE` on gradual; forces branching loss inside `BL-04` (`ER`, `DER++`, `A-GEM`, `EWC`, `SI`, `CBP`) and `Fresh-Init`. |
| **Compatibility with frozen `P00`** | Matches `p00 §2.2/§2.4`, `metric §2.5`, `parity §3`, `P01 §3`; **conflicts** with literal `"regression"` wording in `E00_5 L10`, `p00_baseline_and_evaluation_spec.md L37`, and `RPT-006 L38`. | Matches literal `"regression"` wording in `E00_5 L10`; **conflicts** with `p00 §2.2/§2.4`, `metric §2.5` (`a_{t,t}` accuracy), `parity §3` (`Head CE`, `152f`/`176f`), `P01 §3`, and `e00_5_h6 §2.1` (`47d` Haar `T_shift`). |
| **Compatibility with `H6`** | Clean. `T_inv` and `T_shift` share the `16`-class output space (`P_1factor = 0.25`, chance `0.0625`), while `h6_regime="shift"` remains isolated (`N_adapt > 0`). | Risk of cross-objective head interference: switching readout head between `16`-class softmax and scalar regression complicates `T_inv` retention and `DER++` stored-logit distillation (`176f`). |
| **New assumptions introduced** | Requires explicit owner amendment re-scoping `"gradual bit-flip regression"` as discrete gradual label/rule drift (e.g., gradual flipping of factor/bit assignments yielding `y in {0..15}`). | Requires inventing an entire Dohare target generator (`m`, `f`, `T`, target function, noise), scalar `LearningFeedback` / `QueryEventRecord` fields, `MSE` parity rules, and non-comparable `acc` vs. `MSE` `Delta_plast` bounds (`ADR-004`). |

### 3.4 `S4` verdict

**`Neither is sufficiently specified; owner decision required.`**

`[MATH DEDUCTION]` Operational `P00`/`P01` evidence overwhelmingly aligns with **Alternative A (Unified `16`-class `CE`)**, because Alternative B lacks every mathematical component required to define a regression experiment. Yet choosing Alternative A still requires an explicit owner ruling amending the literal `"regression"` phrasing in `E00_5 L10` (plus `p00_baseline_and_evaluation_spec.md L37` and `RPT-006 L38`) and specifying how gradual bit-flip drift generates discrete `16`-class labels. No scalar target or loss term is created here.

---

## 4. `E1`: `E00.1`-`E00.4` value basis and `E00.1` `E_dist` analysis

**Owner ruling:** `APPROVED` (directional; exact basis and `E_dist` specification pending clarification).

### 4.1 Current frozen identity assignment across `E00.1`-`E00.4` `[SOURCE FACT]`

- [`p00_synthetic_task_schemas.md §1.1 L25`](../specifications/p00_synthetic_task_schemas.md#L25): World ID `w` fixes `"the static world codebook, symbol pool permutation, entity-attribute schema, and underlying graph/rule tables"`.
- [`p00 §1.2 L30`](../specifications/p00_synthetic_task_schemas.md#L30): `"built from world-remapped orthogonal or equiangular codebook vectors so frozen outer weights cannot memorize surface token indices."`
- [`E00_1 L9`](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/E00_1_persistence_protocol.md#L9): held-out worlds `100-149` have `"zero shared entities or attribute mappings"`.
- [`E00_2 L7`](../../Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/E00_2_sequential_incorporation_protocol.md#L7) & [`p00 §3.2 L141`](../specifications/p00_synthetic_task_schemas.md#L141): `V=24` nodes use an `"orthonormal world basis in R^24"` over disjoint graph topologies (`worlds 100-149`).
- [`E00_3 L11`](../../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/E00_3_contradiction_retention_protocol.md#L11): disjoint entity IDs across `E_A, E_B, E_C` drawn from `"the shared equiangular R^24 world codebook and shared attribute pool A_w"` (`|A_w|=4`, `ADR-011 D2a`).
- [`E00_4 L7`](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/E00_4_compressed_inference_protocol.md#L7) & [`p00 §3.4 L173`](../specifications/p00_synthetic_task_schemas.md#L173): held-out entity graphs (`src_entity_proj (20d)`, `dst_entity_proj (20d)`).
- [`RPT-003 §1`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-003_Mathematical_Foundations_of_Latent_State_Systems.md#L14-L27) and [`formal_definitions.md`](../../research/mathematical_models/formal_definitions.md#L5-L8): define abstract spaces $(\mathcal{X}, \mathcal{Z}, \mathcal{M}, \mathcal{Q}, \mathcal{Y})$ and readout $\hat{y}_t = H_\psi(z_t, M_t, q_t)$, leaving completely unspecified whether $\mathcal{Y}$ denotes fixed global integer class indices `{0..V-1}` or world-local prototype vectors in $\mathbb{R}^{d_{\text{val}}}$.

### 4.2 Mathematical comparison of value-basis alternatives

**Identifiability theorem `[MATH DEDUCTION]`:**
Let world $w \in \{100, \dots, 149\}$ draw a prototype matrix $B_w = [\mathbf{v}_0^{(w)}, \dots, \mathbf{v}_{V-1}^{(w)}] = Q_w B_0$ where $Q_w \in O(d)$ is sampled independently per world from Haar measure (and/or columns are randomly permuted across indices $0, \dots, V-1$). Under observation-only encoding (no external integer label $k$ supplied):
- For a fixed outer readout head $H_\psi: \mathbb{R}^h \to \mathbb{R}^{d_{\text{out}}}$ predicting global class index $k \in \{0, \dots, V-1\}$:
  $$I\big(k;\; \mathbf{v}_k^{(w)} \mid \text{meta-train worlds } 0\text{-}99\big) = 0$$
- Even if an agent sees all $V$ distinct vectors $\{\mathbf{v}_0^{(w)}, \dots, \mathbf{v}_{V-1}^{(w)}\}$ during encoding, column permutation symmetry $\pi \in S_V$ yields an identically distributed observation stream. No classifier trained on `worlds 0-99` can recover the global integer index `k` expected by `VerifierOracleRecord.target_class` better than uniform chance $1/V$.

Three candidate resolutions exist (`Option 1` and `Option 2` from `RPT-021 §8 #7`; `Option 3` noted as an **analytical candidate only**, not in `RPT-021` or `P00`):

| Property | Option 1: `world-shared` output basis ($Q_w^{\text{val}} = Q_{\text{shared}}$) | Option 2: `world-remapped` + symmetric labels (`S2` Scope B) | Option 3 *(Analytical Candidate Only)*: `world-remapped` + vector readout scored verifier-side |
| :--- | :--- | :--- | :--- |
| **Mathematical solvability** | $I(k; \mathbf{v}_k) = \log_2 V$ bits; fixed $H_\psi$ decodes stored $\mathbf{v}_k \to k$. | $I(k; (\mathbf{v}_k^{(w)}, k)) = \log_2 V$ bits; agent binds $\mathbf{v}_k^{(w)} \leftrightarrow k$ at test time. | Agent predicts $\hat{\mathbf{v}} \in \mathbb{R}^{d_{\text{val}}}$; verifier computes $\arg\max_j \cos(\hat{\mathbf{v}}, \mathbf{v}_j^{(w)})$ using world $w$'s codebook. |
| **Cross-world generalization** | Tests world-remapped *key* binding (`entity_proj`, `rel_proj`) with a fixed output vocabulary (standard language/symbol-readout setup). | Tests online binding of *both* new keys and new value-to-label mappings from supervised examples. | Tests full $O(d)$-equivariant world-remapped key *and* value binding with zero shared surface tokens. |
| **Identity shortcuts / leakage** | Safe for entity-fact memorization *only* if `entity_proj`, `attr_proj`, `rel_proj` remain world-remapped. Allows memorizing fixed `value_proj -> k` decoder (intended). | **Severe input-copy shortcut (`RPT-021 §6`):** pairing `value_proj != 0` with `y_f32` lets `BL-04` learn `value_proj -> y` directly, bypassing entity storage (`is_query=1` zeroes `value_proj`). | Zero label-copy shortcut; zero shared prototype indices to memorize. Requires verifying `H_psi` cannot exploit norm/coordinate bias. |
| **Unintended supervision** | None (observation-only compatible). | Adds external label supervision across `E00.1`-`E00.4` (changes treatment; requires `S2` Scope B). | None (pure observation-only). |
| **Src-dst symmetry (`E00.2`, `E00.4`)** | **Breaks symmetry** if only `dst_*` is shared while `src_*` is world-remapped (bridge node `w` changes coordinates between edge 1 dst and edge 2 src). Fixing both violates `p00 §1.2`. | Preserves `src`/`dst` vector symmetry inside `obs_vec_f32`, yet intermediate bridge node `w` still needs matching basis (`src` and `dst` share $Q_w$). | **Preserves exact symmetry** (`src` and `dst` both use $Q_w$); output $\hat{\mathbf{v}}$ lies in the exact same world space $\mathbb{R}^d$. |
| **Frozen `P00`/`P01` compatibility** | **Conflicts** with literal `p00 §1.2 L30` (`"world-remapped"`) and `E00_1 L9` (`"zero shared ... mappings"`), plus `E00.2`/`E00.4` symmetry. | **Conflicts** with `E00_1`-`E00_4` (no labels defined); depends on unratified `S2` Scope B. | **Conflicts** with `P00`/`P01` assumptions of `d_out=24` fixed class logits, `Head CE`, and softmax `ECE` (requires verifier-side temperature/cosine logits). |

### 4.3 Cross-world information-flow analysis

- **What `worlds 0-99` (meta-train) may teach:** Binding mechanics (storing key-value pairs across session wipes, 2-hop composition `(u, r_1, w) + (w, r_2, v) -> v`, contradiction updating on repeated `(e, a)`, masked prototype retrieval).
- **What `worlds 100-149` (eval) must hide from outer weights $(\theta, \phi, \psi)$:** Specific entity vectors, graph edges, rule tables `(f_w, g_w)`, and held-out fact values.
- Under `Option 1`, `value_proj` vectors are readable across worlds by design (acting as an output alphabet, not memorized facts). Fact-identity leakage happens **only** if entity keys or attribute-to-pool mappings also stay fixed across worlds. In `E00.2`/`E00.4`, however, values *are* nodes/entities, so "fixed output alphabet" and "world-remapped node identities" are mathematically incompatible on the same vector space.
- Under `Option 2`, world-local identity mapping is conveyed dynamically via `LearningFeedback`, making `S2` Scope B mandatory and exposing `BL-04` and candidates alike to the `is_query=0` `value_proj -> y` shortcut unless replay buffers mask `value_proj` or train only with `entity + attr -> y` (which creates a new rule outside `P00`).

### 4.4 `E00.1` `E_dist` `value_proj` analysis `[SOURCE FACT + MATH DEDUCTION]`

- **What `E_dist` represents:** [`p00 §3.1 L128, L131`](../specifications/p00_synthetic_task_schemas.md#L128-L131) defines a disjoint pool of `|E_dist| = 32` distractor entities never queried at `S_probe`. `G in {0, 5, 20, 50}` isolated distractor sessions sit between `S_1` and `S_probe`.
- **What `value_proj (24d)` encodes:** On `S_1` facts, `value_proj (24d)` encodes value $v_k \in \{0, \dots, 15\}$. On `S_probe` queries (`is_query == 1.0`), `value_proj` is strictly zeroed (`p00 §3.1 L133`).
- **Can `E_dist` `value_proj` be derived from frozen `P00`?** **No.** [`p00 §3.1 L131`](../specifications/p00_synthetic_task_schemas.md#L131) says only `"using observations strictly from E_dist matching encoding format with zero 'distractor flag' leakage."` It omits whether `E_dist` `value_proj` is zero, random from the world value pool $V$, drawn from a disjoint distractor value pool, or unit-norm noise.
- **Mathematical consequences of each choice (no dimensions/norms invented):**
  1. `value_proj = 0` on `E_dist`: `||value_proj||_2 == 0` combined with `is_query == 0` is a **100% deterministic distractor flag**. Any gated model (`GRU`, `Mamba`, `DeltaNet`, `DNC`) can trivially freeze state on distractors, invalidating `E00.1` interference testing.
  2. Random `v_dist` from the world's `V=16` value codebook: Matches encoding format, norm, and subspace with zero flag leakage. Because `E_dist` entities are disjoint from `S_1` entities (`|E_dist|=32`), distractor facts genuinely test interference resistance across `G in {0, 5, 20, 50}` without contradicting `S_1` entities.
  3. Separate disjoint distractor value pool (if remapped outside `span(V_w)`): Leaks a subspace-projection distractor flag if outer weights or learned gating detect vectors orthogonal to `span(V_w)`.
  4. Whether projection weights for `entity_proj`, `attr_proj`, and `value_proj` are shared or world-specific depends directly on the `E1` ruling above.

### 4.5 Compatibility matrix across `E00.1`-`E00.4`

| Experiment | `Option 1`: `world-shared` output basis | `Option 2`: `world-remapped` + `S2` Scope B labels | `Option 3` *(Analytical)*: `world-remapped` + vector readout |
| :--- | :--- | :--- | :--- |
| **`E00.1`** (`entity -> value`) | Compatible with `V=16` fixed output alphabet (entities stay remapped); requires amending `p00 §1.2` / `E00_1 L9` `"zero shared ... mappings"` caveat. `E_dist` `value_proj` still needs ruling. | Solvable; adds `S2` Scope B + `value_proj -> y` shortcut risk. Needs `E_dist` `value_proj` and label policy (`None` on distractors). | Preserves `p00 §1.2` fully; zero labels; needs verifier-side cosine readout & `ECE` definition. `E_dist` still needs ruling. |
| **`E00.2`** (`src, r1, r2 -> dst`) | **Broken src-dst symmetry** if only `dst` shared; sharing *all* `V=24` node vectors violates `p00 §1.2` & `E00_2 L7`. | Solvable if node index labels supplied on edges; alters `E00.2` from pure observation to supervised edge classification; shortcut risk on `dst_node_proj`. | Preserves full `Q_w` node symmetry (1-hop and 2-hop outputs live in the same node space as `src` and `dst`). |
| **`E00.3`** (`E_A, E_B, E_C` + `A_w`) | Compatible with `ADR-011 D2a` shared `A_w` if `value_proj` identical across `E_A/E_B/E_C` (entities remapped). | Solvable; **high risk:** external label on Phase 2 must preserve `E00_3 L12` (no Phase-3 ground truth, no `perturbation` tag) and pre-update scoring order (`U`, `varsigma`). | Preserves `p00 §1.2` & `ADR-011 D2a`; Phase 2 prediction error computed natively in world value vector space (matches `RPT-003 §3` `D(s_t, hat_s_t)`!). |
| **`E00.4`** (`src, r1..3 -> dst`, `kappa < 0.25`) | **Broken src-dst symmetry** if only `dst_entity_proj` shared; `50%` masked identifiability check still open (`RPT-021 §1 L33`). | Solvable; adds supervised edge labels + `dst_entity_proj` copy shortcut; `50%` masked margin check still open. | Preserves full `Q_w` entity symmetry and `RPT-003` latent-vector sufficiency (`JEPA`/`PSR`-aligned); needs verifier prototype readout & `50%` masked check. |

### 4.6 Owner decisions still required for `E1`

1. Select one exact mechanism across `E00.1`-`E00.4`: (a) `world-shared` value/node basis (explicitly scoping how `E00.2`/`E00.4` handle `src`-`dst` symmetry and amending `p00 §1.2` / `E00_1 L9`), (b) `world-remapped` bases + `S2` Scope B supervised labels (with an anti-copy-shortcut rule), or (c) `world-remapped` bases + verifier-side continuous/nearest-prototype readout (Option 3, amending `P00`/`P01` logit/CE assumptions). Per-experiment divergence (e.g., Option 1 on `E00.1`/`E00.3` and Option 3 on `E00.2`/`E00.4`) also needs explicit owner approval if chosen.
2. Specify `E00.1` `E_dist` `value_proj` semantics (must not create a zero-norm distractor flag).
3. Authorize checking `E00.4` `50%` masked nearest-prototype identifiability (`ADR-011 D3-4` `partial_flag=1`).

---

## 5. `S2`: Supervision scope analysis (`CONDITIONAL — NOT RATIFIED`)

**Owner ruling:** `CONDITIONAL — NOT RATIFIED`. No scope is chosen here.

### 5.1 Answers to the six required diagnostic questions

1. **Which protocols actually require online learning feedback?** `[SOURCE FACT + MATH DEDUCTION]` Strictly **`E00.5`** (`T_inv` `P_seen`, `T_shift` `N_adapt`, `Fresh-Init Single-Task`) and **`E00.6`** (support steps for `tau_fast=1` ephemeral bindings and `target_class in {0..15}`), because neither embeds target signal inside its `64d` `obs_vec_f32`. `E00.1`-`E00.4` embed target vectors (`value_proj`, `dst_node_proj`, `dst_entity_proj`) inside non-query observations (`is_query=0`).
2. **Does any protocol define feedback beyond ordinary model observations?** `[SOURCE FACT]` Only **`E00.5`** explicitly states `"alongside full labels"` ([`e00_5_h6 §2.2 L53`](../specifications/e00_5_h6_probe_fixture_spec.md#L53)). `E00.6` entails labels via `target_class in {0..15}` (`p00 §3.6 L193`) with zero target dims in `obs_vec_f32`. `E00.1`-`E00.4` define zero external label fields (`E00_3 L12` explicitly forbids Phase-3 ground truth during Phase 2). External `y_f32(24)` appears solely inside **`BL-04` parity accounting** ([`parity §3 L76`](../specifications/p00_baseline_operational_parity_spec.md#L76)).
3. **Does `BL-04` require equivalent information access?** `[SOURCE FACT]` **Yes.** [`HYPOTHESES.md §2 #4`](../HYPOTHESES.md#L33) requires non-oracle controls to receive identical information access to candidate models. Supplying `y_f32(24)` to `BL-04` (`ER`/`DER++`/`A-GEM`/`EWC`/`SI`/`CBP`) while giving candidate models `obs_vec_f32` alone violates `HYPOTHESES.md §2 #4`. (Only `BL-04 Oracle` upper-bound references carry explicit oracle exemption.)
4. **Equal supervision availability vs. equal information budgets:** Distinguish two parity axes:
   - *Equal supervision availability:* Every compared non-oracle model (`BL-01`-`BL-05`, `Hope-CMS`, candidates) gets identical access to `LearningFeedback` at the same steps (even if stateless/frozen baselines treat it as a `0 B` no-op).
   - *Equal information budget:* Among models that retain past examples or state, total persistent storage stays within `C_byte in {256, 1024, 4096, 16384}` B (`BL-04` `152f`/`176f` tuple billing makes `<= 1 KB` infeasible per [`parity §3 L78-93`](../specifications/p00_baseline_operational_parity_spec.md#L78-L93)).
5. **Does symmetric supervision (Scope B) create a new experimental condition?** **Yes.** Supplying external class labels on `E00.1`-`E00.4` encoding steps does not appear in `p00 §§3.1-3.4` or `E00_1`-`E00_4`; it shifts those four probes from observational state/graph encoding into supervised pair association, adds a `value_proj -> y` input-copy shortcut, and affects `E00.3` Phase 2 pre-update contradiction/novelty scoring.
6. **Can baseline parity be achieved without expanding supervision scope (Scope A)?** **Yes, conditionally.** Scope A preserves parity if and only if: (a) an explicit `parity §3/§4` addendum defines observation-only / self-supervised replay losses for `BL-04` on `E00.1`-`E00.3` (using only `obs_vec_f32` target slices, zero external `y_f32` labels) or restricts `BL-04` `Head CE` to `E00.5`-`E00.6` (note `E00.4` `parity §4 L104` already omits byte-capped `BL-04`), and (b) `E1` resolves fixed-head decoding without external labels (`Option 1` or `Option 3`).

### 5.2 Decision matrix: Scope A vs. Scope B

| Criterion | Scope A (`E00.5` + `E00.6` only) | Scope B (Symmetric `E00.1`-`E00.6`) |
| :--- | :--- | :--- |
| **Frozen `P00` compatibility** | Matches `E00_1`-`E00_4` observation-only phrasing; conflicts with `parity §3` `BL-04` `[x, y]` `Head CE` on `E00.1`-`E00.3`. | Matches `parity §3` `BL-04` `[x, y]` uniformly; **adds** an undefined supervised condition to `E00_1`-`E00_4` / `p00 §§3.1-3.4`. |
| **Experimental validity** | Preserves observational encoding (`H1`, `H2`, `H4`) and uncorrupted `E00.3` Phase 2 surprise; **requires `E1` Option 1 or 3** for solvability. | Solvable with `E1` Option 2 (`world-remapped` + labels); risks testing supervised label memorization instead of latent observation encoding unless input-copy shortcuts are controlled. |
| **Baseline parity** | Symmetric access on `E00.1`-`E00.4` **only** after amending `BL-04` to remove privileged `y_f32` (observation-only replay or removing `BL-04` from `E00.1`-`E00.3`). | Direct uniform `LearningFeedback` parity across all baselines and `BL-04` (`ER`/`DER++`/`A-GEM`/`EWC`/`SI`/`CBP`) in every experiment. |
| **Information leakage risk** | Lower in `E00.1`-`E00.4` (`0` external label channel exists there); `E00.5`/`E00.6` guarded by `S1` policy. | Higher: `value_proj != 0` + `y_f32` copy shortcut in `E00.1`-`E00.4`, plus risk of `E00.3` Phase 2 label leaking revision before pre-update `U`/`varsigma` logging. |
| **New assumptions** | Requires observation-only `BL-04` update rule on `E00.1`-`E00.3` (and `E1` Option 1 or 3). | Requires `P00 §§3.1-3.4` addendum defining external labels, anti-copy-shortcut masking, `E00.1` `E_dist` feedback rule (`None`), and `E00.3` Phase 2 pre-update ordering. |
| **Implementation complexity** | Moderate: two-mode harness (`observe`-only vs. `adapt`+`query`) plus observation-only `BL-04` variant for `E00.1`-`E00.3`. | Higher for leak prevention: symmetric `adapt` across all `6` tasks, per-stage `BL-04` buffer packing vs. `value_proj` masking, and Phase 2 split ordering. |
| **Interpretation of results** | `E00.1`-`E00.4` measure unsupervised persistent representation & latent retrieval; `E00.5`-`E00.6` measure supervised continual adaptation. | All `6` tasks evaluate supervised continual learning/adaptation under matched `LearningFeedback`; `H1`/`H2`/`H4` results depend partly on supervised head training. |

### 5.3 Exact condition the owner must resolve

`S2` stays **`CONDITIONAL — NOT RATIFIED`** until the owner selects **Scope A** (paired with a `parity §3/§4` `BL-04` observation-only amendment and `E1` Option 1 or Option 3) **or Scope B** (paired with a `P00 §§3.1-3.4` supervision addendum, `value_proj` copy-shortcut control, and `E00.3` Phase 2 pre-update ordering rule, compatible with `E1` Option 2).

---

## 6. `S3`: `E00.6` interface and protocol details (`DIRECTION APPROVED — DETAILS PENDING`)

The owner approved only the conceptual **multi-step support-then-query episode direction** (resolving the causal impossibility of learning `tau_fast = 1` ephemeral bindings under a 1-step prequential cycle, [`RPT-021 §5`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L100-L105)). All five items below remain **unratified**.

### `S3.1`: `K_sup` and `K_qry`
- **Frozen source definition:** None. [`p00 §3.6 L191-193`](../specifications/p00_synthetic_task_schemas.md#L191-L193) and [`E00_6 L5-9`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L5-L9) specify `T = 600` episodes, `tau = (1, 20, 600)`, and `is_query (1d)`.
- **Existing `P01` representation:** None (`E00_6Config` in [`P01 §2.3 L115`](../specifications/p01_software_architecture_and_interface_spec.md#L115) lists `t_horizon=600` only).
- **Evidence:** [`E00_6 L6`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L6) calls Fast (`tau=1`) `"Session-local ephemeral bindings changing every episode"`, and `p00 §3.6 L193` includes `is_query (1d)`.
- **Mathematical/semantic implications:** `[MATH DEDUCTION]` Under independent ephemeral bindings sampled per episode, `K_sup = 0` yields zero mutual information about the Fast factor at query time, making `tau=1` unsolvable; thus `K_sup >= 1` and `K_qry >= 1` are necessary. Total steps per run scale linearly as `600 * (K_sup + K_qry)`, impacting the `ADR-002` `< 5 min/seed` CPU budget and `Hope-CMS` update counts.
- **Proposed direction:** Parameterize `K_sup >= 1` labelled support steps followed by `K_qry >= 1` read-only query steps inside each episode. Do **not** fix numeric values here.
- **Remaining uncertainty:** Exact integers `(K_sup, K_qry)`, fixed vs. variable counts per episode, whether support covers all 3 bands jointly or per-band examples, and CPU wall-time impact.
- **Owner approval required:** **Yes.**

### `S3.2`: `session_boundary_before`
- **Frozen source definition:** [`p00 §2.2 L64-65`](../specifications/p00_synthetic_task_schemas.md#L64-L65) defines `session_boundary_before` and `wipe_transient_buffers` generically (`E00.1` clears working buffers between `S_1`, distractors, and `S_probe`). `E00_6 L6` calls `tau=1` `"Session-local ephemeral bindings changing every episode"`.
- **Existing `P01` representation:** [`P01 §3 #1 L123`](../specifications/p01_software_architecture_and_interface_spec.md#L123) enforces identical boundary-reset behavior across all baselines (clearing transient caches, keeping `PersistentStateBundle`).
- **Evidence:** [`p00 §2.2 L64-65`](../specifications/p00_synthetic_task_schemas.md#L64-L65), [`E00_6 L6`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L6), [`P01 §3 #1 L123`](../specifications/p01_software_architecture_and_interface_spec.md#L123).
- **Distinguishing the three reset types:**
  1. *Session reset (`session_boundary_before=true`, `wipe_transient_buffers=true`):* Hard wipe of intra-session transient caches (`BL-02b Conv4`, `BL-03a r_{t-1}`, forward activations); only declared `PersistentStateBundle` survives (`E00.1`, `E00.4`, Tier 2 reload).
  2. *Task reset:* Rule/distribution change (e.g., `E00.5 T_shift` every `K_abrupt` tasks, or `E00.6` Medium-band rule switch every `tau=20` episodes). Does **not** automatically clear persistent state (only `Full-Reset` control zeroes it).
  3. *Episode reset:* Boundary between consecutive `E00.6` episodes (`1..600`), where `tau=1` ephemeral bindings expire while `tau=20` and `tau=600` bindings persist.
- **Proposed direction:** Treat each `E00.6` episode boundary (before support step 1) as the session boundary, keeping intra-episode support-to-query free of hard wipes *unless* the owner explicitly intends `tau=1` to be stored inside persistent memory (`PersistentStateBundle`) rather than transient working state.
- **Remaining uncertainty:** Whether `wipe_transient_buffers` stays `false` between support and query inside an episode (testing transient fast-band + persistent med/slow-band separation) or `true` (forcing all 3 bands, including `tau=1`, through persistent state, overlapping `H1`).
- **Owner approval required:** **Yes.**

### `S3.3`: `query_selector (7d)`
- **Frozen source definition:** [`p00 §3.6 L193`](../specifications/p00_synthetic_task_schemas.md#L193) lists `[mixed_obs_56d (56d), query_selector (7d), is_query (1d)] = 64d`. Zero encoding definition appears anywhere in `P00`.
- **Existing `P01` representation:** None beyond `d_obs=64` slot width.
- **Evidence:** [`p00 §3.6 L193`](../specifications/p00_synthetic_task_schemas.md#L193), [`RPT-021 §1 L32`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L32).
- **Mathematical/semantic implications:** `[MATH DEDUCTION]` Seven float32 dims have enough capacity (`> 4` bits) to accidentally encode the `16`-class target `0..15` or an unpermitted oracle tag (`split_tag` / `band` switch timing). Legitimate query cues specify *what question is asked* (analogous to `attr_proj` in `E00.1` or `rel_hop` in `E00.4`), never the answer or hidden task-regime boundary.
- **Proposed direction:** Reserve `query_selector (7d)` exclusively for a deterministic, non-leaky query specification with identical format on support and query steps (or zeroed consistently if unused on support). Do **not** invent the `7d` layout here.
- **Remaining uncertainty:** Exact encoding (e.g., 3-band selector, query-type one-hot, or key projection), support-step contents, and proof that it encodes zero target/switch-boundary bits.
- **Owner approval required:** **Yes.**

### `S3.4`: Joint `meta_tags.band` semantics
- **Frozen source definition:** [`p00 §2.2 L76`](../specifications/p00_synthetic_task_schemas.md#L76) defines `"band": "fast | med | slow"`. [`E00_6 L9`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L9) requires queries `"combining Fast + Medium + Slow constraints simultaneously"`, and [`E00_6 L16`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L16) reports Joint Accuracy *plus* Fast, Medium, and Slow metrics separately (`ADR-004`).
- **Existing `P01` representation:** [`P01 §3 #2 L125`](../specifications/p01_software_architecture_and_interface_spec.md#L125) names `meta_tags: {band, shift_type, perturbation, h6_regime}` with no enum values pinned.
- **Evidence:** [`p00 §2.2 L76`](../specifications/p00_synthetic_task_schemas.md#L76), [`E00_6 L9, L16`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L9-L16), [`P01 §3 #2 L125`](../specifications/p01_software_architecture_and_interface_spec.md#L125).
- **Mathematical/semantic implications:** The frozen 3-value string `"fast | med | slow"` cannot simultaneously represent (a) joint 3-band queries in `E00.6`, and (b) non-`E00.6` steps in `E00.1`-`E00.5` where timescale bands do not apply. Do **not** assume `"joint"` or `"none"` literals are already authorized.
- **Proposed direction:** Owner selects an explicit verifier-only representation (e.g., expanding the enum with owner ratification, using a nullable/multi-label field, or pairing joint queries with separate per-band probes) while keeping `band` strictly excluded from `ModelInputPacket` and `LearningFeedback`.
- **Remaining uncertainty:** Exact enum/field type and whether `E00.6` includes standalone single-band diagnostic probes alongside joint queries.
- **Owner approval required:** **Yes.**

### `S3.5`: `Hope-CMS` clock unit (`step` vs. `episode`)
- **Frozen source definition:** [`E00_6 L14`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L14) defines the Rate-Equalized control `C^(1) = C^(2) = C^(3)` without stating the clock unit. [`p00_baseline_operational_parity_spec.md §2.1 L63`](../specifications/p00_baseline_operational_parity_spec.md#L63) lists `C=(1,10,50)` vs. `(1,1,1)` with `105,468 (amort. C=(1,10,50))` under column `Online Update FLOPs/Step`.
- **Primary literature evidence (`[SOURCE FACT]`):** [`RPT-011 §2 L28-29`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-011_Deep_Reading_Verification_Titans_Hope_CL_PC.md#L28-L29) and [`nested_learning_hope_2025.md §1 #3`](../literature/papers/nested_learning_hope_2025.md#L9-L11) verify that in `Nested Learning / Hope` (`arXiv:2512.24695`, §7 Eqs. 70-74), block $\ell$ updates when $i \equiv 0 \pmod{C^{(\ell)}}$, where $i$ indexes **sequence/token steps** in autoregressive language modeling, **not** multi-step synthetic episodes.
- **Mathematical/semantic implications:** `[MATH DEDUCTION]` Under `T = 600` episodes with `K_sup` support steps per episode:
  - If `C=(1, 10, 50)` ticks **per episode**, the bands update `(600, 60, 12)` times (vs. `tau=(1, 20, 600)`).
  - If `C=(1, 10, 50)` ticks **per support/adapt step**, total updates multiply by `K_sup` (shrinking the effective period of the slow band to `50 / K_sup` episodes, e.g., updating faster than `tau=20` if `K_sup >= 3`!).
  - *Secondary parity observation `[SOURCE FACT + ARITHMETIC]`*: `RPT-020 L33` notes `105,468 (amortized vs 3.00x (1,1,1))`; notice `1 + 1/10 + 1/50 = 1.12` while `(1,1,1)` gives `3.00`, a ratio of `3.00 / 1.12 = 2.68x` (flag for `parity §2.1` check once `S3.5` is settled; no parity doc edited here).
- **Proposed direction:** Freeze the CMS clock during read-only `is_query=1` evaluation probes, apply the identical tick unit to `Hope-CMS` and the Rate-Equalized control, and let the owner explicitly choose `per support/adapt step` vs. `per episode` (or `per observe+adapt step`).
- **Remaining uncertainty:** Exact tick unit (`step` vs. `episode`) and whether `C=(1, 10, 50)` requires rescaling relative to `K_sup` and `tau=(1, 20, 600)`.
- **Owner approval required:** **Yes.**

---

## 7. `S1`: `LearningFeedback` implementation-independent conceptual contract (`APPROVED`)

`S1` approves **channel separation only**. Field-level typing, Python signatures (`I1`), and supervision scope (`S2`/`S4`/`S3`) remain unratified.

### 7.1 Four independent information domains

1. **`ModelInputPacket` (Observation Domain):** Strictly model-visible step observation (`session_boundary_before`, `wipe_transient_buffers`, `is_query`, `obs_vec_f32[64]`, `obs_mask_f32[64]`). Never carries targets, supervision, or metadata.
2. **`LearningFeedback` (Supervision Domain):** Separately typed, closed teaching-signal container delivered only during policy-authorized adaptation steps. Never carries observation vectors, oracle diagnostics, or evaluation metadata.
3. **`VerifierOracleRecord` (Verification Domain):** Privileged ground-truth record (`step_idx`, `session_id`, `item_id`, `symbolic_tuple`, `target_class`, `bayes_optimal_prob`, `meta_tags`) retained strictly inside verification for scoring, `E00.3` Phase 2/3 pairing, and `E00.5` `novel_prim_ood` calibration diagnostics.
4. **Evaluation Metadata & Telemetry (Provenance/Logging Domain):** `RunKey`, `split_tag`, `probe_subregime`, `control_mode`, `RunManifestRecord`, `BoundaryAuditRecord`, `QueryEventRecord`, and `pilot_calibration_manifest.json`. Strictly outside runtime model visibility and write-only with respect to agents.

### 7.2 Conceptual information-flow diagram

```mermaid
flowchart LR
  ENV["Environment Generator (E00.1-E00.6)"] -->|"observation only (5 fields)"| OBS["Domain 1: ModelInputPacket"]
  ENV -->|"raw truth"| SPLIT{"Eval Mediator + SupervisionPolicy"}
  SPLIT -.->|"authorized non-query adapt only (S2 PENDING)"| SUP["Domain 2: LearningFeedback"]
  SPLIT -->|"privileged truth"| VER["Domain 3: VerifierOracleRecord"]
  META["Domain 4: Eval Metadata and RunKey"] --> VER
  META --> TEL["Domain 4: Telemetry (Write-Only)"]
  OBS --> AGENT["StatefulAgent (inference/observe/adapt)"]
  SUP -.->|"no metadata, no oracle tags"| AGENT
  AGENT <-->|"C_byte bounded, 0 write on H6"| STATE["PersistentStateBundle"]
  AGENT -->|"pred_logits and diag only"| VER
  VER -->|"unbundled ADR-004 metrics"| TEL
```

### 7.3 Seven normative contract clauses (`PROPOSED` formalization of `S1`)

| Clause | Requirement |
| :--- | :--- |
| **1. Trust boundaries** | `src/eval/` (or equivalent evaluator mediator) is the sole component permitted to touch Domains 1, 2, 3, and 4 simultaneously. `StatefulAgent` sees only Domain 1 (and Domain 2 strictly when authorized), plus its own `PersistentStateBundle`. Domain 3 is isolated inside verification; Domain 4 telemetry is write-only. |
| **2. Permitted producers & consumers** | *Domain 1:* produced by env, consumed by agent & verifier (for `mask`/audit). *Domain 2:* produced by env/mediator strictly from permitted task teaching signal (never copied wholesale from Domain 3), consumed solely by agent's adaptation path. *Domain 3:* constructed and consumed solely inside verification (`src/eval/` only forwards truth inputs). *Domain 4:* produced by evaluator/verifier/calibration, consumed solely by offline metrics/audit tooling. |
| **3. Protocol-specific delivery authorization** | Governed by a declarative `(exp_id, stage)` `SupervisionPolicy` table outside `ModelInputPacket`: **Prohibited** on all `is_query == True` probes, `E00.1` `E_dist` distractors, `E00.5` `t=0` sanity & `H6` (`N_adapt=0`, `novel_prim_ood`) probes, and `E00.3` Phase 3 probes. **Permitted** on `E00.5` (`T_inv`, `T_shift` `N_adapt`, `Fresh-Init`) and `E00.6` support steps (`S3` pending). **`E00.1`-`E00.4` encoding/Phase 2 remain `PENDING` under `S2`.** |
| **4. Visibility restrictions** | `LearningFeedback` must contain zero `step_idx`, `session_id`, `item_id`, `symbolic_tuple`, `bayes_optimal_prob`, `meta_tags` (`band`, `shift_type`, `perturbation`, `h6_regime`), `split_tag`, `probe_subregime`, `world_id`, or phase/repetition counters. |
| **5. Persistent-state restrictions** | Any state derived from `LearningFeedback` (adapted weights, replay items `[x, y]`, logits, optimizer moments, reservoir counters) must reside inside `PersistentStateBundle` and bill against `C_byte` (`B_persistent_payload`). Zero verifier-only fields or callbacks may persist in tensors, metadata, `non_tensor_payload`, or Python attributes. Read-only queries (`H6`) assert unchanged `bundle_sha256`. |
| **6. Baseline parity requirements** | Every non-oracle baseline (`BL-01`-`BL-05`, `Hope-CMS`, `Fresh-Init`, candidates) receives identical `(ModelInputPacket, LearningFeedback)` delivery at identical policy-authorized steps (`HYPOTHESES.md §2 #4`). Frozen/non-adapting controls (`BL-01`, `BL-03b`, `BL-05`, `BL-05-UT`) ignore `LearningFeedback` with verified `0 B` state delta (`bundle_sha256` unchanged). |
| **7. Auditability requirements** | Every step logs policy authorization (`permitted: bool`, `exp_id`, `stage` in Domain 4 evaluator logs only), verifies `FLOPs_inf` vs. `FLOPs_upd` separately (`ADR-004`), and keeps static signature checks plus future Wave 2 runtime boundary-spy verification (`test_eval_agent_boundary_isolation`) mandatory. No concrete schema fields are fixed until `S2`, `S4`, `S3`, `I1`, and `I2` close. |

---

## 8. Information-flow threat analysis

| Threat | Mechanism / Failure Mode | Impacted Claims | Governance Basis (`P00` vs. `P01`) | Validation Status |
| :--- | :--- | :--- | :--- | :---: |
| **T1: Truth smuggling via `ModelInputPacket`** | Target dims, `perturbation`, `h6_regime`, `band`, `world_id`, or `E_dist` zero-norm flag inside `obs_vec_f32`. | `H1`, `H3`, `H5`, `H6` | `P00 §2.2`, `ADR-011 D1/D2a/D3`, `P01 §3 #1` | Unvalidated (`0` `.py`) |
| **T2: Truth leaking into `LearningFeedback`** | Passing `VerifierOracleRecord` directly or including `perturbation` / `novel_prim_ood` / `bayes_optimal_prob` in feedback. | `H5`, `H6`, `RQ-06` | `S1` (`APPROVED` direction), `E00_3 L12`, `e00_5_h6 §3 #4` | Conceptual only |
| **T3: Indirect oracle persistence** | Writing step indices, oracle tags, or callback refs into `PersistentStateBundle`, `nn.Module.buffers`, or `vars(agent)`. | `H1`-`H6`, `Byte Parity` | `P00 §2.1/§2.3`, `P01 §4.3/§5` (`A1` gaps open) | Unvalidated |
| **T4: Evaluator-to-agent bypass** | `src/eval/` passing raw `EnvStepTruth` or closures into `StatefulAgent`. | All RQs | Future `ADR-014` runtime boundary (`Invariant 2/6`) | Unvalidated |
| **T5: Baseline supervision asymmetry** | `BL-04` getting `y_f32(24)` when candidates see `obs_vec_f32` only (or vice versa). | `H1`, `H2`, `H4`, `H5` | `HYPOTHESES.md §2 #4` | **Open (`S2` unratified)** |
| **T6: `value_proj -> y` copy shortcut** | Pairing `value_proj != 0` with `y_f32` under `S2` Scope B so models bypass entity storage. | `H1`, `H2`, `H4`, `H5` | `RPT-021 §6` (analysis) | **Open (`S2`/`E1`)** |
| **T7: Telemetry feedback loop** | Reading `QueryEventRecord` (`is_correct`, `target_class`, `split_tag`) back from memory or disk during runs. | All RQs (`ADR-004`) | `P01 §1.1 #4` + `RPT-021 §7` (`E2` Wave 2 gap) | **Open (`E2` deferred)** |
| **T8: Evaluation metadata routing** | Conditioning adaptation/gates on `RunKey`, `control_mode`, or `pilot_calibration_manifest.json`. | `ADR-007`, `H5`, `H6` | `P00 §2.2/§2.4`, `P01 §1.1 #4 & §7.1` | Unvalidated |

Specification existence establishes **zero** empirical leakage protection; runtime AST, spy, and checksum tests stay blocked behind `Implementation Scope: FROZEN`.

---

## 9. Proposed `ADR-013` scientific decision record (`PROPOSED — OWNER RATIFICATION REQUIRED`)

> **Warning:** This draft text is **not** appended to [`docs/DECISIONS.md`](../DECISIONS.md), **not** accepted, does **not** alter `ADR-012` or `P01 v1.2.1`, does **not** execute ADR renumbering, and does **not** lift `Implementation Scope: FROZEN`.

```markdown
## ADR-013: Scientific Resolution of Supervision Channels and E00 Protocol Clarifications (PROPOSED — OWNER RATIFICATION REQUIRED)
- **Date:** [Pending owner ratification date; analysis drafted 2026-12-20, Day 014]
- **Status:** PROPOSED — OWNER RATIFICATION REQUIRED (Implementation Scope: FROZEN)
- **Companion Reports:** RPT-021, docs/reports/RPT-022_scientific_decision_dossier.md, docs/reports/RPT-023_scientific_resolution_analysis.md
- **Historical Continuity (No Mutation):** ADR-012 (P01 v1.2 at f7966fb and P01 v1.2.1 at 7098eda) remains historical and immutable. Under the approved target ADR sequence (ADR-012 historical; ADR-013 scientific record; ADR-014 interface reconciliation proposal; ADR-015 controlled Wave 1 proposal; ADR-016 Wave 2 deferred), ADR-012's 2026-12-16 deferred unlock pointer maps prospectively to ADR-015/ADR-016 without rewriting ADR-012. Renumbering migration is not executed by this draft.

### A. Approved Scientific Directions
1. **S1 — Separate LearningFeedback Channel (APPROVED):** Adopt four independent information domains (ModelInputPacket, LearningFeedback, VerifierOracleRecord, Evaluation metadata/telemetry). Prohibit smuggling supervision into ModelInputPacket, exposing verifier truth or evaluation metadata to agents or PersistentStateBundle, and asymmetric supervision across non-oracle baselines. Delivery requires a declarative protocol-specific supervision policy. Concrete method signatures remain deferred to ADR-014 (I1).
2. **Target ADR Numbering Sequence (APPROVED as migration map; execution deferred):** ADR-012 (historical), ADR-013 (this scientific record), ADR-014 (interface reconciliation, formerly ADR-013 proposal), ADR-015 (Wave 1, formerly ADR-014 proposal), ADR-016 (Wave 2, deferred).

### B. Directionally Approved Decisions (Exact Specifications Pending)
3. **S4 — E00.5 T_shift Objective (APPROVED — DIRECTIONAL; EXACT OBJECTIVE PENDING):** Evidence confirms neither unified 16-class CE nor dual CE + scalar MSE is fully specified across frozen P00 (no scalar target, binary (m+1)-bit input, or MSE metric exists in E00.5, while E00_5 L10 retains literal "regression" wording). Exact owner selection (and any E00_5 wording amendment) remains required before ADR-014.
4. **E1 — E00.1-E00.4 Value Basis & E00.1 E_dist (APPROVED — DIRECTIONAL; EXACT BASIS PENDING):** Independent per-world Haar bases with no labels yield zero mutual information for fixed-head class decoding. Exact selection among world-shared output basis (handling E00.2/E00.4 src-dst symmetry and p00 §1.2), world-remapped + S2 Scope B labels (handling value_proj copy shortcut), or verifier-side nearest-prototype vector readout (Option 3 analytical candidate), plus E00.1 E_dist value_proj semantics, remains required before ADR-014.
5. **S3 — E00.6 Multi-Step Episode Direction (DIRECTION APPROVED — DETAILS PENDING):** Conceptual multi-step support-then-query episode direction is approved to resolve tau_fast=1 causality. Exact values for all five items (S3.1 K_sup/K_qry; S3.2 session_boundary_before; S3.3 query_selector 7d; S3.4 joint meta_tags.band; S3.5 Hope-CMS clock unit step vs. episode) remain unratified.

### C. Conditional Decisions (Not Ratified)
6. **S2 — Supervision Scope Across E00.1-E00.6 (CONDITIONAL — NOT RATIFIED):** Neither Scope A (E00.5 + E00.6 only; requires BL-04 observation-only amendment for E00.1-E00.3 and E1 Option 1 or 3) nor Scope B (symmetric E00.1-E00.6; introduces new P00 supervision condition, copy-shortcut risk, and E00.3 Phase 2 pre-update ordering) is ratified.

### D. Unresolved Mathematical Definitions (Do Not Assume)
- E00.5 gradual bit-flip drift target function and metric (S4).
- E00.1 E_dist value_proj distribution/norm rules and E00.4 50% masked identifiability margin check (E1 / I2).
- E00.6 K_sup, K_qry, query_selector (7d), multi-band metadata representation, and Hope-CMS clock unit (S3.1-S3.5).
- BL-04 replay/head loss rule on E00.1-E00.3 under Scope A vs. value_proj masking under Scope B (S2).
- Parity arithmetic note: Hope-CMS (1,10,50) amortized ratio 3.00 / 1.12 = 2.68x vs. RPT-020 L33 wording "3.00x (1,1,1)".

### E. Explicitly Deferred Decisions
- I1 (tri-op vs. dual-op vs. single-op agent API), I2 (per-protocol None/enum/item_id schema closure), E2 (16 -> 17+ tests & Wave 2 join/disk-read isolation), A1 (ByteAuditor StorageLike.nbytes/storage_offset/OptimizerLike/__slots__ spec), A2 (Wave 1 unlock & Python 3.14.10 CPU torch wheel check under uv 0.5.9).
- ADR renumbering execution (after ADR-013 formal ratification).
- ADR-014 (P01 v1.2.2 interface reconciliation), ADR-015 (Wave 1 authorization), and ADR-016 (Wave 2 authorization).

### Non-Escalation
This record does NOT alter P01 v1.2.1, does NOT authorize ADR-014/ADR-015/ADR-016, does NOT lift Implementation Scope: FROZEN (0 .py files in src/, tests/, experiments/), and provides ZERO empirical evidence on H1-H6 or leakage invariants.
```

---

## 10. Owner decision register

| ID | Decision Required | Available Choices | Coupled Dependencies | Status |
| :---: | :--- | :--- | :--- | :---: |
| **`S4-a`** | `E00.5 T_shift` objective | **(1)** Unified `16`-class `CE` (+ amend `"regression"` prose in `E00_5 L10` etc.) vs. **(2)** Dual `CE` + new scalar Dohare regression `MSE` spec | Blocks `I2`, `BL-04` `E00.5`, `ADR-014` | **OPEN** |
| **`S2-a`** | Supervision scope | **(A)** `E00.5`+`E00.6` only (+ `BL-04` observation-only/removal amendment on `E00.1`-`E00.3`) vs. **(B)** Symmetric `E00.1`-`E00.6` (+ `P00` addendum & copy-shortcut control) | Tightly coupled to `E1-a` | **`CONDITIONAL — NOT RATIFIED`** |
| **`E1-a`** | `E00.1`-`E00.4` value basis | **(1)** `world-shared` basis (resolve `E00.2`/`E00.4` symmetry & `p00 §1.2`) vs. **(2)** `world-remapped` + `S2` Scope B labels vs. **(3)** Verifier-side nearest-prototype vector readout *(analytical candidate)* | Coupled to `S2-a` and `P01 §3`/`§4` | **OPEN** |
| **`E1-b`** | `E00.1` `E_dist` `value_proj` | Must avoid zero-norm distractor flag (e.g., random `V` draw vs. alternative non-leaky rule) | Blocks `E00.1` generator (`ADR-015`) | **OPEN** |
| **`S3.1`** | `E00.6` `K_sup`, `K_qry` | Fixed or variable integers `>= 1` consistent with `< 5 min/seed` CPU budget | Coupled to `S3.5` | **OPEN** |
| **`S3.2`** | `E00.6` `session_boundary_before` | Intra-episode `wipe_transient_buffers=false` (episode boundary resets) vs. `true` (forces `tau=1` into persistent state) | Affects `H3` vs. `H1` separation | **OPEN** |
| **`S3.3`** | `E00.6` `query_selector (7d)` | Exact non-leaky `7d` encoding on support and query steps | Blocks `E00.6` generator | **OPEN** |
| **`S3.4`** | `E00.6` `meta_tags.band` | Exact verifier-only schema for joint 3-band queries + non-`E00.6` steps (do not assume `"joint"`/`"none"` without ruling) | Coupled to `I2` | **OPEN** |
| **`S3.5`** | `Hope-CMS` clock unit | `per support/adapt step` vs. `per episode` (vs. `per observe+adapt step`), plus check `C=(1,10,50)` vs. `tau=(1,20,600)` | Coupled to `S3.1` & `parity §2.1` | **OPEN** |
| **`R-1`** | Formal `ADR-013` ratification & ADR renumbering | Ratify completed `ADR-013`, then authorize atomic reverse-order renumbering (`ADR-014 -> ADR-015`, `ADR-013 -> ADR-014`) | Prerequisite to `P01 v1.2.2` & `ADR-015` | **DEFERRED** |

---

## 11. Source evidence ledger

| Source | Section / Lines Inspected | Evidence Type | What Was Verified |
| :--- | :--- | :---: | :--- |
| [`docs/reports/RPT-022_scientific_decision_dossier.md`](RPT-022_scientific_decision_dossier.md) | Full (`362` lines, SHA-256 `2886c700...`) | Local Dossier | Owner Day 013 rulings, `ADR-012`..`016` renumbering map, unverified items |
| [`RE:Memorise - Research Reports and Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md) | Full (`156` lines) | Local Audit | `S1`-`S4`, `I1`-`I2`, `E1`-`E2`, `A1`-`A2` register; `(recommended)` on `S1`/`I1` only |
| [`docs/DECISIONS.md`](../DECISIONS.md) | Full (`ADR-000` to `ADR-012`) | Governance | `ADR-003`, `ADR-004`, `ADR-007`..`ADR-012` immutable baseline & L203-208 deferred `ADR-013` note |
| [`docs/HYPOTHESES.md`](../HYPOTHESES.md) | Full (`34` lines; `+3/-0` unstaged preserved) | Frozen Protocol | `§2 #4` equal Information Access requirement across controls |
| [`docs/specifications/p01_software_architecture_and_interface_spec.md`](../specifications/p01_software_architecture_and_interface_spec.md) | Full (`P01 v1.2.1`, `283` lines) | Active Baseline | `§1`, `§1.1`, `§2.3`, `§3`, `§4.1`, `§5`, `§7.3`, `§9` |
| [`docs/specifications/p00_synthetic_task_schemas.md`](../specifications/p00_synthetic_task_schemas.md) | Full (`207` lines) | Ratified Spec | `§1.1-1.2`, `§2.1-2.4`, `§3.1-3.6` (`E00.1`-`E00.6` layouts, `"drift"`, `E_dist`, `query_selector`) |
| [`docs/specifications/p00_baseline_operational_parity_spec.md`](../specifications/p00_baseline_operational_parity_spec.md) | Full (`112` lines) | Parity Spec | `§1`, `§2.1` (`Hope-CMS L63`), `§3` (`BL-04` `152f`/`176f`, `Head CE`, `DER++`), `§4` (`L101-106`) |
| [`docs/specifications/p00_metric_operationalization.md`](../specifications/p00_metric_operationalization.md) | Full (`105` lines) | Frozen Spec | `§2.5` (`a_{t,t}` accuracy only), `§2.6` (generic MSE), `§3` (`E00.5` calibration) |
| [`docs/specifications/p00_baseline_and_evaluation_spec.md`](../specifications/p00_baseline_and_evaluation_spec.md) | Full (`58` lines) | P00 Spec | `§2 L37` Dohare wording, `§3 L55` generic `"accuracy or MSE"` |
| [`docs/specifications/e00_5_h6_probe_fixture_spec.md`](../specifications/e00_5_h6_probe_fixture_spec.md) | Full (`130` lines) | Ratified Spec | `§2.1` `47d` Haar `T_shift` & `16`-class `y(u,v)`; `§2.2` `"alongside full labels"`; `§2.3` `novel_prim_ood` |
| [`Research Questions/RQ-01..RQ-06/E00_*.md`](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/E00_1_persistence_protocol.md) | All `6` files in full | P00 Protocols | `E00_1 L9`, `E00_2 L7`, `E00_3 L11-12`, `E00_4 L7-8`, `E00_5 L10`, `E00_6 L5-14` |
| [`RE:Memorise - Research Reports and Documents/RPT-003_Mathematical_Foundations_of_Latent_State_Systems.md`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-003_Mathematical_Foundations_of_Latent_State_Systems.md) | `§1-§4` (`79` lines) | Foundation | `F_theta, G_phi, H_psi` omitting `y_t`; Property 2 with `(x, q, y)`; `D(s_t, hat_s_t)` |
| [`research/mathematical_models/formal_definitions.md`](../../research/mathematical_models/formal_definitions.md) | Full (`13` lines) | Math Sheet | Confirms `H_psi(z_t, M_t, q_t)` leaves `Y` (class index vs. vector) unspecified |
| [`docs/literature/papers/loss_of_plasticity_2024.md`](../literature/papers/loss_of_plasticity_2024.md) | Full (`18` lines) | Local Audit | Covers ImageNet/CIFAR-100/RL only; no slowly-changing regression equations |
| [`PMC11338828` (Dohare et al. 2024)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11338828/) | Web lookup summary (no local PDF) | External Summary | Confirms real-valued scalar regression, MSE loss, and `(m+1)`-bit binary input (`f` slow bits, `m-f` random, `1` constant) |
| [`docs/literature/papers/nested_learning_hope_2025.md`](../literature/papers/nested_learning_hope_2025.md) & [`RPT-011 §2`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-011_Deep_Reading_Verification_Titans_Hope_CL_PC.md#L23-L39) | Full / `§2` | Local Audit | Confirms CMS `i == 0 (mod C^(l))` indexes sequence/token steps in `arXiv:2512.24695 §7` |
| [`docs/literature/papers/derpp_2020.md`](../literature/papers/derpp_2020.md), [`a_gem_2019.md`](../literature/papers/a_gem_2019.md), [`ewc_2017.md`](../literature/papers/ewc_2017.md), [`synaptic_intelligence_2017.md`](../literature/papers/synaptic_intelligence_2017.md) | Full (`18-21` lines each) | Local Audit | `DER++` MSE is logit distillation; `EWC`/`SI`/`A-GEM` byte counts (`derpp_2020.md L19` pre-joint note superseded by `parity §3`) |
| [`RPT-020`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-020_Day003_Baseline_Operational_Parity_Spec.md), [`RPT-013 §2`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md#L75-L105), [`RPT-006 L38`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-006_Research_Gaps_and_Experimental_Agenda.md#L38) | Targeted sections | Local Reports | `Hope-CMS` `3.00x` ratio note (`L33`); `RPT-006` Dohare motif wording |
| [`docs/proposals/ADR-013`](../proposals/ADR-013_p01_environment_verification_interface_reconciliation.md) & [`ADR-014`](../proposals/ADR-014_wave1_implementation_proposal.md) | Full (`144`/`156` lines) | Unaccepted Proposals | Verified untouched; renumbering not executed |
| Local PDF of Dohare et al. (2024) | Missing (`0` PDFs in repo) | **Unavailable locally** | Full primary PDF could not be read directly from disk |

---

## 12. Explicit unresolved issues and next dependencies

1. **Blocking `ADR-013` ratification (must be resolved by owner explicitly):** `S4-a`, `S2-a`, `E1-a`, `E1-b`, and `S3.1`-`S3.5` (table in §10).
2. **Minor secondary audit discrepancy noted (do not edit yet):**
   - `RPT-020 L33` cites `"3.00x (1,1,1)"` vs. `C=(1,10,50)` (`1 + 1/10 + 1/50 = 1.12`, so `3.00 / 1.12 = 2.68x`).
   - `derpp_2020.md L19` lists pre-joint item counts (`1/5/23` at `1/4/16 KB`) superseded by `parity §3 L82-83` (`Infeasible` at `1 KB`, `3/1` at `4 KB`, `20/19` at `16 KB`).
   - `p00_baseline_operational_parity_spec.md §4 L104` omits byte-capped `BL-04` for `E00.4` while `E00_4 L8` and `p00 §3.4 L174` include `BL-04 Oracle`.
   - `docs/reports/` holds `RPT-022` and `RPT-023` per task boundaries, whereas `RPT-000` to `RPT-021` reside in `RE:Memorise - Research Reports and Documents/`.
3. **Sequential dependencies (strict hard stop):**
   - **Now:** Owner reviews `RPT-023` and records rulings for §10 (`S4-a`, `S2-a`, `E1-a/b`, `S3.1`-`S3.5`).
   - **Next (separate authorization):** Formalize and ratify `ADR-013` in `docs/DECISIONS.md` and execute atomic ADR renumbering (`ADR-014 -> ADR-015`, `ADR-013 -> ADR-014`).
   - **After `ADR-013`:** Resolve `I1`, `I2`, `E2`, `A1` inside revised `ADR-014` (`P01 v1.2.2`), plus check `Python 3.14.10` CPU `torch` wheel availability under `uv 0.5.9` (`A2`).
   - **After `ADR-014`:** Separate owner vote on `ADR-015` (Wave 1 code unlock); `ADR-016` (Wave 2) remains deferred.

**Hard stop:** No ratification, no `P01 v1.2.2`, no ADR renumbering execution, no Wave 1 work, and no implementation occurred. `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`).
