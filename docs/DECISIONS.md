# RE:Memorise — Architectural & Research Decision Log (`DECISIONS.md`)

> **Governance Rule:** Every significant methodological, architectural, scope, or experimental decision is recorded here as an append-only ADR. Historical ADRs are never silently overwritten; later revisions must supersede them explicitly with documented justification.

---

## ADR-000: Research-First Posture & P00 Code Freeze
- **Date:** 2026-12-07
- **Status:** Accepted
- **Context:** Establishing RE:Memorise (`P00 — Scientific Foundation`) before any neural model selection or code implementation.
- **Decision:** Keep `src/` and `tests/` intentionally empty of neural architectures, and forbid model training or premature architecture selection throughout `P00`. All work packages `P00.0`–`P00.6` and the 12-item P00 Completion Gate must be satisfied before `P01` begins.
- **Consequences:** Prevents "solution-first" drift toward Transformers/LLMs or ad-hoc RNN prototypes without falsifiable hypotheses (`H1`–`H6`) and baseline controls.

---

## ADR-001: Dual-Layer Documentation & Living Obsidian Knowledge Graph
- **Date:** 2026-12-07
- **Status:** Accepted
- **Context:** The project must maintain clean GitHub-renderable research artifacts (`docs/`, `RE:Memorise - Research Reports and Documents/`, `Research Questions/`) while actively using the Obsidian Vault (`RE:Memorise - Obsidian Vault/RE:Memorise/`) as a living knowledge base over a 200-day research horizon.
- **Decision:**
  1. Standard GitHub-Flavored Markdown (`docs/`, `RE:Memorise - Research Reports and Documents/`, `Research Questions/`) serves as the formal, portable, GitHub-native record using relative Markdown links.
  2. `RE:Memorise - Obsidian Vault/RE:Memorise/` serves as the living interactive research graph using Obsidian-Flavored Markdown (`[[wikilinks]]`, YAML frontmatter properties, callouts, `.base` database views, `.canvas` visual architecture maps, and daily research journal notes).
  3. Obsidian UI state files (`.obsidian/workspace.json`, `.obsidian/workspace-mobile.json`) are `.gitignore`d to keep Git history clean, while vault notes, bases, canvas, and core plugin configs remain versioned.
- **Consequences:** Requires synchronized updates to both repository markdown and Obsidian vault notes after each milestone or session, enforced in `AGENTS.md`.

---

## ADR-002: CPU-First Synthetic Experimental Discipline
- **Date:** 2026-12-07
- **Status:** Accepted
- **Context:** Verified hardware environment is an `AMD Ryzen 7 5800H` (8 cores / 16 threads, 14 GiB system RAM, Linux, Python 3.14.10) with **no discrete NVIDIA GPU**. Additionally, Charter Part II §6 explicitly warns against starting with large language datasets.
- **Decision:** All `P01`–`P03` experimental probes (`E00.1`–`E00.6`) shall run on small, deterministic, synthetic non-linguistic or minimal symbolic environments designed for fast CPU reproducibility, strict seed logging, and fair parameter/compute parity across baselines.
- **Consequences:** Eliminates hardware bottlenecks, removes confounding natural-language complexity, and enables rapid, reproducible falsification loops across the 200-day horizon.

---

## ADR-003: Tripartite Mechanism Separation (Persistence ≠ Adaptation ≠ Inference)
- **Date:** 2026-12-07
- **Status:** Accepted
- **Context:** Literature frequently conflates sequence hidden states with continual learning, or test-time parameter updates with long-term consolidation.
- **Decision:** Every architecture reviewed in `P00` and every prototype evaluated in `P01+` must be independently audited and tested along three orthogonal axes:
  1. **State Persistence (Representation):** Cross-session survival of internal state.
  2. **Memory Adaptation (Learning):** Replay-free incorporation of new experiences without destroying plasticity or prior knowledge.
  3. **Latent Inference (Computation):** Multi-step reasoning/prediction performed internally over latent representations ($H_\psi(z_t, M_t, q_t)$).
- **Consequences:** Ensures baseline comparisons (`Stateless`, `Recurrent`, `External Episodic`, `Replay`, `Latent Prediction`) expose exactly which of the three capabilities succeeds or fails.

---

## ADR-004: Unbundled Multi-Metric Evaluation (No Composite Score)
- **Date:** 2026-12-07
- **Status:** Accepted
- **Context:** Charter Part II §7 requires tracking Retention, Plasticity, Forward Transfer, Backward Transfer, State Consistency, Predictive Accuracy, State Efficiency, Update Efficiency, and Calibration (plus Average Accuracy and Forgetting Measure).
- **Decision:** Explicitly prohibit aggregating evaluation metrics into a single composite score. Every experiment report must present all applicable metrics independently so failure in one capability (e.g., catastrophic forgetting masked by high plasticity, or vice versa) cannot be concealed.
- **Consequences:** Makes failure modes immediately transparent during `H1`–`H6` hypothesis testing.

---

## ADR-005: 200-Day Research Scope Prioritization (Minimum 4/8 RQs Covered)
- **Date:** 2026-12-07
- **Status:** Accepted
- **Context:** Project target is to establish scientific foundations and rigorously cover at least half (≥ 4 of 8) of the Supporting Research Questions within 200 real-life days (`2026-12-07` → `2027-06-25`).
- **Decision:** Designate **Tier 1 Core RQs** (`RQ-01`, `RQ-02`, `RQ-04`, `RQ-05`) for full P00–P03 theoretical + experimental coverage within the 200-day window (50% threshold guaranteed), **Tier 2 Stretch RQs** (`RQ-03`, `RQ-06`) for P00 theoretical grounding plus `E00.6`/`E00.3` initial probes, and **Tier 3 Synthesis RQs** (`RQ-07`, `RQ-08`) for continuous cross-experiment telemetry and comparative synthesis.
- **Consequences:** Concentrates finite researcher + CPU compute time on the foundational dependency chain (`Persistence` → `Update` → `Latent Inference` → `Retention/Plasticity`) before attempting full consolidation or retrieval replacement claims.

