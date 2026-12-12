# `E00.2` Protocol — Incorporation of Sequential Observations

1. **Research Objective:** Isolate **Memory Adaptation** (`ADR-003`) from full-history replay by testing whether sequential isolated observations update $(z_t, M_t)$ into a jointly queryable state.
2. **Hypothesis Mapping:** Tests **`H2`** (Sequential incorporation without full historical replay); informs **`RQ-02`**, **`RQ-07`**.
3. **Synthetic Task Specification:** Directed relational graph $\mathcal{G}$ of $V=24$ nodes and $R=3$ edge types. Edges $(u_t, r_t, v_t)$ arrive one per step across $T \in \{12, 24, 36\}$ sequential sessions without repeating earlier edges. At step $T+1$, query single-hop $(u, r, ?)$ and 2-hop transitive pairs $(u, r_1 \circ r_2, ?)$ bridging early ($t \le T/3$) and late ($t \ge 2T/3$) edges.
4. **Data Generation Procedure:** Seeded DAG/acyclic-path generator guaranteeing unique path answers; edge presentation order randomized per seed while preserving early/late bridge dependencies.
5. **Training & Evaluation Separation:** Meta-trained/calibrated on disjoint graph topologies (`worlds 0–99`); evaluated on unseen held-out topologies (`worlds 100–149`, partitioned under `ADR-007`, [`p00_synthetic_task_schemas.md §1.1`](../../docs/specifications/p00_synthetic_task_schemas.md), and **ratified `ADR-011 D3-1`** into `100–124` pilot `seeds 0–4` and `125–149` confirmatory `seeds 5–14`) with zero raw observation replay during evaluation unless specified by `BL-04`.
6. **Baselines:** `BL-02` (`GRU` / `DeltaNet` / `TTT-KV` linear-attention parity control per `ADR-008` / `RPT-010`), `BL-04 (Full Replay Oracle)` (retains $X_{1:T}$), `BL-04 (Byte-Capped Replay)` (buffer size matched to $\text{bytes}(z_t, M_t)$).
7. **Negative Controls:**
   - **Order-Only / Last-Step Control:** Present only the final session $x_T$ to verify 2-hop queries genuinely depend on early observations $x_1 \dots x_{T/3}$.
   - **Frozen-Update Control:** Disable $G_\phi$ / test-time update ($M_t = M_0$) during evaluation to isolate online incorporation from pretrained priors.
   - *(Ratified Schema Controls `ADR-011 D3-3`:* `p00_synthetic_task_schemas.md §3.2` enforces the **Branching Decoy Constraint** and **Edge-Swap / Shuffled-Binding Control**.)*
8. **Random Seeds:** Pilot `seeds 0–4`; confirmatory `seeds 5–14`.
9. **Metrics:** Average Accuracy $A_T$, Early-Edge Retention, Transitive Accuracy, State Update Efficiency $\eta_{\text{upd}} = (\text{FLOPs}_{\text{upd}}, t_{\text{ms}}, \text{bytes})$.
10. **Falsification Criteria:** `H2` is falsified if replay-free models fail to exceed frozen-update / last-step controls on early+late bridges, or consistently require `BL-04 (Full Replay Oracle)` to succeed, or if update FLOPs scale super-linearly with $T$.
11. **Reproducibility Requirements:** Seeded graph manifests, config JSON, exact parameter/FLOP/byte logs, and raw per-seed JSON archived in `experiments/results/`.
