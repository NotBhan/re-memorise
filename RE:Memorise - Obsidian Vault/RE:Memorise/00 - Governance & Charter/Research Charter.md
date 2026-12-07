---
title: Research Charter
date: 2026-12-07
tags:
  - governance
  - charter
  - phase/p00
status: draft-for-freeze
---

# Research Charter (`RE:Memorise`)

> [!important] Foundational Boundary
> RE:Memorise is **not** initially a project to build a better memory module for an LLM. It investigates whether an intelligent computational system can learn, remember, and infer through continuously evolving internal states—without assuming Transformers, autoregressive decoders, RAG pipelines, or natural-language tokens must form the foundation.

## Problem Diagnosis
1. Inference-time observations are not persistently integrated into standard LLM representations.
2. Long-term context relies on external storage, retrieval, or repeated prompt reconstruction.
3. Continual updates cause catastrophic forgetting, representation drift, and loss of plasticity.
4. Autoregressive next-token objectives optimize surface likelihood rather than persistent state evolution.
5. Working representations are recomputed per prompt rather than maintained as evolving state.

## Scope & Exclusions
- **In Scope:** Continual/online learning, latent representation learning, recurrent & state-space computation, predictive representation learning (`JEPA`/`PSRs`), associative & Hopfield memory, hierarchical multi-timescale memory, non-autoregressive inference, plasticity & stability.
- **Out of Scope Initially:** Conversational assistant, RAG/vector DB product, LLM fine-tuning as main contribution, token-generation quality optimization, biological equivalence claims.

## Success Criteria
1. Cross-session persistent state ([[E00.1 Cross-Session Persistence]])
2. Measurable incorporation of new observations ([[E00.2 Sequential Observation Incorporation]])
3. Retention under distribution shifts & contradictions ([[E00.3 Contradiction and Retention]], [[E00.5 Distribution Shift Continual Learning]])
4. Inference from accumulated compressed state ([[E00.4 Compressed Latent Inference]])
5. Generalization beyond memorized examples ([[H6 Generalization to Unseen Incomplete Inputs]])
6. Reproducible trade-offs/advantages against matched controls ([[Baseline Families Control Matrix]])

> [!note] Repository Counterpart
> Formal file: `docs/CHARTER.md`