---

## ADR-006: Separation of Three Forms of Learning & Addition of `RQ-09`
- **Date:** 2026-12-07
- **Status:** Accepted
- **Context:** During P00 review, separating *State Persistence*, *Memory Adaptation*, and *Latent Inference* (`ADR-003`) proved insufficient on its own because "learning" itself spans three distinct timescales: fast state-level adaptation ($z_t$), intermediate memory-level consolidation ($M_t$), and long-timescale structural learning (updating underlying representational/computational operators $\theta, \phi, \psi$).
- **Decision:** Add the three-form learning distinction to `CHARTER.md` and establish **`RQ-09`** (*How do state-level adaptation, memory-level consolidation, and structural learning separate and interact across timescales?*), after verifying it does not duplicate `RQ-02`, `RQ-03`, or `RQ-05`.
- **Consequences:** Prevents conflating fast hidden-state tracking with memory consolidation or structural capability growth; `RQ-09` is tracked in `Research Questions/RQ-09 - Three-Form Learning Separation/`.

---

## ADR-007: Pilot-Calibrated Non-Arbitrary Thresholding
- **Date:** 2026-12-07
- **Status:** Accepted
- **Context:** Assigning arbitrary constant values to $\delta_{\text{persist}}$ or $\epsilon_{\text{suff}}$ during `P00` documentation risks post-hoc bias or meaningless falsification tests.
- **Decision:** Prohibit arbitrary threshold constants. All falsification thresholds must be computed from a pre-registered **Pilot Calibration Split** (`seeds 0–4`) using baseline variance $\hat{\sigma}_{\text{null}}$ and a Minimum Practically Meaningful Effect (`MPME`), frozen prior to running the **Confirmatory Evaluation Split** (`seeds 5–14`), as specified in `docs/specifications/p00_metric_operationalization.md`.
- **Consequences:** Preserves statistical validity and prevents tuning thresholds against final evaluation outcomes.

---

## ADR-008: Controlled Literature-Reconciliation Phase & Scope Containment (Deferring `RQ-09`)
- **Date:** 2026-12-07
- **Status:** Accepted (Supersedes `RQ-09` expansion in `ADR-006`)
- **Context:** Project-owner review rejected the external Deep Research report, retained verified leads (`Engram`, `TTT-KV Binding`, `DeepSeek-V3.2/V4`, `GLM-4.5/4.6`, `Universal Transformer`, `Dohare et al. 2024`), and directed that `RQ-01`–`RQ-08`, `H1`–`H6`, `E00.1`–`E00.6`, `BL-01`–`BL-05`, and `ADR-007` be preserved without creating premature new RQs.
- **Decision:**
  1. Preserve `RQ-01`–`RQ-08` as the canonical eight Supporting Research Questions (`≥ 4/8 = 50%` 200-day target).
  2. Retain the three-form learning conceptual distinction (`State-Level Adaptation`, `Memory-Level Consolidation`, `Structural Learning`) inside `CHARTER.md` and `RPT-009`, but mark `RQ-09` as **Deferred / Subsumed under `RQ-02`, `RQ-03`, and `RQ-05`** unless experimental evidence later proves `RQ-01`–`RQ-08` cannot capture structural learning.
  3. Require all future continual-adaptation evaluations to track the 5 independent properties (`State Persistence`, `Plasticity`, `Selective Revision`, `Interference Resistance`, `State Stability`).
- **Consequences:** Prevents unnecessary programme expansion while preserving historical traceability (`ADR-006` archived without silent deletion).

---

## ADR-009: Charter & Pre-Registered Calibration Rules Freeze (P00 Gate Held Pending Final Review)
- **Date:** 2026-12-07
- **Status:** Accepted
- **Context:** Deep reading verification (`RPT-011`) confirmed Titans Appendix C, Hope §§7–8, predictive coding, and secondary continual learning baselines (`GEM`, `DER++`, `SI`). Project-owner decision authorized freezing the Research Charter and deterministic `E00.1`–`E00.6` calibration rules (`ADR-007`), while keeping the overall P00 Completion Gate unaccepted pending final review.
- **Decision:** Freeze `docs/CHARTER.md` (`v1.0`) and `docs/specifications/p00_metric_operationalization.md` §3 (`v1.0`), while keeping `P00 Gate: UNACCEPTED` and `Implementation Scope: FROZEN` (`src/`, `tests/`, `experiments/` remain without `.py` implementation code).
- **Consequences:** Locks research scope, hypotheses, and non-arbitrary calibration rules ahead of any future `P01` execution without prematurely unlocking `src/`.

---

