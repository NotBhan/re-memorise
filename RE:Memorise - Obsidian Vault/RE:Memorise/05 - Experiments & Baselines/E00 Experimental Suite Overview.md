---
title: E00 Experimental Suite Overview
tags:
  - moc
  - experiment
  - phase/p00
status: owner-ratified-code-frozen
---

# E00 Pre-Registered Experimental Suite (`P00.6` → `P01+`)

> [!note] Phase & Code Posture (`ADR-011` Applied `2026-12-11`)
> Experiments below are **Owner-Ratified in Specification Form** (`ADR-011`), and `P00` Gate `#12` (`ACCEPTED FOR P01 PREPARATION ONLY`) unlocks pre-code architecture design only. Zero `.py` coding, training, or execution occurs until `Implementation Scope: FROZEN` is lifted by separate owner authorization.

## Live Experiment Tracker
![[Experiments & Protocols.base]]

## Suite
- [[E00.1 Cross-Session Persistence]] (`H1`, `H6`, `RQ-01`)
- [[E00.2 Sequential Observation Incorporation]] (`H2`, `RQ-02`)
- [[E00.3 Contradiction and Retention]] (`H5`, `RQ-06`, `ADR-010` Option B)
- [[E00.4 Compressed Latent Inference]] (`H4`, `H6`, `RQ-04`)
- [[E00.5 Distribution Shift Continual Learning]] (`H5`, `H6` Conditional per [[ADR-010 Day 001 Owner Decision Record]], `RQ-05`)
- [[E00.6 Multi-Timescale State Evolution]] (`H3`, `RQ-03`)

See [[Baseline Families Control Matrix]], [[Evaluation Metrics Framework]], `docs/specifications/p00_synthetic_task_schemas.md` (`E00.1`–`E00.6` deterministic I/O schemas), and `RPT-013` (Day 001 H1–H6 five-property audit & baseline reconciliation).
