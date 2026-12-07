---
title: Baseline Families Control Matrix
tags:
  - experiment
  - baselines
  - phase/p00
---

# Baseline Families Control Matrix

| Baseline | Type | Purpose | Parity Controls |
| :--- | :--- | :--- | :--- |
| **`BL-01`** | Stateless Feed-Forward | Cross-session zero-state floor | Params, data, compute |
| **`BL-02`** | Recurrent Hidden State (`GRU`/`SSM`) | Sequence state without continual adaptation | Params, state bytes |
| **`BL-03`** | External Episodic KV Store (`DNC`-like) | Raw slot lookup vs. unified latent state | State byte footprint |
| **`BL-04`** | Replay-Based Learner (`+ EWC / CBP`) | History replay oracle & byte-capped replay | Buffer byte cap, compute |
| **`BL-05`** | Offline Latent Prediction (`JEPA/PSR`) | Non-continual latent pred control | Params, predictor depth |