## ADR-010: Day 001 Owner Decision Record (`H6`/`E00.3` Option B, Seed Wording, `N_nov` Deferral & `E00.5` Preconditions)
- **Date:** 2026-12-08
- **Status:** Accepted
- **Context:** Project-owner review (`Day 001`) resolved three open P00 stabilization questions (`RPT-013 §5`) while deliberately keeping the P00 Completion Gate (`#12`) unaccepted and `Implementation Scope: FROZEN`.
- **Decision:**
  1. **`H6` ↔ `E00.3` Separation (Option B):** Keep `E00.3` focused strictly on `H5` selective revision and contradiction handling (`RQ-06`, `RQ-05`). `N_nov` serves solely as a non-contradictory negative contrast class for $\text{AUROC}_{\text{contra}}$, **not** as an `H6` pattern-completion test. Preserve frozen [`HYPOTHESES.md`](HYPOTHESES.md) verbatim until a separate authorization explicitly amends its `Linked RQs` (`RQ-06`) line.
  2. **Seed Wording Alignment Authorized:** Align [`p00_baseline_and_evaluation_spec.md`](specifications/p00_baseline_and_evaluation_spec.md) line 25 and [`p00_compute_feasibility.md`](specifications/p00_compute_feasibility.md) line 28 with `5` pilot seeds (`0–4`: debugging, calibration, protocol validation) and `10` confirmatory seeds (`5–14`: frozen evaluation). This alignment does **not** alter `ADR-009` calibration methodology or automatically imply adequate statistical power (which still depends on independent sampling units, cross-world variance, and uncertainty estimation).
  3. **`E00.3` `N_nov` Kept Symbolic (Deferred):** No numeric `N_nov` value is approved. Final fixture selection awaits analysis of novelty distribution, negative-example difficulty, estimator precision (without AUROC class-balancing assumptions), sampling independence, and CPU / `ADR-009` constraints.
  4. **Explicit Preconditions for Direct `H6` Evidence in `E00.5`:** `E00.5` stays **`Conditional` for `H6`** (leaving `E00.1` and `E00.4` as uncontested direct `H6` tests) unless all four conditions are explicitly implemented and verified in `E00.5` fixtures:
     - *(a)* Checkpoint sweeps ($t \in \{50, 200, 500, 1000, 2000\}$) evaluate explicit held-out **unseen** combinations or **incomplete/masked** input cues (`obs_mask_f32`) bound to an uncontradicted persistent rule (`T_inv`);
     - *(b)* Matched parameter-parity nonpersistent controls (`BL-01` and `BL-05`, matching `HYPOTHESES.md` `H6` falsification) run on the same unseen/incomplete probes;
     - *(c)* Probed unseen/incomplete items receive **zero** training/adaptation steps (`N_adapt` holdout);
     - *(d)* Metrics are reported under an isolated `ADR-004` `split_tag` (`unseen_or_incomplete`) separate from standard `T_shift` tracking ($a_{t,t}$, `FWT`).
  5. **Gate Posture Unchanged:** Keep `P00 Gate: UNACCEPTED` (`#12` held pending `N_nov` decision, explicit `H6`–`E00.5` fixture specification, and full 12-item review) and `src/`, `tests/`, `experiments/` free of `.py` code.
- **Consequences:** Closes the `H6`–`E00.3` conflation risk and ambiguous seed wording while holding `P01` locked until remaining fixture specifications and Gate `#12` receive explicit approval.


---

## ADR-011: Day 004 Owner Decision Record (`D1`-`D3` Fixture Ratification, Pilot Parameterization & Conditional `P01` Prep Gate)
- **Date:** 2026-12-11 (`Day 004` / Working Session Day 5)
- **Status:** Accepted (`D1`, `D2`, `D3` ratified; `9/9` Criterion `#9` consistency checks passed -> **`P00` Gate `#12`: `ACCEPTED FOR P01 PREPARATION ONLY`**)
- **Context:** Following [`RPT-019`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-019_Day003_Secondary_Baseline_Equation_Audits.md) (`Criterion #4` closed) and [`RPT-020`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-020_Day003_Baseline_Operational_Parity_Spec.md) (`Criterion #8` spec-verified), `10 / 12` P00 completion criteria stood closed or spec-verified (`1` Accepted, `4` Frozen, `5` Satisfied/Synchronized/Spec-Verified), leaving only the owner ballot items `D1`, `D2`, `D3`, and conditional `D6` in [`RPT-018`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-018_P00_Gate12_Owner_Decision_Packet.md), [`RPT-014`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-014_E00_5_H6_Fixture_Ratification_Review.md), and [`RPT-015`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-015_E00_3_N_nov_Sampling_and_Precision_Analysis.md) plus `ADR-010`.
- **Decision (`Owner-Approved Rulings`):**
  1. **`D1`: `E00.5` `H6` Probe Design (`RPT-014` & `e00_5_h6_probe_fixture_spec.md`):**
     - **`D1a` (`Option 1A`):** Approve the four separated probe regimes (`unseen_comb`, `novel_prim_struct`, `novel_prim_ood` calibration control, `incomplete_seen`/`incomplete_unseen`, separated from `shift`), retaining the unused core signal complement construction `W_sig \ span(U_w)` (`alpha in [0.75, 0.85]`). *(Rejected alternatives: `Option 1B` intra-class convex interpolation and `Option 1C` dropping `H6` probes from `E00.5`.)*
     - **`D1b` (`Option 2A`):** Approve `128` deterministic read-only queries per checkpoint (`32 unseen_comb + 16 novel_prim_struct + 16 novel_prim_ood + 32 incomplete_seen + 32 incomplete_unseen`). *(Rejected alternative: `Option 2B` `96`-query half-sampling, which adds pair-selection variance without material CPU savings.)*
     - **`D1c` (Pilot Calibration Rule):** Do **not** fix `gamma_MPME^H6` in `P00`. Calibrate `gamma_MPME^H6` during the `P01` pilot on `seeds 0-4` (`worlds 100-124`) alongside the `ADR-007` Single-Factor Ablation Control (`Delta_1factor`). Preserve **`N_eff = N_seeds = 5`** strictly for seed-level summary means; never treat nested probes (`128`), checkpoints (`5`), or worlds (`25`) as independent seed-level observations. *(Rejected alternative: prematurely fixing `gamma_MPME^H6 in {0.25, 0.35, 0.50}` prior to measuring pilot control variance.)*
  2. **`D2`: `E00.3` Negative Contrast (`RPT-015` & `E00_3_contradiction_retention_protocol.md`):**
     - **`D2a` (`Option A`):** Replace legacy `P00.6` disjoint group tags `(a, b, c)` with a shared world attribute pool $\mathcal{A}_w$ (`|A_w| = 4`) sampled identically across $\mathcal{E}_A$, $\mathcal{E}_B$, and $\mathcal{E}_C$, closing the `attr_proj (8d)` shortcut. *(Rejected alternative: `Option B` keeping disjoint `(a, b, c)` attributes.)*
     - **`D2b` (Symbolic `N_nov` + Pilot Sweep):** Keep `N_nov` **symbolic within `[8, 16]`**. Authorize a parameterized `P01` pilot sweep over `N_nov in {8, 12, 16}` strictly on pilot `worlds 100-124` (`seeds 0-4`) to estimate empirical between-world heterogeneity `tau_w` and capacity pressure. The `N_nov` selection rule must be documented prior to confirmatory evaluation, confirmatory `worlds 125-149` must never be used for tuning, and the selected integer value must be frozen before `Gate G1` execution. *(Rejected alternatives: fixing `N_nov` arbitrarily in `P00` or class-balancing `N_nov` against `N_B = 16` for AUROC, which is prevalence-independent.)*
  3. **`D3`: Gate `#9` Six Hardened Schema Controls (`p00_synthetic_task_schemas.md`):**
     Ratify all six controls across parent and child specifications:
     - *(1)* Disjoint world partitions: `0-99` meta-train, `100-124` pilot calibration (`seeds 0-4`), `125-149` confirmatory evaluation (`seeds 5-14`);
     - *(2)* `E00.1` equiangular entity codebook margin constraint `max |<u_i, u_j>| <= 0.35`;
     - *(3)* `E00.2` branching decoy constraint and `Edge-Swap / Shuffled-Binding` control;
     - *(4)* `E00.4` `dst_entity_proj = 0` at query time paired with multi-branch non-shortcut topology;
     - *(5)* `E00.5` `Fresh-Init Single-Task` control separating secular plasticity loss from distribution mismatch;
     - *(6)* `E00.6` fixed orthogonal `56 x 56` Haar matrix $Q_{\text{mix}}$ blocking coordinate-slicing shortcuts.
  4. **`D6`: Conditional Gate `#12` Verdict (`P00` Exit Gate `G0`) & Implementation Boundary:**
     - **Conditional Authorization Rule:** The project owner authorizes **`ACCEPT FOR P01 PREPARATION ONLY`** **if and only if** `ADR-011` is recorded, `D1`–`D3` decisions are propagated across specifications and child protocols, and **Criterion `#9` passes an independent nine-check consistency audit**.
     - **Audit Verification Outcome (`Passed 9/9` on `2026-12-11`):** Criterion `#9` passed all nine consistency checks (`ADR-011` accuracy, `RPT-014`/`E00.5`, `RPT-015`/`E00.3`, all six hardened controls across parent/child protocols, `model_input`/`verifier_oracle` isolation, seed/world partitions, immutable frozen files unchanged, zero stale unratified Gate `#9` tags, valid cross-document links). Accordingly, **`P00` Gate `#12` is `ACCEPTED FOR P01 PREPARATION ONLY`** and `P01` is authorized strictly for pre-code architecture/interface preparation (`Gate G1` design).
     - **Strict Separation (`P01` Prep vs. Code Implementation):** `Implementation Scope: FROZEN` stays unconditionally in force under all outcomes (`0` `.py` files inside `src/`, `tests/`, and `experiments/`). Any authorized transition to `P01` preparation permits pre-code architecture/interface design only; lifting the code freeze requires separate, explicit owner authorization.
