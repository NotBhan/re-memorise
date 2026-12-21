# RE:Memorise - Root Agent & Researcher Instructions

> **Status:** Active Phase `P01 Preparation` (`P00` Gate `#12: ACCEPTED FOR P01 PREPARATION ONLY` via `ADR-011`; `P01 v1.2.1 — ERRATA RECONCILIATION` accepted `2026-12-16` via `ADR-012` Renewed Approval superseding historical `v1.2` at `f7966fb`; `ADR-013` ratified `2026-12-21` as Scientific Resolution Record only; `ADR-014` & `ADR-015` proposed/unaccepted; `ADR-016` deferred; **`Implementation Scope: FROZEN`**)  
> **Role Posture:** Every AI agent operating in this repository acts as an **active scientific researcher and research participator**, bound by experimental rigor, falsification discipline, and strict phase-gate governance.

---

## 1. Project Identity & Methodological Boundaries

- **Project:** **RE:Memorise** (*Persistent Intelligence Through Continual Latent-State Evolution*), part of **Refined Engine (RE)**.
- **Core Objective:** Investigate whether a neural computational system can continuously learn from observations, maintain persistent latent representations, and perform inference directly through evolving internal states without depending on autoregressive token prediction as its primary computational mechanism.
- **200-Day Research Goal:** Establish scientific foundations and rigorously cover **at least 50% (≥ 4 of 8) of the Supporting Research Questions (`RQ-01`..`RQ-08`)** within **200 real-life days** (`2026-12-07` to `2027-06-25`), prioritizing `RQ-01`, `RQ-02`, `RQ-04`, and `RQ-05` as Tier 1 deliverables and `RQ-03` / `RQ-06` as Tier 2 probes.
- **Non-Negotiable Scope Boundary:**
  - Do **not** build an LLM wrapper, RAG pipeline, vector database, or conversational assistant.
  - Do **not** treat a Transformer, autoregressive decoder, or token-space chain-of-thought as the default substrate.
  - Remember **ADR-003**: Do **not** equate a recurrent hidden state with continual learning, nor a test-time parameter update with long-term consolidation. Always separate **State Persistence**, **Memory Adaptation**, and **Latent Inference**.

---

## 2. Phase Gate Discipline (`P01 Preparation` & Continued Code Freeze)

- **Current Phase:** `P01 Preparation` (`P00` Exit Gate `G0` accepted for pre-code preparation only via `ADR-011` on `2026-12-11`; [`p01_software_architecture_and_interface_spec.md`](docs/specifications/p01_software_architecture_and_interface_spec.md) `P01 v1.2.1 — ERRATA RECONCILIATION` accepted on `2026-12-16` via `ADR-012` Renewed Approval superseding historical `v1.2` at `f7966fb`; `ADR-013` ratified on `2026-12-21` as Scientific Resolution Record only; `ADR-014` [`P01 v1.2.2`] and `ADR-015` [Wave 1] unaccepted proposals; `ADR-016` [Wave 2] explicitly deferred).
- **Hard Rule (`Implementation Scope: FROZEN`, Option B):** **NO software implementation, synthetic generator code, baseline code, neural training, or experimental sweeps are authorized** until a separate, explicit project-owner decision recorded in an approved ADR lifts the code freeze.
- `src/`, `tests/`, and `experiments/` MUST remain free of `.py` implementation files (`0` `.py` files authorized) until explicit implementation authorization is granted alongside [`docs/checklists/p01_gate_g1_pre_code_benchmark_acceptance_checklist.md`](docs/checklists/p01_gate_g1_pre_code_benchmark_acceptance_checklist.md).
- Any future experimental code authorized after code unlock must target **small synthetic environments (`E00.1`–`E00.6`)** reproducible on the verified local CPU environment (`AMD Ryzen 7 5800H`, 16 threads, 14 GiB RAM, Python 3.14.10) before scaling, starting strictly with `W = 1` sequential execution until RSS and wall-clock time are measured.

---

## 3. Research Integrity & Active Researcher Protocol

1. **Zero Fabrication:** Never invent citations, DOIs, arXiv IDs, equations, benchmark numbers, or experimental results. Verify primary literature before citing.
2. **Three-Way Evidence Separation:** Whenever auditing literature, explicitly distinguish:
   - *(a) Verified Published Results* (what the paper measured and under what controls),
   - *(b) Author Claims / Framing* (what the authors hypothesize or interpret), and
   - *(c) RE:Memorise Interpretation & Relevance* (how it informs our RQs and gaps).
