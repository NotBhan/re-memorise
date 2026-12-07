# `experiments/` — Experimental Harnesses, Baselines & Results (Frozen During `P00`)

> **Phase Gate Notice:** During `P00 — Scientific Foundation`, no experimental runs or neural training implementations are authorized (`ADR-000`).  
> Experimental code and deterministic fixture generation begin in `P01` only after `RPT-008` (P00 Completion Gate) is formally accepted.

## Planned Layout (`P01+`)
- [`baselines/`](baselines/README.md) — `BL-01`..`BL-05` parameter-matched controls
- [`synthetic_environments/`](synthetic_environments/README.md) — Deterministic generators & online verifiers for `E00.1`–`E00.6`
- [`evaluation/`](evaluation/README.md) — Unbundled metrics suite (`ADR-004`)
- [`results/`](results/README.md) — Seeded raw JSON artifacts & negative findings archive
