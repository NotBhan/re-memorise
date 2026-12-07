---
title: ADR-007 Pilot-Calibrated Thresholds
date: 2026-12-07
tags:
  - decision
  - metrics
  - phase/p00
status: accepted
---

# ADR-007: Pilot-Calibrated Non-Arbitrary Thresholding

- **Decision:** Prohibit arbitrary threshold constants for $\delta_{\text{persist}}$, $\epsilon_{\text{suff}}$, and falsification bounds. Derive all thresholds from a pre-registered **Pilot Calibration Split** (`seeds 0–4`) using baseline variance and MPME, then evaluate untouched on **Confirmatory Splits** (`seeds 5–14`).
- **Rationale:** Prevents tuning thresholds against final evaluation outcomes (`docs/specifications/p00_metric_operationalization.md`).
