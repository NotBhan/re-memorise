# RE:Memorise — Append-Only Research Log

> **Rule:** Entries are strictly chronological and append-only. Never rewrite or delete historical hypotheses, negative results, or milestone verdicts.

---

## `2026-12-07` (`Day 000`) — Initialization & `P00.0` Intake Completed
- **Phase / Milestone:** `P00 — Scientific Foundation` / `P00.0 — Research Intake & Evidence Recovery`
- **Active Contributors:** User (`NotBhan`) + Antigravity Research Agent
- **Verified Environment:** `AMD Ryzen 7 5800H` (8 cores / 16 threads), `14 GiB RAM`, Linux, `Python 3.14.10`, `uv 0.5.9`, no discrete GPU.
- **Work Completed:**
  - Verified primary literature provenance across `Titans (2025)`, `Nested Learning/Hope (2025)`, `Loss of Plasticity (Nature 2024)`, `I-JEPA (2023)`, `Mamba (2023/2024)`, `RMT (2022)`, `Modern Hopfield (Widrich NeurIPS 2020 / Ramsauer 2020)`, and `Yang et al. (2026) Continual Learning SLR`, plus 7 foundational citations (`LeCun 2022`, `PSRs 2001`, `Fast Weights 2016`, `DNC 2016`, `EWC 2017`, `Wang et al. 2024`, `Qamar et al. 2026`).
  - Established root governance (`README.md`, `AGENTS.md`, `LICENSE`, `.gitignore`), `docs/` (charter, RQs, hypotheses, gaps, `ADR-000`–`ADR-005`, 7 foundation files, comparative matrix, paper audits, compute & evaluation specs), formal reports (`RPT-000`–`RPT-008`), dedicated `Research Questions/` folders (`CRQ` + `RQ-01`..`RQ-08`), frozen `src/`/`tests/`/`experiments/`, and synchronized Obsidian Knowledge Vault (`Welcome.md`, notes, `.base` trackers, `.canvas`, templates).
  - Established 200-day research execution plan (`RPT-007`) targeting Tier-1 full experimental coverage of `RQ-01`, `RQ-02`, `RQ-04`, and `RQ-05` (`≥ 4/8 = 50%`) plus Tier-2 probes on `RQ-03` and `RQ-06`.
- **Gate Status:** `P00` Gate remains **UNACCEPTED** (`Implementation Scope: FROZEN`, `RPT-008`). No model implementation authorized.

---

## `2026-12-07` (`Day 000` — Stabilization Pass) — Literature Audits, Metric Operationalization, `E00` Protocols & `RQ-09`
- **Phase / Milestone:** `P00 — Scientific Foundation` (Stabilization & Verification Pass)
- **Work Completed:**
  - **Workstream A:** Audited Titans Appendix C (`LMM = Generalized Gated DeltaNet`), Nested Learning / Hope §§7–9 (CMS vs. LM benchmarks), Predictive Coding (`Rao & Ballard 1999`, `Millidge et al. 2021`), `A-GEM` (`Chaudhry et al. 2019`), and `DeltaNet` (`Schlag et al. 2021`, `Yang et al. 2024`); expanded `COMPARATIVE_MATRIX.md` to 14 rows and updated `references.bib`.
  - **Workstream B:** Created `docs/specifications/p00_metric_operationalization.md` defining mathematical formulas, measurement procedures, null/baseline behavior, pilot-vs-confirmatory calibration (`seeds 0–4` vs. `5–14`), MPME rationale, and falsification criteria for $\delta_{\text{persist}}$, $\epsilon_{\text{suff}}$, State Consistency, Retention, Plasticity, Predictive Sufficiency, Uncertainty/Calibration, and State Update Efficiency (`ADR-007`).
  - **Workstream C:** Upgraded all six protocols (`E00.1`–`E00.6`) to full 11-part pre-registered specifications including negative controls, train/eval world separation, and reproducibility manifests.
  - **Workstream D & E:** Added 3-form learning separation (`State-Level Adaptation`, `Memory-Level Consolidation`, `Structural Learning`) to `CHARTER.md`, established `RQ-09` + `ADR-006`/`ADR-007`, fixed gate terminology (`P00 Gate: UNACCEPTED` / `Implementation Scope: FROZEN`), added end-to-end traceability matrix in `RESEARCH_STATUS.md`, synced Obsidian Vault, and updated `RPT-008` (`1/12` Accepted, `10/12` Verified/Drafted, `1/12` Pending).
