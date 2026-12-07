# `RQ-02` Child Note — Experiment Design `E00.2` (Sequential Incorporation)

- **Tests Hypothesis:** `H2` (*Incorporation without full historical replay*)
- **Synthetic Environment Concept:**
  - An underlying hidden relational graph or state machine emits incremental local transitions $(u_t, r_t, v_t)$ one observation per step/session across $T$ observations without repeating past edges.
  - At step $T+1$, query single-hop and transitive multi-hop properties requiring joint integration of early ($t=1$) and late ($t=T$) observations.
- **Controls (`BL-02`, `BL-04`):**
  - `BL-04 (Full Replay Oracle)`: Retains and replays complete history $X_{1:T}$ (upper bound).
  - `BL-04 (Bounded Replay)`: Retains buffer matching exact byte footprint of $(z_t, M_t)$.
  - `BL-02`: Standard gated RNN / selective SSM without test-time memory adaptation.
- **Falsification Criterion:** `H2` is falsified if replay-free latent architectures consistently fail to integrate sequential observations unless full-history replay (`BL-04 Oracle`) is enabled.