- **Epistemic Guardrail:** Ratifying fixture specifications in `ADR-011` marks them **Owner-Ratified in Specification Form**, not execution-ready or experimentally validated. Pilot calibration (`seeds 0-4`, `worlds 100-124`) establishes threshold bounds only and never substitutes for confirmatory evidence (`seeds 5-14`, `worlds 125-149`). Frozen [`CHARTER.md`](CHARTER.md), [`RESEARCH_QUESTIONS.md`](RESEARCH_QUESTIONS.md), [`HYPOTHESES.md`](HYPOTHESES.md), [`p00_metric_operationalization.md`](specifications/p00_metric_operationalization.md), `ADR-009`, and `ADR-010` historical clauses remain untouched.
- **Affected Documents:** `docs/DECISIONS.md`, `docs/RESEARCH_STATUS.md`, `docs/specifications/p00_synthetic_task_schemas.md`, `docs/specifications/e00_5_h6_probe_fixture_spec.md`, `Research Questions/RQ-*/E00_*.md`, `RPT-008`, `RPT-014`, `RPT-015`, `RPT-018`, Obsidian Governance & Experiment notes, execution logs, and (if `D6` audit passes) pre-code `docs/specifications/p01_software_architecture_and_interface_spec.md`.


---

## ADR-012: P01 v1.2 Engineering Specification Sign-Off and Continued Code Freeze (`Option B`)
- **Date:** 2026-12-12 (`Day 005` on the 200-day research roadmap / Working Session Day `6`)
- **Status:** Accepted (`Option B` Selected; **`Implementation Scope: FROZEN`**)
- **Decision:** **`P01 v1.2: ACCEPTED AS FROZEN ENGINEERING SPECIFICATION.`**
- **Disposition:** `DESIGN READY WITH EXPLICIT LIMITATIONS`
- **Governance Summary:** Date `2026-12-12`, `Day 005`, Working Session Day `6`, Decision `Option B`, `Implementation Scope: FROZEN`, `P01 v1.2` accepted as frozen engineering specification, Execution readiness: **Not established**, Empirical validation: **Not established**.
- **Context:** Following `ADR-011` (`P00` Exit Gate `G0` accepted for `P01` preparation only), Day 5 engineering review and design audit cycles produced [`p01_software_architecture_and_interface_spec.md`](specifications/p01_software_architecture_and_interface_spec.md) (`v1.2`), committed and pushed to `origin/main` in commit `f7966fb` (`docs(re-memorise): finalize P01 v1.2 design and governance`, `34` files, excluding and preserving the user-owned unstaged change in `docs/HYPOTHESES.md`). Day 6 governance signs off `P01 v1.2` as a frozen engineering specification while selecting **Option B** to keep all software implementation frozen.
- **Scope Accepted (Historical `P01 v1.2` Baseline at `f7966fb`):**
  1. `P01` software architecture and interface specification `v1.2` (committed in `f7966fb`).
  2. Documented interface contracts (`ModelInputPacket`, `VerifierOracleRecord`, `StatefulAgent.step(packet, persistent_state_in)`, `PersistentStateBundle`, normalized `1:K:M` telemetry schemas `RunManifestRecord`, `BoundaryAuditRecord`, and `QueryEventRecord`, plus acyclic AST import boundaries).
  3. Deterministic seed derivation design (`REM_SEED_V1` length-prefixed SHA-256 binary framing, domain-separated world, init, and episode streams, `13` known-answer test vectors, canonical `RunKey`, and split/world partition rules).
  4. Serialization and persistent-state accounting design (`REMST01` binary framing and checksum, 3-tier reload verification, 5 separated byte categories `B_tensor`, `B_metadata + B_nonTensor`, `B_serialized`, transient working memory, and `B_process` RSS, binary `object_leakage_audit`, six object accounting rules, and `frozen_components_snapshot`).
  5. `E00.1` to `E00.6` synthetic-world design (`E00_1Config` through `E00_6Config`, all six `ADR-011` controls, pre-registered `E00.3` `N_nov` in `{8, 12, 16}` pilot selection algorithm, `E00.5` `384`/`768` H6 checkpoint schedule, and `E00.6` `float64`/`float32` elementwise `Q_mix` norm checks).
  6. Baseline integration architecture (`BL-01` through `BL-05` and `Hope-CMS` under the governing `<= +/- 5%` Charter parameter-parity ceiling `[95,000, 105,000]`, exact integer `P_exact` assertions `[99,320, 100,111]` across registered `11` baseline/control identifiers, and `BL-04` `INFEASIBLE_UNDER_CAP` reporting).
  7. `Gate G1` test and acceptance architecture (`16` mandatory test groups in `tests/` and signed immutable `pilot_calibration_manifest.json` provenance).
  8. Explicit CPU feasibility limitations (measured host hardware profile `AMD Ryzen 7 5800H`, `14 GiB` RAM, `Python 3.14.10`, CPU-only separated from unmeasured runtime projections, defaulting execution to `W = 1` sequential mode until measured).