- **Gate Status:** `P00` Gate remains **UNACCEPTED** (`P01` locked pending project-owner authorization).

---

## `2026-12-07` (`Day 000` — Controlled Literature Reconciliation) — External Report Audit & Four Outputs
- **Phase / Milestone:** `P00 — Scientific Foundation` (Controlled Literature Reconciliation)
- **Work Completed:**
  - Reviewed and **rejected** external Deep Research report due to misattributed/fabricated citations, wrong RQ framing, and arbitrary thresholding (`>90%`), while preserving verified leads (`Engram arXiv:2601.07372`, `TTT-KV Binding arXiv:2602.21204`, `DeepSeek-V3.2 arXiv:2512.02556`, `DeepSeek-V4 arXiv:2606.19348`, `GLM-4.5/4.6`, `Universal Transformer arXiv:1807.03819`).
  - Produced the 4 requested reconciliation deliverables:
    1. `01 — Verified Literature Ledger`: `docs/literature/VERIFIED_LITERATURE_LEDGER.md` + 4 audited paper notes (`engram_2026.md`, `ttt_kv_linear_attention_2026.md`, `deepseek_glm_moe_2025_2026.md`, `universal_transformer_2019.md`).
    2. `02 — Architecture Classification`: `docs/literature/ARCHITECTURE_CLASSIFICATION.md` + expanded `COMPARATIVE_MATRIX.md` (18 rows) + 5 continual-state properties (`State Persistence`, `Plasticity`, `Selective Revision`, `Interference Resistance`, `State Stability`).
    3. `03 — RE:Memorise Alignment Audit`: `RPT-009_Literature_Reconciliation_and_Alignment_Audit.md`.
    4. `04 — P00 Scientific Reconciliation`: `RPT-010_P00_Scientific_Reconciliation.md`.
  - Recorded `ADR-008` preserving `RQ-01`–`RQ-08`, `H1`–`H6`, `E00.1`–`E00.6`, `BL-01`–`BL-05`, and `ADR-007`, and deferring `RQ-09` expansion back into `RQ-02`, `RQ-03`, and `RQ-05`.
- **Gate Status:** `P00` Gate remains **UNACCEPTED** (`Implementation Scope: FROZEN`, `P01` NOT authorized).

---

## `2026-12-08` (`Day 001`) — `H1`–`H6` Five-Property Audit, Baseline Alignment & Deterministic `E00` Task Schemas
- **Phase / Milestone:** `P00 — Scientific Foundation` (P00 Stabilization & Gate Synchronization)
- **Active Contributors:** User (`NotBhan`) + Antigravity Research Agent
- **Governing Baseline:** `ADR-007`, `ADR-008` (`RQ-09` deferred), `ADR-009` (`CHARTER.md v1.0` & `p00_metric_operationalization.md §3` calibration rules frozen; `30` verified literature works in ledger)
- **Work Completed:**
  - **Step 1 & 2 (`RPT-013`):** Conducted individual 6×5 audit of `H1`–`H6` across all five continual-state properties (*State Persistence*, *Plasticity*, *Selective Revision*, *Interference Resistance*, *State Stability*), separating tested vs. untested properties without modifying underlying hypothesis definitions. Reconciled `BL-01`–`BL-05` with verified works (`Engram`, `TTT-KV`, `Universal Transformer`, `EWC`, `SI`, `A-GEM`, `DER++`, `CBP`) across `E00.1`–`E00.6`.
  - **Step 4 (`RPT-013 §3`):** Logged five unresolved experimental requirements and cross-document inconsistencies verbatim without silently altering frozen files: (1) `HYPOTHESES.md` `H6 ↔ RQ-06` omits `E00.3`; (2) `p00_baseline_and_evaluation_spec.md` line 24 vs. line 43 seed-count wording split; (3) mutable cross-session fast-weight/optimizer byte-parity accounting (`z_t + M_t^mutable + S_t^carried`); (4) disjoint meta-train (`0–99`) vs. pilot (`100–124`) vs. confirmatory (`125–149`) worlds; (5) `ADR-002` CPU ceiling ($d_{\text{obs}} \le 64$, `10K–500K` params).
  - **Step 5 (`docs/specifications/p00_synthetic_task_schemas.md`):** Specified deterministic synthetic I/O schemas, hard session-boundary reset directives, flat JSON telemetry (`ADR-004`), byte-parity formula, and negative controls for all six suites (`E00.1`–`E00.6`) strictly under `ADR-009` pilot-calibration rules with zero arbitrary thresholds.
  - **Step 3 & 6 (`RPT-008` & Status Sync):** Synchronized `RPT-008`, `docs/RESEARCH_STATUS.md`, `docs/AGENTS.md`, `RE:Memorise - Research Reports and Documents/README.md`, and Obsidian Vault (`P00 Completion Gate`, `Welcome`, `E00 Experimental Suite Overview`, Day 001 journal).
