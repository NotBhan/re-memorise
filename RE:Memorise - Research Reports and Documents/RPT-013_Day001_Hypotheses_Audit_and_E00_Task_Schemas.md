# `RPT-013`: Day 001 Hypotheses Audit, Baseline Alignment, and `E00` Schema Readiness

- **Document ID:** `RPT-013`
- **Date:** 2026-12-08 (`Day 001` of 200)
- **Governing Baseline:** `ADR-009` (`CHARTER.md v1.0` and `p00_metric_operationalization.md §3` calibration rules frozen; `P00` Gate **UNACCEPTED**; `Implementation Scope: FROZEN`)
- **Companion Schema Spec:** [`docs/specifications/p00_synthetic_task_schemas.md`](../docs/specifications/p00_synthetic_task_schemas.md)
- **Constraint Compliance:** Preserves `H1`–`H6`, the five continual-state properties, `RQ-01`–`RQ-08`, and `BL-01`–`BL-05` definitions unchanged; uses `ADR-007` / `ADR-009` pilot-calibration rules with zero invented constants; authorizes zero `P01` implementation code.

---

## 1. Hypothesis-Property Evidence Matrix (`H1` – `H6` × Five Continual-State Properties)

Per P00 stabilization governance, each hypothesis is audited independently against **all five continual-state properties** (`State Persistence`, `Plasticity`, `Selective Revision`, `Interference Resistance`, `State Stability`). A property is marked **Tested** only when the hypothesis's linked experiments and controls actually isolate and measure it.

### 1.1 `H1` — *Persistent latent representations can retain useful information across independent interaction sessions* (`RQ-01`, `RQ-07`)

| Property | Direct Supporting Evidence | Contradictory / Limiting Evidence | Relevant Exp & Baselines | Tested by `H1`? | Remaining Evidence Gap |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **State Persistence** | `RMT` (segment carry, `2207.06881`), `Titans` (long-stream $\mathcal{M}_t$, `2501.00663`), `CogNGen` (single-trial episodic VSA) | `Titans`/`LaCT` reset between sessions; `GLM-5.4`/`UT` carry zero state across inputs; `Engram` static lookup freezes post-training | `E00.1` vs. `BL-01`, `BL-02`, `BL-03` (`Engram`-style static control) | **Yes (Direct)** | Whether compressed non-token state beats `BL-01` and `BL-02` after $G \ge 20$ hard-reset distractor gaps (`ADR-007` / `ADR-009`). |
| **Plasticity** | None tested directly by `H1` | Holding session-1 facts constant under distractors could trivially succeed via low plasticity or frozen weights | `E00.1` does not test late-stream new learning (delegated to `E00.5`) | **No** | `H1` alone cannot distinguish a frozen state from a plastic one; requires `E00.2`/`E00.5` co-evaluation. |
| **Selective Revision** | None tested directly by `H1` | Session-1 facts in `E00.1` are static bindings with zero contradiction updates | None in `H1` (`E00.3` tests revision) | **No** | Static retention in `E00.1` provides zero evidence of belief updating when facts change. |
| **Interference Resistance** | `E00.1` injects $G$ orthogonal distractor sessions, exposing partial interference from unrelated stream noise | Orthogonal distractors do not impose competing updates on overlapping keys/entities | `E00.1` (`BL-02` vs. candidate) | **Partial (Distractor Only)** | Distractor resistance does not establish resistance against overlapping task/domain shifts (`E00.5`). |
| **State Stability** | `I-JEPA` (EMA anti-collapse), `Titans` ($\alpha_t$ decay prevents blow-up) | Naive recurrent states collapse to constant vectors or drift under distractors ($C_{\text{state}}$) | `E00.1` ($C_{\text{state}}(G)$ + inter-query variance) | **Yes (Direct)** | Whether contractive/anti-collapse bounds survive hard session resets on CPU-scale streams without offline batch normalization. |

### 1.2 `H2` — *State transitions can incorporate new observations without replaying the complete historical sequence* (`RQ-02`, `RQ-07`)

