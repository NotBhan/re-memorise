---
title: 2026-12-10 - Day 003 - Baseline Equation Audits and Operational Parity Spec
date: 2026-12-10
day_number: 3
phase: P00-Foundation
tags:
  - journal
  - daily-log
  - phase/p00
  - literature-audit
  - parity-spec
---

# 2026-12-10: Day 003 of 200 (Working Day 4: Baseline Equation Audits & Operational Parity Spec)

## Focus & Governance Posture
- Active Work: Day 4 Path A under `HOLD` -- close **Criterion `#4`** (upgrade secondary/baseline papers from `Partial` / `Abstract Only` to primary equation & control audits) and **Criterion `#8`** (`100K +/- 1%` operational baseline parity specification with `ADR-005` mutable-byte packing and `2*MAC` FLOP equations), without auto-accepting Gate `#12`, unlocking `P01`, or writing `.py` files.
- Gate Posture: [[P00 Completion Gate]] (`10 / 12` closed/spec-verified: `#1..#8, #10, #11`; `#9` `Partial / Unratified` on `D1`..`D3`; `#12` **`UNACCEPTED / HOLD` Recommended**); `P01` **LOCKED**; `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`).

## Completed Today
- **`[LITERATURE | RPT-019]` Primary-Source Equation Audits & Erratum Repair:**
  - Verified full HTML/PDF equations and experimental controls across `18` papers (`I-JEPA`, `RMT`, `Modern Hopfield`, `PSR`, `Ba Fast Weights`, `DNC`, `EWC`, `A-GEM`, `DeltaNet`, `Predictive Coding`, `Engram`, `TTT-KV`, `Universal Transformers`, `GEM`, `DER++`, `SI`, `LaCT`, `CogNGen`, plus `DeepSeek-V3.2`/`V4` abstracts).
  - Promoted **`LaCT`** (`2505.23884v1`) and **`CogNGen`** (`2204.00619`) from `Abstract Only` to `Full Text + Eqns` (`Evidence Level: 2. Mechanistic Evidence`, preserving `0 Direct Validation` in `P00`).
  - Repaired verified bibliography erratum: `PMLR 306` record for `TTT-KV Binding Is Secretly Linear Attention` (`pp. 76116-76135`) is **`liu26ae.html`** (replacing `liu26ai.html`, which points to *BRIDGE*) across `VERIFIED_LITERATURE_LEDGER.md`, `references.bib`, `ttt_kv_linear_attention_2026.md`, and [[Liu 2026 - TTT-KV Linear Attention]].
  - Authored `9` new standalone paper audits (`psr_2001`, `fast_weights_2016`, `dnc_2016`, `ewc_2017`, `gem_2017`, `derpp_2020`, `synaptic_intelligence_2017`, `lact_2025`, `cogngen_2022`), upgraded `9` existing paper notes + `LITERATURE_INDEX.md` + `VERIFIED_LITERATURE_LEDGER.md` + `COMPARATIVE_MATRIX.md` + `ARCHITECTURE_CLASSIFICATION.md` + Obsidian notes, and published `RPT-019` (`22 Full+Eqns, 2 PDF/SI Core Eqs [PSR, DNC], 4 Ref Partial, 0 Abstract Only, 1 GLM-5.4 Provisional`).
- **`[SPEC & PARITY | RPT-020]` Operational Baseline Parity Specification (`100K +/- 1%`):**
  - Published `docs/specifications/p00_baseline_operational_parity_spec.md` and `RPT-020` verifying integer layer dimensions, `ADR-005` joint mutable-byte packing (`0.25 / 1 / 4 / 16 KB`), and exact per-step forward/update `2*MAC` FLOP formulas across `BL-01`..`BL-05`, `Engram`, `TTT-KV`, `Universal Transformer` (`K_iter in {1,2,4,8}`), and `Hope-CMS` (`C=(1,10,50)` vs `(1,1,1)`), all within **`[-0.68%, +0.11%]`** of `P_target = 100,000` (zero `.py` files written).
  - Documented two validity catches from structural checks: (1) `Mamba-CPU` `d_conv=4` adds `192f (768 B)` to `ADR-005` mutable state (defaulting `BL-02b` to vector-step `d_conv=1` `NoConv` across `0.25..16 KB`, with `Conv4` `N in {1,13,61}` as short-window ablation); and (2) under joint `ADR-005` accounting (`theta_adapt + buffers`), `BL-04` (`ER`, `DER++`, `A-GEM`, `EWC`, `SI`) is infeasible inside `0.25/1 KB` on the `100K` trunk (`head=408f`), with `EWC`/`SI` entering only at `16 KB` (`4,896 B` / `6,528 B`) and `CBP` (`2,848 B`) at `4 KB`.
  - Updated [[Baseline Families Control Matrix]], [[P00 Completion Gate]], `RPT-008`, `RPT-018` (`D4`/`D5` Option A closed in spec form), `docs/RESEARCH_STATUS.md`, and [[Welcome]].

## Remaining Critical Owner Decisions (`D1`..`D3`, `D6`)
1. **`D1` (`RPT-014` `E00.5 H6`):** Four probe regimes, `128` vs `96` probes/ckpt, and $\gamma_{\text{MPME}}^{H6} \in \{0.25, 0.35, 0.50\}$ + `Delta_1factor`.
2. **`D2` (`RPT-015` `E00.3`):** Shared `A_w` vs `(a,b,c)` attribute pool and exact `N_nov` (or keep symbolic pending pilot `worlds 100-124`).
3. **`D3` (Gate `#9` Draft Controls):** Six hardened schema controls in `p00_synthetic_task_schemas.md`.
4. **`D6` (Gate `#12` Verdict):** Owner vote to hold or accept `P00` Exit Gate `G0` (`P01` remains locked and `Implementation Scope: FROZEN` until separately authorized).