- **Explicit Limitations (Not Established):**
  Accepting `P01 v1.2` as a frozen engineering specification establishes specification completeness only. The following are **not established**:
  - Implementation correctness
  - Runtime feasibility
  - Empirical validity of `H1` to `H6`
  - `Gate G1` execution readiness
  - Successful baseline parity
  - Successful experimental execution
  - Actual memory-budget compliance under execution
  - Actual CPU/RSS feasibility (all benchmark values currently marked `UNMEASURED`, including per-experiment peak RSS, `E00.5` `768`-probe peak RSS, per-seed wall-clock time, `W_max`, and concurrent RAM headroom, remain `UNMEASURED`)
- **Code-Freeze Ruling (`Option B` Selected):**
  - **`Implementation Scope: FROZEN`**. No implementation authorization is granted by `ADR-012`.
  - Prohibited until a separate, explicit owner decision is recorded in an approved ADR:
    - `P01` harness implementation (`src/`, `tests/`, `experiments/`)
    - Synthetic generator implementation
    - `BL-01` to `BL-05` implementation
    - `Gate G1` execution
    - Experimental training or sweeps
    - `P02+` implementation
  - Do not reinterpret `P00` acceptance (`ADR-011`) or `P01` design sign-off (`ADR-012`) as implementation permission.
- **Epistemic Guardrail:** Frozen [`CHARTER.md`](CHARTER.md), [`RESEARCH_QUESTIONS.md`](RESEARCH_QUESTIONS.md), [`HYPOTHESES.md`](HYPOTHESES.md) (including the preserved user-owned unstaged edit), [`p00_metric_operationalization.md`](specifications/p00_metric_operationalization.md), and historical clauses `ADR-000` to `ADR-011` remain unmodified. Specification consistency does not substitute for software conformance (`Gate G1`), experimental execution, or scientific validation of `H1` to `H6`.

### Post-Sign-Off Errata Reconciliation (`2026-12-12`)
- **Original Decision:** `P01 v1.2` (committed verbatim at [`f7966fb`](specifications/p01_software_architecture_and_interface_spec.md)) accepted as a frozen engineering specification (`DESIGN READY WITH EXPLICIT LIMITATIONS`) under **Option B** (`Implementation Scope: FROZEN`). The committed `f7966fb` snapshot remains preserved as the historical `v1.2` acceptance baseline.
- **Subsequent Discovery:** A post-sign-off repository inconsistency audit verified four internal defects in `P01 v1.2` (`f7966fb`):
  1. `§2.1` lines 75 and 88 contained stale raw concatenation formulas (`uint64_le(s_parent) || domain_utf8 || "v1"` and `episode_root_seed || "fresh_init_task" || uint64_le(checkpoint_t) || "v1"`) that contradicted `derive_child_seed` (line 68) and the 10 literal child SHA-256 test vectors (lines 73–74);
  2. `§5` line 177 carried a symbol typo (`P_persistent_payload`) above the `B_persistent_payload` equation;
  3. `§6` / `§7.3` used ambiguous `"11 registered BL topologies"` wording for `11` registered baseline/control families spanning `21` Table 2.1 parameterized configurations (`p00_baseline_operational_parity_spec.md §2.1`) and omitted the `4 KB` `EWC`/`SI`/`A-GEM adp+head` cutoffs in `§7.3`;
  4. `§1` (line 22) and `§5` (along with Day 4–5 parity specs and reports) misattributed unified Memory Byte Parity (`Charter Part II §7` / `ADR-003` / `p00_baseline_operational_parity_spec.md §1.3 & §3`) to `ADR-005` (`200-Day Research Scope Prioritization`).
- **Errata Action:** Prepared non-architectural post-acceptance errata corrections inside [`docs/specifications/p01_software_architecture_and_interface_spec.md`](specifications/p01_software_architecture_and_interface_spec.md) (`Header/Preamble`, `§1`, `§2.1`, `§5`, `§6`, `§7.3`, plus `§9 Revision History`) alongside parity citation repairs across `p00_baseline_and_evaluation_spec.md`, `p00_baseline_operational_parity_spec.md`, `RPT-008`, `RPT-018`, `RPT-020`, `RESEARCH_STATUS.md`, Gate `G1` checklist, and Obsidian notes. No architectural design choices, frozen `P00` definitions, `ADR-000`–`ADR-011`, or frozen `E00` experimental protocols were altered.
- **Current Proposed Authoritative Revision (As of `2026-12-12`):** `P01 v1.2.1 — ERRATA RECONCILIATION` awaited renewed project-owner approval following the `2026-12-12` inconsistency audit before superseding historical `v1.2` (`f7966fb`).

