---
title: Evaluation Metrics Framework
tags:
  - metrics
  - governance
  - phase/p00
---

# Evaluation Metrics Framework (`ADR-004`)

> [!warning] Prohibited Practice
> **Never invent a single composite score** that hides individual capability failures. Report every metric separately across `5` pilot seeds (`0–4`) and `10` confirmatory seeds (`5–14`) per `ADR-007`, `ADR-009`, and `[[ADR-010 Day 001 Owner Decision Record]]` (assigning `10` confirmatory seeds does not automatically guarantee statistical power).

- **Average Accuracy ($A_T$)** & **Predictive Accuracy**
- **Forgetting Measure ($F_T$)** & **Retention**
- **Plasticity Trajectory** (new-task error as stream $t \to \infty$)
- **Backward Transfer ($\text{BWT}$)** & **Forward Transfer ($\text{FWT}$)**
- **State Consistency** (embedding/readout stability across distractor steps)
- **State Efficiency** (bits/accuracy retained per KB of $(z_t, M_t)$)
- **Update Efficiency** (FLOPs & CPU ms per observation update)
- **Calibration** (`ECE`, `Brier`, contradiction surprise AUROC)
