---
title: DeepSeek & GLM 2025-2026 - Sparse MoE Baselines
authors: DeepSeek-AI; Zhipu AI
venue: arXiv / Official Releases
year: 2026
identifier: arXiv:2512.02556 / 2606.19348 / 2508.06471
priority: reference-control
area: MoE & Sparse Attention LLMs
persistent_state: Ephemeral KV cache only
continual_updates: None at inference
latent_inference: Autoregressive token decoding
tags:
  - literature
  - token-centric-control
status: audited-p00
linked_rqs:
  - "[[RQ-07 State vs Context Retrieval]]"
  - "[[RQ-08 Computational Trade-offs]]"
---

# Frontier MoE & Sparse Attention (`GLM-4.5/4.6`, `DeepSeek-V3.2/V4`)

- **Links:** [GLM-4.5 `2508.06471`](https://arxiv.org/abs/2508.06471) · [DeepSeek-V3.2 `2512.02556`](https://arxiv.org/abs/2512.02556) · [DeepSeek-V4 `2606.19348`](https://arxiv.org/abs/2606.19348) · [DeepSeek-R1 *Nature* 2025 `10.1038/s41586-025-09422-z`](https://arxiv.org/abs/2501.12948)
- **Verified Architecture Distinctions:** `GLM-4.5` (`355B/32B`, `128K`) and `GLM-4.6` (`355B` MoE backbone / `~357B` HF safetensors, `200K`) use MoE + hybrid reasoning modes; `DeepSeek-V3.2` uses `DSA`; `DeepSeek-V4` uses `CSA` + `HCA` (`1M` context). All remain frozen token-centric autoregressive decoders without cross-session continual memory.