### Renewed Owner Approval of `P01 v1.2.1` and Deferred `ADR-013` (`2026-12-16`, Calendar Day 009 / Working Session Day 7)
- **Owner Decision (`2026-12-16`):** Following Stage 1 independent inspection of the full `10`-hunk working-tree diff against committed `P01 v1.2` (`f7966fb`) and verification of `13/13` `REM_SEED_V1` seed vectors, `11` baseline families / `21` Table 2.1 topologies, persistent-state accounting, `E00.3`/`E00.5`/`E00.6` parameters, untouched frozen `P00` files/`ADR-000`–`ADR-011`, and preserved unstaged `docs/HYPOTHESES.md` diff:
  1. **`P01 v1.2.1 — ERRATA RECONCILIATION` is accepted as the current engineering specification** (`DESIGN READY WITH EXPLICIT LIMITATIONS`), **superseding `P01 v1.2` (`f7966fb`) as the active engineering baseline**.
  2. **`P01 v1.2` (`f7966fb`) and its original `2026-12-12` `ADR-012` acceptance remain preserved historically** (history is not rewritten).
  3. **`Implementation Scope: FROZEN`** (**Path B selected; `ADR-013` explicitly deferred**). **No software implementation, Wave 1 work, training, benchmark execution, or experimental sweep is authorized** (`0` `.py` files in `src/`, `tests/`, `experiments/`).
  4. **Execution readiness and empirical validation remain not established.** Lifting `Implementation Scope: FROZEN` still requires a separate, explicit project-owner decision recorded in a future approved ADR (`ADR-013`) enumerating exact permitted paths, tests, dependencies, and prohibited scopes.
- **Affected Documents:** `docs/DECISIONS.md`, `docs/RESEARCH_STATUS.md`, `README.md`, `AGENTS.md`, `docs/AGENTS.md`, `docs/specifications/p01_software_architecture_and_interface_spec.md` (`v1.2.1` accepted engineering spec), `docs/specifications/p00_baseline_and_evaluation_spec.md`, `docs/specifications/p00_baseline_operational_parity_spec.md`, `RE:Memorise - Research Reports and Documents/RPT-008`, `RPT-018`, `RPT-020`, `README.md`, `docs/checklists/p01_gate_g1_pre_code_benchmark_acceptance_checklist.md`, `logs/research_log.md`, `logs/daily_summary.md`, `logs/phase_log.md`, and Obsidian Governance, Baseline, & Day 005/Day 009 Journal notes.


---

## ADR-013: Day 014 Scientific Resolution Record (Supervision Channels, E00 Readout/Basis Rules, E00.5/E00.6 Semantics, and ADR Sequence)
- **Date:** `2026-12-21` (Calendar Day `014` on `2026-12-07 = Day 000` clock; ratified from `2026-12-20` in-session owner rulings)
- **Status:** Accepted (**Scientific Resolution Record Only; Does NOT Authorize Implementation; `Implementation Scope: FROZEN`**)
- **Companion Reports:** [`RPT-021`](../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md), [`RPT-022`](reports/RPT-022_scientific_decision_dossier.md), [`RPT-023`](reports/RPT-023_scientific_resolution_analysis.md), [`RPT-024`](reports/RPT-024_e1_identifiability_audit.md), [`RPT-025`](reports/RPT-025_pre_ratification_technical_specification_packet.md)
- **Historical Continuity (`ADR-012` Immutable):** `ADR-012` (`P01 v1.2` at `f7966fb` and `P01 v1.2.1 — ERRATA RECONCILIATION` at `7098eda`) remains preserved verbatim without edits, renumbering, or amendment. Under the proposed target ADR sequence in §D below, `ADR-012`'s historical `2026-12-16` deferred implementation-unlock pointer (`"ADR-013"`) maps prospectively to `ADR-015` (Wave 1) and `ADR-016` (Wave 2).
- **Context:** Adversarial audits (`RPT-021`, `RPT-024`) and resolution packets (`RPT-022`, `RPT-023`, `RPT-025`) established that `P00` and `P01 v1.2.1` lacked an authorized runtime teaching-signal channel for `E00.5`/`E00.6`/`BL-04`, contained conflicting `E00.5` classification vs. regression wording, left `E00.1`-`E00.4` value-basis/readout identifiability under-specified (proving marginal `I(k; v_k^(w)) = 0` alone does not cover full unlabeled streams without `M2` symmetry assumptions), left `E00.1` `E_dist` `value_proj` undefined, and left `E00.6` intra-episode causality and `Hope-CMS` clock units undefined. This ADR records the closed scientific rulings while keeping all unresolved constants and deferred engineering specifications explicitly open.