- **Gate Status:** `P00` Gate remains **UNACCEPTED** (`1` Accepted, `5` Frozen, `5` Verified/Drafted, `1` Pending Owner Acceptance; `Implementation Scope: FROZEN`, zero `.py` files in `src/`, `tests/`, `experiments/`).

---

## `2026-12-08` (`Day 001` — Loopy Decision Audit & Bounded Repair Passes 1–3)
- **Phase / Milestone:** `P00 — Scientific Foundation` (Pre-Gate Audit & Anti-Leakage Hardening)
- **Work Completed:**
  - Ran a 3-pass bounded audit-and-repair loop over `d873d04` resolving `14` baseline audit failures + `1` Pass-2 Obsidian relative-link failure without altering frozen `CHARTER.md`, `HYPOTHESES.md`, `p00_metric_operationalization.md §3`, or setting unapproved `N_nov` constants.
  - **Schema Hardening (`p00_synthetic_task_schemas.md`):** Separated `model_input` from `verifier_oracle`; removed `repetition_step_enc`, `phase_id`, `phase_flag`, `flip_state_mask`, and `stream_regime_flag` from model inputs; added `E00.1` equiangular margin check & pure state-carrier fresh-instance reload check; added `E00.2` branching-decoy topology & `Edge-Swap` control; added `E00.4` symmetric `dst_entity_proj` (`64d`) & bridge-branch guarantee; added `E00.5` `Fresh-Init Single-Task` control; added `E00.6` orthogonal $56 \times 56$ mixing transform $Q_{\text{mix}}$; separated Run Seed IDs (`0–4`/`5–14`) from World IDs (`0–99`/`100–124`/`125–149`); kept `E00.3 N_nov` strictly symbolic (`[PENDING OWNER FIXTURE DECISION]`).
  - **Traceability, Counts & Vault Sync:** Added `RPT-013 §5` (forensic `H6 ↔ E00.3` Option A/B analysis, `N_nov` rubric, and full verification audit log explaining prior exit-1 runs); reconciled `VERIFIED_LITERATURE_LEDGER.md`, `RPT-008`, `RESEARCH_STATUS.md`, `README.md`, and Obsidian `P00 Completion Gate` on `29` verified primary ledger rows (`31` indexed IDs in `LITERATURE_INDEX.md`, `18` matrix rows); synced `H5`/`H6` YAML experiment lists and `Evaluation Metrics Framework.md`.
- **Gate Status:** `P00` Gate remains **UNACCEPTED** (`Implementation Scope: FROZEN`, `P01` locked pending owner decision review on `H6 ↔ E00.3`, seed wording, `N_nov`, and schema validity).

---

