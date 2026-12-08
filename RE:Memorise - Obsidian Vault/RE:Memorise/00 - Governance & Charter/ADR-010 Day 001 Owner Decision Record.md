---
title: ADR-010 Day 001 Owner Decision Record
date: 2026-12-08
tags:
  - decision
  - governance
  - phase/p00
status: accepted
---

# ADR-010: Day 001 Owner Decisions (`Option B`, Seed Alignment, Symbolic `N_nov`, `E00.5` Preconditions)

- **Decision:**
  1. **`H6` ↔ `E00.3` (`Option B`):** [[E00.3 Contradiction and Retention]] tests [[H5 Retention-Adaptation Balance]] (`RQ-06`, `RQ-05`) only; `N_nov` is a negative contrast class for `AUROC_contra`, not [[H6 Generalization to Unseen Incomplete Inputs]]. Frozen `HYPOTHESES.md` remains unedited pending separate authorization.
  2. **Seed Wording Alignment:** Align specification text to `5` pilot seeds (`0–4`: debugging, calibration, validation) and `10` confirmatory seeds (`5–14`: frozen evaluation), without altering [[ADR-009 Charter & Calibration Freeze]] or assuming automatic statistical power.
  3. **`N_nov` Deferred:** Kept symbolic (`[PENDING OWNER FIXTURE DECISION]`) with zero approved numeric default.
  4. **`E00.5` Preconditions for `H6`:** [[E00.5 Distribution Shift Continual Learning]] stays `Conditional` for `H6` until unseen/incomplete cue probes, nonpersistent `BL-01`/`BL-05` controls, zero probe adaptation exposure, and isolated `ADR-004` telemetry tags are explicitly ratified.
  5. **Gate Posture:** [[P00 Completion Gate]] stays **UNACCEPTED** (`Implementation Scope: FROZEN`, `P01` locked).
