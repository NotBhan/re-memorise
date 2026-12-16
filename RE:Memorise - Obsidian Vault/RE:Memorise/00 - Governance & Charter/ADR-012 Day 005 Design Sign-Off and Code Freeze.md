---
title: ADR-012 Day 005 Design Sign-Off and Code Freeze
date: 2026-12-12
tags:
  - decision
  - governance
  - phase/p01
status: accepted
errata_v1_2_1_status: accepted-supersedes-v1_2
date_v1_2_1_approved: 2026-12-16
---

# ADR-012: P01 v1.2 Design Sign-Off and Continued Code Freeze (Option B)

- **Original Decision (`2026-12-12`, Day 005 / Working Session Day 6, `Option B`):** **`P01 v1.2: ACCEPTED AS FROZEN ENGINEERING SPECIFICATION.`** Disposition: **`DESIGN READY WITH EXPLICIT LIMITATIONS`**. **`Implementation Scope: FROZEN`**. Committed snapshot `f7966fb` (`docs/specifications/p01_software_architecture_and_interface_spec.md`) remains preserved as the historical `v1.2` acceptance baseline covering interface contracts, `REM_SEED_V1`, `REMST01` serialization and persistent-state accounting, `E00.1` to `E00.6` schemas, `BL-01` to `BL-05` plus `Hope-CMS` integration, `Gate G1` test/manifest design, and unmeasured CPU feasibility limits (`W = 1` default).
- **Explicit Limitations (Not Established):** Does not establish implementation correctness, runtime feasibility, empirical validity of `H1` to `H6`, `Gate G1` execution readiness, successful baseline parity, successful experimental execution, actual memory-budget compliance under execution, or actual CPU/RSS feasibility. All runtime benchmarks remain **`UNMEASURED`**.
- **Prohibited Until Separate Explicit ADR:** `P01` harness implementation, synthetic generator implementation, `BL-01` to `BL-05` implementation, `Gate G1` execution, experimental training or sweeps, and `P02+` implementation (`0` `.py` files authorized in `src/`, `tests/`, `experiments/`). Neither [[ADR-011 Day 004 Owner Decision Record]] nor this note grants implementation permission.
- **Post-Sign-Off Errata Reconciliation (`2026-12-12`):**
  - *Subsequent Discovery:* Post-sign-off inconsistency audit identified four internal defects inside `P01 v1.2` (`f7966fb`): `§2.1` lines 75 & 88 child-seed notation contradicting `derive_child_seed` and the 10 child golden vectors, `§5` `P_persistent_payload` heading typo, `§6`/`§7.3` `"11 registered BL topologies"` family-vs-row ambiguity (`11` families / `21` Table 2.1 configs) and missing `4 KB` cutoff note, plus misattributed `ADR-005` Memory Byte Parity citations (`ADR-005` governs 200-Day Scope Prioritization; byte parity derives from [[Research Charter]] Part II §7, [[ADR-003 Tripartite Mechanism Separation]], and `p00_baseline_operational_parity_spec.md`).
  - *Errata Action & Renewed Owner Approval (`2026-12-16`, Day 009 / Working Session Day 7):* Following Stage 1 independent inspection of all `10` diff hunks against `f7966fb` (`§1`, `§2.1`, `§5`, `§6`, `§7.3`, `§9 Revision History`, zero architectural or `P00` protocol edits), renewed explicit owner approval accepts **`P01 v1.2.1 — ERRATA RECONCILIATION`** as the current engineering specification (`DESIGN READY WITH EXPLICIT LIMITATIONS`), superseding `P01 v1.2` (`f7966fb`) as the active baseline while preserving `P01 v1.2` (`f7966fb`) and its original `2026-12-12` `ADR-012` acceptance historically. **Path B selected (`ADR-013` deferred):** **`Implementation Scope: FROZEN`**, zero implementation, training, benchmark execution, or experimental sweep authorized (`0` `.py` files in `src/`, `tests/`, `experiments/`), and execution readiness plus empirical validation remain **not established**.
- **Links:** [[P00 Completion Gate]] · [[ADR-005 200-Day Research Scope Prioritization]] · [[E00 Experimental Suite Overview]] · [[2026-12-12 - Day 005 - P01 v1.2 Sign-Off and Gate G1 Checklist]]
