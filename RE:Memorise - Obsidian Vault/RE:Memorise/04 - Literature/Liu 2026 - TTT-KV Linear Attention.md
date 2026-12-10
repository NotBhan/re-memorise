---
title: Liu 2026 - TTT-KV Linear Attention
authors: Junchen Liu, Sven Elflein, Or Litany, Zan Gojcic, Ruilong Li
venue: ICML 2026 (arXiv)
year: 2026
identifier: arXiv:2602.21204 / PMLR 306
priority: secondary-core
area: Test-Time Training Theory
persistent_state: Equivalent linear-attention state
continual_updates: Reparameterized linear attn
latent_inference: Sequence layer
tags:
  - literature
  - neural-memory
status: audited-p00
linked_rqs:
  - "[[RQ-01 Persistent Latent State]]"
  - "[[RQ-02 Experience Incorporation]]"
---

# Test-Time Training with KV Binding Is Secretly Linear Attention (`arXiv:2602.21204`)

- **Links:** [arXiv:2602.21204](https://arxiv.org/abs/2602.21204) · [PMLR 306:76116–76135 (`liu26ae`)](https://proceedings.mlr.press/v306/liu26ae.html)
- **Verified Findings (`Full HTML Audited`):** Proves KV-binding TTT layers reduce mathematically to learned linear attention operators (`Theorems 5.1–5.3`), exposes gradient-ascent & $Q \leftrightarrow K$ anomalies, and identifies nonlinear kernel parameter updates + weight norm (`App I`) as the sole break points from linear equivalence (`RPT-019`).
- **RE:Memorise Relevance:** Raises the scientific bar: online weight/matrix updates must prove genuine continual persistence and revision beyond equivalent linear attention ([[E00.3 Contradiction and Retention]], [[E00.5 Distribution Shift Continual Learning]]).
