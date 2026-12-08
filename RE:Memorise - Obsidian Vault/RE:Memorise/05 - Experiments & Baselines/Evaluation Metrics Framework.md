---
title: Evaluation Metrics Framework
tags:
  - metrics
  - governance
  - phase/p00
---

# Evaluation Metrics Framework (`ADR-004`)

> [!warning] Prohibited Practice
> **Never invent a single composite score** that hides individual capability failures. Report every metric separately across $\ge 5$ pilot seeds (`0–4`) and $\ge 10$ confirmatory seeds (`5–14`) per `ADR-007` and `ADR-009` (note: `docs/specifications/p00_baseline_and_evaluation_spec.md` line 24 still carries legacy `>= 5` phrasing pending owner sign-off).

- **Average Accuracy ($A_T$)** & **Predictive Accuracy**
- **Forgetting Measure ($F_T$)** & **Retention**
- **Plasticity Trajectory** (new-task error as stream $t \to \infty$)
- **Backward Transfer ($\text{BWT}$)** & **Forward Transfer ($\text{FWT}$)**
- **State Consistency** (embedding/readout stability across distractor steps)
- **State Efficiency** (bits/accuracy retained per KB of $(z_t, M_t)$)
- **Update Efficiency** (FLOPs & CPU ms per observation update)
- **Calibration** (`ECE`, `Brier`, contradiction surprise AUROC)
