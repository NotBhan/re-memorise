# RE:Memorise - Persistent Intelligence Through Continual Latent-State Evolution

> **Parent Initiative:** Refined Engine (RE)  
> **Current Phase:** `P01 Preparation` (`P00` Gate `G0` Accepted for Pre-Code Preparation Only via `ADR-011`; `P01 v1.2.1` Accepted `2026-12-16` via `ADR-012` Renewed Approval, superseding historical `v1.2` at `f7966fb`; `ADR-013` ratified `2026-12-21` as scientific record only; `ADR-014` & `ADR-015` proposed/unaccepted; `ADR-016` deferred)  
> **Research Horizon:** 200 Real-Life Days (`2026-12-07` → `2027-06-25`), target to establish and test **>= 4 of 8 Research Questions**  
> **P00 Gate:** **`ACCEPTED FOR P01 PREPARATION ONLY` (`ADR-011`)** | **P01 Spec:** **`v1.2.1` Accepted (Supersedes `v1.2` `f7966fb`, `ADR-012`)** | **Implementation Scope:** **FROZEN (`0` `.py` files in `src/`, `tests/`, `experiments/`; separate `ADR-015` / `ADR-016` required)**  
> **Verified Compute Environment:** CPU-first reproducibility (`AMD Ryzen 7 5800H`, 8 cores / 16 threads, 14 GiB RAM, Linux, Python 3.14.10, no discrete NVIDIA GPU).

---

## 1. Mission & Core Boundary

**RE:Memorise** investigates an alternative computational foundation for intelligent systems: one in which **persistent internal representations**, **continual state evolution**, and **non-autoregressive latent-state inference** are primary computational mechanisms rather than auxiliary memory attachments bolted onto a conventional language model.

### Foundational Methodological Boundary
- RE:Memorise is **not** initially a project to build a better memory module, vector store, or RAG pipeline for an LLM.
- We do **not** assume that Transformers, autoregressive token decoding, vector databases, or natural-language tokens must form the computational core.
- We explicitly separate three distinct mechanisms that existing literature frequently conflates:
  1. **State Persistence (Representation):** Does the system maintain an internal representation across separate observations and sessions?
  2. **Memory Adaptation (Learning):** Can the system incorporate genuinely new information into that persistent representation without full-history replay or loss of plasticity?
  3. **Latent Inference (Computation):** Can the system perform iterative computation and draw new conclusions directly through evolving internal states without autoregressive token generation at every reasoning step?

---

## 2. Central Research Question & 200-Day Coverage Target

> **CRQ:** *Can we construct a neural computational system that continuously learns from observations, maintains persistent latent representations, and performs inference through the evolution of those representations, without depending on autoregressive token prediction as its primary computational mechanism?*

### Research Questions Matrix (200-Day Priority Tiers)

| ID | Research Question | Priority Tier | 200-Day Target | Linked Hypotheses | Folder |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **RQ-01** | What constitutes a persistent latent state? | **Tier 1 (Core)** | Full P00–P03 Coverage | H1, H6 | [`RQ-01`](Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/README.md) |
| **RQ-02** | How can new experiences modify an existing internal state? | **Tier 1 (Core)** | Full P00–P03 Coverage | H2 | [`RQ-02`](Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/README.md) |
| **RQ-03** | How can knowledge be consolidated across multiple timescales? | **Tier 2 (Stretch)** | P00–P02 + E00.6 Probe | H3 | [`RQ-03`](Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/README.md) |
| **RQ-04** | How can inference occur directly over latent representations? | **Tier 1 (Core)** | Full P00–P03 Coverage | H4, H6 | [`RQ-04`](Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/README.md) |
| **RQ-05** | How can a system preserve old knowledge while acquiring new knowledge? | **Tier 1 (Core)** | Full P00–P03 Coverage | H5 (`H6` Conditional per `ADR-010`) | [`RQ-05`](Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/README.md) |
| **RQ-06** | How can the system detect uncertainty, contradictions and outdated information? | **Tier 2 (Stretch)** | P00–P02 + E00.3 Probe | H5 (`ADR-010` Option B) | [`RQ-06`](Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/README.md) |
| **RQ-07** | Can persistent state evolution replace some functions handled via context reconstruction/retrieval? | **Tier 3 (Synthesis)** | Literature + Baseline Contrast | H1, H2, H4 | [`RQ-07`](Research%20Questions/RQ-07%20-%20State%20Evolution%20vs%20Context%20Retrieval/README.md) |
| **RQ-08** | What computational and representational trade-offs emerge compared with token-centric systems? | **Tier 3 (Synthesis)** | Cross-Experiment Telemetry | H1–H6 | [`RQ-08`](Research%20Questions/RQ-08%20-%20Computational%20and%20Representational%20Trade-offs/README.md) |

By Day 200 (`2027-06-25`), the program is structured to definitively cover **at least 4/8 RQs** (`RQ-01`, `RQ-02`, `RQ-04`, `RQ-05`) with theoretical foundations, pre-registered synthetic benchmarks (`E00.1`–`E00.6`), controlled baselines, and reproducible evidence, while advancing `RQ-03` and `RQ-06` into initial controlled probes. See [`RPT-007_200_Day_Research_Execution_Roadmap.md`](RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-007_200_Day_Research_Execution_Roadmap.md).