### A. Approved Scientific Directions
1. **`S1` (Four-Domain Channel Separation):** Establish four independent information domains: `ModelInputPacket` (five closed observation fields only), `LearningFeedback` (closed, policy-gated teaching signal only), `VerifierOracleRecord` (verifier-only ground truth), and evaluation metadata/telemetry (`RunKey`, `split_tag`, `probe_subregime`, `RunManifestRecord`, `BoundaryAuditRecord`, `QueryEventRecord`). Supervision must never enter `ModelInputPacket`, verifier truth and evaluation metadata must never enter agent inputs or `PersistentStateBundle`, telemetry stays write-only relative to agents, and all non-oracle baselines receive identical supervision delivery. Concrete method signatures remain deferred to `ADR-014` (`I1`).
2. **`S2-a` (`Scope A` Supervision Scope):** External `LearningFeedback` is delivered **only** in `E00.5` (`T_inv`, `T_shift` `N_adapt`, `Fresh-Init Single-Task`) and `E00.6` (support steps). `E00.1`-`E00.4` remain strictly observation-only (`0` external `y_f32` labels).
3. **`E1-a` (`Option 3` Verifier-Side Vector Readout):** Across `E00.1`-`E00.4`, learners emit a world-local vector `out[0:d_val]` (`d_out = 24` unchanged) and never receive world codebook `B_w` or global class index `k`. Scoring against `B_w` executes solely inside `src/verification/`.
4. **`E1` Mathematical Symmetry Contract (`M2`):** Across `E00.1`-`E00.4`, apply Haar rotation `Q_w` plus independent uniform target-index permutation `pi_w` (`target_class` follows `M2`), equal unit prototype norms (`||v_j^(w)||_2 = 1`), uniform class priors `p(k) = 1/V`, shuffled presentation order, and vertex-exchangeable graph generation (`E00.2`, `E00.4`). Do not claim global-index non-identifiability from Haar rotation alone.
5. **`RPT-003` Target-Space Addendum (`Y`):** In a separate addendum leaving frozen `RPT-003` text intact, type `Y` per protocol: world-local vector in `R^{d_val}` for `E00.1`-`E00.4` and discrete `16`-class index for `E00.5`-`E00.6`.
6. **`S3` Conceptual Episode Structure:** Use a multi-step support-then-query episode structure in `E00.6` (`tau_fast = 1` causality). `S3.2`: place hard `session_boundary_before` / transient buffer wipes at episode start only (no hard wipe between support and query inside an episode). `S3.5`: advance the `Hope-CMS` clock on support/adapt steps and freeze it on read-only query steps (identical clock for the Rate-Equalized control). Reject unscaled `C = (1, 10, 50)` on the support-step clock (`16.67`-ep slow period collapses below `tau_med = 20`).

### B. Closed Exact Technical Specifications (Pending Post-Ratification Doc Propagation)
7. **`S4-a` (`Approve A` + `S4-D1` + `S4-D2` mode):** Use one unified `16`-class `CE` objective across `E00.5` (`T_inv`, `T_shift`, `BL-04`, `Fresh-Init`). This is a discrete non-stationary drift adaptation inspired by Dohare et al. (2024), **not** a replication of Dohare's real-valued scalar `MSE` Slowly-Changing Regression benchmark.
   - `S4-D1` (`S4-C1`): Apply an alternating abrupt/gradual schedule (`S4-D2` mode) where each elementary gradual step **swaps `2` class outputs inside the `16`-class table** (`2/16 = 12.5%` changed per drift event, preserving exact `1/16` balance). **Recorded factorization note:** swapping `2` arbitrary outputs of the `16`-class table departs from strict `4 f_t(u) + g_t(v)` factorizability on `T_shift` gradual steps; `T_inv` retains `4 f_w(u) + g_w(v)` unchanged.
   - Post-ratification wording amendment queued (not yet applied): update `"gradual bit-flip regression"` in `E00_5 L10`, `p00_baseline_and_evaluation_spec.md L37`, and `RPT-006 L38`.
8. **`E1-a` Verifier Scoring, Collapse Guard, Vector Loss & `ECE` (`E1a-D1..D4`):**
   - Cosine similarity `s_j(v_hat) = <v_hat, v_j^(w)> / (||v_hat||_2 * ||v_j^(w)||_2)` over `out[0:d_val]`, scaled as `l_j(tau) = tau * s_j(v_hat)`.
   - `E1a-D1` (`T1` mode): Fit per-baseline-family scalar temperature `tau_b^*` strictly on pilot `seeds 0-4` / `worlds 100-124` (`ADR-007`), frozen in `pilot_calibration_manifest.json` prior to `worlds 125-149`.
   - `E1a-D2`: Fail-closed norm-collapse guard at `eps_norm = 1e-6` (`float32`) or `NaN`/`Inf`: emit uniform `p_j = 1/V`, `is_correct = False`, `norm_collapse_flag = True`, and raw `pred_norm_l2` (zero silent denominator `eps`).
   - `E1a-D3`: Use `MSE` on unit-sphere target vectors (`||v_hat - v_target^(w)||_2^2`) for `E00.1`-`E00.4` meta-training and observation-only updates (`O(d)`-equivariant, anchors `||v_hat||_2 -> 1`).
   - `E1a-D4` (Acknowledged): Report `Option 3` verifier-calibrated `ECE` (`E00.1`-`E00.4`) separately from `16`-class `CE` `ECE` (`E00.5`-`E00.6`); never pool (`ADR-004`).
9. **`E1-b` (`E00.1` `E_dist` Rules, `E1b-D1..D2`):** Draw `v_dist` uniformly with replacement from ordinary world `V=16` value codebook `V_w` (same norm/subspace; no zero vector, no disjoint orthogonal subspace; pigeonhole-forced for `G in {20, 50} > 16` and `G = 50 > |E_dist| = 32`) via `distractor_sampling` child RNG.
   - `E1b-D1` (`D-C2`): Enforce conflict-free unique `(e_dist, a_dist)` pairs matching `S_1` (`128 >= 50`), with `cue_mask` format parity.
   - `E1b-D2`: Extend `ADR-011 D3-2` `max_{i != j} |<u_i, u_j>| <= 0.35` across `E union E_dist` (`64` vectors in `24d`, Welch bound `0.1627 << 0.35`).
