# RE:Memorise — Research Questions Registry

> **Central Research Question (CRQ):** *Can we construct a neural computational system that continuously learns from observations, maintains persistent latent representations, and performs inference through the evolution of those representations, without depending on autoregressive token prediction as its primary computational mechanism?*

Each Research Question below has a dedicated deep-dive folder under [`Research Questions/`](../Research%20Questions/README.md) with theoretical analyses, literature mappings, experimental protocols, and open questions, plus a synchronized node in the Obsidian Vault (`01 - Research Questions/`).

---

## Supporting Research Questions (`RQ-01` – `RQ-08`)

| ID | Research Question | Core Problem Area | Linked Gaps | Linked Hypotheses | Linked Experiments | 200-Day Priority | Dedicated Folder |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **RQ-01** | **What constitutes a persistent latent state?** | Minimal state structure (single vector vs. field vs. slots), collapse prevention, sufficiency | GAP-01, GAP-05 | H1, H6 | E00.1, E00.4 | **Tier 1 (Core)** | [`RQ-01`](../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/README.md) |
| **RQ-02** | **How can new experiences modify an existing internal state?** | Continuous vs. event-triggered updates, surprise-gated plasticity, replay-free incorporation | GAP-01, GAP-04 | H2 | E00.2 | **Tier 1 (Core)** | [`RQ-02`](../Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/README.md) |
| **RQ-03** | **How can knowledge be consolidated across multiple timescales?** | Fast working state vs. episodic vs. slow semantic abstractions; frequency hierarchies | GAP-03 | H3 | E00.6 | **Tier 2 (Stretch)** | [`RQ-03`](../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/README.md) |
| **RQ-04** | **How can inference occur directly over latent representations?** | Iterative latent-space computation $H_\psi(z_t, M_t, q_t)$, attractor/energy settling | GAP-02, GAP-05 | H4, H6 | E00.4 | **Tier 1 (Core)** | [`RQ-04`](../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/README.md) |
| **RQ-05** | **How can a system preserve old knowledge while acquiring new knowledge?** | Stability-plasticity dilemma, catastrophic forgetting vs. loss of plasticity | GAP-04 | H5 | E00.5 | **Tier 1 (Core)** | [`RQ-05`](../Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/README.md) |
| **RQ-06** | **How can the system detect uncertainty, contradictions and outdated information?** | Probabilistic/hybrid states, discrepancy/surprise vs. conflict, belief revision | GAP-04, GAP-05 | H5, H6 | E00.3 | **Tier 2 (Stretch)** | [`RQ-06`](../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/README.md) |
| **RQ-07** | **Can persistent state evolution replace some functions currently handled through context reconstruction and retrieval?** | Parametric/latent state vs. RAG / external KV buffers / RMT segment carry | GAP-01, GAP-02 | H1, H2, H4 | E00.1–E00.4 | **Tier 3 (Synthesis)** | [`RQ-07`](../Research%20Questions/RQ-07%20-%20State%20Evolution%20vs%20Context%20Retrieval/README.md) |
| **RQ-08** | **What computational and representational trade-offs emerge compared with token-centric systems?** | Capacity per unit memory, FLOPs per update, inference compute, calibration | GAP-01–GAP-05 | H1–H6 | E00.1–E00.6 | **Tier 3 (Synthesis)** | [`RQ-08`](../Research%20Questions/RQ-08%20-%20Computational%20and%20Representational%20Trade-offs/README.md) |
| **RQ-09** | **How do state-level adaptation, memory-level consolidation, and structural learning separate and interact across timescales?** | Distinguishing fast state updates ($z_t$), intermediate episodic/semantic consolidation ($M_t$), and long-timescale capability change ($\theta, \phi, \psi$) | GAP-03, GAP-04 | H2, H3, H5 | E00.2, E00.5, E00.6 | **Tier 2/3 (Foundational)** | [`RQ-09`](../Research%20Questions/RQ-09%20-%20Three-Form%20Learning%20Separation/README.md) |

---

## P00 Central Organizing Question

Before committing to any neural architecture, P00 centers on one unifying foundational question:

> **P00 Central Question:** *What is the minimal persistent internal representation required for a system to retain, update and infer knowledge over an indefinite sequence of experiences?*

This breaks down into eight pre-architectural design sub-questions tracked across `RQ-01`..`RQ-06`:
1. Is a single latent state vector sufficient, or is a structured/indexed memory collection $M_t$ required? (`RQ-01`)
2. Should memory be distributed across multiple timescales? (`RQ-03`)
3. Should memory updates be continuous or event-triggered? (`RQ-02`)
4. Should state transitions be deterministic, probabilistic, or hybrid? (`RQ-01`, `RQ-06`)
5. How can uncertainty be represented inside latent state? (`RQ-06`)
6. How can the system distinguish genuinely new information from a contradiction or outdated fact? (`RQ-06`)
7. What prevents representation/state collapse or uncontrolled capacity saturation? (`RQ-01`, `RQ-05`)
8. How does the system determine which information must survive for future predictive sufficiency? (`RQ-01`, `RQ-04`)
