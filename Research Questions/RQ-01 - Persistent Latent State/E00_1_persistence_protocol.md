# `E00.1` Protocol — Persistence Across Independent Processing Sessions

1. **Research Objective:** Isolate **State Persistence** (`ADR-003`) across hard session boundaries where transient working activations are wiped and distractor episodes intervene.
2. **Hypothesis Mapping:** Tests **`H1`** (Cross-session persistence) and **`H6`** (Incomplete-cue generalization); informs **`RQ-01`**, **`RQ-07`**.
3. **Synthetic Task Specification:** Deterministic entity-attribute world with $E=32$ entities, $A=4$ attributes, $V=16$ values. Session $\mathcal{S}_1$ presents $N_{\text{facts}} \in \{8, 16, 24\}$ triples $(e_i, a_j, v_k)$. Probe session $\mathcal{S}_{\text{probe}}$ queries $(e_i, a_j, ?)$ and incomplete/noisy cues $(\tilde{e}_i, a_j, ?)$.
4. **Data Generation Procedure:** Seeded synthetic sampler generates conflict-free triples per episode; inserts $G \in \{0, 5, 20, 50\}$ distractor sessions containing orthogonal random-entity observations from a disjoint symbol pool $\mathcal{E}_{\text{dist}}$.
5. **Training & Evaluation Separation:**
   - Outer transition parameters $(\theta, \phi, \psi)$ are meta-trained/calibrated on **Training Worlds** (`world_ids 0–99`).
   - Evaluation runs strictly on **Held-Out Worlds** (`world_ids 100–149`) with zero shared entities or attribute mappings; under `ADR-007`, [`p00_synthetic_task_schemas.md §1.1`](../../docs/specifications/p00_synthetic_task_schemas.md), and **ratified `ADR-011 D3-1`**, `100–124` maps to Pilot Calibration (`seeds 0–4`) and `125–149` maps to Confirmatory Evaluation (`seeds 5–14`).
   - **Hard Boundary Rule:** Between $\mathcal{S}_1$, distractors, and $\mathcal{S}_{\text{probe}}$, all input buffers and non-persistent activations are zeroed; only $(z_t, M_t)$ carries forward.
6. **Baselines:** `BL-01` (Stateless), `BL-02` (GRU / Selective-SSM / `DeltaNet` recurrent state), `BL-03` (External KV slot bank matched in persistent float32 bytes, plus `Engram`-style static lookup negative control per `ADR-008` / `RPT-013 §2`).
7. **Negative Controls:**
   - **State-Scramble Control:** Randomly permute $(z_t, M_t)$ at session boundary to confirm gains require structured state rather than capacity/bias leakage.
   - **Distractor-Only Control:** Omit $\mathcal{S}_1$ entirely to confirm $\mathcal{S}_{\text{probe}}$ cannot be guessed from distractor statistics.
   - *(Ratified Schema Guard `ADR-011 D3-2`:* `p00_synthetic_task_schemas.md §3.1` enforces a per-world Hadamard/equiangular codebook margin check `max |<u_i, u_j>| <= 0.35` alongside `64d` observation vectors.)*
8. **Random Seeds:** Pilot calibration `seeds 0–4`; confirmatory evaluation `seeds 5–14` ($N=10$ confirmatory seeds).
9. **Metrics:** $\Delta_{\text{persist}}(G)$, State Consistency $C_{\text{state}}(G)$, State Efficiency (bits/KB), Predictive Accuracy on incomplete cues (`p00_metric_operationalization.md`).
10. **Falsification Criteria:** `H1` is falsified if $\Delta_{\text{persist}}(G) \le \delta_{\text{persist}}$ for $G \ge 20$ (collapsing to `BL-01` or state-scramble control). `H6` is falsified if incomplete-cue accuracy fails to beat `BL-01`.
11. **Reproducibility Requirements:** Deterministic seed manifest, frozen config JSON, exact parameter & persistent-byte counts, CPU wall-clock, and raw per-seed JSON logged in `experiments/results/`.