## `2026-12-08` (`Day 001` — Primary-Source Re-Verification & Repository Citation Corrections)
- **Work Completed:**
  - Verified the pasted external report directly against primary records (`arXiv:2606.19348`, `2512.02556`, `2601.07372`, `2602.21204`, `2508.06471`, `2501.12948`, `2501.00663`, `2512.24695`, `2301.08243`, `1901.02860`, `2008.02217`, `2312.00752`, `2505.23884`, `2204.00619`, CVF Open Access CVPR 2023, OpenReview `ALrtqnmuyA`, `huggingface.co/zai-org/GLM-4.6`), confirming its rejection under `RPT-009` / `RPT-010` (`ADR-008`) and expanding `RPT-009 §1` to catalog all citation, architectural, and governance errors.
  - Corrected repository literature records where primary metadata was incomplete or misattributed: updated `Mamba` from `ICLR 2024` to **`COLM 2024`** (`OpenReview: ALrtqnmuyA`) across `LITERATURE_INDEX.md`, `VERIFIED_LITERATURE_LEDGER.md`, `papers/mamba_2023.md`, `RPT-000`, `references.bib`, and Obsidian `Gu & Dao 2023 - Mamba.md`; added **`arXiv:2508.06471`** (`GLM-4.5`), `GLM-4.6` (`355B` MoE / `~357B` HF safetensors), full `DeepSeek-V4` title (`Towards Highly Efficient Million-Token Context Intelligence`), and `DeepSeek-R1` (*Nature* 645, `10.1038/s41586-025-09422-z`); added **`ICML 2026`** venue for `TTT-KV Binding` (`2602.21204`); added **`arXiv:2505.23884`** (`LaCT`) and **`arXiv:2204.00619`** (`CogNGen`) to `LITERATURE_INDEX.md`, `VERIFIED_LITERATURE_LEDGER.md`, `RPT-012`, `references.bib`, and Obsidian notes.
- **Gate Status:** `P00` Gate remains **UNACCEPTED** (`Implementation Scope: FROZEN`, `P01` locked).

---

## `2026-12-08` (`Day 001` — Epistemic Verification Split & Pre-Decision Schema Refinements)
- **Work Completed:**
  - **Ledger Epistemic Separation (`VERIFIED_LITERATURE_LEDGER.md`):** Replaced the single collapsed status column with four distinct fields (`Metadata Verified`, `Primary Text Accessed`, `Methods & Eqns Reviewed`, `RE:Memorise Relevance Assessed`); added verified `PMLR 306:76116–76135` metadata for `TTT-KV Binding`; kept `GLM-5.4` (`LIT-28`) explicitly **Provisional** pending a primary technical paper; and preserved honest `Abstract Only` equation-audit boundaries for `LaCT` and `CogNGen`.
  - **Methodological Decision Cautions (`p00_synthetic_task_schemas.md`, `RPT-013 §1.6`, `§5.1–§5.3`):** Corrected the `N_nov` rubric by removing class-balance requirements for `AUROC` (since `AUROC` is prevalence-independent) and grounding `N_nov` selection in target novelty distribution, negative-example difficulty, estimator precision, sampling independence, and compute budget (keeping `N_nov` strictly symbolic); added unit-of-analysis statistical-power caveat on the `5 pilot + 10 confirmatory` seed split; and documented the Option B qualification forbidding automatic mapping from `E00.5` to `H6` without explicit unseen/incomplete cues.
- **Gate Status:** `P00` Gate remains **UNACCEPTED** (`Implementation Scope: FROZEN`, awaiting owner decision steps `1–5`).

## 2026-12-08 (Day 001 — `ADR-010` Owner Decision Reconciliation & Three-Pass Review)
- **Actions Taken:**
  - Recorded **`ADR-010`** (`docs/DECISIONS.md` + Obsidian companion `ADR-010 Day 001 Owner Decision Record.md`): Option B decoupling `E00.3` from `H6` (preserving frozen `HYPOTHESES.md`), authorized `5 pilot (0–4) + 10 confirmatory (5–14)` seed wording alignment across `p00_baseline_and_evaluation_spec.md` and `p00_compute_feasibility.md` (with `ADR-009` unchanged and statistical power caveat retained), strictly symbolic `E00.3 N_nov` deferral, and four explicit preconditions `(a)–(d)` (`unseen_or_incomplete` `split_tag`, `BL-01`/`BL-05` parity, zero adaptation) before `E00.5` yields direct `H6` evidence.
  - Synchronized `p00_synthetic_task_schemas.md`, `E00_3`/`E00_5` protocols, `RQ-05`/`RQ-06` READMEs, `E00_1_to_E00_6_proposals.md`, `RPT-013`, `RPT-008`, `docs/RESEARCH_STATUS.md`, `README.md`, `AGENTS.md`, and Obsidian vault notes.
- **Gate Status:** `P00` Gate `#12` remains **UNACCEPTED** (`Implementation Scope: FROZEN`, `src/`, `tests/`, `experiments/` free of `.py` code).