10. **`E00.3` Explicit `V` & Phase Separation:** Explicitly specify `V = 16` in `E00.3` and preserve separation between Phase 2 relative contradiction (`AUROC_contra`, `U`, `varsigma`, `ECE`, independent of `tau_b^*`) and Phase 3 vector readout.
11. **`E00.4` `kappa` Denominator & Relation Masking (`E004-D2`, `E004-D3` partial):** Define `bits(X_{1:t})` using `64d` `obs_vec_f32` only (`2,048` bits/step; `kappa < 0.25` requires `> 16 / 64 / 256` raw steps at `1 / 4 / 16 KB`). Keep `rel_hop1..3` unmasked when `partial_flag = 1`.
12. **`S2-a` `BL-04` Observation-Only Amendments (`S2a-D1..D3`):**
    - `S2a-D1`: On `E00.1`-`E00.3`, replace `BL-04` external `y_f32(24)` / `Head CE` with observation-only masked-target `MSE` (zeroing `value_proj` / `dst_node_proj` in the replay forward pass and using the stored slice as target) with tuple sizes `128f` (`ER`/`A-GEM`, `512 B`) and `152f` (`DER++`, `608 B` storing dark predicted vector), billing mandatory `4f` (`16 B`) reservoir counters (`ER` `head`: `4/28` items at `4/16 KB`; `ER` `adp+head`: `2/26`; `DER++` `head`: `4/24`; `DER++` `adp+head`: `2/22`; `A-GEM` `head`: `1/25`; `A-GEM` `adp+head`: `Infeasible/20`; `0.25/1 KB` `INFEASIBLE_UNDER_CAP`). `EWC`/`SI`/`CBP` retain existing `P_adapt` footprints while swapping `Head CE` for obs-only `MSE` on `E00.1`-`E00.3`.
    - `S2a-D2` (`P4-A`): Keep `BL-04 Oracle` mandatory for `Delta_suff` in `E00.4`; exclude byte-capped `BL-04` from `E00.4` (matching `parity §4 L104`).
    - `S2a-D3`: `BL-04` reservoir on `E00.1` stores `E_dist` packets identically to `S_1` (zero distractor filtering).
13. **`S3` Encoding Structures (`S3-D2` layout, `S3-D3`):**
    - `S3-D2` (`QS-B`): Encode `query_selector (7d)` as a `7`-way one-hot over the `7` non-empty subsets of `{fast, med, slow}` (zero target or switch-boundary bits).
    - `S3-D3` (`BE-B`): Encode verifier-only band attribution as multi-label tuple `band_set` over `{"fast", "med", "slow"}` (`()` for non-`E00.6`; strictly excluded from `ModelInputPacket` and `LearningFeedback`).

### C. Provisional Choices (Not Finalized)
- **`S3-D1` (`K_sup = 3, K_qry = 1`):** Provisional only pending specification of the exact `E00.6` `factor -> target_class` map (needed to verify `12`-bit Shannon identifiability for `tau_fast = 1`) and post-unlock CPU dry-run (`2,400` steps/episode wall-clock time is `UNMEASURED`).

### D. Target ADR Renumbering Sequence (Proposed; Requires Separate Explicit `R-1` Authorization)
- `ADR-012`: Historical `P01 v1.2` (`f7966fb`) and `P01 v1.2.1` (`7098eda`) approval (immutable).
- `ADR-013`: This scientific decision record.
- `ADR-014`: `P01 v1.2.2` environment-to-verification interface and DAG reconciliation proposal (formerly `ADR-013` proposal; unaccepted).
- `ADR-015`: Controlled Wave 1 core & synthetic harness proposal (formerly `ADR-014` proposal; unaccepted).
- `ADR-016`: Future Wave 2 authorization (deferred).

### E. Explicitly Unresolved / Symbolic Parameters (Must Not Be Silently Filled)
- `S4-D2`: Exact `(K_abrupt, K_grad)` integers (pending pilot `T=200` feasibility check) and abrupt shift redraw rule (`S_16` permutation vs. full `(f_t, g_t)` redraw).
- `S4-D3`: Exact `N_adapt` integer (identical on `T_shift` and `Fresh-Init`, sized post-unlock inside `< 5 min/seed`).
- `E1a-D1`: Exact pilot temperature search bracket `[tau_min, tau_max]` and `ECE` bin count `M` (plus tie-break `tie_flag` logging details).
- `E004-D1`: Exact entity count `E` and relation count `R` (pending `kappa < 0.25` sizing across `1 / 4 / 16 KB`).
- `E004-D3`: Exact `m_mask^{E00.4}` margin constant (pending post-unlock Haar geometry check across `50` worlds x `200` masks; `20d` variance is `+7.0%` to `+9.2%` above `E00.5` `23d`/`24d`).
- `S3-D1`: Exact `E00.6` `factor -> target_class in {0..15}` mapping.
- `S3-D2`: `query_selector (7d)` contents on `is_query = 0` support steps (all zeros vs. matching subset).
- `S3-D4`: Final `Hope-CMS` `C^(l)` periods on support-step clock (candidate `(1, 30, 150)` noted as episode-period-preserving, not adopted) and Rate-Equalized `C_eq` definition (`(1, 1, 1)` vs. compute-matched uniform `C_eq`).

### F. Explicitly Deferred Outside `ADR-013`
- `ADR-014` (`P01 v1.2.2`): `I1` (tri-op vs. dual-op vs. single-op API + `SupervisionPolicy`), `I2` (per-protocol `None`/enum/`item_id` schema closure), `A1` (`ByteAuditor` `.nbytes()`/`.storage_offset()`, `Optimizer.state`, `mutable_slots()`, `__slots__`, nested mutation, dtype/`.grad`, canonical JSON), `E2` (`16 -> 17+` test groups, Wave 2 `VerifierOracleRecord`/join/disk-read isolation, stale `Gate G1` refs).
- `ADR-015` (`Wave 1`, `A2`): Path/test re-verification against `P01 v1.2.2` and read-only `Python 3.14.10` CPU `torch` wheel check under `uv 0.5.9`.
- `ADR-016` (`Wave 2`): Deferred.
- Queued doc errata (separate doc pass): `RPT-020 L33` (`2.68x` vs. `"3.00x (1,1,1)"`), `derpp_2020.md L19` pre-joint note, repo/logs/Vault sync from `f91ca16` through `982758b`, and `docs/reports/` vs. `RE:Memorise - Research Reports and Documents/` placement decision.

### G. Non-Escalation & Code Freeze
Ratifying `ADR-013` does **NOT** edit `P01 v1.2.1`, does **NOT** approve `ADR-014`, `ADR-015`, or `ADR-016`, does **NOT** lift `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`), and establishes **zero** runtime execution readiness, leakage-test passage, or empirical evidence on `H1`-`H6`.
