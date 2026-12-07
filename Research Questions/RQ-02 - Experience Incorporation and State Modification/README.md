# `RQ-02` — How Can New Experiences Modify an Existing Internal State?

- **Tier:** **Tier 1 (Core 200-Day Deliverable)**
- **Linked Hypotheses:** `H2` (*Incorporation without full historical replay*)
- **Linked Gaps:** `GAP-01`, `GAP-04`
- **Linked Experiment:** `E00.2` (*Incorporation of sequential observations*)
- **Status:** `P00` Literature & Protocol Drafted

## Core Problem Statement
How do state transition operators $F_\theta$ and $G_\phi$ assimilate sequential observations $x_1, x_2, \dots, x_t$ one-by-one (or episode-by-episode) into $(z_t, M_t)$ without requiring raw replay of $X_{1:t-1}$, while deciding what to write, merge, or ignore?

## Child Documents
1. [`update_dynamics_and_triggers.md`](update_dynamics_and_triggers.md)
2. [`literature_evidence.md`](literature_evidence.md)
3. [`E00_2_sequential_incorporation_protocol.md`](E00_2_sequential_incorporation_protocol.md)
4. [`open_questions.md`](open_questions.md)