## 2026-12-08 (Day 001 — `E00.5` `H6` Probe-Fixture Spec & Gate `#9` / `P01` Boundary Clarification)
- **Actions Taken:**
  - Authored `docs/specifications/e00_5_h6_probe_fixture_spec.md` (Draft, Pending Owner Review): specifies deterministic four-regime probe fixtures (`unseen_comb`, `novel_prim_struct` vs. `novel_prim_ood` OOD calibration control, `incomplete_seen`/`incomplete_unseen` with per-slice mask margin >= 0.25, and explicit separation from `H5` `T_shift` / `cov_shift_seen`), Latin-block balanced factorization (`32 P_seen + 32 P_unseen`), `N_adapt = 0` isolated checkpoint-snapshot replay, `verifier_oracle` tag isolation (`split_tag = "unseen_or_incomplete"`, `probe_subregime`), and `BL-01`/`BL-05` parity controls without modifying frozen `HYPOTHESES.md`.
  - Updated `RPT-008`, `docs/RESEARCH_STATUS.md`, `RPT-013`, `p00_synthetic_task_schemas.md`, `E00_5_distribution_shift_protocol.md`, `AGENTS.md`, `docs/AGENTS.md`, and Obsidian Gate notes to distinguish all five Gate `#9` sub-states (`Partial: Not Execution-Ready`) and clarify that `P00` Gate `#12` acceptance authorizes only `P01` transition, keeping `Implementation Scope: FROZEN` until separately authorized.
- **Gate Status:** `P00` Gate `#12` remains **UNACCEPTED** (`P01` Locked; `Implementation Scope: FROZEN`; `E00.3 N_nov` queued for Step 2 analysis).

## 2026-12-09 (Day 002 / Working Day 3: `E00.5 H6` Ratification Review & Obsidian Provenance Map)
- **Actions Taken:**
  - Conducted Monte Carlo geometry audit & `ADR-007` calibration check of `docs/specifications/e00_5_h6_probe_fixture_spec.md`, publishing [`RPT-014`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-014_E00_5_H6_Fixture_Ratification_Review.md) owner ratification packet (nothing pre-frozen). Corrected `T_shift` full-basis stimulus support (closing `W_ood` shortcut), `novel_prim_struct` unused signal complement (`25/25` worlds pass `margin >= 0.750`), masked prototype floor `>= 0.15` (`50/50` `23d`, `49/50` `24d`, `min Bayes accuracy = 1.000`), and `ADR-007` denominator + `P_1factor = 0.25` derivation (`gamma_MPME^H6 in {0.25, 0.35, 0.50}` left for owner choice).
  - Created Obsidian `04 - Literature/Paper-to-Component Provenance Map.md` mapping all 23 vaulted paper notes to RE:Memorise components, equations, baselines, gaps, and `E00` experiments; linked from `Literature Synthesis MOC.md`, `Tripartite Mechanism Model.md`, and `Welcome.md`; added `2026-12-09` Day 002 Obsidian journal note.
- **Gate Status:** `P00` Gate `#12` remains **UNACCEPTED** (`P01` Locked; `Implementation Scope: FROZEN`; awaiting `RPT-014` owner sign-off, Step 2 `E00.3 N_nov` analysis, and Step 3 `RPT-008` substance audit).

## 2026-12-09 (Day 002 / Working Day 3 Step 2: `RPT-014` Statistical Refinements, Provenance Hierarchy & `E00.3 N_nov` Analysis)
- **Actions Taken:**
  - Refined [`RPT-014`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-014_E00_5_H6_Fixture_Ratification_Review.md) (kept strictly as review document, nothing approved) with `ADR-007` uncertainty framing for the `0.25` single-factor ceiling (`Delta_1factor`), `Seed -> World -> Checkpoint -> Probe` `N_eff` scope, and `128` vs. `96` estimand coverage check; added `Evidence Level` (`1. Inspiration` / `2. Mechanistic Evidence` / `3. Direct Validation: None Tested in P00`) to Obsidian `Paper-to-Component Provenance Map.md`.
  - Authored [`RPT-015`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-015_E00_3_N_nov_Sampling_and_Precision_Analysis.md) (`N_nov` kept strictly symbolic): separated item, episode/world (`25`), seed (`10`), and longitudinal phase levels; caught `(a, b, c)` group-attribute shortcut risk in `E00.3` and proposed shared world attribute pool `A_w`; derived exact Hanley-McNeil + 25-world cluster AUROC SE and byte-capacity trade-offs identifying `8 <= N_nov <= 16` as the non-saturating precision range without freezing a numerical constant.
