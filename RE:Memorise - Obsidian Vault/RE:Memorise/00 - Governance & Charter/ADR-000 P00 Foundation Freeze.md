---
title: ADR-000 P00 Foundation Freeze
date: 2026-12-07
tags:
  - decision
  - governance
  - phase/p00
status: accepted
---

# ADR-000: Research-First Posture & P00 Code Freeze

- **Decision:** Keep `src/` and `tests/` intentionally empty of neural architectures during `P00`. Forbid model training or premature architecture selection prior to [[P00 Completion Gate]] sign-off.
- **Rationale:** Prevents defaulting to Transformers/LLMs or ad-hoc RNNs before establishing falsifiable criteria and controlled baselines (`RPT-008`).
