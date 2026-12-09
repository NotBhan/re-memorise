# `RQ-05` Child Note — Open Unresolved Questions

1. Does test-time gradient memory (`Titans LMM`) suffer Dohare-style plasticity loss (dead units / rank collapse) after 1000+ sequential session updates?
2. Can utility-based unit renewal (`CBP`) operate safely on a *fast* adaptive memory partition while a *slow* consolidated partition protects cross-session invariants?
3. How do we benchmark plasticity vs. retention fairly without letting `E00.5` reward simple high-learning-rate forgetting? *(Note: draft `p00_synthetic_task_schemas.md §3.5` proposes pairing the `Fresh-Init Single-Task` control with `Delta_plast` + invariant `F_T` constraints, pending Gate `#9` owner review; the broader optimality of non-zero forgetting vs. learning-rate bounds remains open.)*
