# `RPT-007`: 200-Day Active Research Execution Roadmap (`2026-12-07` → `2027-06-25`)

- **Document ID:** `RPT-007`
- **Horizon:** 200 Real-Life Days (`Day 000`: `2026-12-07` to `Day 200`: `2027-06-25`)
- **Primary Mandate:** Establish scientific foundations and rigorously cover **at least 50% (≥ 4 of 8) of the Supporting Research Questions (`RQ-01`..`RQ-08`)** with reproducible evidence, preserved negative findings, and a continuously maintained Obsidian Vault + GitHub repository.

---

## 1. Strategic Target Selection (`ADR-005`)

Attempting all 8 Research Questions superficially within 200 days risks shallow results. Following `ADR-005`, we commit to **full experimental coverage of 4 Tier-1 RQs (50% guaranteed)** plus **initial controlled probes on 2 Tier-2 RQs** and **continuous telemetry synthesis for Tier-3 RQs**:

| Tier | Research Questions | 200-Day Definition of "Covered" |
| :--- | :--- | :--- |
| **Tier 1 (Guaranteed ≥ 4/8)** | **`RQ-01`** (Persistent State)<br>**`RQ-02`** (Experience Incorporation)<br>**`RQ-04`** (Direct Latent Inference)<br>**`RQ-05`** (Stability–Plasticity Balance) | Literature grounded + Mathematical formalization + Pre-registered synthetic benchmark (`E00.1`, `E00.2`, `E00.4`, `E00.5`) + All 5 baseline controls (`BL-01`–`BL-05`) + Multi-seed CPU evaluations + Hypothesis verdict (`H1`, `H2`, `H4`, `H5`, `H6`) documented in formal report & Obsidian vault. |
| **Tier 2 (Active Stretch +2/8)** | **`RQ-03`** (Multi-Timescale Consolidation)<br>**`RQ-06`** (Uncertainty & Contradiction) | Literature & formal model complete (`P00`), plus controlled `E00.6` (Tier 1 vs. Dual-rate CMS ablation) and `E00.3` (contradiction revision probe) executed if Tier 1 schedule stays on track. |
| **Tier 3 (Cross-Cutting Telemetry)** | **`RQ-07`** (State vs. Retrieval)<br>**`RQ-08`** (Trade-offs vs. Token Systems) | Quantitative state-byte efficiency, update FLOPs, and latency comparison logged across every `E00` experiment (`BL-03`/`BL-04` vs. latent models). |

---

## 2. Five-Phase 200-Day Schedule

| Phase | Days | Calendar Dates | Core Objectives & Milestones | Gate / Deliverable |
| :--- | :---: | :--- | :--- | :--- |
| **Phase 0: `P00` Scientific Foundation & Gate Freeze** | **Days 000–025** | `2026-12-07` → `2027-01-01` | • Complete deep reading & verification of secondary CL/SSM/JEPA/Hopfield papers (`P00.1`–`P00.5`).<br>• Finalize mathematical definitions & `E00.1`–`E00.6` synthetic task schemas (`P00.6`).<br>• Review & formally accept **12-item P00 Completion Gate** (`RPT-008`). | **Gate G0:** `CHARTER.md` frozen; `RPT-008` accepted; `src/` unlocked for synthetic harnesses ONLY. |
| **Phase 1: `P01` Synthetic Environments & Procedural/Baseline Harness** | **Days 026–065** | `2027-01-02` → `2027-02-10` | • Implement deterministic synthetic benchmark generators & online verifiers for `E00.1`, `E00.2`, `E00.4`, `E00.5` (plus `E00.3`, `E00.6` schemas).<br>• Implement unbundled metrics logger (`ADR-004`).<br>• Implement & verify `BL-01`..`BL-05` controls under parameter/byte parity on CPU. | **Gate G1:** Frozen benchmark fixtures + verified `BL-01`..`BL-05` baseline report + unit tests passing on CPU. |
| **Phase 2: `P02` Persistence & Incorporation Probes (`RQ-01`, `RQ-02`)** | **Days 066–110** | `2027-02-11` → `2027-03-27` | • Test candidate persistent state substrates (recurrent vs. fast-weight/Titans-LMM vs. Hopfield-slot) on **`E00.1`** & **`E00.2`**.<br>• Test `H1` (cross-session retention) & `H2` (replay-free incorporation).<br>• Audit collapse & capacity saturation behaviors. | **Gate G2:** Formal verdict report covering **`RQ-01`** & **`RQ-02`** (2/8 RQs covered = 25%). |
| **Phase 3: `P03` Latent Inference & Plasticity–Stability Probes (`RQ-04`, `RQ-05`)** | **Days 111–160** | `2027-03-28` → `2027-05-16` | • Test iterative latent refinement (`H4`, `H6`) vs. single-pass & token-scratchpad baselines on **`E00.4`**.<br>• Run long-horizon distribution-shift streams (`500`–`2000+` steps) on **`E00.5`** testing `H5` (forgetting vs. Dohare plasticity loss, evaluating decay + CBP-style renewal). | **Gate G3:** Formal verdict report covering **`RQ-04`** & **`RQ-05`** (4/8 RQs covered = **50% Milestone Met**). |
| **Phase 4: `P04` Stretch Probes (`RQ-03`, `RQ-06`) & 200-Day Synthesis (`RQ-07`, `RQ-08`)** | **Days 161–200** | `2027-05-17` → `2027-06-25` | • Run **`E00.6`** (multi-timescale CMS vs. single-rate, testing `H3`) and **`E00.3`** (contradiction vs. novelty probe, `RQ-06`).<br>• Compile cross-experiment trade-off ledger (`RQ-07`, `RQ-08`).<br>• Publish **Day-200 Research Findings Synthesis Report** & decide next architecture phase (`P05+` or Charter revision). | **Gate G4 (Day 200):** Comprehensive 200-Day Scientific Report, updated Obsidian Vault graph, clean GitHub release tag. |

---

## 3. Cadence & Active Researcher Rhythm

- **Per Research Session:**
  1. Log experiments/reading in `RE:Memorise - Obsidian Vault/RE:Memorise/06 - Research Journal/YYYY-MM-DD...md`.
  2. Update relevant `Research Questions/RQ-XX.../` child notes & `docs/RESEARCH_STATUS.md`.
  3. Append 1-line summary to `logs/daily_summary.md` and detailed entry to `logs/research_log.md`.
- **Every 20 Days (Checkpoint Review):**
  - Audit progress against the 200-day milestone table, verify Obsidian `.base` trackers, prune dead hypotheses while archiving negative evidence, and tag a clean repository checkpoint.
