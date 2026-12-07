# `RQ-01` — What Constitutes a Persistent Latent State?

- **Tier:** **Tier 1 (Core 200-Day Deliverable)**
- **Linked Hypotheses:** `H1` (*Cross-session retention*), `H6` (*Generalization to incomplete/unseen queries*)
- **Linked Gaps:** `GAP-01`, `GAP-05`
- **Linked Experiment:** `E00.1` (*Persistence across independent processing sessions*)
- **Status:** `P00` Literature & Protocol Drafted

## Core Problem Statement
Does a single evolving vector $z_t \in \mathbb{R}^d$ suffice as persistent internal state across independent episodes, or is a structured / multi-component collection $M_t = \{m_t^{(1)}, \dots, m_t^{(k)}\}$ required to avoid interference, capacity collapse, and silent overwriting?

## Child Documents
1. [`state_representation_taxonomy.md`](state_representation_taxonomy.md) — Vector vs. fast-weight matrix vs. attractor slots vs. field topologies.
2. [`literature_evidence.md`](literature_evidence.md) — Grounding from Mamba, RMT, Titans, I-JEPA, PSRs, and Modern Hopfield.
3. [`E00_1_persistence_protocol.md`](E00_1_persistence_protocol.md) — Pre-registered experimental design for `E00.1`.
4. [`open_questions.md`](open_questions.md) — Unresolved issues around collapse and minimal sufficient dimension.
