---
title: ADR-013 Day 014 Scientific Resolution Record
date: 2026-12-21
status: accepted
tags:
  - adr
  - governance
  - p01
aliases:
  - ADR-013
---

# ADR-013: Day 014 Scientific Resolution Record

- **Status:** Accepted (`2026-12-21`, Calendar Day `014`; ratified from `2026-12-20` in-session rulings; **`Implementation Scope: FROZEN`**)
- **Authoritative Record:** `docs/DECISIONS.md` (`ADR-013`), backed by `RPT-021` and `docs/reports/RPT-022`..`RPT-025`.
- **Immutable History:** [[ADR-012 Day 005 Design Sign-Off and Code Freeze]] (`P01 v1.2` at `f7966fb` and `P01 v1.2.1` at `7098eda`) remains unchanged.
- **Core Rulings:**
  - **`S1`:** Four-domain channel separation (`ModelInputPacket`, `LearningFeedback`, `VerifierOracleRecord`, eval metadata/telemetry).
  - **`S2-a` (`Scope A`):** External `LearningFeedback` only in `E00.5` and `E00.6`; `E00.1`-`E00.4` observation-only with masked-target `MSE` `BL-04` (`128f`/`152f` incl. `4f` counters; `P4-A` excludes byte-capped `BL-04` from `E00.4`; `E_dist` stored symmetrically in `E00.1`).
  - **`S4-a` (`Approve A` + `S4-C1`):** Unified `16`-class `CE` in `E00.5`; alternating abrupt/gradual schedule with `2/16` swap (departs from strict `4 f_t + g_t` factorization on gradual steps; abrupt redraw left open).
  - **`E1-a` (`Option 3` + `M2`) & `E1-b`:** Verifier-side nearest-prototype cosine readout (`T1` pilot-fitted `tau_b^*`, `eps_norm=1e-6`, `MSE` unit-sphere loss, unbundled `ECE`); `M2` symmetry contract; `E_dist` random uniform `V=16` draw with `D-C2` conflict-free `(e_dist, a_dist)` and `E union E_dist` (`64` in `24d`) `<= 0.35`.
  - **`E00.3` / `E00.4` / `RPT-003`:** Explicit `V=16` and Phase 2/3 separation in `E00.3`; `64d` (`2,048` bits/step) `kappa` denominator and unmasked `rel_hop1..3` in `E00.4`; typed `Y` addendum for `RPT-003`.
  - **`S3`:** Multi-step support-then-query (`K_sup=3, K_qry=1` provisional), episode-start boundary only, `QS-B` `7d` layout, `BE-B` verifier-only `band_set`, `Hope-CMS` support-step clock (unscaled `(1,10,50)` rejected).
- **Explicitly Unresolved / Deferred:** `(K_abrupt, K_grad)`, abrupt redraw (`S_16` vs `(f_t, g_t)`), `N_adapt`, `[tau_min, tau_max]` & `ECE` bins `M`, `E00.4` `(E, R)` & `m_mask^{E00.4}`, `E00.6` `factor -> target_class` map, support-step `query_selector`, final `C^(l)` & `C_eq`.
- **Separate Authorizations:** Renumbering (`ADR-014` interface reconciliation, `ADR-015` Wave 1, `ADR-016` Wave 2 deferred) executed separately via owner-authorized `R-1`. `P01 v1.2.1` stays active until `ADR-014` is approved; `src/`, `tests/`, and `experiments/` stay at `0` `.py` files.
