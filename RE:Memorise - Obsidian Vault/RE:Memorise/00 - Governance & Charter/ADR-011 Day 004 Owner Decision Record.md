---
title: ADR-011 Day 004 Owner Decision Record
date: 2026-12-11
tags:
  - decision
  - governance
  - phase/p00
status: accepted
---

# ADR-011: Day 004 Owner Decisions (`D1`–`D3` Fixture Ratification & Conditional `D6` `P01` Prep)

- **Decision (`2026-12-11`):**
  1. **`D1` (`E00.5 H6`, `Option 1A` + `Option 2A` + Pilot Calibration):** Ratify four separated probe regimes retaining `W_sig \ span(U_w)` (`1A`), `128` deterministic probes per checkpoint (`2A`), and pilot calibration of $\gamma_{\text{MPME}}^{H6}$ on `seeds 0-4` (`worlds 100-124`) alongside `Delta_1factor`, keeping `N_eff = N_seeds = 5` strictly for seed-level summaries (no fixed numeric $\gamma_{\text{MPME}}^{H6}$ in `P00`).
  2. **`D2` (`E00.3`, Shared `A_w` + Symbolic `N_nov` Pilot Sweep):** Replace `(a, b, c)` tags with shared world pool `A_w` (`|A_w| = 4`) across `E_A`, `E_B`, `E_C`; keep `N_nov` symbolic in `[8, 16]` with parameterized `P01` pilot sweep over `{8, 12, 16}` estimating empirical `tau_w` on `worlds 100-124` (pre-document selection rule, zero tuning on `worlds 125-149`, freeze prior to `Gate G1`).
  3. **`D3` (Six Hardened Schema Controls Ratified):** Ratify disjoint `0-99`/`100-124`/`125-149` worlds, `E00.1` codebook `<= 0.35`, `E00.2` decoy + `Edge-Swap`, `E00.4` `dst_entity_proj = 0`, `E00.5` `Fresh-Init Single-Task`, and `E00.6` orthogonal `56 x 56` `Q_mix`.
  4. **`D6` (Gate `#12` Verdict Applied After `9/9` Criterion `#9` Audit Pass):** Criterion `#9` passed all `9/9` consistency checks on `2026-12-11`; accordingly `P00 Gate #12` is **`ACCEPTED FOR P01 PREPARATION ONLY`** (pre-code `P01` architecture/interface spec authorized). **`Implementation Scope: FROZEN`** stays unconditionally in force (`0` `.py` files in `src/`, `tests/`, `experiments/`) until separate explicit owner authorization.
