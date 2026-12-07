---
title: Behrouz 2025 - Nested Learning & Hope
authors: Ali Behrouz, Meisam Razaviyayn, Peilin Zhong, Vahab Mirrokni
venue: NeurIPS 2025
year: 2025
identifier: arXiv:2512.24695
priority: read-first
area: Multi-Timescale Optimization & Memory
persistent_state: Yes (multi-rate CMS)
continual_updates: Yes (self-modifying nested updates)
latent_inference: Tested in AR LM
tags:
  - literature
  - multi-timescale
  - priority
status: audited-p00
linked_rqs:
  - "[[RQ-03 Multi-Timescale Consolidation]]"
  - "[[RQ-02 Experience Incorporation]]"
---

# Nested Learning: The Illusion of Deep Learning Architectures (NeurIPS 2025)

- **Links:** [arXiv:2512.24695](https://arxiv.org/abs/2512.24695) · [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/4309616aaed8e848009bc4a7ef73b493-Abstract-Conference.html)
- **Core Ideas:** Reframes model + optimizer as multi-level nested optimization; proves momentum/Adam act as associative gradient memories; introduces **Continuum Memory System (CMS)** & self-modifying **Hope** module.
- **Verified Results:** `HOPE` outperforms `Transformer++`, `RetNet`, `DeltaNet`, `TTT`, `Samba`, and `Titans (LMM)` on 760M/1.3B LM and zero-shot reasoning averages.
- **RE:Memorise Caveat:** Directly informs [[GAP-03 Multi-Timescale State Evolution]] and [[RQ-03 Multi-Timescale Consolidation]] (we claim no broad novelty for multi-timescale memory itself; we test its non-autoregressive continual behavior in [[E00.6 Multi-Timescale State Evolution]]).