- **Gate Status:** `P00` Gate `#12` remains **UNACCEPTED** (`P01` Locked; `Implementation Scope: FROZEN`; ready for Step 3 `RPT-008` substance audit).

## 2026-12-09 (Day 002 / Working Day 3 Step 3: `RPT-015` Statistical Tightening & `RPT-016` Independent Evidence Audit)
- **Actions Taken:**
  - Updated [`RPT-015`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-015_E00_3_N_nov_Sampling_and_Precision_Analysis.md) per review notes: explicitly documented paired Phase-2/Phase-3 tracking, stated the random-effects cluster equation with `tau_w in {0.05, 0.10}` explicitly marked illustrative (non-empirical), and converted the `24 + N_nov` comparison into a common-unit (`224` B/raw triple) capacity-pressure warning rather than a saturation proof.
  - Conducted independent artifact audit of `RPT-008` Criteria `#4`, `#5`, `#6`, `#8`, `#9`, `#11` in [`RPT-016`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-016_RPT008_Independent_Evidence_Audit.md) (`HOLD` Verdict): surfaced shallow secondary-paper depth (`#4`), missing `LaCT`/`CogNGen`/`GLM-5.4`/`GEM`/`DER++`/`SI` rows & Obsidian `11`-row lag (`#5`), missing `TTT-KV`/`LaCT`/`CogNGen` back-porting in `RESEARCH_GAPS.md` (`#6`), missing `BL-01..05` operational parity sizing (`#8`), and contradictions inside child `Research Questions/RQ-*/E00_*.md` protocols (`100-149`, `(a,b,c)`, `RQ-09` in `E00_6`, unratified fixtures) (`#9`). Honestly reflected these downgrades inside `RPT-008`, `docs/RESEARCH_STATUS.md`, and Obsidian `P00 Completion Gate.md`.
- **Gate Status:** `P00` Gate `#12` remains **`UNACCEPTED` (`HOLD` per `RPT-016`)**, `P01` Locked, `Implementation Scope: FROZEN`.

## 2026-12-09 (Day 002 / Working Day 3 Step 3.5: Controlled Evidence Reconciliation `RPT-017`)
- **Actions Taken:**
  - Authored [`RPT-017`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-017_Day002_Controlled_Evidence_Reconciliation.md) establishing the three-tier Source-of-Truth Hierarchy (`Rule 8`) and a 13-row Master Discrepancy & Reconciliation Ledger (`#4` depth breakdown `5/1/20/2/1`, `#5` unified `21`-system policy, `#8` 10-column Baseline Operational Parity Readiness Table), leaving `RPT-014` and `RPT-015` unratified.
  - Reconciled `E00_1`–`E00_6` protocols and `p00_synthetic_task_schemas.md`: removed active `RQ-09` reference in `E00_6` per `ADR-008`, aligned `worlds 0–99 / 100–124 / 125–149` draft split & `ADR-008`/draft anti-shortcut controls tagged `[Pending Gate #9]`, and aligned `E00_3` + `schemas §3.3` so legacy `(a,b,c)` vs. proposed shared `A_w` and symbolic `N_nov` remain visibly pending owner approval.
  - Reconciled `COMPARATIVE_MATRIX.md`, `ARCHITECTURE_CLASSIFICATION.md`, and Obsidian `Comparative Architecture Matrix.md` to one identical `21`-system inventory with Role & Evidence Tier (`2 Abstract-Only`; `GLM-5.4` isolated as `Provisional`); back-ported `TTT-KV`, `LaCT`, and `CogNGen` caveats into `docs/RESEARCH_GAPS.md` preserving 3-tier evidence boundaries; updated stale framing in `RQ-09`/`RQ-05` `open_questions.md`; synchronized `RPT-008`, `docs/RESEARCH_STATUS.md`, Obsidian `P00 Completion Gate.md`, journal, `README.md`, and `AGENTS.md`.
- **Gate Status:** `P00` Gate `#12` stays **`UNACCEPTED` (`HOLD`)** (`#4` & `#8` kept `Incomplete Evidence`; `#9` `Partial / Unratified`; `P01` Locked; `Implementation Scope: FROZEN`).

