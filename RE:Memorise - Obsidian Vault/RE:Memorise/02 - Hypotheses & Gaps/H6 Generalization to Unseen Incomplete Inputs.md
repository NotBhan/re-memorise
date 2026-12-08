---
title: H6 Generalization to Unseen Incomplete Inputs
hyp_id: H6
status: untested
experiment:
  - "[[E00.1 Cross-Session Persistence]]"
  - "[[E00.4 Compressed Latent Inference]]"
  - "[[E00.5 Distribution Shift Continual Learning]]"
linked_rqs:
  - "[[RQ-01 Persistent Latent State]]"
  - "[[RQ-04 Direct Latent Inference]]"
  - "[[RQ-06 Uncertainty and Contradiction]]"
tags:
  - hypothesis
  - phase/p00
---

# H6 — Generalization to Incomplete or Unseen Observations

- **Claim:** Persistent state can support useful generalization to incomplete or previously unseen observations.
- **Falsification Condition:** Performance does not exceed relevant nonpersistent-state controls (`BL-01`, `BL-05`).
- **Tested In:** [[E00.1 Cross-Session Persistence]], [[E00.4 Compressed Latent Inference]], and **conditionally** [[E00.5 Distribution Shift Continual Learning]] (four-regime probe-fixture spec drafted in `docs/specifications/e00_5_h6_probe_fixture_spec.md` covering unseen combinations, structural vs. orthogonal novel primitives, incomplete cues, and distribution-shift separation under [[ADR-010 Day 001 Owner Decision Record]]; pending owner ratification). Under `ADR-010` Option B, the historical `[[RQ-06 Uncertainty and Contradiction]]` link token in frozen `HYPOTHESES.md` is not tested by [[E00.3 Contradiction and Retention]].