---

## 3. Repository Structure

```text
re-memorise/
├── README.md                                       # Project overview, posture, and navigation
├── AGENTS.md                                       # Governance rules, P00 gate, and repository map
├── LICENSE                                         # MIT License
├── .gitignore                                      # Git exclusions (caches, Obsidian workspace state)
├── docs/                                           # Authoritative governance, foundations & literature
│   ├── CHARTER.md                                  # Frozen research charter & scope
│   ├── RESEARCH_QUESTIONS.md                       # Master index of CRQ & RQ-01..RQ-08
│   ├── HYPOTHESES.md                               # H1..H6 hypotheses & falsification criteria
│   ├── RESEARCH_GAPS.md                            # GAP-01..GAP-05 candidate gaps & novelty checks
│   ├── DECISIONS.md                                # Architectural & research decision records (ADRs)
│   ├── RESEARCH_STATUS.md                          # Live phase status & P00 completion gate checklist
│   ├── checklists/                                 # Documentation-only pre-code gate checklists (Gate G1)
│   ├── foundations/                                # 7 scientific foundation domain syntheses
│   ├── literature/                                 # Literature index, verified ledger, comparative matrix & paper notes
│   ├── proposals/                                  # Unapproved proposals (ADR-014 P01 v1.2.2 & ADR-015 Wave 1; ADR-016 deferred)
│   ├── reports/                                    # Standalone audit & scientific decision packets (RPT-022..RPT-025)
│   └── specifications/                             # P00 specs, ratified E00 schemas/E00.5-H6/parity specs, compute feasibility, P01 interface spec
├── RE:Memorise - Research Reports and Documents/   # Formal numbered research reports (RPT-000..RPT-021)
├── Research Questions/                             # Dedicated folder per CRQ & RQ-01..RQ-08 with child docs
├── RE:Memorise - Obsidian Vault/RE:Memorise/       # Live Obsidian knowledge graph, .base views & canvas
├── research/                                       # Hypotheses trackers, BibTeX, math models, proposals
├── experiments/                                    # Pre-registered synthetic benchmarks & baselines (frozen)
├── src/                                            # Intentionally empty during P00
├── tests/                                          # Intentionally empty during P00
└── logs/                                           # Append-only research log, phase log, daily summary
```

---

## 4. Quick Navigation

- **Start Here (Governance):** [`docs/CHARTER.md`](docs/CHARTER.md) · [`docs/RESEARCH_STATUS.md`](docs/RESEARCH_STATUS.md) · [`docs/DECISIONS.md`](docs/DECISIONS.md)
- **Formal Reports:** [`RE:Memorise - Research Reports and Documents/README.md`](RE:Memorise%20-%20Research%20Reports%20and%20Documents/README.md)
- **Research Questions Tree:** [`Research Questions/README.md`](Research%20Questions/README.md)
- **Literature Matrix:** [`docs/literature/COMPARATIVE_MATRIX.md`](docs/literature/COMPARATIVE_MATRIX.md) · [`docs/literature/LITERATURE_INDEX.md`](docs/literature/LITERATURE_INDEX.md)
- **Obsidian Knowledge Vault:** Open `RE:Memorise - Obsidian Vault/RE:Memorise` in Obsidian (`Welcome.md` is the live dashboard, paired with `.base` trackers in `07 - Bases & Dashboards/`).
- **Logs:** [`logs/research_log.md`](logs/research_log.md) · [`logs/phase_log.md`](logs/phase_log.md) · [`logs/daily_summary.md`](logs/daily_summary.md)

---

## 5. Research Integrity Standards

1. **No Fabricated Citations or Claims:** Every referenced paper, DOI, arXiv ID, and equation is verified against primary sources.
2. **Evidence vs. Interpretation Separation:** Literature audits explicitly separate published empirical results, author claims, and RE:Memorise interpretations.
3. **Preservation of Negative Results:** Falsified hypotheses and failed baselines are permanently retained and documented.
4. **Strict Phase Gate:** `P00` Exit Gate `G0` is `ACCEPTED FOR P01 PREPARATION ONLY` ([`RPT-008`](RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-008_P00_Completion_Gate_Assessment.md), `ADR-011`); `P01 v1.2.1 — ERRATA RECONCILIATION` is accepted via `ADR-012` Renewed Approval (`2026-12-16`), superseding historical `v1.2` (`f7966fb`); `ADR-013` is ratified (`2026-12-21`) as a scientific resolution record only; `ADR-014` (`P01 v1.2.2`) and `ADR-015` (Wave 1) stay unaccepted proposals, `ADR-016` (Wave 2) stays deferred, and `src/`, `tests/`, and `experiments/` stay empty (`0` `.py` files) under `Implementation Scope: FROZEN` until a separate, explicit owner authorization ADR (`ADR-015` / `ADR-016`) is approved.
