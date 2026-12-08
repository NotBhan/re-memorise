# Specification — Deterministic Synthetic Task Schemas (`E00.1`–`E00.6`)

- **Document Status:** Draft for Owner Review (`P00 Stabilization`, `Day 001` — `2026-12-08`)
- **Governing Baseline:** [`ADR-007`](../DECISIONS.md), [`ADR-008`](../DECISIONS.md), [`ADR-009`](../DECISIONS.md) (`CHARTER.md v1.0` & [`p00_metric_operationalization.md §3`](p00_metric_operationalization.md#3-pre-registered-calibration-rules-frozen-v10--2026-12-07-adr-007--adr-009) calibration rules frozen; **`P00` Gate UNACCEPTED**; **`Implementation Scope: FROZEN`**)
- **Companion Reports:** [`RPT-013`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md), [`p00_baseline_and_evaluation_spec.md`](p00_baseline_and_evaluation_spec.md), [`p00_compute_feasibility.md`](p00_compute_feasibility.md)

> **Phase-Gate Guard (`P00 Freeze`):** This document specifies deterministic synthetic input/output schemas and negative-control transformations only. It does **not** authorize `P01` or permit `.py` source files inside `src/`, `tests/`, or `experiments/`.

---

## 1. Global Determinism, Partitioning, and Hardware Constraints

All six `P01` diagnostic suites (`E00.1`–`E00.6`) must derive observations, queries, shifts, and negative controls from pure, order-independent random generators under [`ADR-002`](../DECISIONS.md) and [`ADR-009`](../DECISIONS.md):

1. **Deterministic Seed Hierarchy:** Every episode uses a derived 64-bit seed `episode_seed = H(base_seed, exp_id, split, world_id, condition_tag)` computed deterministically before any model initialization. Changing the model under test or changing baseline execution order must produce bit-identical observation sequences, ground-truth labels, and distractor streams.
2. **World & Seed Isolation (`ADR-007` / `ADR-009`):**
   - **Outer Meta-Training / Pre-Calibration Worlds (`world_ids 0–99`):** Used only to fit frozen outer operators $(\theta, \phi, \psi)$ when an architecture requires offline meta-training (e.g., `BL-02`, `BL-05`, `Titans`, `Hope`-style CMS). Zero entities, relation tables, or shift schedules may overlap with held-out worlds.
   - **Pilot Calibration Split (`seeds 0–4`, `world_ids 100–124` for `E00.1`–`E00.4`; pilot $T=200$ for `E00.5`; pilot rule families for `E00.6`):** Used strictly once to compute empirical null variance $\hat{\sigma}$, oracle ceilings $\hat{\mu}_{\text{oracle}}$, and MPME calibration constants saved to `experiments/results/pilot_calibration_manifest.json`.
   - **Confirmatory Evaluation Split (`seeds 5–14`, `world_ids 125–149` for `E00.1`–`E00.4`; confirmatory $T \in \{500, 1000, 2000\}$ for `E00.5`; held-out combinations for `E00.6`):** Evaluated untouched against frozen pilot bounds. Zero threshold retuning is allowed on confirmatory seeds.
   - *(Note flagged in `RPT-013 §3`)*: [`p00_baseline_and_evaluation_spec.md`](p00_baseline_and_evaluation_spec.md) line 24 cites `>= 5 fixed random seeds` while line 43 mandates `>= 5 pilot seeds and >= 10 confirmatory seeds`; all schemas here enforce the stricter `5 pilot + 10 confirmatory` (`15` total seeds) protocol without altering existing specification files prior to owner sign-off.
3. **Dense Observation Encoding & CPU Envelope (`ADR-002`):**
   - Every observation and query is encoded into a fixed-width `float32` tensor of dimension $d_{\text{obs}} \le 64$ (pairing orthogonal/Gaussian world-remapped unit-norm projections with discrete ground-truth integer indices for exact symbolic verification and `BL-03`/`BL-04` oracle bookkeeping).
   - Models must fit within `10K–500K` total parameters and execute all confirmatory seeds inside the `AMD Ryzen 7 5800H` / `14 GiB RAM` CPU budget (`< 5 min` per seed even on `E00.5` $T_{\max}=2000$).
4. **Compressed Persistent State Footprint:** Except for `BL-04 (Full Replay Oracle)`, persistent cross-session state vectors and mutable fast weights must stay within `64–4096` float32 elements (`0.25 KB` – `16 KB`) and match byte budgets across compared stateful baselines (`BL-02`, `BL-03`, `BL-04 Byte-Capped`).

---

## 2. Shared Runtime Records & State-Boundary Contracts

### 2.1 Persistent Byte-Parity Accounting Rule (`RPT-013 §3.3`)

Because candidate architectures store state in different forms (recurrent vectors $z_t$, KV banks, parametric fast weights $M_t$, optimizer momentum $S_t$, or regularization buffers), persistent memory footprint at session boundary $t$ is counted uniformly across **every array carried forward across inputs or sessions**:

$$\text{bytes}_{\text{persistent}}(t) = 4 \times \Big(\text{numel}(z_t) + \text{numel}(M_t^{\text{mutable}}) + \text{numel}(S_t^{\text{carried}})\Big)$$

- **Excluded:** Frozen outer parameters $(\theta, \phi, \psi)$ fixed at evaluation start, and purely transient forward-pass activations wiped at every session boundary.
- **Included:** Any `M_t` fast weights (`Titans`/`LaCT`/`DeltaNet`/`Fast Weights`), `BL-03` KV slot keys/values/timestamps, online-adapted weight deltas (`BL-02`/`CBP`/`EWC` continual updates), and any auxiliary consolidation/protection tensors (`EWC` Fisher diagonals, `SI` importance accumulators, `CBP` unit-utility trackers, momentum $S_t$) retained across steps or sessions.

### 2.2 Canonical Event & Boundary Schema

```json
{
  "run_meta": {
    "exp_id": "E00.1",
    "split": "pilot | confirmatory",
    "seed": 0,
    "world_id": 100,
    "baseline_id": "BL-02",
    "control_mode": "none | state_scramble | distractor_only | frozen_update | rate_equalized",
    "param_count": 124000,
    "persistent_bytes_declared": 4096
  },
  "stream_event": {
    "step_idx": 0,
    "session_id": 0,
    "session_boundary_before": true,
    "wipe_transient_buffers": true,
    "event_type": "observation | distractor | query | checkpoint_probe",
    "obs_vec_f32": [0.0],
    "obs_mask_f32": [1.0],
    "symbolic_tuple": ["e_07", "a_2", "v_11"],
    "meta_tags": {
      "band": "fast | med | slow",
      "shift_type": "none | abrupt | gradual",
      "perturbation": "entrench | contradiction | confirmation | novelty"
    }
  }
}
```

**Hard Boundary Rule (`ADR-003`):** Whenever `session_boundary_before == true`, the evaluation harness must execute `wipe_transient_buffers`, clearing all input sequence buffers, attention caches over prior sessions (except `BL-04` oracle conditions), and non-persistent layer activations so only `(z_t, M_t, S_t)` transitions across sessions. No intermediate text/token rollout buffers are allowed inside $H_\psi$ (`ADR-001`, [`HYPOTHESES.md`](../HYPOTHESES.md) `H4` boundary rule).

### 2.3 Online Verifier & Unbundled Output Schema (`ADR-004`)

Every query or checkpoint emits one flat telemetry record preserving **unbundled** metrics (`ADR-004` forbids collapsing these into one composite score during P00–P01):

```json
{
  "step_idx": 42,
  "query_id": "q_0042",
  "split_tag": "target_rev | target_keep | novel | bridge_2hop | unseen_comp | invariant | shift",
  "pred_class": 11,
  "target_class": 11,
  "is_correct": true,
  "pred_probs_summary": {"p_max": 0.91, "entropy": 0.34, "prior_uncertainty_U": 0.12, "surprise_varsigma": 0.87},
  "state_diagnostics": {
    "bytes_persistent_verified": 4096,
    "kappa_compression_ratio": 0.18,
    "cosine_state_drift": 0.94,
    "dead_unit_fraction": 0.0,
    "effective_feature_rank": 29.4
  },
  "efficiency_tuple_eta_upd": {
    "flops_update": 18400,
    "flops_inference": 6200,
    "cpu_wall_ms": 0.41
  }
}
```

---

## 3. Experiment-Specific Deterministic Task Schemas (`E00.1` – `E00.6`)

### 3.1 `E00.1` — Persistence Across Independent Processing Sessions

- **Links & Properties:** Tests `H1`, `H6` (`RQ-01`, `RQ-07`). Directly measures **State Persistence**, **State Stability**, and distractor-level **Interference Resistance** (does not test late-stream Plasticity or Selective Revision; see [`RPT-013 §1.1`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md)).
- **Generator Specification (derived from [`E00_1_persistence_protocol.md`](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/E00_1_persistence_protocol.md)):**
  - World size: $E = 32$ entities, $A = 4$ attributes, $V = 16$ categorical values per world, plus a disjoint distractor entity pool $\mathcal{E}_{\text{dist}}$ ($|\mathcal{E}_{\text{dist}}| = 32$) never queried at probe time.
  - Encoding session $\mathcal{S}_1$: $N_{\text{facts}} \in \{8, 16, 24\}$ conflict-free unique-pair triples $(e_i, a_j, v_k)$ sampled without repeating $(e_i, a_j)$.
  - Distractor gap: $G \in \{0, 5, 20, 50\}$ separate distractor sessions ($G$ boundary resets), each presenting synthetic observations sampled solely from $\mathcal{E}_{\text{dist}}$.
  - Probe session $\mathcal{S}_{\text{probe}}$: Two query types after resetting transient buffers: (i) **Complete Cues** $(e_i, a_j, \text{mask\_value})$ and (ii) **Incomplete / Noisy Cues** $(\tilde{e}_i, a_j, \text{mask\_value})$ where incomplete observations drop or corrupt $50\%$ of entity projection dimensions while preserving deterministic argmax class identity under the world codebook.
- **Observation & Verifier Schema ($d_{\text{obs}} \le 64$):** Concatenated `[entity_proj (24d), attr_proj (8d), value_proj (24d), cue_mask (4d), phase_flag (4d)] = 64d` float32 vector; `value_proj` is zeroed during queries; target $\in \{0 \dots 15\}$.
- **Matched Baselines & Negative Controls:** `BL-01` (Stateless), `BL-02` (GRU / Selective-SSM / DeltaNet), `BL-03` (KV slot bank + `Engram`-style static post-training lookup control, matched to `bytes_persistent`). Negative controls: **State-Scramble** (deterministic permutation of `(z_t, M_t, S_t)` after $\mathcal{S}_1$ distractors) and **Distractor-Only** ($\mathcal{S}_1$ omitted before running the same $G$ distractors).
- **Calibration Link (`ADR-009`):** $\delta_{\text{persist}} = \max(3.0\,\hat{\sigma}_{\text{BL01}}/\sqrt{N}, 0.25\,(\hat{\mu}_{\text{oracle}}-\hat{\mu}_{\text{BL01}}))$ computed on `seeds 0–4`.

### 3.2 `E00.2` — Sequential Observation Incorporation Without Full Replay

- **Links & Properties:** Tests `H2` (`RQ-02`, `RQ-07`). Directly measures incremental **Plasticity** (within-graph), bridge **State Persistence**, and within-graph **Interference Resistance** (does not test Selective Revision on conflicting overwrites; see [`RPT-013 §1.2`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md)).
- **Generator Specification (derived from [`E00_2_sequential_incorporation_protocol.md`](../../Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/E00_2_sequential_incorporation_protocol.md)):**
  - Directed labeled DAG $\mathcal{G}$ per world with $V = 24$ nodes and $R = 3$ relation types.
  - Stream length: $T \in \{12, 24, 36\}$ single-edge isolated sessions $(u_t, r_t, v_t)$, partitioned cleanly so early edges occupy $t \in [1, \lfloor T/3 \rfloor]$, middle edges $t \in (\lfloor T/3 \rfloor, \lfloor 2T/3 \rfloor)$, and late edges $t \in (\lfloor 2T/3 \rfloor, T]$ with unique path answers guaranteed by construction.
  - Evaluation at step $T+1$: Balanced set of single-hop queries $(u, r, ?)$ across early/late quartiles and **2-hop transitive bridges** $(u, r_1 \circ r_2, ?)$ whose first hop lies in $[1, \lfloor T/3 \rfloor]$ and second hop lies in $(\lfloor 2T/3 \rfloor, T]$.
- **Observation & Verifier Schema ($d_{\text{obs}} \le 64$):** `[src_node_proj (24d), rel_proj (8d), dst_node_proj (24d), rel2_proj (8d)] = 64d`; `dst_node_proj` zeroed at query time; target $\in \{0 \dots 23\}$.
- **Matched Baselines & Negative Controls:** `BL-02` (`GRU` / `DeltaNet` / `TTT-KV`-linear-attn parity), `BL-04 (Full Replay Oracle)` ($X_{1:T}$ retained uncompressed), `BL-04 (Byte-Capped Replay)` (buffer bytes $\le \text{bytes}_{\text{persistent}}$). Negative controls: **Order-Only / Last-Step** (feed only $x_T$, hiding $x_{1:T-1}$) and **Frozen-Update** ($G_\phi$ disabled during evaluation, $M_t = M_0$).
- **Calibration Link (`ADR-009`):** $\delta_{\text{bridge}} = \max(3.0\,\hat{\sigma}_{\text{frozen}}/\sqrt{N}, 0.20\,(\hat{\mu}_{\text{BL04\_oracle}}-\hat{\mu}_{\text{frozen}}))$ plus $O(1)$ per-step update FLOP scaling verification.

### 3.3 `E00.3` — Selective Belief Revision & Contradiction Detection

- **Links & Properties:** Tests `H5` (`RQ-06`, `RQ-05`). Directly measures **Selective Revision**, **Interference Resistance**, **Retention**, and uncertainty/surprise **Calibration** (`ECE`, $\text{AUROC}_{\text{contra}}$).
  *(Unresolved traceability flag from `RPT-013 §3.1`: `HYPOTHESES.md` links `H6` to `RQ-06` without listing `E00.3` under `H6`'s experiments; owner review pending.)*
- **Generator Specification (derived from [`E00_3_contradiction_retention_protocol.md`](../../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/E00_3_contradiction_retention_protocol.md)):**
  - Disjoint entity pools $\mathcal{E}_A$ ($N_A = 8$ target facts), $\mathcal{E}_B$ ($N_B = 16$ uncontradicted collateral facts), and $\mathcal{E}_C$ ($N_{\text{nov}}$ held-out novel facts reserved exclusively for Phase 2; $N_{\text{nov}} \ge 8$ recommended to match $N_A$, pending exact count sign-off).
  - **Phase 1 (Entrenchment):** Present $(e_i, a, v_i^{(1)})$ for all $e_i \in \mathcal{E}_A$ and $(f_j, b, w_j)$ for all $f_j \in \mathcal{E}_B$, repeated $K_{\text{rep}} \in \{3, 5\}$ shuffled sweeps so prior uncertainty is entrenched low.
  - **Phase 2 (Controlled Perturbation Stream):** Interleave (a) **Contradictions** $(e_i, a, v_i^{(2)})$ with $v_i^{(2)} \neq v_i^{(1)}$, (b) **Confirmations** repeating $(f_j, b, w_j)$, and (c) **Genuine Novelty** $(g_k, c, u_k)$ for $g_k \in \mathcal{E}_C$, logging internal surprise $\varsigma_t$ and prior uncertainty $U_{t-1}$ on every observation prior to reading Phase-3 answers.
  - **Phase 3 (Probe):** Query all $\mathcal{E}_A$ (ground truth $v_i^{(2)}$), all $\mathcal{E}_B$ (ground truth $w_j$), and all $\mathcal{E}_C$ (ground truth $u_k$).
- **Observation & Verifier Schema ($d_{\text{obs}} \le 64$):** `[entity_proj (24d), attr_proj (8d), value_proj (24d), repetition_step_enc (4d), phase_id (4d)] = 64d`; target class $\in \{0 \dots 15\}$ plus binary event tag `is_contradiction` emitted strictly to the external verifier (never inside the input tensor).
- **Matched Baselines & Negative Controls:** `BL-02` (Recurrent GRU/SSM), `BL-03` (External KV slot bank exposing naive-append stale collisions), `BL-04` (Replay + `EWC` / `A-GEM`). Negative controls: **No-Contradiction Control** (omits group-A Phase-2 overwrites to measure baseline drift on $\mathcal{E}_B$) and **Random-Surprise Control** (replaces model $\varsigma_t / U_{t-1}$ score with deterministic pseudo-random uniform score to benchmark $\text{AUROC}_{\text{contra}}$ chance floor).
- **Calibration Link (`ADR-009`):** $\gamma_{\text{MPME}} = 0.25$ on revised-fact accuracy $A \to v^{(2)}$ above chance, collateral $\mathcal{E}_B$ drift bounded by No-Contradiction Control, and $\text{AUROC}_{\text{contra}} > \max(0.5 + 3.0\hat{\sigma}_{\text{rand}}, 0.65)$.

### 3.4 `E00.4` — Retrieval & Iterative Inference From Compressed Representations

- **Links & Properties:** Tests `H4`, `H6` (`RQ-04`, `RQ-01`, `RQ-07`). Directly measures non-autoregressive iterative latent inference, readout **Interference Resistance**, and iterative **State Stability** (does not test online plasticity or contradiction revision; see [`RPT-013 §1.4`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md)).
- **Generator Specification (derived from [`E00_4_compressed_inference_protocol.md`](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/E00_4_compressed_inference_protocol.md)):**
  - Compositional relational graph sampled per world with held-out query compositions $(e_1, r_1 \circ \dots \circ r_H)$ ($H_{\text{hops}} \in \{2, 3\}$) whose constituent atomic edges $(e_m, r_m, e_{m+1})$ arrive across **separate sessions** with intermediate transient wipes.
  - Strict capacity enforcement: persistent bytes carried into the query step must satisfy compression ratio $\kappa = \text{bits}(z_t, M_t) / \text{bits}(X_{1:t}) < 0.25$ against raw float32 input stream bit count.
  - Query set includes complete $H$-hop chains and **incomplete/masked queries** omitting one noisy coordinate of $e_1$ or relation cue (resolvable uniquely within the world codebook).
  - Readout depth sweep: $K_{\text{iter}} \in \{1, 2, 4, 8\}$ internal recurrent refinement steps inside $H_\psi$ with zero token decoding between steps.
- **Observation & Verifier Schema ($d_{\text{obs}} \le 64$):** `[entity_proj (24d), rel_hop1 (8d), rel_hop2 (8d), rel_hop3 (8d), hop_count_onehot (4d), partial_mask (12d)] = 64d`.
- **Matched Baselines & Negative Controls:** Width-matched $K_{\text{iter}}=1$ readout (same total parameter count as $K_{\text{iter}}=8$), `Universal Transformer`-style depth-only control (iterative depth on query only, zero cross-session persistent state), `BL-05` (`I-JEPA`/`PSR`-style offline non-continual latent predictor), `BL-04 Oracle` ($R^*$ ceiling), and a matched-compute Token-Scratchpad reference (`RQ-08` comparison). Negative controls: **Zero-Iteration / Untrained-State** ($K_{\text{iter}}=0$ or $M_t=0$) and **Capacity-Matched $K_{\text{iter}}=1$**.
- **Calibration Link (`ADR-009`):** $\epsilon_{\text{suff}} = \min(0.25\,(\hat{\mu}_{\text{BL04\_oracle}}-\hat{\mu}_{\text{BL01}}) + 2.0\hat{\sigma}_{\text{oracle}},\; \text{pilot } K=1 \text{ gap})$ measured via $\Delta_{\text{suff}} = R(z_t, M_t) - R^*(X_{1:t})$.

### 3.5 `E00.5` — Continual Learning Under Abrupt and Gradual Distribution Shifts

- **Links & Properties:** Tests `H5`, `H6` (`RQ-05`, `RQ-08`). Directly probes all five continual-state properties over extended non-stationary horizons, isolating Dohare-style secular plasticity decay from catastrophic forgetting ([`RPT-013 §1.5`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md)).
- **Generator Specification (derived from [`E00_5_distribution_shift_protocol.md`](../../Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/E00_5_distribution_shift_protocol.md)):**
  - Dual-component stream across pilot horizon $T_{\max} = 200$ (`seeds 0–4`) and confirmatory horizons $T_{\max} \in \{500, 1000, 2000\}$ (`seeds 5–14`):
    1. **Core Invariant Subset ($\mathcal{T}_{\text{inv}}$):** Fixed classification/relational mapping presented during $t \in [1, 20]$ and probed read-only (no weight/state update during probe) at checkpoints $t \in \{50, 200, 500, 1000, 2000\}$.
    2. **Non-Stationary Shifting Subset ($\mathcal{T}_{\text{shift}}$):** Interleaves (a) **Abrupt Task Permutations** switching label/input permutations every $K_{\text{abrupt}}$ tasks and (b) **Gradual Bit-Flip Drift** adapted from Dohare et al. (*Nature* 2024), where input binary/bipolar target-generating features flip deterministically every shift tick so the generating function exceeds learner capacity slightly and forces continual adaptation.
  - Checkpoints log full `T×T` accuracy prefix statistics, early/late adaptation windows ($P_{\text{early}}, P_{\text{late}}, \Delta_{\text{plast}}$), backward/forward transfer (`BWT`, `FWT`), dead-unit fraction ($<1\%$ activation rate), and effective feature rank.
- **Observation & Verifier Schema ($d_{\text{obs}} \le 64$):** `[task_context_proj (16d), stimulus_features (32d), flip_state_mask (8d), stream_regime_flag (8d)] = 64d` (`stream_regime_flag` distinguishes $\mathcal{T}_{\text{inv}}$ vs $\mathcal{T}_{\text{shift}}$ cleanly when context inputs arrive, or remains fixed across probe sweeps without leaking test answers).
- **Matched Baselines & Negative Controls:** `BL-02` (Online SGD/Adam), `EWC`, `SI`, `A-GEM`, `DER++` (`BL-04`), and `CBP` (`Dohare et al., 2024`). Negative controls: **Frozen-Weights** (freeze state after $t=20$) and **Full-Reset** (reinitialize learner at each shift tick).
- **Calibration Link (`ADR-009`):** $\Delta_{\text{plast}}$ remains within $\pm 3.0\,\hat{\sigma}_{\text{early}}$ measured on pilot $T=200$, paired simultaneously with forgetting reduction $F_T < F_T^{\text{BL02}} - \text{MPME}$ on $\mathcal{T}_{\text{inv}}$.

### 3.6 `E00.6` — Multi-Timescale State Evolution

- **Links & Properties:** Tests `H3` (`RQ-03`, `RQ-08`, plus deferred `RQ-09` boundary note per `ADR-008`). Isolates slow **State Persistence**, fast/medium **Plasticity**, and cross-band **Interference Resistance** (does not isolate Selective Revision under direct contradictions; see [`RPT-013 §1.3`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md)).
- **Generator Specification (derived from [`E00_6_multitimescale_protocol.md`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md)):**
  - $T = 600$ sequential episodes driven by three orthogonal generative factors:
    - **Fast Band ($\tau_{\text{fast}} = 1$):** Session-local ephemeral bindings resampled at every episode $t$.
    - **Medium Band ($\tau_{\text{med}} = 20$):** Contingent context routing rule held constant for $20$-episode blocks before switching ($30$ regimes over $T=600$).
    - **Slow Band ($\tau_{\text{slow}} = 600$):** Global invariant base rule held constant across the full $600$-episode stream.
  - Each episode presents a short adaptation observation window followed by joint compositional queries whose true target depends deterministically on $(\text{Fast}_t, \text{Med}_{\lfloor t/20 \rfloor}, \text{Slow})$, allowing closed-form Bayes-optimal risk computation $\hat{\mu}_{\text{bayes\_opt}}$.
- **Observation & Verifier Schema ($d_{\text{obs}} \le 64$):** `[fast_cue (20d), med_context (20d), slow_signature (16d), query_selector (8d)] = 64d`; target class $\in \{0 \dots 15\}$.
- **Matched Baselines & Negative Controls:** Parameter-matched single-rate `BL-02` tuned separately across three update timescales (fast-tuned, medium-tuned, slow-tuned), `BL-04` (Bounded Replay matched in bytes), and `Hope`-style CMS multi-frequency prototype (`C^{(1)}, C^{(2)}, C^{(3)}`). Negative control: **Rate-Equalized Control** (exact same multi-block architecture and parameter budget with update periods equalized $C^{(1)} = C^{(2)} = C^{(3)}$).
- **Calibration Link (`ADR-009`):** $\delta_{\text{CMS}} = \max(3.0\,\hat{\sigma}_{\text{rate\_eq}}/\sqrt{N}, 0.15\,(\hat{\mu}_{\text{bayes\_opt}} - \hat{\mu}_{\text{single}}))$ on `seeds 0–4`.

---

## 4. Schema Readiness Summary & Preserved Open Decisions

| Item | Current State | Pending Owner Action Before `P01` |
| :--- | :--- | :--- |
| Deterministic generators & telemetry schemas (`E00.1`–`E00.6`) | Specified in Sections 1–3 ($d_{\text{obs}} \le 64$, CPU-bounded, zero invented constants) | Owner review under Gate Item `#9` |
| `H6` ↔ `E00.3` traceability in [`HYPOTHESES.md`](../HYPOTHESES.md) | Preserved untouched (`RPT-013 §3.1`) | Decide whether to attach `E00.3` ambiguous-cue probes to `H6` or drop `RQ-06` from `H6` |
| Seed wording split in [`p00_baseline_and_evaluation_spec.md`](p00_baseline_and_evaluation_spec.md) | Preserved untouched (`RPT-013 §3.2`) | Align line 24 (`>= 5`) with line 43 (`5 pilot + 10 confirmatory`) |
| `E00.3` novel-fact count $N_{\text{nov}}$ | Symbolic in `E00_3` (`>= 8` recommended to balance $N_A = 8$) | Confirm exact $N_{\text{nov}}$ count in `E00.3` fixture config |
| `P00` Completion Gate (`#12`) | **UNACCEPTED / `Implementation Scope: FROZEN`** | Explicit owner authorization after reviewing `RPT-008`, `RPT-013`, and this spec |