| Property | Direct Supporting Evidence | Contradictory / Limiting Evidence | Relevant Exp & Baselines | Tested by `H2`? | Remaining Evidence Gap |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **State Persistence** | `DeltaNet` (`2406.06484`), `Titans` (`2501.00663`), `Fast Weights` (`1610.06258`) preserve within-stream associations without full-token KV caches | `TTT-KV` (`2602.21204`) shows KV-binding TTT reduces to learned linear attention; `Titans`/`LaCT` still reset across sessions | `E00.2` vs. `BL-02`, `BL-04` (Oracle & Byte-Capped) | **Yes (Bridge Retention)** | Whether early edges ($t \le T/3$) survive across isolated sessions to compose with late edges ($t \ge 2T/3$) without `BL-04 Oracle` replay. |
| **Plasticity** | `Titans` surprise gradient $+\eta_t$ momentum, `DeltaNet` error-correcting delta rule | Single-pass updates may fail to encode rare/low-magnitude facts if step size $\theta_t$ under-reacts | `E00.2` vs. Frozen-Update Control | **Yes (Sequential Assimilation)** | Does not test $T_{\max} \ge 500$ Dohare-style secular plasticity decay (tested in `E00.5`). |
| **Selective Revision** | `DeltaNet` subtracts old key predictions before adding new values ($\mathbf{S}_t(\mathbf{I}-\theta_t \mathbf{k}_t\mathbf{k}_t^\top)$) | `E00.2` edges form a conflict-free DAG; key-overwrite collisions are not isolated explicitly | None in `E00.2` (`E00.3` tests conflict) | **No** | Delta-rule overwriting on conflicting targets must be verified separately in `E00.3`. |
| **Interference Resistance** | `Titans` Table 4 shows weight decay $\alpha_t$ + momentum $S_t$ mitigate overwriting across long streams | Fixed-size recurrent states (`BL-02`) suffer capacity interference as edge count $T$ grows | `E00.2` (early-edge accuracy vs. $T$) | **Yes (Within-Graph)** | Capacity saturation curve as $T$ increases under fixed persistent byte budget (`RQ-08`). |
| **State Stability** | `Titans` adaptive decay $\alpha_t \in (0,1)$ bounds weight growth; `Mamba` $\Delta(x_t)$ gates uninformative inputs | Unbounded additive updates (`W_{t-1}+v_t k_t^\top`, Schlag 2021) saturate and destabilize | `E00.2` (Update FLOPs slope + early-edge drift) | **Partial** | Long-horizon stability beyond $T=36$ steps requires `E00.5`. |

### 1.3 `H3` — *Multi-timescale state evolution can improve continual learning* (`RQ-03`)

| Property | Direct Supporting Evidence | Contradictory / Limiting Evidence | Relevant Exp & Baselines | Tested by `H3`? | Remaining Evidence Gap |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **State Persistence** | `Hope` (`2512.24695` §§7–9) shows `CMS` multi-frequency MLP blocks retain slower knowledge across tokens/CIL | `Hope` empirical wins are exclusively in LLM / text-classification settings (`Llama-3`, FineWeb-Edu), not non-AR latent worlds | `E00.6` (Slow-Band $R_T$) vs. single-rate `BL-02` | **Yes (Slow Band)** | Whether CMS-style frequency separation outperforms parameter-matched single-rate controls in compact CPU synthetic worlds. |
| **Plasticity** | `Hope` §7 fast blocks ($\texttt{MLP}^{(f_k)}$) adapt quickly to local shifts while slow blocks stay anchored | Fixed periodic update schedules $C^{(\ell)}$ may lag abrupt regime changes between update ticks | `E00.6` (Fast & Medium Band adaptation speed) | **Yes (Fast/Med Bands)** | Whether periodic updates beat event/surprise-triggered adaptation when medium bands shift unpredictably. |
| **Selective Revision** | None directly isolated by `H3` | Slow blocks could resist valid global rule updates if consolidation lags | None in `E00.6` (delegated to `E00.3`) | **No** | Interaction between multi-timescale consolidation and direct contradiction remains untested in `E00.6`. |
| **Interference Resistance** | `Hope` §7 argues slower blocks create a time-dimension loop recovering forgotten fast-block items | Rate-Equalized architectures might explain gains via parameter topology/width rather than timescale separation | `E00.6` vs. Rate-Equalized Control | **Yes (Cross-Band)** | Isolating timescale separation from parameter-layout effects using the Rate-Equalized Control. |
| **State Stability** | Separating update rates reduces rapid drift in slow invariant weights | Multi-rate loops risk feedback instability if fast errors leak into slow consolidation | `E00.6` (Joint 3-band accuracy stability) | **Partial** | Conditions preventing transient noise from corrupting slow structural bands. |

