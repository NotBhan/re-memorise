---
title: Loss of Plasticity vs Catastrophic Forgetting
tags:
  - concept
  - continual-learning
  - phase/p00
---

# Loss of Plasticity vs. Catastrophic Forgetting

- **Catastrophic Forgetting (Stability failure):** New updates overwrite shared weights or warp representations, destroying prior performance ([[Yang 2026 - Continual Learning Systematic Review]], [[Kirkpatrick 2017 - Elastic Weight Consolidation]]).
- **Loss of Plasticity (Adaptation failure):** Extended continual backpropagation causes inactive/dead units and rank collapse, destroying the ability to learn *new* tasks ([[Dohare 2024 - Loss of Plasticity]]).

> [!warning] Dual Trap (`RQ-05`)
> Fixing forgetting via parameter stiffness (e.g., high-$\lambda$ EWC) accelerates plasticity loss; fixing plasticity via indiscriminate unit reinitialization (`CBP`) threatens rare retained memories. See [[E00.5 Distribution Shift Continual Learning]].
