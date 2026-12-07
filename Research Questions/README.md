# Research Questions Workspace (`CRQ` & `RQ-01` – `RQ-08`)

> **200-Day Objective:** Rigorously investigate and empirically cover **≥ 4 of 8 Research Questions** (`≥ 50%`) between `2026-12-07` (`Day 000`) and `2027-06-25` (`Day 200`).  
> Each Research Question maintains its own folder containing theoretical notes, verified literature mappings, pre-registered `E00` experiment designs, and open unresolved sub-questions.

---

## Dependency Graph & Priority Tiers (`ADR-005`)

```text
                        ┌───────────────────────────────────────┐
                        │  CRQ: Non-Autoregressive Persistent   │
                        │    Latent-State Computation           │
                        └───────────────────┬───────────────────┘
                                            │
         ┌──────────────────────────────────┼──────────────────────────────────┐
         ▼                                  ▼                                  ▼
   [RQ-01: Persistent State] ──► [RQ-02: State Modification] ──► [RQ-05: Stability-Plasticity]
         │                                  │                                  │
         ▼                                  ▼                                  ▼
   [RQ-04: Latent Inference]       [RQ-03: Multi-Timescale]       [RQ-06: Uncertainty/Contradiction]
         │                                  │                                  │
         └──────────────────────────────────┴──────────────────────────────────┘
                                            │
                         ┌──────────────────┴──────────────────┐
                         ▼                                     ▼
               [RQ-07: State vs. Retrieval]       [RQ-08: Compute/Rep Trade-offs]
```

| Folder | Tier | Target Coverage by Day 200 | Current Phase Status |
| :--- | :---: | :--- | :--- |
| [`CRQ - Persistent Non-Autoregressive Computation/`](CRQ%20-%20Persistent%20Non-Autoregressive%20Computation/README.md) | Umbrella | Synthesized continuously via RQs | `P00` Formulated |
| [`RQ-01 - Persistent Latent State/`](RQ-01%20-%20Persistent%20Latent%20State/README.md) | **Tier 1 (Core)** | Full Theory + `E00.1` Multi-Seed Verdict | `P00` Literature & Protocol Drafted |
| [`RQ-02 - Experience Incorporation and State Modification/`](RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/README.md) | **Tier 1 (Core)** | Full Theory + `E00.2` Multi-Seed Verdict | `P00` Literature & Protocol Drafted |
| [`RQ-03 - Multi-Timescale Knowledge Consolidation/`](RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/README.md) | **Tier 2 (Stretch)** | Theory + `E00.6` Initial Controlled Probe | `P00` Literature & Protocol Drafted |
| [`RQ-04 - Direct Latent-Space Inference/`](RQ-04%20-%20Direct%20Latent-Space%20Inference/README.md) | **Tier 1 (Core)** | Full Theory + `E00.4` Multi-Seed Verdict | `P00` Literature & Protocol Drafted |
| [`RQ-05 - Stability-Plasticity and Knowledge Preservation/`](RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/README.md) | **Tier 1 (Core)** | Full Theory + `E00.5` Multi-Seed Verdict | `P00` Literature & Protocol Drafted |
| [`RQ-06 - Uncertainty Contradiction and Staleness Detection/`](RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/README.md) | **Tier 2 (Stretch)** | Theory + `E00.3` Initial Controlled Probe | `P00` Literature & Protocol Drafted |
| [`RQ-07 - State Evolution vs Context Retrieval/`](RQ-07%20-%20State%20Evolution%20vs%20Context%20Retrieval/README.md) | **Tier 3 (Synthesis)** | Literature + Baseline Comparison (`BL-03`, `BL-04`) | `P00` Framing Established |
| [`RQ-08 - Computational and Representational Trade-offs/`](RQ-08%20-%20Computational%20and%20Representational%20Trade-offs/README.md) | **Tier 3 (Synthesis)** | Cross-Experiment Telemetry Ledger | `P00` Metrics Defined |
| [`RQ-09 - Three-Form Learning Separation/`](RQ-09%20-%20Three-Form%20Learning%20Separation/README.md) | **Tier 2 / Foundational (`ADR-006`)** | Formal Distinction + Overlap Analysis | `P00` Formulated |
