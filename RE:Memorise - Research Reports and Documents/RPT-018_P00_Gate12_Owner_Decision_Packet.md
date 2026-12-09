# `RPT-018`: `P00` Gate `#12` Accept-or-Hold Owner Decision Packet (`Day 3 Closure`)

- **Document ID:** `RPT-018`
- **Date:** 2026-12-09 (`Day 002`, Working Session Day 3 Step 4)
- **Prerequisite Records:** [`RPT-008`](RPT-008_P00_Completion_Gate_Assessment.md), [`RPT-013`](RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md), [`RPT-014`](RPT-014_E00_5_H6_Fixture_Ratification_Review.md), [`RPT-015`](RPT-015_E00_3_N_nov_Sampling_and_Precision_Analysis.md), [`RPT-016`](RPT-016_RPT008_Independent_Evidence_Audit.md), [`RPT-017`](RPT-017_Day002_Controlled_Evidence_Reconciliation.md)
- **Gate Recommendation:** **`HOLD` (`P00` Gate `#12` Remains `UNACCEPTED`)**
- **Phase & Code Boundaries:** **`P01` Remains `LOCKED`** | **`Implementation Scope: FROZEN`** (`0` `.py` files inside `src/`, `tests/`, `experiments/`)
- **Readiness State:** **Decision-Ready** (`Step 3.5` resolved all reconcilable document contradictions from [`ADR-007`](../docs/DECISIONS.md)..[`ADR-010`](../docs/DECISIONS.md); remaining open items are explicit owner design and scope rulings `D1`..`D6` below).

---

## 1. Executive Recommendation & Authorization Boundaries

All reconcilable specification contradictions identified by [`RPT-016`](RPT-016_RPT008_Independent_Evidence_Audit.md) were resolved in [`RPT-017`](RPT-017_Day002_Controlled_Evidence_Reconciliation.md) (`commit 3f53de6`). The repository is now internally consistent wherever an authoritative `ADR` exists, while open scientific design choices remain visibly open.

**Recommendation: `HOLD` Gate `#12` (`UNACCEPTED`).**

Accepting `P00` now without explicit owner rulings on `D1`..`D5` below would lock in unratified experimental fixtures ([`RPT-014`](RPT-014_E00_5_H6_Fixture_Ratification_Review.md), [`RPT-015`](RPT-015_E00_3_N_nov_Sampling_and_Precision_Analysis.md)), an unresolved attribute-pool schema in `E00.3`, and unowned scope boundaries for Criteria `#4` and `#8`. Under project governance:

1. **Gate `#12` Acceptance Is Not Code Unlocking:** Even if a future `ADR` records an owner `ACCEPT` verdict after `D1`..`D5` are resolved, accepting Gate `#12` authorizes transition only to `P01` experimental preparation (`BL` operational sizing and fixture finalization), never model implementation or neural training inside `src/` or `tests/`.
2. **Code Freeze Remains Independent:** `Implementation Scope: FROZEN` stays in effect until a separate, explicit project-owner authorization unlocks implementation.

---

## 2. What `P00` Has Established (12-Criterion Evidence Inventory)

After the [`RPT-017`](RPT-017_Day002_Controlled_Evidence_Reconciliation.md) reconciliation pass, the 12 completion criteria split cleanly into **8 closed/reconciled criteria** (`1 Accepted`, `4 Frozen`, `3 Satisfied / Synchronized`), **3 open technical criteria** (`#4`, `#8`, `#9`), and **1 pending owner vote** (`#12`):

