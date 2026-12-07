---
title: Lopez-Paz, Buzzega & Zenke - GEM, DER++, SI
authors: David Lopez-Paz, Pietro Buzzega, Friedemann Zenke, et al.
venue: NeurIPS 2017 / ICML 2017 / NeurIPS 2020
year: 2020
identifier: arXiv:1706.08840 / 2004.07211 / 1703.04200
priority: secondary-core
area: Continual Learning Baselines
persistent_state: Consolidated weights / replay buffer
continual_updates: Constrained / distilled / regularized
latent_inference: Standard forward pass
tags:
  - literature
  - continual-learning
status: audited-p00
linked_rqs:
  - "[[RQ-05 Stability-Plasticity Balance]]"
---

# Secondary Continual Learning Baselines (`GEM`, `DER++`, `Synaptic Intelligence`)

- **`GEM` (`arXiv:1706.08840`, NeurIPS 2017):** Defines `BWT`/`FWT` metrics and multi-constraint QP gradient projection using episodic replay.
- **`DER++` (`arXiv:2004.07211`, NeurIPS 2020):** Combines rehearsal with past-logit distillation for task-free General Continual Learning (`BL-04` control).
- **`Synaptic Intelligence` (`arXiv:1703.04200`, ICML 2017):** Online path-integral synaptic stiffness without task-boundary Fisher passes; risks late-stream plasticity loss (`E00.5`).
