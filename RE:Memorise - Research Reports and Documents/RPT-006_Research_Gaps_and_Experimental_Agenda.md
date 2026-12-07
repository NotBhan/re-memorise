# `RPT-006`: Research Gaps, Falsifiable Hypotheses & P00 Experimental Agenda

- **Document ID:** `RPT-006`
- **Work Package:** `P00.6`
- **Date:** 2026-12-07
- **Status:** Draft for P00 Review
- **Companion Specs:** [`docs/RESEARCH_GAPS.md`](../docs/RESEARCH_GAPS.md) · [`docs/HYPOTHESES.md`](../docs/HYPOTHESES.md) · [`docs/specifications/p00_baseline_and_evaluation_spec.md`](../docs/specifications/p00_baseline_and_evaluation_spec.md)

---

## 1. Literature-Grounded Gap Validation Summary (`GAP-01` – `GAP-05`)

- **`GAP-01` (Persistent representation as computational substrate):** Confirmed as genuinely distinct from `RMT` (token slots) and `Titans MAC/MAG/MAL` (attention hybrids), though closely adjacent to standalone `Titans LMM` and `Hope` — requiring head-to-head comparison in non-token environments.
- **`GAP-02` (Unified memory and inference):** Confirmed relative to `DNC` (controller/RAM split) and `RAG` (frozen LLM + vector index). `Modern Hopfield` and `Hope` partially unify retrieval/update, leaving open whether *multi-hop compositional inference* works without token-space decoding.
- **`GAP-03` (Multi-timescale state evolution):** **Partially addressed in 2025 literature** by `Nested Learning / Hope` Continuum Memory Systems (CMS). Therefore, RE:Memorise claims **no broad novelty** for multi-timescale memory itself; instead, `RQ-03` (`E00.6`) tests whether multi-timescale evolution produces measurable continual-learning gains over matched single-rate baselines in **non-autoregressive synthetic worlds with contradictions (`E00.3`) and shifts (`E00.5`)**.
- **`GAP-04` (State plasticity):** Confirmed critical by `Dohare et al. (Nature, 2024)` and `Yang et al. (2026)` SLR. Maintaining adaptability *and* cross-session retention simultaneously remains unresolved.
- **`GAP-05` (Information sufficiency):** Grounded in `I-JEPA (2023)` and `PSRs (2001)`, yet unifying predictive sufficiency with continual online updates and contradiction detection (`RQ-06`) remains open.

---

## 2. Operational Mapping: Hypotheses ↔ Experiments ↔ RQs

| Hypothesis | Experiment | RQs Tested | Primary Control Baseline | Falsification Threshold Summary |
| :--- | :--- | :--- | :--- | :--- |
| **`H1`** | `E00.1` | `RQ-01`, `RQ-07` | `BL-01` (Stateless), `BL-02` (Recurrent) | Fails if cross-session accuracy collapses to `BL-01` after distractor gaps. |
| **`H2`** | `E00.2` | `RQ-02`, `RQ-07` | `BL-04` (Full/Bounded Replay) | Fails if sequential incorporation consistently requires full-history replay. |
| **`H3`** | `E00.6` | `RQ-03` | `BL-02` (Single-rate matched params) | Fails if multi-rate evolution shows zero measurable gain over matched single-rate control. |
| **`H4`** | `E00.4` | `RQ-04`, `RQ-07` | Single-pass readout vs. Token-scratchpad baseline | Fails if target multi-hop inference requires intermediate autoregressive token steps. |
| **`H5`** | `E00.3`, `E00.5` | `RQ-05`, `RQ-06` | `BL-02`, `BL-04` + EWC / CBP controls | Fails if retention gains destroy adaptation or adaptation destroys uncontradicted retention. |
| **`H6`** | `E00.1`, `E00.4`, `E00.5` | `RQ-01`, `RQ-04`, `RQ-06` | `BL-01`, `BL-05` (Offline JEPA/PSR) | Fails if generalization to incomplete/unseen queries $\le$ nonpersistent controls. |

---

## 3. Synthetic Domain Design Principles for `P01`

To avoid confounding results with language tokenization while fitting the `AMD Ryzen 7 5800H` CPU budget (`ADR-002`):
1. **Latent Relational World (`E00.1`, `E00.2`, `E00.3`, `E00.4`):** Deterministic synthetic entity-relation graphs where facts $(e_1, r, e_2)$ arrive incrementally across isolated sessions, uninformative distractor episodes intervene, contradictions $r'(e_1) \neq r(e_1)$ test selective revision, and held-out multi-hop queries $(e_1, r_1 \circ r_2, ?)$ test latent inference without token chains.
2. **Non-Stationary Shifting Dynamics (`E00.5`, `E00.6`):** Long streams ($500$–$2000+$ epochs/tasks) mixing fast local state variables, medium session-level bindings, and slowly shifting/invariant global generative laws (extending Dohare et al.'s slowly-changing regression motif with a multi-timescale retention component).

Exact fixture generators and frozen seed manifests will be implemented in `P01` only **after** `P00` Gate acceptance.
