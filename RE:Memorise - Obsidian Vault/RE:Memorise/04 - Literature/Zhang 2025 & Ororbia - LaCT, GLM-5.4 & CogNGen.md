---
title: Zhang 2025 & Ororbia - LaCT, GLM-5.4 & CogNGen
authors: Tianyuan Zhang et al.; Zhipu AI; Alexander Ororbia & M. Alex Kelly
venue: arXiv / Official Releases
year: 2026
identifier: arXiv:2505.23884 / arXiv:2204.00619 / RPT-012
priority: secondary-core
area: Looped Depth, Chunk TTT & Cognitive Memory
persistent_state: Session-only (LaCT) / None (GLM-5.4) / Multi-store (CogNGen)
continual_updates: Chunk fast weights (LaCT) / Local NGC (CogNGen)
latent_inference: VSA + NGC (CogNGen) / AR tokens (GLM-5.4)
tags:
  - literature
  - neural-memory
status: audited-p00
linked_rqs:
  - "[[RQ-01 Persistent Latent State]]"
  - "[[RQ-02 Experience Incorporation]]"
  - "[[RQ-04 Direct Latent Inference]]"
---

# Deep Research Additions (`GLM-5.4`, `LaCT`, `CogNGen`)

- **`GLM-5.4` (Zhipu AI, Nov 2026, *Provisional, Vendor Docs Only*):** Vendor releases describe looping a 28-layer block twice from a ~750B base (`1M` context); architecture details remain provisional pending a primary technical paper. Strictly intra-prompt depth refinement; zero cross-session memory.
- **`LaCT` (`Zhang et al., 2025`, `arXiv:2505.23884`, `Full HTML + Eqns Audited`):** Large-chunk (`2K–1M` tokens) test-time fast-weight training of bias-free SwiGLU MLPs up to `12d^2` per block (~40% of parameters) using 5-step Newton-Schulz `Muon` + `L2-Normalize`; applies shifted chunk masking (`App B.2`) and discards fast weights across independent sessions (`RPT-019`).
- **`CogNGen` (`Ororbia & Kelly`, `arXiv:2204.00619`, `Full PDF + Eqns Audited`):** Decoupled predictive-coding (`NGC` Eq. 18) + self-recurrent slot buffers (`2x100`) + dual MINERVA 2 stores (`short-term cleared per episode`, `long-term <= 10^6`) solving `Mem` mazes (`98.5%` success vs `BeBold 48.0%`) on CPU-scale MLPs (`ADR-002`, `RPT-019`).
