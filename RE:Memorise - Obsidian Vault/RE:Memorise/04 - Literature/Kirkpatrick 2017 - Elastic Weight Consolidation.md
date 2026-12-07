---
title: Kirkpatrick 2017 - Elastic Weight Consolidation
authors: James Kirkpatrick, Razvan Pascanu, Neil Rabinowitz, et al.
venue: PNAS
year: 2017
identifier: 10.1073/pnas.1611835114
priority: foundational
area: Continual Learning Regularization
persistent_state: Parameter anchors
continual_updates: Fisher-penalized SGD
latent_inference: Standard forward pass
tags:
  - literature
  - continual-learning
status: audited-p00
linked_rqs:
  - "[[RQ-05 Stability-Plasticity Balance]]"
---

# Overcoming Catastrophic Forgetting in Neural Networks (Kirkpatrick et al., PNAS 2017)

- **Equation:** $\mathcal{L}(\theta) = \mathcal{L}_B(\theta) + \sum_i \frac{\lambda}{2} F_i (\theta_i - \theta^*_{A,i})^2$.
- **RE:Memorise Relevance:** Canonical regularization control for [[E00.5 Distribution Shift Continual Learning]], demonstrating how preserving stability via parameter stiffness induces plasticity loss when tasks accumulate ([[Loss of Plasticity vs Catastrophic Forgetting]]).
