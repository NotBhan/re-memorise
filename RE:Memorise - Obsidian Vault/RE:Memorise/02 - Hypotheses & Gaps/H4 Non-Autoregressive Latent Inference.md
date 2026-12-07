---
title: H4 Non-Autoregressive Latent Inference
hyp_id: H4
status: untested
experiment: "[[E00.4 Compressed Latent Inference]]"
linked_rqs:
  - "[[RQ-04 Direct Latent Inference]]"
  - "[[RQ-07 State vs Context Retrieval]]"
tags:
  - hypothesis
  - phase/p00
---

# H4 — Iterative Latent Inference Without Stepwise Tokens

- **Claim:** Inference can be performed through iterative latent-state transformations without requiring autoregressive generation at every reasoning step.
- **Falsification Condition:** The system cannot perform target inference without relying on token-based intermediate reasoning.
- **Methodological Rule:** Boundary encoders and decoders are allowed; intermediate token reasoning is prohibited.
- **Tested In:** [[E00.4 Compressed Latent Inference]]