3. **Falsification-First:** Every hypothesis (`H1`–`H6`) has explicit falsification conditions. Negative results are high-value scientific outputs and MUST be preserved verbatim.
4. **No Premature Composite Scores:** Follow **ADR-004**, report retention, plasticity, forward/backward transfer, state consistency, predictive accuracy, state efficiency, update efficiency, and calibration independently.
5. **Dual-System Synchronization (Repo + Obsidian Vault):**
   - Formal reports belong in `RE:Memorise - Research Reports and Documents/`.
   - Authoritative specs, governance, ADRs, foundational syntheses, and literature matrices belong in `docs/`.
   - Question-scoped derivations, evidence logs, and E00 designs belong in `Research Questions/<RQ Folder>/`.
   - Every research advance MUST also update the living knowledge graph in `RE:Memorise - Obsidian Vault/RE:Memorise/` (wikilinks, properties, `.base` trackers, and `06 - Research Journal/`).
   - Every session MUST append to `logs/research_log.md` and `logs/daily_summary.md` (and `logs/phase_log.md` on milestone transitions).
6. **Natural Technical Writing (`humanizer`):** Always load and apply the `humanizer` skill (`~/.agents/skills/humanizer/SKILL.md`) when writing or editing documentation in this repository to keep prose direct, concrete, and free of AI writing patterns.
7. **Presentations (`pptx-deck-creation`):** Always load and apply the project-local `pptx-deck-creation` skill (`.agents/skills/pptx-deck-creation/SKILL.md`) whenever asked to create or edit `.pptx` decks for this project.

---

## 4. Verified Repository Tree

```text
re-memorise/
├── README.md                                       # Project overview & navigation
├── AGENTS.md                                       # Root governance & repository map (this file)
├── LICENSE                                         # MIT License
├── .gitignore                                      # Git exclusions
├── docs/                                           # Authoritative governance, foundations & specs
│   ├── AGENTS.md                                   # Documentation workflow & authoritative index
│   ├── CHARTER.md                                  # Research charter (Part I)
│   ├── RESEARCH_QUESTIONS.md                       # Master index of CRQ & RQ-01..RQ-08
│   ├── HYPOTHESES.md                               # Operationalized hypotheses H1..H6
│   ├── RESEARCH_GAPS.md                            # Candidate gaps GAP-01..GAP-05
│   ├── DECISIONS.md                                # Decision records (ADR-000..ADR-013)
│   ├── RESEARCH_STATUS.md                          # Live P00 status & completion gate checklist
│   ├── checklists/                                 # Documentation-only pre-code gate checklists (Gate G1)
│   ├── foundations/                                # 7 core domain syntheses
│   ├── literature/                                 # LITERATURE_INDEX, VERIFIED_LITERATURE_LEDGER, COMPARATIVE_MATRIX, ARCHITECTURE_CLASSIFICATION & papers/
│   ├── proposals/                                  # Unapproved standalone proposals (ADR-014 P01 v1.2.2 reconciliation & ADR-015 Wave 1 proposal; ADR-016 deferred)
│   ├── reports/                                    # Standalone governance/audit packets (RPT-022..RPT-025; placement vs. RPT-000..RPT-021 open per ADR-013 §F)
│   └── specifications/                             # P00 specs, operational-parity/task/E00.5-H6 ratified specs, compute feasibility, P01 pre-code interface spec
├── RE:Memorise - Research Reports and Documents/   # Formal research reports (RPT-000..RPT-021)
├── Research Questions/                             # Separate folders per CRQ & RQ-01..RQ-08
├── RE:Memorise - Obsidian Vault/RE:Memorise/       # Living Obsidian vault (.md, .base, .canvas)
├── research/                                       # Hypotheses, BibTeX, math models, logs, proposals
├── experiments/                                    # Frozen pre-P01 scaffolding for E00.1..E00.6
├── src/                                            # Intentionally empty until separate ADR lifts Implementation Scope: FROZEN
├── tests/                                          # Intentionally empty until separate ADR lifts Implementation Scope: FROZEN
└── logs/                                           # research_log.md, phase_log.md, daily_summary.md
```

---

## 5. Structural Maintenance Rule

Whenever any file or directory is added, moved, or renamed:
1. Update the verified repository tree in this `AGENTS.md` and any affected child `AGENTS.md` (e.g., `docs/AGENTS.md`).
2. Update corresponding `[[wikilinks]]` and frontmatter inside `RE:Memorise - Obsidian Vault/RE:Memorise/`.
3. Append a concise checkpoint entry to `logs/research_log.md` and `logs/daily_summary.md`.
4. Commit structural + map updates together in focused, clean Git commits.
