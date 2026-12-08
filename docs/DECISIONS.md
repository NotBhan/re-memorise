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