| # | Criterion | Current Classification | Verified Basis in Repository | Blocks `P01` Preparation? |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **Research charter frozen** | **FROZEN (`ADR-009`)** | [`CHARTER.md`](../docs/CHARTER.md) (`v1.0`): non-LLM scope, tripartite mechanism separation (`ADR-003`), unbundled metrics (`ADR-004`). | **No** (Closed) |
| 2 | **Central research question defined** | **FROZEN (`ADR-009`)** | [`RESEARCH_QUESTIONS.md`](../docs/RESEARCH_QUESTIONS.md): `CRQ` + `RQ-01`..`RQ-08` mapped; `RQ-09` deferred/subsumed (`ADR-008`). | **No** (Closed) |
| 3 | **Hypotheses operationalized (`H1`..`H6`)** | **FROZEN (`ADR-009` / `ADR-010`)** | [`HYPOTHESES.md`](../docs/HYPOTHESES.md) + 5-property audit ([`RPT-013 §1`](RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md)); `E00.3` decoupled from `H6` (`ADR-010` Option B). | **No** (Closed; `H6` in `E00.5` stays Conditional on `D1`) |
| 4 | **Literature covers 7 major areas** | **Incomplete Evidence** | All 7 areas written in `docs/foundations/*`; `5` Full-Text / `6` `Eqns=Yes` audits done, yet `20` secondary rows remain `Partial`, `2` (`LaCT`, `CogNGen`) `Abstract Only`, and `1` (`GLM-5.4`) `Provisional` ([`RPT-017 §3`](RPT-017_Day002_Controlled_Evidence_Reconciliation.md)). | **Scoped by `D4`** (Hold in `P00` vs. mandate in `P01 G1`) |
| 5 | **Comparative architecture matrix** | **Synchronized (`21` Systems)** | [`COMPARATIVE_MATRIX.md`](../docs/literature/COMPARATIVE_MATRIX.md), [`ARCHITECTURE_CLASSIFICATION.md`](../docs/literature/ARCHITECTURE_CLASSIFICATION.md), and Vault Matrix match identically (`21` systems with Role & Evidence Tiers; `2 Abstract-Only`, `0 Direct Validation`; `GLM-5.4` isolated). | **No** (Synchronized; depth limits documented honestly) |
| 6 | **Research gaps reviewed** | **Satisfied (`Caveats Back-Ported`)** | [`RESEARCH_GAPS.md`](../docs/RESEARCH_GAPS.md) (`GAP-01`..`GAP-05`) includes `TTT-KV`, `LaCT`, and `CogNGen` narrowing caveats under the 3-level evidence hierarchy (`0` direct validation in `P00`). | **No** (Closed) |
| 7 | **Metric operationalization** | **FROZEN (`ADR-009`)** | [`p00_metric_operationalization.md`](../docs/specifications/p00_metric_operationalization.md) (`v1.0`): 8 metrics, `ADR-007` calibration equations, `ADR-004` non-bundling rule. | **No** (Closed) |
| 8 | **Baseline families (`BL-01`..`BL-05`)** | **Incomplete Evidence** | Conceptual parity & child protocol leads synced across `BL-01`..`BL-05` ([`RPT-017 §5`](RPT-017_Day002_Controlled_Evidence_Reconciliation.md)); concrete widths, `<= +/- 5%` param matching, byte packing, and FLOP instrumentation do not exist yet. | **Scoped by `D5`** (Must gate `P01 G1` before any training) |
| 9 | **Protocols, schemas & fixtures** | **Partial / Unratified** | `ADR-009` calibration rules, `d_obs=64` I/O schemas, `model_input`/`verifier_oracle` isolation, `seeds 0-4/5-14`, and child `ADR` sync done (`RPT-017`); `RPT-014`, `RPT-015`, and `[Pending Gate #9]` schema controls remain unratified; execution readiness `No`. | **Yes until `D1`..`D3` decided** |
| 10 | **Compute feasibility assessment** | **Accepted (`Hardware Only`)** | [`p00_compute_feasibility.md`](../docs/specifications/p00_compute_feasibility.md): `AMD Ryzen 7 5800H`, `16` threads, `14 GiB` RAM, Python `3.14.10`, CPU-only verified as hardware-feasible (`ADR-002`). Does **not** establish statistical power. | **No** (Accepted within hardware scope) |
| 11 | **Limitations & open questions** | **Satisfied (`Stale Framing Updated`)** | Risks, power caveats, CPU kernel bounds, and open scientific questions tracked across `RPT-008`, `RPT-013`..`RPT-017`, and `Research Questions/*/open_questions.md` (`RQ-09` deferral & `RQ-05` #3 synced). | **No** (Closed) |
| 12 | **Formal P00 acceptance** | **Pending (`UNACCEPTED / HOLD`)** | Decision-ready packet assembled here (`RPT-018`); requires explicit owner rulings on `D1`..`D6` before transitioning to `P01`. | **Blocking Gate** |

### Assessment: Can `P00` Transition to `P01` With Remaining Gaps?
- **No, not unconditionally.** While Criteria `#4` (`Partial` secondary ledger depth) and `#8` (concrete layer sizing prior to implementation specs) can responsibly transfer into a hard pre-code **`P01` Gate `G1`** checklist (`D4` and `D5` Option B), **Criterion `#9` (`D1`..`D3`) involves active experimental design choices** (`E00.3` `(a,b,c)` attribute shortcut vs. `A_w`, symbolic `N_nov`, and conditional `E00.5 H6` probes) that alter synthetic task generation before any `P01` work starts.
- If the owner prefers solving `BL` baseline equation audits and concrete `<= +/- 5%` sizing inside `P01` before writing code, recording explicit **`D1`..`D5` rulings via a future ADR** clears the path for an orderly transition while keeping `Implementation Scope: FROZEN`. Until those rulings exist, `HOLD` protects scientific validity.

---

## 3. Explicit Owner Decision Ballot (`D1`..`D6`)

No default below is pre-approved or auto-selected. Record your explicit choice for each decision item before lifting the hold on Gate `#12`:

### `D1`: `E00.5` `H6` Probe Fixtures ([`RPT-014`](RPT-014_E00_5_H6_Fixture_Ratification_Review.md) & [`e00_5_h6_probe_fixture_spec.md`](../docs/specifications/e00_5_h6_probe_fixture_spec.md))
- **`D1a` (Regime Layout):**
  - **Option 1A:** Approve four separated probe regimes using unused core signal complement `W_sig \ span(U_w)` for `novel_prim_struct` (`25/25` simulated Haar worlds clear `margin >= 0.750` at `alpha = 0.75`), keeping `E00.5 H6` active under `ADR-010`.
  - **Option 1B:** Replace `W_sig \ span(U_w)` with intra-class convex blending between factor primitives.
  - **Option 1C:** Keep `E00.5` strictly `H5`-only (`leave H6 on E00.1 and E00.4 alone`).
- **`D1b` (Probes per Checkpoint):**
  - **Option 2A (`128` queries/ckpt):** Full deterministic sweeps of `P_seen` and `P_unseen` (`32 + 16 + 16 + 32 + 32`), preserving exact partition estimands at negligible forward-only CPU cost (`640` queries over 5 checkpoints).
  - **Option 2B (`96` queries/ckpt):** Half-sampled masked sweeps (`16 + 16` incomplete queries), saving `25%` forward calls while adding pair-subsampling variance.
- **`D1c` (`ADR-007` Floor & Calibration Fraction $\gamma_{\text{MPME}}^{H6}$):**
  - Select whether $\gamma_{\text{MPME}}^{H6} \in \{0.25, 0.35, 0.50\}$ (`min pass acc = 29.69%, 39.06%, 53.13%` vs. `0.25` single-factor guessing) is fixed now or calibrated on pilot `seeds 0-4` alongside the **`ADR-007` Single-Factor Ablation Control (`Delta_1factor`)** under seed-level **`N_eff = N_seeds = 5`** (`RPT-014 §2.4`).

### `D2`: `E00.3` Contradiction Negative Contrast ([`RPT-015`](RPT-015_E00_3_N_nov_Sampling_and_Precision_Analysis.md) & [`E00_3`](../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/E00_3_contradiction_retention_protocol.md))
- **`D2a` (Attribute Anti-Shortcut Fix):**
  - **Option A:** Replace legacy `P00.6` disjoint group tags `(a, b, c)` with a shared world attribute pool `A_w` (`|A_w| = 4`) sampled uniformly across `E_A`, `E_B`, and `E_C` (closing the `attr_proj (8d)` shortcut caught in [`RPT-015 §2.2`](RPT-015_E00_3_N_nov_Sampling_and_Precision_Analysis.md#L34-L40)).
  - **Option B:** Keep `(a, b, c)` fixed and document why cross-group attribute novelty is desired.
- **`D2b` (`N_nov` Count, `N_nov` Currently Symbolic):**
  - Candidate non-saturating precision range from [`RPT-015 §3`](RPT-015_E00_3_N_nov_Sampling_and_Precision_Analysis.md#L53-L80) (without AUROC prevalence balancing, which is unnecessary): choose **`8`** (`32` total stored facts, `0.0156` grid, `SE_ep = 0.1149` at `AUC = 0.80`), **`12`** (`36` facts, `0.0104` grid, `SE_ep = 0.1084`), **`16`** (`40` facts, `0.0078` grid, `SE_ep = 0.1051`), OR leave `N_nov` symbolic until `P01` pilot runs measure empirical between-world heterogeneity $\tau_w$ on `worlds 100-124`. *(Note: Paired Phase-2 detection and Phase-3 acquisition remain coupled on identical `(g_k, c, u_k)` encounters.)*

### `D3`: Gate `#9` Hardened Draft Controls ([`p00_synthetic_task_schemas.md`](../docs/specifications/p00_synthetic_task_schemas.md))
- Confirm ratifying all six schema hardening rules currently tagged `[Pending Gate #9]`:
  1. Disjoint world split (`0-99` meta-train, `100-124` pilot, `125-149` confirmatory);
  2. `E00.1` equiangular codebook constraint (`max |<u_i, u_j>| <= 0.35`);
  3. `E00.2` branching decoy constraint + `Edge-Swap` control;
  4. `E00.4` non-shortcut multi-hop graph (`dst_entity_proj` zeroed at query);
  5. `E00.5` `Fresh-Init Single-Task` plasticity-loss control;
  6. `E00.6` orthogonal $56 \times 56$ $Q_{\text{mix}}$ anti-slicing matrix.

### `D4`: Scope Ruling on Criterion `#4` (Secondary Literature Depth)
- **Option A (`Finish in P00`):** Keep Gate `#12` held while auditing full equations for secondary `BL-02`/`BL-03`/`BL-04`/`BL-05` works (`I-JEPA`, `Modern Hopfield`, `DeltaNet`, `TTT-KV`, `DER++`, `SI`) and deciding treatment of `Abstract Only` rows (`LaCT`, `CogNGen`).
- **Option B (`Gate into P01 G1`):** Accept `7`-area foundations + `6` full-equation core audits (`Titans`, `Hope`, `CBP`, `Mamba`, `Yang SLR`, `A-GEM`) as sufficient for `P00` Exit Gate `G0`, and require full equation verification for every selected baseline model before **`P01` Gate `G1`** sign-off.

### `D5`: Scope Ruling on Criterion `#8` (Operational Baseline Parity Configs)
- **Option A (`Finish in P00`):** Pre-register exact hidden sizes, `<= +/- 5%` parameter counts, slot/tracker byte packing, and FLOP instrumentation formulas (`RPT-017 §5`) inside `P00` before voting on Gate `#12`.
- **Option B (`Gate into P01 G1`):** Accept the 10-column conceptual parity contract in [`RPT-017 §5`](RPT-017_Day002_Controlled_Evidence_Reconciliation.md#L65-L77) for `P00`, and assign concrete model instantiation tables to **`P01` Gate `G1`** prior to lifting `Implementation Scope: FROZEN`.

### `D6`: Final Gate `#12` Verdict (`P00` Exit Gate `G0`)
- **`HOLD` (Current Recommendation):** Retain `P00 Gate #12: UNACCEPTED`, `P01: LOCKED`, and `Implementation Scope: FROZEN` until you return explicit decisions on `D1`..`D5`.
- **`ACCEPT FOR P01 PREPARATION ONLY` (Unavailable Until `D1`..`D5` Recorded):** After `D1`..`D5` are answered in a signed `ADR`, transition only to `P01` research design (`G1`), while keeping `src/` and `tests/` frozen until separate implementation authorization.

---

## 4. State Transition Matrix (Governance Boundaries Preserved)

| Decision Outcome | `P00` Gate `#12` | Phase `P01` | `Implementation Scope` (`src/`, `tests/`) | Required Next Step |
| :--- | :---: | :---: | :---: | :--- |
| **Current Posture (`HOLD` Recommended)** | **`UNACCEPTED`** | **`LOCKED`** | **`FROZEN` (`0` `.py` files)** | Project owner reviews `D1`..`D6` and issues formal `ADR` |
| If Owner Approves `D1`..`D5` with `G1` Transfers (`D4/D5 = Option B`) | Accepted for `P01` Prep | Unlocked (`G1` Design Only) | **Remains `FROZEN`** | Close `#9` drafts per `D1`..`D3`; execute equation/parity `G1` configs before unlocking `src/` |
| If Owner Chooses `Option A` on `D4` or `D5` | Stays **`UNACCEPTED`** | Stays **`LOCKED`** | **Remains `FROZEN`** | Complete secondary equation audits (`#4`) and concrete `BL` sizing tables (`#8`) inside `P00` first |