### 1.4 `H4` — *Inference can be performed through iterative latent-state transformations without requiring autoregressive generation at every reasoning step* (`RQ-04`, `RQ-07`)

| Property | Direct Supporting Evidence | Contradictory / Limiting Evidence | Relevant Exp & Baselines | Tested by `H4`? | Remaining Evidence Gap |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **State Persistence** | `E00.4` queries compressed state $(z_t, M_t)$ populated across disjoint sessions | `Universal Transformer` (`1807.03819`) and `GLM-5.4` iterate across depth *only within one prompt*, carrying zero persistent state | `E00.4` vs. `BL-05` & `UT`-style depth control | **Prerequisite (Not Primary)** | Disentangling persistent compressed storage from iterative depth compute (`K_iter > 1`). |
| **Plasticity** | None directly tested by `H4` | `I-JEPA` and `Modern Hopfield` (`DeepRC`) are trained offline; iterative settling alone does not confer online plasticity | None in `E00.4` | **No** | `H4` focuses on *inference computation*, not online learning plasticity. |
| **Selective Revision** | None directly tested by `H4` | Iterative attractors retrieve stored equilibria rather than revising conflicting memories | None in `H4` | **No** | How iterative readout handles conflicting attractors (`E00.3` + `E00.4` intersection). |
| **Interference Resistance** | `Modern Hopfield` (`2008.02217`) achieves exponential pattern capacity with exponentially small retrieval error | Superposition inside compressed states ($\kappa < 0.25$) causes readout crosstalk during multi-hop transitions | `E00.4` ($\Delta_{\text{suff}}$ vs. $\epsilon_{\text{suff}}$) | **Yes (Readout Interference)** | Whether $K_{\text{iter}} > 1$ iterative latent settling resolves multi-hop interference better than width-matched $K_{\text{iter}}=1$. |
| **State Stability** | Contractive Hopfield energy updates and `Predictive Coding` (`2308.07870`) settle to stable fixed points | Unrolled iterative steps $u^{(0)} \to \dots \to u^{(R)}$ can diverge or collapse off-manifold (`GLM-5.4` "marathon thinking" / activation blow-up) | `E00.4` across $K_{\text{iter}} \in \{1,2,4,8\}$ | **Yes (Inference Stability)** | Ensuring iterative latent loops remain stable without explicit intermediate token projections. |

### 1.5 `H5` — *A native latent-state system can balance retention and adaptation* (`RQ-05`, `RQ-06`)

