---
title: Littman 2001 - Predictive State Representations
authors: Michael L. Littman, Richard S. Sutton, Satinder Singh
venue: NeurIPS 2001
year: 2001
identifier: NeurIPS-2001-PSR
priority: foundational
area: Predictive State Representations
persistent_state: Vector of core tests
continual_updates: Trajectory estimation
latent_inference: Predictive test rollout
tags:
  - literature
  - predictive-learning
status: audited-p00
linked_rqs:
  - "[[RQ-01 Persistent Latent State]]"
  - "[[RQ-04 Direct Latent Inference]]"
---

# Predictive Representations of State (Littman, Sutton, & Singh, NeurIPS 2001)

- **Core Contribution:** Defines dynamical system state as a vector of action-conditional predictions of future observations (*tests*) rather than hidden unobservable POMDP labels; proves finite POMDPs admit linear PSRs with $\le$ POMDP state dimensionality.
- **RE:Memorise Relevance:** Formal grounding for Property 5 (**Predictive Sufficiency**, [[Mathematical Formulation]]) and `BL-05` control.
