---
title: H2 Sequential Update Without Replay
hyp_id: H2
status: untested
experiment: "[[E00.2 Sequential Observation Incorporation]]"
linked_rqs:
  - "[[RQ-02 Experience Incorporation]]"
  - "[[RQ-07 State vs Context Retrieval]]"
tags:
  - hypothesis
  - phase/p00
---

# H2 — Sequential Observation Incorporation Without Full Replay

- **Claim:** State transitions can incorporate new observations without replaying the complete historical sequence.
- **Falsification Condition:** Successful updates consistently require full-history reconstruction (`BL-04 Oracle`).
- **Tested In:** [[E00.2 Sequential Observation Incorporation]]
