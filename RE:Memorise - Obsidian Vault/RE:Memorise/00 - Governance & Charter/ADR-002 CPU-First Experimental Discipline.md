---
title: ADR-002 CPU-First Experimental Discipline
date: 2026-12-07
tags:
  - decision
  - governance
  - compute
status: accepted
---

# ADR-002: CPU-First Synthetic Experimental Discipline

- **Verified Hardware:** `AMD Ryzen 7 5800H` (8 cores / 16 threads, 14 GiB RAM, Linux, Python 3.14.10, no discrete NVIDIA GPU).
- **Decision:** All `P01`–`P03` evaluations (`E00.1`–`E00.6`) operate on compact synthetic non-linguistic environments ($10\text{K}$–$500\text{K}$ params) with deterministic multi-seed CPU execution.
