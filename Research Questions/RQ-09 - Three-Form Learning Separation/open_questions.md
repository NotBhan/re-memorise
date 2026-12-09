# `RQ-09` Child Note — Open Unresolved Questions

> **Governance Status (`ADR-008`):** `RQ-09` is **Deferred / Subsumed** under `RQ-02`, `RQ-03`, and `RQ-05` (`P00` keeps `RQ-01`–`RQ-08` as the canonical eight Research Questions). The conceptual questions below are preserved for traceability without expanding `P01`–`P03` scope.

1. In `P01`–`P03` synthetic tests, should structural operators $(\theta, \phi, \psi)$ remain frozen after pilot/meta-training so `E00.1`–`E00.4` isolate state-level and memory-level adaptation cleanly, or should `E00.5` explicitly allow structural adaptation?
2. How does `Hope`'s nested optimization (`Behrouz et al., 2025`) map onto these three strata, and where does it blur memory-level consolidation with structural learning?
3. Can structural learning (e.g., utility-based unit renewal or representation expansion) occur safely without invalidating existing memory-level representations $M_t$?
