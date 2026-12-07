# Specification — `P00` Scientific Foundation Master Plan

> **Phase:** `P00 — Scientific Foundation`  
> **Milestones:** `P00.0` (Intake & Evidence Recovery) → `P00.1`..`P00.6` (Work Packages) → `P00` Completion Gate  
> **Freeze Enforcement:** No neural network implementation in `src/` or training runs until all 12 Gate Criteria pass review.

---

## 1. Purpose of `P00`

`P00` prevents premature commitment to an architecture (e.g., assuming a Transformer with a vector store, or an ad-hoc GRU) before establishing:
1. What is already known and verified in continual learning, state-space computation, neural memory, associative attractors, and latent predictive learning.
2. Precise mathematical definitions of persistence, plasticity, stability, compositionality, predictive sufficiency, uncertainty, and retention.
3. Falsifiable hypotheses (`H1`–`H6`) paired with pre-registered synthetic experiments (`E00.1`–`E00.6`), matched control baselines, and unbundled metrics.
4. Realistic CPU-first compute bounds matching the local environment.

---

## 2. Work Package Decomposition & Deliverables

| Work Package | Scope & Analytical Question | Authoritative Docs | Formal Report |
| :--- | :--- | :--- | :--- |
| **`P00.0`** | Literature inventory, assumptions, compute bounds, provenance & ADR baseline | `LITERATURE_INDEX.md`, `DECISIONS.md`, `p00_compute_feasibility.md` | `RPT-000` |
| **`P00.1`** | Token-centric vs. state-centric paradigms; tripartite mechanism model | `docs/foundations/computational_paradigms.md` | `RPT-001` |
| **`P00.2`** | Learning, catastrophic forgetting, and loss-of-plasticity foundations | `docs/foundations/continual_learning.md` | `RPT-002` |
| **`P00.3`** | Mathematical state-evolution vocabulary, 5 properties, 6 distinctions, JEPA/PSR | `docs/foundations/latent_representations.md`, `predictive_learning.md` | `RPT-003` |
| **`P00.4`** | Neural memory, state dynamics, multi-timescale CMS, and associative memory | `neural_memory.md`, `state_dynamics.md`, `associative_memory.md` | `RPT-004` |
| **`P00.5`** | 10-column comparative architecture matrix & 3-way paper audits | `docs/literature/COMPARATIVE_MATRIX.md`, `papers/*` | `RPT-005` |
| **`P00.6`** | Gap validation (`GAP-01`..`GAP-05`), `H1`–`H6` operationalization, `E00` specs | `RESEARCH_GAPS.md`, `HYPOTHESES.md`, `p00_baseline_and_evaluation_spec.md` | `RPT-006` |

---

## 3. Core Methodological Constraints Carried Forward to `P01+`

1. **No Raw Language Datasets Initially:** Early synthetic probes (`E00.1`–`E00.6`) operate over controlled symbolic, relational, dynamical, and compositional synthetic worlds where exact ground truth, contradiction timing, and shift magnitudes are observable.
2. **Tripartite Isolation Before Unification (`ADR-003`):** Each prototype must first demonstrate persistence (`E00.1`), incremental incorporation (`E00.2`), and latent inference (`E00.4`) on separate controlled axes before unifying into multi-timescale continual systems (`E00.5`, `E00.6`).
3. **Boundary-Decoder Rule (`H4`):** Boundary observation encoders and readout heads are allowed, but intermediate reasoning steps must occur via latent transformations rather than autoregressive token generation.
4. **Full Reproducibility Metadata:** Every future experimental run must record deterministic seeds, config YAML/JSON, parameter count, compute FLOPs/wall-clock, environment hash, and raw JSON outputs.
