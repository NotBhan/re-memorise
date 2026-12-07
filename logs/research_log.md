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
