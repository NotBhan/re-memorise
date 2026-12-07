---
title: Widrich & Ramsauer 2020 - Modern Hopfield Networks
authors: Michael Widrich, Hubert Ramsauer, Sepp Hochreiter, Günter Klambauer, et al.
venue: NeurIPS 2020 / ICLR 2021
year: 2020
identifier: arXiv:2008.02217
priority: priority
area: Associative Memory
persistent_state: Pattern matrix X
continual_updates: Offline training
latent_inference: Attractor energy settling
tags:
  - literature
  - associative-memory
status: audited-p00
linked_rqs:
  - "[[RQ-01 Persistent Latent State]]"
  - "[[RQ-04 Direct Latent Inference]]"
---

# Modern Hopfield Networks (`Widrich et al., NeurIPS 2020` & `Ramsauer et al., 2020/2021`)

- **Links:** [NeurIPS 2020 DeepRC](https://proceedings.neurips.cc/paper/2020/hash/da4902cb0bc38210839714ebdcf0efc3-Abstract.html) · [arXiv:2008.02217](https://arxiv.org/abs/2008.02217)
- **Update Rule:** $\xi^{\text{new}} = \mathbf{X}\,\text{softmax}(\beta \mathbf{X}^\top \xi)$.
- **Verified Findings:** Exponential pattern capacity, single-step retrieval, three fixed-point regimes (global, metastable, single pattern), and exact equivalence to Transformer attention; DeepRC solves massive immune repertoire MIL.
- **RE:Memorise Relevance:** Candidate non-autoregressive attractor settling mechanism for [[RQ-04 Direct Latent Inference]] & [[E00.4 Compressed Latent Inference]].
