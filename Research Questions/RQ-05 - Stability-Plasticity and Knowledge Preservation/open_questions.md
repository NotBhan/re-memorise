# `RQ-05` Child Note — Open Unresolved Questions

1. Does test-time gradient memory (`Titans LMM`) suffer Dohare-style plasticity loss (dead units / rank collapse) after 1000+ sequential session updates?
2. Can utility-based unit renewal (`CBP`) operate safely on a *fast* adaptive memory partition while a *slow* consolidated partition protects cross-session invariants?
3. How do we benchmark plasticity vs. retention fairly without letting `E00.5` reward simple high-learning-rate forgetting? *(Note: `ADR-011 D3-5` ratified pairing the `Fresh-Init Single-Task` control in `p00_synthetic_task_schemas.md §3.5` with `Delta_plast` + invariant `F_T` constraints; the broader optimality of non-zero forgetting vs. learning-rate bounds remains open.)*
