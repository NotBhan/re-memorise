---
title: Baseline Families Control Matrix
tags:
  - experiment
  - baselines
  - phase/p00
---

# Baseline Families Control Matrix

| Baseline | Type | Purpose | Verified `100K +/- 1%` Operational Spec & Memory Byte Parity Controls (`RPT-020`) |
| :--- | :--- | :--- | :--- |
| **`BL-01`** | Stateless Feed-Forward (`128->187^3->24`) | Cross-session zero-state floor | `100,069` params (`+0.07%`), `0 B` persistent state, `200,488` fwd FLOPs, `0` update FLOPs |
| **`BL-02a/b/c/d`** | `GRU` (`h=64/96/128`), `Mamba-CPU` (`NoConv` / `Conv4`), `DeltaNet`, `TTT-KV` | Recurrent & linear-attn controls without long-term consolidation | `99,565`..`100,039` params (`-0.43%`..`+0.04%`), `256 B`..`16 KB` (counting Mamba `192f` conv ring buffer under `Conv4`) |
| **`BL-03a/b`** | `DNC` / External KV (`KV-NoLink`, `Full-DNC`) & `Engram` (`512x32` static LUT) | Explicit external slot storage & static hash negative control | `DNC`/`KV`: `100,099` params (`+0.10%`), `256 B`..`16 KB` (`N^2+32N` for `Full-DNC`); `Engram`: `99,947` params (`-0.05%`), `0 B` online |
| **`BL-04`** | `ER`, `DER++`, `A-GEM`, `EWC`, `SI`, `CBP` on shared trunk (`100,111` params) | Replay & continual-learning comparators under unified joint byte accounting | Infeasible at `0.25/1 KB` (`head=408f`); `ER`/`DER++`/`A-GEM head-only`/`CBP` at `4 KB` (`A-GEM adp+head`/`EWC`/`SI` at `16 KB`, + uncapped oracle) |
| **`BL-05` / `UT`** | Non-continual `JEPA` / `PSR` & `Universal Transformer` (`4x107`, `K_iter=1..8`) | Offline latent prediction & depth-only multi-pass control | `JEPA`: `100,019` params (`+0.02%`), `0 B` online; `UT`: `99,320` params (`-0.68%`), `0 B` cross-session, `0.78M`..`6.02M` fwd FLOPs |

> [!note] Operational Spec Synchronized (`RPT-020`)
> Exact integer layer widths, unified joint mutable-byte packing formulas (Charter Part II §7 / `ADR-003`), and analytical `2*MAC` FLOP totals are fixed in `docs/specifications/p00_baseline_operational_parity_spec.md` and `RPT-020`. No neural modules exist in `src/` yet (`Implementation Scope: FROZEN`). Also note `Hope-CMS` (`d_cms=182`, `99,952` params `-0.05%`, `280.15 KB` band weights) used in [[E00.6 Multi-Timescale State Evolution]].