## 2026-12-09 (Day 002 / Working Day 3 Step 4 & Closure: `RPT-018` `P00` Gate `#12` Owner Decision Packet)
- **Actions Taken:**
  - Authored [`RPT-018`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-018_P00_Gate12_Owner_Decision_Packet.md) assembling the final Day 3 Accept-or-Hold decision packet (`1 Accepted`, `4 Frozen`, `3 Satisfied/Synchronized`, `3 Incomplete/Partial`, `1 Decision-Ready Pending Owner Vote`), scoping whether `#4`/`#8` can transfer to `P01 G1` and itemizing owner ballot `D1`..`D6` (`RPT-014` `E00.5` `H6` regimes/`128 vs. 96`/$\gamma_{\text{MPME}}^{H6}$, `RPT-015` `E00.3` `A_w` & `N_nov`, `[Pending Gate #9]` schema controls, `#4`/`#8` `G1` scope rulings, and `#12` Gate vote).
  - Recorded the explicit **`HOLD` (`UNACCEPTED`)** Gate `#12` recommendation across `RPT-008`, `docs/RESEARCH_STATUS.md`, `README.md`, `AGENTS.md`, `docs/AGENTS.md`, Obsidian `P00 Completion Gate.md`, and `Welcome.md`, and closed the Day 3 research journal (`2026-12-09`) with `P01` locked, `Implementation Scope: FROZEN`, and `RPT-014`/`RPT-015` unratified.
- **Gate Status:** Day 3 objectives complete (`Decision-Ready`); `P00` Gate `#12` remains **`UNACCEPTED` (`HOLD` Recommended)**; `P01` remains **LOCKED**; `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`).

## 2026-12-10 (Day 003 / Working Day 4: Secondary & Baseline Equation Audits `RPT-019` + Operational Parity Spec `RPT-020`)
- **Actions Taken:**
  - Executed primary-source equation and control audits across `18` secondary/baseline papers and published [`RPT-019`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-019_Day003_Secondary_Baseline_Equation_Audits.md): created `9` new standalone paper audits (`psr_2001`, `fast_weights_2016`, `dnc_2016`, `ewc_2017`, `gem_2017`, `derpp_2020`, `synaptic_intelligence_2017`, `lact_2025`, `cogngen_2022`), upgraded `9` existing paper audits + `LITERATURE_INDEX.md` + `VERIFIED_LITERATURE_LEDGER.md` (`22` Full+Eqns, `2` PDF/SI Core Eqs, `4` Ref Partial, `0` Abstract Only, `1` `GLM-5.4` Provisional), and repaired verified `PMLR 306` erratum (`liu26ae.html` for *TTT-KV*, replacing `liu26ai.html` which points to *BRIDGE*) across repo & Vault.
  - Solved and verified exact `100K +/- 1%` (`[-0.68%, +0.11%]`) operational baseline topologies, `ADR-005` mutable-byte packing across `0.25 / 1 / 4 / 16 KB`, and analytical `2*MAC` FLOP formulas in [`docs/specifications/p00_baseline_operational_parity_spec.md`](../docs/specifications/p00_baseline_operational_parity_spec.md) and [`RPT-020`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-020_Day003_Baseline_Operational_Parity_Spec.md) (zero `.py` files written). Documented Mamba `d_conv=4` `+192f` ring buffer exclusion (`NoConv` default vs `Conv4` control) and `BL-04` `<= 1 KB` joint mutable-byte infeasibility (`head=408f`).
  - Closed Criteria `#4` (`Satisfied`) and `#8` (`Spec Verified`) across `RPT-008`, `RPT-018`, `docs/RESEARCH_STATUS.md`, `README.md`, `AGENTS.md`, `docs/AGENTS.md`, `Baseline Families Control Matrix.md`, `P00 Completion Gate.md`, and Obsidian Day 003 journal (`Welcome.md` updated).
- **Gate Status:** `P00` Gate `#12` remains **`UNACCEPTED` (`HOLD` Recommended on critical owner decisions `D1`..`D3` and `D6`)**; `P01` **LOCKED**; `Implementation Scope: FROZEN` (`0` `.py` files inside `src/`, `tests/`, `experiments/`).
