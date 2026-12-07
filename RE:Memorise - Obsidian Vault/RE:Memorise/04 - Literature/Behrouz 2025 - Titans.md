---
title: Behrouz 2025 - Titans
authors: Ali Behrouz, Peilin Zhong, Vahab Mirrokni
venue: NeurIPS 2025
year: 2025
identifier: arXiv:2501.00663
priority: read-first
area: Neural Memory & Test-Time Learning
persistent_state: Yes (test-time MLP memory)
continual_updates: Yes (within-stream surprise + decay)
latent_inference: Attention hybrids (MAC/MAG/MAL) or LMM
tags:
  - literature
  - neural-memory
  - priority
status: audited-p00
linked_rqs:
  - "[[RQ-01 Persistent Latent State]]"
  - "[[RQ-02 Experience Incorporation]]"
  - "[[RQ-05 Stability-Plasticity Balance]]"
---

# Titans: Learning to Memorize at Test Time (NeurIPS 2025)

- **Links:** [arXiv:2501.00663](https://arxiv.org/abs/2501.00663) · [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a4ca07aa108036f80cbb5b82285fd4b1-Abstract-Conference.html)
- **Core Update Equation:**
  $$\mathcal{M}_t = (1-\alpha_t)\mathcal{M}_{t-1} + S_t, \qquad S_t = \eta_t S_{t-1} - \theta_t \nabla \ell(\mathcal{M}_{t-1}; x_t)$$
- **Verified Results:** Outperforms Transformers & Mamba2/DeltaNet/TTT on language modeling, common-sense reasoning, genomics, and >2M token NIAH (`BABILong`). Table 4 shows removing weight decay ($\alpha_t$) or momentum ($S_t$) substantially degrades NIAH (`97.95` → `85.60`/`87.12`).
- **RE:Memorise Relevance:** `LMM` standalone is closest precedent to [[GAP-01 Persistent State Substrate]], yet `MAC`/`MAG`/`MAL` remain attention hybrids, and cross-session continual contradiction (`E00.3`) & plasticity loss (`E00.5`) remain untested.