| Property | Direct Supporting Evidence | Contradictory / Limiting Evidence | Relevant Exp & Baselines | Tested by `H5`? | Remaining Evidence Gap |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **State Persistence** | `EWC` (`2017`), `SI` (`2017`), `GEM`/`A-GEM` (`2017/2019`), `DER++` (`2020`) preserve prior task performance | `Yang et al.` (`2026`) shows persistent weights still suffer representation drift and parameter overlap in online streams | `E00.5` ($\mathcal{T}_{\text{inv}}$ retention) & `E00.3` ($B$ retention) | **Yes (Direct)** | Retaining invariant knowledge across $500$–$2000$ shifts without raw sample replay (`BL-04`). |
| **Plasticity** | `Dohare et al.` (*Nature* 2024) proves `CBP` maintains late-stream plasticity indefinitely | `Dohare et al.` proves standard SGD/Adam/EWC progressively lose plasticity (dead units, rank collapse); `CBP` risks forgetting rare old units | `E00.5` ($P_{\text{late}}$, $\Delta_{\text{plast}}$, dead units) | **Yes (Direct)** | Whether any replay-free mechanism avoids both `EWC` rigidity and `CBP`/Reset forgetting simultaneously. |
| **Selective Revision** | `Titans` surprise gradient + decay $\alpha_t$ provides a candidate revision mechanism | `A-GEM` projects out conflicting gradients (resisting revision); `Titans` has not been tested on distinguishing contradiction from novelty | `E00.3` (Revised $A \to v^{(2)}$, $\text{AUROC}_{\text{contra}}$) | **Yes (Direct in `E00.3`)** | Distinguishing high surprise due to **contradiction** (low prior uncertainty) vs. **novelty** (high prior uncertainty). |
| **Interference Resistance** | `DER++` logit distillation, `A-GEM` orthogonal projection, `Hope` CMS separation | Replay methods (`A-GEM`, `DER++`) store raw samples/logits, conflicting with replay-free `H2` | `E00.3` ($B$ retention) & `E00.5` ($F_T$, $\text{BWT}$) | **Yes (Direct)** | Achieving replay-free interference resistance under strict persistent byte budgets. |
| **State Stability** | `CBP` keeps unit utility active and prevents rank collapse; `Titans` weight decay bounds parameter norm | Continuous random reinitialization (`CBP`) perturbs representation geometry; `ECE` often degrades under shifts | `E00.3` ($\text{ECE}$) & `E00.5` (Feature rank) | **Yes (Direct)** | Maintaining calibrated uncertainty and low representation drift across $2000$-task horizons. |

### 1.6 `H6` — *Persistent state can support useful generalization to incomplete or previously unseen observations* (`RQ-01`, `RQ-04`, `RQ-06`)

| Property | Direct Supporting Evidence | Contradictory / Limiting Evidence | Relevant Exp & Baselines | Tested by `H6`? | Remaining Evidence Gap |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **State Persistence** | `E00.1` & `E00.4` require persistent state from prior sessions to resolve incomplete or held-out queries | `I-JEPA` (`2301.08243`) and `PSR` (`2001`) generalize from static training sets without cross-session episode memory | `E00.1` (incomplete cues), `E00.4` (unseen pairs) vs. `BL-01`, `BL-05` | **Yes (Prerequisite)** | Exceeding nonpersistent `BL-01` and offline `BL-05` controls on unseen worlds (`100–149`). |
| **Plasticity** | `E00.5` tests forward transfer (`FWT`) to newly introduced shifted distributions | Standard `E00.5` shifts test adaptation/transfer under new task permutations, **not** masked/incomplete cues (`BL-05` control missing) | `E00.5` (`FWT` — *requires explicit unseen/incomplete cues to count as direct `H6` evidence*) | **Conditional** | Do not automatically treat `E00.5` as direct `H6` evidence unless unseen/incomplete cue probes are added. |
| **Selective Revision** | `HYPOTHESES.md` links `H6` to `RQ-06`, yet **inconsistency noted**: `HYPOTHESES.md` omits `E00.3` from `H6`'s experiment list | Without testing incomplete/ambiguous contradictory cues in `E00.3`, `H6`'s `RQ-06` link has no revision testbed | Reported gap (`E00.3` currently tests `H5` + `RQ-06`) | **No (Traceability Gap)** | Flagged for owner decision: either add `E00.3` ambiguous-cue probes to `H6` or remove `RQ-06` from `H6` in `HYPOTHESES.md` (not silently edited per Constraint 1). |
| **Interference Resistance** | Compositional unseen queries (`E00.4`) require preserving distinct source relations from separate sessions without merging errors | Superposition noise degrades unseen multi-hop generalization faster than verbatim recall | `E00.4` (unseen composition accuracy) | **Yes (Compositional)** | Measuring exact error gap vs. uncompressed `BL-04 Oracle`. |
| **State Stability** | `JEPA` predictive sufficiency preserves semantic invariants rather than surface noise (`GAP-05`) | Representation collapse or uncalibrated confidence invalidates generalization under partial cues | `E00.1`, `E00.4`, `E00.5` | **Yes (Invariant Readout)** | Verifying that incomplete cues yield calibrated uncertainty rather than confident hallucination. |

