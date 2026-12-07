---
title: Graves 2016 - Differentiable Neural Computer
authors: Alex Graves, Greg Wayne, et al.
venue: Nature
year: 2016
identifier: Nature-2016-DNC
priority: foundational
area: External Differentiable Memory
persistent_state: External RAM matrix
continual_updates: Episodic write heads
latent_inference: Controller read/write
tags:
  - literature
  - neural-memory
status: audited-p00
linked_rqs:
  - "[[RQ-07 State vs Context Retrieval]]"
---

# Hybrid Computing Using a Neural Network With Dynamic External Memory (Graves et al., *Nature*, 2016)

- **Core Contribution:** Pairs an RNN controller with an external differentiable RAM matrix ($N \times W$) supporting content addressing, dynamic allocation, and temporal linkage.
- **RE:Memorise Relevance:** Canonical external episodic memory baseline (`BL-03`) illustrating the controller/storage split targeted by [[GAP-02 Unified Memory and Inference]].
