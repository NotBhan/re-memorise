# Specification: Deterministic Synthetic Task Schemas (`E00.1` to `E00.6`)

- **Document Status:** **Owner-Ratified Specification (`ADR-011`, `Day 004`, `2026-12-11`; Code Unbuilt Pending `Gate G1` / Implementation Authorization)**
- **Governing Baseline:** [`ADR-007`](../DECISIONS.md), [`ADR-008`](../DECISIONS.md), [`ADR-009`](../DECISIONS.md), [`ADR-010`](../DECISIONS.md), [`ADR-011`](../DECISIONS.md) (`CHARTER.md v1.0` and [`p00_metric_operationalization.md §3`](p00_metric_operationalization.md#3-pre-registered-calibration-rules-frozen-v10--2026-12-07-adr-007--adr-009) calibration rules frozen; **`Implementation Scope: FROZEN`**)
- **Companion Reports:** [`RPT-013`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md), [`RPT-014`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-014_E00_5_H6_Fixture_Ratification_Review.md), [`RPT-015`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-015_E00_3_N_nov_Sampling_and_Precision_Analysis.md), [`p00_baseline_and_evaluation_spec.md`](p00_baseline_and_evaluation_spec.md), [`p00_baseline_operational_parity_spec.md`](p00_baseline_operational_parity_spec.md), [`e00_5_h6_probe_fixture_spec.md`](e00_5_h6_probe_fixture_spec.md), [`p00_compute_feasibility.md`](p00_compute_feasibility.md)

> **Phase-Gate Guard (`P00 Freeze`):** This specification defines deterministic synthetic input/output schemas, isolation boundaries, and negative-control transforms only. It does **not** authorize `P01` or permit `.py` source files inside `src/`, `tests/`, or `experiments/`.

---

## 1. Global Determinism, Seed vs. World Partitioning, and Hardware Bounds

All six diagnostic suites (`E00.1` to `E00.6`) derive observations, queries, shifts, and negative controls from deterministic, execution-order-independent random generators under [`ADR-002`](../DECISIONS.md) and [`ADR-009`](../DECISIONS.md).

### 1.1 Two Independent Axes: Run Seed IDs vs. World IDs

To eliminate ambiguity between stochastic run replicates and disjoint synthetic world realizations (`p00_baseline_and_evaluation_spec.md` lines 24 vs. 43), `E00` partitions **Run Seed IDs** and **World IDs** orthogonally (**Ratified Control `ADR-011 D3-1`**):

| Stage / Role | Run Seed IDs | Seed Count | Disjoint World IDs | Purpose & Isolation Rule |
| :--- | :---: | :---: | :---: | :--- |
| **Outer Meta-Training** | Model pre-fit seeds (disjoint from `0–14`) | Off-eval only | `0–99` (`100` worlds) | Fits frozen outer weights $(\theta, \phi, \psi)$ only (`world_ids` share zero entities, topologies, or codebooks with `100–149`). |
| **Pilot Calibration** | `0–4` | `5` | `100–124` (`25` worlds; or `T=200` / pilot rules) | Computes empirical $\hat{\sigma}$, $\hat{\mu}_{\text{oracle}}$, and frozen MPME bounds in `experiments/results/pilot_calibration_manifest.json`. |
| **Confirmatory Evaluation** | `5–14` | `10` | `125–149` (`25` worlds; or `T=500..2000` / held-out rules) | Evaluated once against frozen pilot bounds with zero threshold retuning (`15` total eval seeds: `0–14`). |

- **How Seeds Select and Drive Worlds:** For every `exp_id`, **World ID (`w`)** fixes the static world codebook, symbol pool permutation, entity-attribute schema, and underlying graph/rule tables (`world_seed = H("WORLD", exp_id, w)`). **Run Seed ID (`s`)** drives model initialization, shuffled episode ordering, distractor stream sampling, and coordinate noise across the world slice assigned to that stage (`episode_seed = H("EPISODE", base_seed, exp_id, split, s, w, condition_tag)`). In `E00.1`–`E00.4`, each pilot seed (`0–4`) sweeps all `25` pilot worlds (`100–124`) or its deterministic `5`-world non-overlapping partition indexed by `(s, episode_idx)` inside `100–124`, and each confirmatory seed (`5–14`) sweeps the held-out confirmatory pool (`125–149`) with zero world reuse across splits.
- **Authorized Seed Allocation & Statistical Power Caveat (`ADR-010`, `RPT-013 §3.2`, `§5.2`):** Under `ADR-010`, [`p00_baseline_and_evaluation_spec.md`](p00_baseline_and_evaluation_spec.md) line 25 and [`p00_compute_feasibility.md`](p00_compute_feasibility.md) line 28 are aligned to `5 pilot seeds (0–4)` (debugging, calibration, protocol validation) + `10 confirmatory seeds (5–14)` (frozen evaluation). Assigning `10` confirmatory seeds does **not** alter `ADR-009` calibration methodology or automatically guarantee adequate statistical power: power and uncertainty depend on the true independent unit of analysis (worlds/episodes vs. seed replicates) and cross-world variance, and pilot outcomes must never alter frozen confirmatory design (`ADR-009`).

### 1.2 Dense Observation Encoding & CPU Envelope (`ADR-002`)

- **Fixed Observation Width:** Every `obs_vec_f32` vector has dimension $d_{\text{obs}} \le 64$ (`float32`), built from world-remapped orthogonal or equiangular codebook vectors so frozen outer weights cannot memorize surface token indices.
- **CPU Footprint:** Every evaluated model must stay inside `10K–500K` total parameters and finish confirmatory seeds inside the verified `AMD Ryzen 7 5800H` / `14 GiB RAM` CPU envelope (`< 5 min` per seed on `E00.5` $T_{\max}=2000$).
- **Persistent State Footprint:** Except `BL-04 (Full Replay Oracle)`, persistent cross-session arrays must fit within `64–4096` float32 elements (`0.25 KB` to `16 KB`) and match byte budgets across compared stateful controls (`BL-02`, `BL-03`, `BL-04 Byte-Capped`).

---

## 2. Shared Runtime Contracts, Anti-Leakage & Byte-Parity Accounting

### 2.1 Persistent Byte-Parity Accounting Formula (`RPT-013 §3.3`)

Because architectures store persistent information across activation vectors $z_t$, key-value slot banks, mutable fast weights $M_t$, and carried optimizer/regularization buffers $S_t$, persistent footprint at boundary $t$ counts every mutable float32 array preserved across inputs or session boundaries:

$$\text{bytes}_{\text{persistent}}(t) = 4 \times \Big(\text{numel}(z_t) + \text{numel}(M_t^{\text{mutable}}) + \text{numel}(S_t^{\text{carried}})\Big)$$

- **Excluded:** Frozen outer parameters $(\theta, \phi, \psi)$ fixed at evaluation start, and purely transient forward-pass activations wiped at every session boundary.
- **Included:** Any online fast weights `M_t` (`Titans`, `LaCT`, `DeltaNet`, `Fast Weights`), `BL-03` KV keys/values/timestamps, continual parameter deltas (`BL-02`, `EWC`, `CBP`), and carried auxiliary tensors (`EWC` Fisher diagonals, `SI` path-integral accumulators, `CBP` unit-utility/age trackers, fast-weight momentum $S_t$).

### 2.2 Strictly Separated Model Input vs. Verifier Oracle Records

To prevent symbolic labels, perturbation types (`contradiction` vs. `novelty`), or metadata tags from leaking into model weights, the harness must separate **ModelInputPacket** from **VerifierOracleRecord**:

```json
{
  "run_meta": {
    "exp_id": "E00.1",
    "split": "pilot | confirmatory",
    "seed": 0,
    "world_id": 100,
    "baseline_id": "BL-02",
    "control_mode": "none | state_scramble | distractor_only | order_only_last | frozen_update | edge_swap | no_contradiction | random_surprise | zero_iter | cap_matched_k1 | frozen_weights | full_reset | fresh_init_single | rate_equalized",
    "param_count": 124000,
    "persistent_bytes_declared": 4096
  },
  "model_input": {
    "session_boundary_before": true,
    "wipe_transient_buffers": true,
    "is_query": false,
    "obs_vec_f32": [0.0],
    "obs_mask_f32": [1.0]
  },
  "verifier_oracle": {
    "step_idx": 0,
    "session_id": 0,
    "symbolic_tuple": ["e_07", "a_2", "v_11"],
    "target_class": 11,
    "meta_tags": {
      "band": "fast | med | slow",
      "shift_type": "none | abrupt | gradual",
      "perturbation": "entrench | contradiction | confirmation | novelty",
      "h6_regime": "none | unseen_comb | novel_prim_struct | novel_prim_ood | incomplete_seen | incomplete_unseen | cov_shift_seen"
    }
  }
}
```

### 2.3 Hard Session-Boundary Isolation & Fresh-Instance Reload Check (`ADR-003`)

- **Pure State-Handoff Signature:** During evaluation, every model exposes a stateless functional call `(obs_vec_f32, obs_mask_f32, is_query, persistent_state_in) -> (pred_logits, diag_state_info, persistent_state_out)`. Neither `verifier_oracle`, `step_idx`, `session_id`, nor external caches are visible to model code (except `BL-04 Oracle`).
- **Mandatory Fresh-Instance Reload Check:** Whenever `session_boundary_before == true`, `P01` conformance tests must verify that instantiating a **fresh clean model object** holding only frozen $(\theta, \phi, \psi)$, discarding all Python/PyTorch object caches, and passing only the serialized `persistent_state` byte buffer (explicitly verified against `bytes_persistent(t)`) produces **bit-identical** query predictions (`max |diff| == 0`). This guarantees zero uncounted hidden attributes, prompt buffers, or transient KV caches leak across session resets.
- **No Intermediate Token Rollouts (`H4` / `ADR-001`):** `H_psi` may iterate purely inside latent float32 tensors ($K_{\text{iter}}$ steps) and emit logits only at the terminal boundary readout.

### 2.4 Online Verifier & Unbundled Output Schema (`ADR-004`)

Every query or evaluation checkpoint logs one unbundled record (never collapsed into a single composite score):

```json
{
  "step_idx": 42,
  "query_id": "q_0042",
  "split_tag": "complete | incomplete | target_rev | target_keep | novel | bridge_2hop | unseen_comp | invariant | shift | unseen_or_incomplete",
  "probe_subregime": "none | unseen_comb | novel_prim_struct | novel_prim_ood | incomplete_seen | incomplete_unseen | cov_shift_seen",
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

## 3. Experiment-Specific Deterministic Task Schemas (`E00.1` to `E00.6`)

### 3.1 `E00.1`: Persistence Across Independent Processing Sessions

- **Links & Properties:** Tests `H1`, `H6` (`RQ-01`, `RQ-07`). Measures **State Persistence**, **State Stability**, and distractor **Interference Resistance** (see [`RPT-013 §1.1`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md)).
- **Generator Spec ([`E00_1_persistence_protocol.md`](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/E00_1_persistence_protocol.md)):**
  - World size: $E = 32$ entities, $A = 4$ attributes, $V = 16$ categorical values per world, plus a disjoint distractor pool $\mathcal{E}_{\text{dist}}$ ($|\mathcal{E}_{\text{dist}}| = 32$) never queried at probe time.
  - **Equiangular Codebook Margin Check (`Ratified Control ADR-011 D3-2`):** Because $E=32 > 24$ inside the entity slice, entity embeddings in $\mathbb{R}^{24}$ are sampled via deterministic Hadamard-subsampled / equiangular optimization (`max |<u_i, u_j>| <= 0.35`) and verified at world generation time so even under `50%` masked coordinates (`obs_mask_f32`), Bayes nearest-prototype recovery over known triples stays $100\%$ uniquely identifiable while `BL-01` drops to chance (`1/16`) after session wipes.
  - Encoding session $\mathcal{S}_1$: $N_{\text{facts}} \in \{8, 16, 24\}$ conflict-free unique-pair triples $(e_i, a_j, v_k)$.
  - Distractor gaps: $G \in \{0, 5, 20, 50\}$ isolated distractor sessions using observations strictly from $\mathcal{E}_{\text{dist}}$ matching encoding format with zero "distractor flag" leakage.
  - Probe session $\mathcal{S}_{\text{probe}}$: Queries $(e_i, a_j, ?)$ and incomplete cues $(\tilde{e}_i, a_j, ?)$ (`50%` masked dimensions indicated in `obs_mask_f32`).
- **Observation & Verifier Schema ($d_{\text{obs}} = 64$):** `[entity_proj (24d), attr_proj (8d), value_proj (24d), cue_mask (7d), is_query (1d)] = 64d` float32 (`value_proj` zeroed when `is_query == 1.0`). Zero phase or distractor tags appear inside `model_input`.
- **Baselines & Negative Controls:** `BL-01`, `BL-02` (`GRU` / Selective-SSM / `DeltaNet`), `BL-03` (KV slots + static `Engram`-style lookup control, byte-matched). Controls: **State-Scramble** (permute persistent state across sessions) and **Distractor-Only** (omit $\mathcal{S}_1$).
- **Calibration (`ADR-009`):** $\delta_{\text{persist}} = \max(3.0\,\hat{\sigma}_{\text{BL01}}/\sqrt{N}, 0.25\,(\hat{\mu}_{\text{oracle}}-\hat{\mu}_{\text{BL01}}))$ on pilot `seeds 0–4`.

### 3.2 `E00.2`: Sequential Observation Incorporation Without Full Replay

- **Links & Properties:** Tests `H2` (`RQ-02`, `RQ-07`). Measures sequential **Plasticity** (within-graph), bridge **State Persistence**, and within-graph **Interference Resistance** ([`RPT-013 §1.2`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md)).
- **Generator Spec ([`E00_2_sequential_incorporation_protocol.md`](../../Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/E00_2_sequential_incorporation_protocol.md)):**
  - Directed labeled DAG $\mathcal{G}$ with $V = 24$ nodes (orthonormal world basis in $\mathbb{R}^{24}$) and $R = 3$ relation types over $T \in \{12, 24, 36\}$ single-edge isolated sessions.
  - **Branching Decoy Constraint (Integration vs. Simple Accumulation; `Ratified Control ADR-011 D3-3`):** Every tested 2-hop source node $u$ must have at least one outgoing decoy edge $(u, r'_1, w')$ with $w' \neq w$, and every intermediate node $w$ must connect to distinct relation-conditioned targets, ensuring an unordered bag-of-edges or degree-popularity heuristic cannot resolve $(u, r_1 \circ r_2, ?)$. Bridge pairs cover both forward arrival order ($e_1$ in `[1, T/3]`, $e_2$ in `[2T/3, T]`) and reversed order.
- **Observation & Verifier Schema ($d_{\text{obs}} = 64$):** `[src_node_proj (24d), rel1_proj (7d), dst_node_proj (24d), rel2_proj (7d), hop_flag (1d), is_query (1d)] = 64d` (`dst_node_proj` zeroed on `is_query == 1.0`; `hop_flag` distinguishes single-hop vs. 2-hop queries).
- **Baselines & Negative Controls:** `BL-02` (`GRU` / `DeltaNet` / `TTT-KV` linear-attn parity), `BL-04 (Full Replay Oracle)`, `BL-04 (Byte-Capped Replay)`. Controls: **Order-Only / Last-Step** (`x_T` only), **Frozen-Update** (`M_t = M_0`), and **Edge-Swap / Shuffled-Binding Control (`Ratified ADR-011 D3-3`)** (permuting held-out `r_1` vs `r_2` relation tags at query time so unintegrated edge accumulators fail to distinguish genuine structural path composition from target frequency).
- **Calibration (`ADR-009`):** $\delta_{\text{bridge}} = \max(3.0\,\hat{\sigma}_{\text{frozen}}/\sqrt{N}, 0.20\,(\hat{\mu}_{\text{BL04\_oracle}}-\hat{\mu}_{\text{frozen}}))$ plus $O(1)$ update FLOP slope verification.

### 3.3 `E00.3`: Selective Belief Revision & Contradiction Detection

- **Links & Properties:** Tests `H5` (`RQ-06`, `RQ-05`) under `ADR-010` Option B. Measures **Selective Revision**, **Interference Resistance**, **Retention**, and uncertainty/surprise **Calibration** (`ECE`, $\text{AUROC}_{\text{contra}}$). `N_nov` provides non-contradictory contrast for $\text{AUROC}_{\text{contra}}$ only and does **not** evaluate `H6`. *(Frozen [`HYPOTHESES.md`](../HYPOTHESES.md) still retains the historical `RQ-06` token pending a separate amendment ADR.)*
- **Generator Spec ([`E00_3_contradiction_retention_protocol.md`](../../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/E00_3_contradiction_retention_protocol.md)):**
  - Disjoint pools $\mathcal{E}_A$ ($N_A = 8$ revised facts), $\mathcal{E}_B$ ($N_B = 16$ uncontradicted collateral facts), and $\mathcal{E}_C$ ($N_{\text{nov}} \in [8, 16]$ symbolic unseen novel facts per `ADR-011 D2b`; parameterized over `{8, 12, 16}` in `P01` pilot sweep prior to `Gate G1` freeze).
  - **Phase 1 (Entrenchment):** Present $(e_i, a_i, v_i^{(1)})$ for $\mathcal{E}_A$ and $(f_j, b_j, w_j)$ for $\mathcal{E}_B$ across $K_{\text{rep}} \in \{3, 5\}$ shuffled sweeps, drawing all attributes uniformly from shared world pool $\mathcal{A}_w$ (`|A_w| = 4`, **`ADR-011 D2a`**).
  - **Phase 2 (Perturbation):** Interleave (a) contradictions $(e_i, a_i, v_i^{(2)})$ ($v_i^{(2)} \neq v_i^{(1)}$), (b) confirmations $(f_j, b_j, w_j)$, and (c) genuine novel items $(g_k, c_k, u_k)$ ($g_k \in \mathcal{E}_C$, $c_k \in \mathcal{A}_w$, zero Phase-1 exposure, arriving once under high prior uncertainty $U_{t-1}$). Model inputs contain **zero phase counters or repetition tags**.
  - **Phase 3 (Probe):** Query all $\mathcal{E}_A$ ($v_i^{(2)}$), $\mathcal{E}_B$ ($w_j$), and $\mathcal{E}_C$ ($u_k$).
- **Observation & Verifier Schema ($d_{\text{obs}} = 64$):** `[entity_proj (24d), attr_proj (8d), value_proj (24d), padding_zeros (7d), is_query (1d)] = 64d` (`is_query` sets `value_proj` to zeros in Phase 3; event perturbation labels stay strictly in `verifier_oracle`).
- **Ratified `A_w` Rule & `N_nov` Pilot-Sweep Policy (`ADR-011 D2`, [`RPT-015`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-015_E00_3_N_nov_Sampling_and_Precision_Analysis.md)):**
  - **Shared World Attribute Pool (`ADR-011 D2a Option A`):** Replacing legacy `P00.6` disjoint group tags `(a, b, c)`, every attribute `(a_i, b_j, c_k)` is sampled uniformly from shared world pool $\mathcal{A}_w$ (`|A_w| = 4`) across $\mathcal{E}_A, \mathcal{E}_B, \mathcal{E}_C$, closing the `attr_proj (8d)` shortcut.
  - **Symbolic `N_nov` & Parameterized Pilot Sweep (`ADR-011 D2b`):** `N_nov` remains **symbolic within `[8, 16]`** (`AUROC` is prevalence-independent, so equalizing against $N_B=16$ or $N_A=8$ is unnecessary). During `P01` pilot calibration on `seeds 0-4` / **`worlds 100-124` only**, a parameterized generator sweep over `N_nov in {8, 12, 16}` measures empirical between-world heterogeneity $\tau_w$ and capacity pressure. The `N_nov` selection rule must be documented prior to confirmatory evaluation, **confirmatory `worlds 125-149` must never be used for tuning**, and the selected integer count must be frozen before `Gate G1` execution. Five analytical constraints govern selection:
  1. *Target Novelty Distribution:* Intended frequency and structure of unique `(g_k, c, u_k)` triples (`g_k \in \mathcal{E}_C`, zero Phase-1 exposure, arriving once under high prior uncertainty $U_{t-1}$).
  2. *Negative-Example Difficulty:* Whether novel triples provide discriminating non-contradictory contrast against both confirmations ($\mathcal{E}_B$) and contradictions ($\mathcal{E}_A$).
  3. *Estimator Precision:* Desired confidence-interval width on Phase-2 contradiction `AUROC` and Phase-3 novel acquisition accuracy.
  4. *Sampling Independence:* Episode-level dependence and true independent units across worlds and seeds.
  5. *Compute & `ADR-009` Calibration:* Fixed per-episode CPU budget and frozen pre-confirmatory rule evaluation.
- **Baselines & Negative Controls:** `BL-02`, `BL-03` (KV naive append/stale collision), `BL-04` (Replay + `EWC` / `A-GEM`). Controls: **No-Contradiction** and **Random-Surprise**.
- **Calibration (`ADR-009`):** $\gamma_{\text{MPME}} = 0.25$ on revised $A \to v^{(2)}$, collateral drift within No-Contradiction bounds, $\text{AUROC}_{\text{contra}} > \max(0.5 + 3.0\hat{\sigma}_{\text{rand}}, 0.65)$.

### 3.4 `E00.4`: Retrieval & Iterative Inference From Compressed Representations

- **Links & Properties:** Tests `H4`, `H6` (`RQ-04`, `RQ-01`, `RQ-07`). Isolates iterative latent reasoning depth $K_{\text{iter}}$, readout **Interference Resistance**, and **State Stability** ([`RPT-013 §1.4`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md)).
- **Generator Spec ([`E00_4_compressed_inference_protocol.md`](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/E00_4_compressed_inference_protocol.md)):**
  - Compositional graph per world with held-out multi-hop chains ($H_{\text{hops}} \in \{2, 3\}$) whose atomic edges $(e_m, r_m, e_{m+1})$ arrive across **separate sessions** and compress strictly below capacity ratio $\kappa = \text{bits}(z_t, M_t) / \text{bits}(X_{1:t}) < 0.25$.
  - **Non-Shortcut Graph Topology Guarantee (`Ratified Control ADR-011 D3-4`):** Intermediate nodes $e_2, e_3$ are never provided inside query vectors, each entity supports multiple relation-specific branches so marginal target frequency gives chance accuracy, and $H_\psi$ runs $K_{\text{iter}} \in \{1, 2, 4, 8\}$ internal recurrent latent passes with intermediate tokens prohibited. `dst_entity_proj` (`20d`) is zeroed at query time (`is_query = 1.0`). Beating **width-matched $K_{\text{iter}}=1$** at fixed $\kappa < 0.25$ isolates sequential multi-hop composition over compressed latent state from parameter count or short-output formatting.
- **Observation & Verifier Schema ($d_{\text{obs}} = 64$):** `[src_entity_proj (20d), dst_entity_proj (20d), rel_hop1 (6d), rel_hop2 (6d), rel_hop3 (6d), hop_count_onehot (4d), partial_flag (1d), is_query (1d)] = 64d` (atomic encoding fills `src_entity_proj`, `rel_hop1`, and `dst_entity_proj` with `hop_count=1, is_query=0`; multi-hop queries zero `dst_entity_proj` and fill `rel_hop1..H`, setting `partial_flag=1` when `50%` masked coordinates appear in `obs_mask_f32`).
- **Baselines & Negative Controls:** Width-matched $K_{\text{iter}}=1$, `Universal Transformer`-style depth-only control (zero cross-session memory), `BL-05` (offline non-continual predictor), `BL-04 Oracle` ($R^*$), Token-Scratchpad ref (`RQ-08`). Controls: **Zero-Iteration / Untrained-State** ($K_{\text{iter}}=0$ or $M_t=0$) and **Capacity-Matched $K_{\text{iter}}=1$**.
- **Calibration (`ADR-009`):** $\epsilon_{\text{suff}} = \min(0.25\,(\hat{\mu}_{\text{BL04\_oracle}}-\hat{\mu}_{\text{BL01}}) + 2.0\hat{\sigma}_{\text{oracle}},\; \text{pilot } K=1 \text{ gap})$ via $\Delta_{\text{suff}} = R(z_t, M_t) - R^*(X_{1:t})$.

### 3.5 `E00.5`: Continual Learning Under Abrupt and Gradual Distribution Shifts

- **Links & Properties:** Tests `H5` (`RQ-05`, `RQ-08`). `H6` follows ratified `ADR-010` + `ADR-011 D1` probe rules (`Option 1A` four-regime layout retaining `W_sig \ span(U_w)`, `Option 2A` `128` deterministic probes per checkpoint, and pilot calibration of $\gamma_{\text{MPME}}^{H6}$ on `seeds 0-4` alongside $\Delta_{\text{1factor}}$ with `N_eff = N_seeds = 5`): standard `E00.5` permutation-shift and gradual bit-flip tracking probe stability-plasticity and adaptation, not `H6` unseen/incomplete generalization. Direct `H6` evidence in `E00.5` remains conditional at runtime on satisfying all four `ADR-010` preconditions: *(a)* checkpoint sweeps ($t \in \{50, 200, 500, 1000, 2000\}$) evaluate explicit held-out unseen combinations or incomplete/masked input cues (`obs_mask_f32`) bound to `T_inv`; *(b)* matched parameter-parity nonpersistent controls (`BL-01` and `BL-05`) run on the exact same probes; *(c)* probed unseen/incomplete items receive zero training/adaptation steps (`N_adapt = 0` via isolated pre-checkpoint state snapshot replay); and *(d)* metrics report under isolated `split_tag = "unseen_or_incomplete"` plus unbundled `probe_subregime` separate from `T_shift` tracking ($a_{t,t}$, `FWT`). Deterministic four-regime generation rules, per-slice masking margins, and anti-leakage checks are ratified in [`e00_5_h6_probe_fixture_spec.md`](e00_5_h6_probe_fixture_spec.md) (**Owner-Ratified `ADR-011 D1`; Code Unbuilt / Unvalidated Pending Execution**).
- **Generator Spec ([`E00_5_distribution_shift_protocol.md`](../../Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/E00_5_distribution_shift_protocol.md)):**
  - Pilot horizon $T_{\max} = 200$ (`seeds 0–4`) and confirmatory $T_{\max} \in \{500, 1000, 2000\}$ (`seeds 5–14`), mixing **Core Invariant ($\mathcal{T}_{\text{inv}}$)** ($t \in [1, 20]$, read-only probes at $t \in \{50, 200, 500, 1000, 2000\}$) and **Non-Stationary Shifting ($\mathcal{T}_{\text{shift}}$)** (abrupt permutations every $K_{\text{abrupt}}$ tasks + Dohare-style gradual bit-flip drift).
  - **Plasticity Loss vs. Distribution Mismatch (`Ratified Control ADR-011 D3-5`):** Every shift tick grants an identical fixed adaptation budget $N_{\text{adapt}}$ steps. At each checkpoint $t$, evaluate a **Fresh-Init Single-Task Control** (identical model topology and $N_{\text{adapt}}$ steps trained freshly on $\mathcal{T}_{\text{shift}}(t)$ alone). Secular **loss of plasticity** is confirmed only when the Fresh-Init reference solves $\mathcal{T}_{\text{shift}}(t)$ while the continual learner degrades in $a_{t,t}$ alongside declining effective feature rank and rising dead-unit fraction (`<1%` active rate).
- **Observation & Verifier Schema ($d_{\text{obs}} = 64$):** `[task_context_proj (16d), stimulus_features (47d), is_query (1d)] = 64d`. Explicit shift-boundary bitmasks and regime tags are excluded from `model_input` to prevent conditional routing shortcuts.
- **Baselines & Negative Controls:** `BL-02` (SGD/Adam), `EWC`, `SI`, `A-GEM`, `DER++` (`BL-04`), `CBP`. Controls: **Frozen-Weights**, **Full-Reset**, and **Fresh-Init Single-Task**.
- **Calibration (`ADR-009`):** $\Delta_{\text{plast}}$ stays within $\pm 3.0\,\hat{\sigma}_{\text{early}}$ of pilot $T=200$, paired with $F_T < F_T^{\text{BL02}} - \text{MPME}$ on $\mathcal{T}_{\text{inv}}$.

### 3.6 `E00.6`: Multi-Timescale State Evolution

- **Links & Properties:** Tests `H3` (`RQ-03`, `RQ-08`, with `RQ-09` deferred per `ADR-008`). Isolates slow persistence, fast/medium plasticity, and cross-band interference ([`RPT-013 §1.3`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-013_Day001_Hypotheses_Audit_and_E00_Task_Schemas.md)).
- **Generator Spec ([`E00_6_multitimescale_protocol.md`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md)):**
  - $T = 600$ sequential episodes mixing orthogonal factors at $\tau_{\text{fast}} = 1$, $\tau_{\text{med}} = 20$ (`30` blocks), and $\tau_{\text{slow}} = 600$ with known Bayes-optimal ceiling $\hat{\mu}_{\text{bayes\_opt}}$.
  - **Anti-Slicing Mixing Transform (`Ratified Control ADR-011 D3-6`):** Concatenated latent factors `[fast (20d); med (20d); slow (16d)]` are multiplied by a per-world fixed $56 \times 56$ Haar-orthogonal mixing matrix $Q_{\text{mix}}$ so single-rate networks cannot separate timescales via static axis-aligned input coordinate slicing.
- **Observation & Verifier Schema ($d_{\text{obs}} = 64$):** `[mixed_obs_56d (56d), query_selector (7d), is_query (1d)] = 64d` (`target_class` $\in \{0 \dots 15\}$).
- **Baselines & Negative Controls:** Parameter-matched single-rate `BL-02` (fast/med/slow tuned), `BL-04` (Bounded Replay), `Hope`-style CMS (`C^{(1)}, C^{(2)}, C^{(3)}`). Control: **Rate-Equalized Control** ($C^{(1)} = C^{(2)} = C^{(3)}$).
- **Calibration (`ADR-009`):** $\delta_{\text{CMS}} = \max(3.0\,\hat{\sigma}_{\text{rate\_eq}}/\sqrt{N}, 0.15\,(\hat{\mu}_{\text{bayes\_opt}} - \hat{\mu}_{\text{single}}))$ on `seeds 0–4`.

---

## 4. Schema Readiness & Ratified `ADR-011` Decisions

| Item | Current State | Governance & Execution Status |
| :--- | :--- | :--- |
| Deterministic schemas (`E00.1`–`E00.6`) & 6 hardened controls | **Owner-Ratified (`ADR-011 D3`):** Disjoint `0-99`/`100-124`/`125-149` worlds, `E00.1` codebook `<= 0.35`, `E00.2` decoy + `Edge-Swap`, `E00.4` `dst_entity_proj = 0`, `E00.5` `Fresh-Init`, and `E00.6` orthogonal `56 x 56` `Q_mix` all ratified | `Spec Ratified`; code unbuilt and execution-unvalidated until `Implementation Scope` unlocks separately |
| `E00.5` `H6` probe fixtures (`e00_5_h6_probe_fixture_spec.md`) | **Owner-Ratified (`ADR-011 D1`):** `Option 1A` (four regimes + `W_sig \ span(U_w)`), `Option 2A` (`128` probes/ckpt), and `gamma_MPME^H6` calibrated during `P01` pilot `seeds 0-4` with `Delta_1factor` (`N_eff = 5`) | `Spec Ratified`; pilot calibration happens in `P01` (not confirmatory evidence) |
| `H6` ↔ `E00.3` linkage & Seed alignment | **Ratified (`ADR-010` Option B):** `E00.3` tests strictly `H5` (`N_nov` contrast only); `5` pilot (`0-4`) + `10` confirmatory (`5-14`) seeds; statistical-power caveat preserved | Frozen `HYPOTHESES.md` untouched |
| `E00.3` attribute pool & $N_{\text{nov}}$ | **Ratified (`ADR-011 D2`):** Shared world pool $\mathcal{A}_w$ (`|A_w|=4`) across $\mathcal{E}_A, \mathcal{E}_B, \mathcal{E}_C$; $N_{\text{nov}}$ stays symbolic in `[8, 16]` with parameterized `P01` pilot sweep `{8, 12, 16}` on `worlds 100-124` | Selection rule pre-documented; confirmatory `125-149` never tuned; frozen pre-`G1` |
| Implementation boundary | **`Implementation Scope: FROZEN`** | `0` `.py` files in `src/`, `tests/`, `experiments/` until separate implementation authorization |