---

## 2. Reconciled Baseline (`BL-01`–`BL-05`) & Experiment (`E00.1`–`E00.6`) Alignment Matrix

Following `ADR-008` and project-owner instructions, baseline family identities **`BL-01`–`BL-05`** remain unchanged. Newly verified architectures map cleanly as **concrete baseline instantiations / contrast controls** inside the existing families:

| Exp ID | Primary RQ(s) & Hypotheses | Five Properties Isolated | Matched Controls (`BL-01`–`BL-05` + Reconciled Instantiations) | Negative Controls | Calibration Rule (`ADR-009`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`E00.1`** | `RQ-01`, `RQ-07`<br>`H1`, `H6` | Persistence, State Stability, Partial Interference | `BL-01` (Stateless), `BL-02` (GRU / `Mamba`-style SSM / `DeltaNet`), `BL-03` (KV slot bank + static `Engram`-style lookup instantiation) | State-Scramble Control; Distractor-Only Control | $\delta_{\text{persist}}$ calibrated on pilot `seeds 0–4` |
| **`E00.2`** | `RQ-02`, `RQ-07`<br>`H2` | Persistence, Plasticity, Interference Resistance | `BL-02` (`GRU` / `DeltaNet` / `TTT-KV` linear-attn parity), `BL-04` (Full Replay Oracle & Byte-Capped Replay) | Order-Only / Last-Step Control; Frozen-Update Control | $\delta_{\text{bridge}}$ calibrated on pilot `seeds 0–4` |
| **`E00.3`** | `RQ-06`, `RQ-05`<br>`H5` | Selective Revision, Interference Resistance, Retention, Calibration | `BL-02` (Recurrent), `BL-03` (External KV append control), `BL-04` (Replay + `EWC` / `A-GEM`) | No-Contradiction Control; Random-Surprise Control | $\gamma_{\text{MPME}}=0.25$, $\text{AUROC}_{\text{contra}}$ pilot-bounded |
| **`E00.4`** | `RQ-04`, `RQ-01`, `RQ-07`<br>`H4`, `H6` | Latent Inference, Interference Resistance, State Stability | Width-matched $K_{\text{iter}}=1$ readout, `Universal Transformer`-style depth-only control (no cross-session memory), `BL-05` (`JEPA`/`PSR` offline), `BL-04 Oracle`, Token-Scratchpad ref | Zero-Iteration / Empty-State Control; Capacity-Matched $K_{\text{iter}}=1$ | $\epsilon_{\text{suff}}$ via $\Delta_{\text{suff}}$ (`ADR-007`) on pilot `seeds 0–4` |
| **`E00.5`** | `RQ-05`, `RQ-08`<br>`H5`, `H6` | Plasticity, Persistence, Interference Resistance, Stability | `BL-02` (Online SGD/Adam), `EWC`, `SI`, `A-GEM`, `DER++` (`BL-04`), `CBP` (`Dohare 2024`) | Frozen-Weights Control; Full-Reset Control | $\Delta_{\text{plast}}$ within $\pm 3\hat{\sigma}_{\text{early}}$ + $F_T < F_T^{\text{BL02}} - \text{MPME}$ |
| **`E00.6`** | `RQ-03`, `RQ-08`<br>`H3` | Slow Persistence, Fast/Med Plasticity, Cross-Band Interference | Parameter-matched single-rate `BL-02` (fast/med/slow tuned), `BL-04` (Bounded Replay), `Hope`-style CMS prototype | Rate-Equalized Control ($C^{(1)} = C^{(2)} = C^{(3)}$) | $\delta_{\text{CMS}}$ calibrated on pilot `seeds 0–4` |

---

## 3. Unresolved Experimental Requirements & Inconsistencies Found (`Step 4`)

Per Constraint 1, inconsistencies discovered during reconciliation are **reported explicitly rather than silently altered**:

1. **`H6` ↔ `E00.3` Traceability Mismatch (`HYPOTHESES.md`):** `HYPOTHESES.md` links `H6` to `RQ-06`, yet lists only `E00.1, E00.4, E00.5` under Linked Experiments (omitting `E00.3`). Needs owner decision to either add `E00.3` incomplete-cue probes to `H6` or restrict `H6` to `RQ-01, RQ-04`.
2. **Seed-Count Wording Split (`p00_baseline_and_evaluation_spec.md`):** Line 24 states `≥ 5 fixed random seeds per condition`, whereas line 43 specifies `≥ 5 pilot seeds and ≥ 10 confirmatory seeds` (`seeds 0–4` vs. `5–14`). All schemas in `p00_synthetic_task_schemas.md` enforce the stricter `seeds 0–4` (pilot) + `seeds 5–14` (confirmatory) split; line 24 should be aligned at next owner edit.
3. **Byte-Parity Accounting for Parametric Fast Weights (`Titans` / `LaCT` vs. `BL-03`/`BL-04`):** When `M_t` consists of fast weights (parameters) rather than activation vectors $z_t$, persistent state bytes (`sizeof(float32) * state_dims`) must count **all** mutable cross-session arrays (`z_t` + mutable `M_t` + optimizer/momentum buffers $S_t$ if carried across sessions!), excluding only frozen outer meta-weights $(\theta, \phi, \psi)$.
4. **Outer Meta-Training vs. Evaluation Separation:** Parametric memory learners (`Titans`, `Hope`, `BL-02`, `BL-05`) require an outer training split to learn $(\theta, \phi, \psi)$ before test-time evaluation. Training worlds (`world_ids 0–99`) must share **zero** entity IDs, attribute schemas, or shift sequences with calibration worlds (`world_ids 100–124`) and confirmatory worlds (`world_ids 125–149`, preserving the held-out `100–149` partition in `E00.1`–`E00.4`).
5. **CPU Runtime Ceiling (`ADR-002`):** Long-stream `E00.5` runs ($T_{\max}=2000$ tasks × 10 seeds × 6 baselines) must stay under `~5 minutes` per seed on `AMD Ryzen 7 5800H`, capping synthetic input dimensions at $d_{\text{obs}} \le 64$ and parameter counts inside `10K–500K`.

---

## 4. Review of All 12 `P00` Completion Gate Items & Acceptance Recommendation (`Step 6`)

| # | Gate Criterion | Current Status | Remaining Blocker / Evidence Assessment |
| :-: | :--- | :---: | :--- |
| 1 | Research charter reviewed and frozen | **FROZEN (`ADR-009`)** | Complete (`CHARTER.md v1.0`). |
| 2 | Central research question formally defined | **FROZEN (`ADR-009`)** | Complete (`CRQ` + `RQ-01`–`RQ-08`). |
| 3 | Research hypotheses operationalized (`H1`–`H6`) | **Calibration Rules FROZEN** | Individual 5-property audit completed (`RPT-013 §1`); **`H6` ↔ `E00.3` mismatch pending owner resolution**. |
| 4 | Literature review covers all 7 major areas | **Verified** | `29` verified primary ledger rows (`31` indexed IDs in `LITERATURE_INDEX.md`), audited via `VERIFIED_LITERATURE_LEDGER.md`, `RPT-011`, and `RPT-012`. |
| 5 | Comparative architecture matrix completed | **Verified** | `18` rows (`COMPARATIVE_MATRIX.md`) + `ARCHITECTURE_CLASSIFICATION.md`. |
| 6 | Research gaps reviewed against literature | **Verified** | `GAP-01`–`GAP-05` reconciled (`RPT-009`, `RPT-010`). |
| 7 | Mathematical vocabulary & calibration documented | **FROZEN (`ADR-009`)** | `RPT-003` + `p00_metric_operationalization.md`. |
| 8 | Baseline families identified (`BL-01`–`BL-05`) | **Verified** | Reconciled in `RPT-013 §2` with `Engram`, `TTT-KV`, `UT`, `EWC/SI/A-GEM/DER++/CBP`. |
| 9 | Evaluation metrics & `E00.1`–`E00.6` schemas | **Drafted for Review** | Hardened deterministic schemas (`model_input`/`verifier_oracle` split, fresh-reload check, orthogonal mixing) in [`p00_synthetic_task_schemas.md`](../docs/specifications/p00_synthetic_task_schemas.md); pending owner review. |
| 10 | Compute feasibility assessment completed | **Accepted** | Verified on local CPU (`AMD Ryzen 7 5800H`, `14 GiB RAM`). |
| 11 | Research limitations & unresolved questions | **Verified** | Tracked in `RPT-008`, `RPT-010`, `RPT-013 §3` & `§5`, and `Research Questions/*/open_questions.md`. |
| 12 | P00 foundation report accepted | **UNACCEPTED** | **Recommend keeping `P00` OPEN** until owner resolves `H6 ↔ E00.3`, seed wording, `N_nov` fixture count, and reviews `p00_synthetic_task_schemas.md`. |

### Gate Verdict Recommendation
**KEEP `P00` OPEN / `Implementation Scope: FROZEN`.** Do not authorize `P01` yet. While the literature verification (`29` primary ledger rows / `31` indexed works), five-property hypothesis audit, baseline alignment, and anti-leakage schemas are coherent, three explicit owner decisions in §5 (`H6 ↔ E00.3`, seed-wording alignment, `E00.3 N_nov`) plus final 12-item gate review remain open before unlocking `src/`.

---

## 5. Forensic Decision Support & Verification Audit Log (Decision Review)

### 5.1 Forensic Analysis of `H6 ↔ E00.3` (Preserving Frozen `HYPOTHESES.md`)

Cross-repository inspection clarifies the exact disagreement without changing frozen files:

- **`docs/HYPOTHESES.md` (line 16):** States `H6` (*"Persistent state can support useful generalization to incomplete or previously unseen observations"*, falsified against nonpersistent `BL-01`, `BL-05`), lists `RQ-01, RQ-04, RQ-06` under `Linked RQs`, and lists only `E00.1, E00.4, E00.5` under `Linked Experiments` (`E00.3` omitted). `RPT-006`, `H6` Obsidian note body, and `E00.3` Obsidian note match this omission.
- **`docs/specifications/p00_baseline_and_evaluation_spec.md` (line 35):** Maps `E00.3` to `RQ-06, RQ-05, H5` (omitting `H6`).
- **`Research Questions/RQ-06.../E00_3_contradiction_retention_protocol.md` (line 6), `RQ-06/README.md` (line 4), `docs/RESEARCH_QUESTIONS.md` (line 18), and `research/experiment_proposals/E00_1_to_E00_6_proposals.md` (line 9):** Link `E00.3` / `RQ-06` to both `H5` and `H6`, noting unseen novel items `(g_k, c, u_k)` in Phase 2 (`N_nov`), yet `E00_3` currently specifies `BL-02`, `BL-03`, `BL-04` and omits `BL-01` and incomplete-cue probes.
- **Explicit Owner Options & `H6` Scope Qualification:**
  - **Option A (`E00.3` co-tests `H6`):** Add explicit `BL-01` nonpersistent controls and unseen/incomplete Phase-3 ambiguity probes to `E00.3`, and authorize an ADR amending `HYPOTHESES.md` line 16 to include `E00.3`.
  - **Option B (`E00.3` strictly tests `H5` — provisional methodological preference):** Keep `E00.3` scoped to selective revision / contradiction handling (`H5`/`RQ-06`) so pattern completion (`H6`) and contradiction revision (`E00.3`) are not conflated, treat Phase-2 novelty `N_nov` purely as non-contradictory contrast for $\text{AUROC}_{\text{contra}}$, and update non-frozen cross-links (plus optional ADR narrowing `H6` `Linked RQs` to `RQ-01, RQ-04`). **Qualification on `E00.5`:** Under Option B, do **not** automatically map `H6` to `E00.5` unless explicit unseen or incomplete input probes against `BL-01`/`BL-05` are included in `E00.5` (leaving `E00.1` and `E00.4` as `H6`'s uncontested direct tests).

### 5.2 Seed IDs vs. World IDs and `E00.3 N_nov` Design Criteria

- **Seed vs. World Separation & Statistical Power Caveat:** [`p00_synthetic_task_schemas.md §1.1`](../docs/specifications/p00_synthetic_task_schemas.md) defines Run Seed IDs (`0–4` pilot = 5 for debugging/calibration/validation; `5–14` confirmatory = 10 for frozen evaluation) orthogonally from World IDs (`0–99` meta-train, `100–124` pilot worlds, `125–149` confirmatory worlds). Ten confirmatory seeds alone do **not** guarantee adequate statistical power: unit of analysis (worlds/episodes vs. seed runs), cross-world variance, and uncertainty estimation still govern power (`ADR-009`), and pilot results must not change frozen confirmatory design. Owner authorization is required before aligning `p00_baseline_and_evaluation_spec.md` line 24 (`>= 5`).
- **`E00.3 N_nov` Fixture Status (Symbolic — Prevalence Correction):** Kept symbolic (`[PENDING OWNER FIXTURE DECISION]`). Note that **AUROC does not require equal positive/negative class counts (`N_nov` vs. $N_B=16$)** because AUROC is inherently prevalence-independent. `N_nov` must never be selected to chase a favorable pilot AUROC; instead, owner selection depends on (1) the intended distribution of novel non-contradictory inputs, (2) difficulty as negative contrast examples, (3) target precision of contradiction-detection & novel-recall estimators, (4) episode-level dependence and independent sampling units, and (5) fixed CPU budget under `ADR-009`.

### 5.3 Bibliography Count, Verification Separation & Day 2 Audit Log

- **Ledger Integrity Upgrade:** `VERIFIED_LITERATURE_LEDGER.md` (`29` rows covering `34` individual papers/releases + `2` secondary reviews in `LITERATURE_INDEX.md` = `31` indexed IDs) now separates **Metadata Verified**, **Primary Text Accessed**, **Methods & Eqns Reviewed**, and **RE:Memorise Relevance Assessed**, keeping vendor-only `GLM-5.4` (`LIT-28`) explicitly **Provisional** pending a primary technical paper and distinguishing abstract-level records (`LaCT` `2505.23884`, `CogNGen` `2204.00619`) from full-equation audits (`Titans App C`, `Hope §§7–9`, `Dohare 2024`, `Mamba COLM 2024`).
- **Verification Audit Trail (Earlier Exit-1 Runs vs. Clean Confirmation):**
  1. *Initial Day 001 link-check failure (exit 1):* Triggered exclusively by `5` upstream relative links inside the external installed skill `.agents/skills/pptx-deck-creation/SKILL.md` (`references/*.md` not bundled with the standalone skill file); repository documents outside `.agents/` had `0` broken relative links.
  2. *Second Day 001 validation failure (exit 1):* `yaml.safe_load` failed on Obsidian placeholder syntax `date: {{date}}` inside `99 - Templates/`; all `75` active vault notes and `4` `.base` files passed YAML parsing cleanly.
  3. *Day 2 Loopy Schema Audit (initial baseline `AUDIT_FAILURES=14`):* Identified `model_input`/`verifier_oracle` bundle leakage, `phase_flag`/`phase_id`/`repetition_step_enc`/`flip_state_mask`/`stream_regime_flag` leaks, missing `dst_entity_proj` slot in `E00.4`, missing `Edge-Swap` (`E00.2`), `Fresh-Init Single-Task` (`E00.5`), and orthogonal `Q_mix` (`E00.6`) anti-shortcut controls, unapproved `N_nov >= 8` default, `VERIFIED_LITERATURE_LEDGER.md` header mismatch (`23` vs `29` rows), stale `README.md` (`RPT-000..RPT-008`), and `"30"` vs `"29"` ledger count mismatch. All `14` items were resolved across bounded repair passes and verified on the full rerun over all active repo `.md` files (`196` excluding `.agents/`), `79` vault notes (`75` active + `4` skipped templates), `.base`, `.canvas`, and `.obsidian/*.json` files with `0` Python files inside `src/`, `tests/`, or `experiments/`.
