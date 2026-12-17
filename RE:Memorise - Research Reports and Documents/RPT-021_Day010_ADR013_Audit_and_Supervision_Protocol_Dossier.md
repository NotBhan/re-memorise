# `RPT-021`: Day 010 `ADR-013` / `ADR-014` Adversarial Audit & Supervision Protocol Decision Dossier

- **Report ID:** `RPT-021`
- **Date:** `2026-12-17` (`Day 010` / Working Session Day 8)
- **Authoring Role:** Day 010 Governance Audit & Scientific Interface Investigation Record
- **Targets Audited:** [`ADR-013_p01_environment_verification_interface_reconciliation.md`](../docs/proposals/ADR-013_p01_environment_verification_interface_reconciliation.md) (`PROPOSED`), [`ADR-014_wave1_implementation_proposal.md`](../docs/proposals/ADR-014_wave1_implementation_proposal.md) (`PROPOSED`), [`p01_software_architecture_and_interface_spec.md`](../docs/specifications/p01_software_architecture_and_interface_spec.md) (`P01 v1.2.1`), [`p00_synthetic_task_schemas.md`](../docs/specifications/p00_synthetic_task_schemas.md), [`p00_baseline_operational_parity_spec.md`](../docs/specifications/p00_baseline_operational_parity_spec.md), [`p00_metric_operationalization.md`](../docs/specifications/p00_metric_operationalization.md), [`e00_5_h6_probe_fixture_spec.md`](../docs/specifications/e00_5_h6_probe_fixture_spec.md), and `E00_1`-`E00_6` protocols
- **Verdict Recorded:** **`Revise ADR-013`** (`Hold owner ratification`), **`Revise ADR-014`** (`Hold pending ADR-013`), **`Implementation Scope: FROZEN`** (`0` `.py` files in `src/`, `tests/`, `experiments/`). **Sources are not sufficient to authorize `ADR-013` revision without prior owner scientific rulings (`S1`-`S4`, `E1`).**

---

## Executive Finding

Adversarial review of the unapproved [`ADR-013`](../docs/proposals/ADR-013_p01_environment_verification_interface_reconciliation.md) and [`ADR-014`](../docs/proposals/ADR-014_wave1_implementation_proposal.md) proposals uncovered a deeper scientific protocol gap inside `P00` and `P01 v1.2.1` alongside schema, byte-accounting, and test-inventory defects. Locking `Inputs(Agent.step) = (ModelInputPacket, PersistentStateBundle)` leaves `E00.5` (`T_inv`, `T_shift` `N_adapt`, `Fresh-Init Single-Task`), `E00.6` (`Hope-CMS` multi-timescale evolution), and `BL-04` (`ER`, `DER++`, `A-GEM`, `EWC`, `SI`, `CBP`) without an authorized runtime teaching-signal channel, because `obs_vec_f32 (64d)` in `E00.5` and `E00.6` carries zero target dims while world mappings `(Q_A, Q_B, U_w, V_w, f_w, g_w)` are regenerated fresh per held-out `world_id`. Separately, the audit invalidated generalizing `target_class = None` to every `is_query == False` step (`E00.3` Phase 2 is scored despite `is_query = False`), identified incompatible classification vs. regression specifications in `E00.5`, established that `E00.6` lacks a defined intra-episode causal sequence, and exposed physical-storage view/slice, optimizer-state, `__slots__`, and nested-mutation gaps in `ByteAuditor`.

---

## 1. Source Hierarchy & Five-Tier Evidence Ledger

1. **Explicitly Specified Requirements (`Class 1`):**
   - **Scope & Parity Rules:** [`CHARTER.md §4`](../docs/CHARTER.md#L43-L61) + [`ADR-003`](../docs/DECISIONS.md#L37-L45) separate State Persistence, Memory Adaptation, and Latent Inference. [`HYPOTHESES.md §2`](../docs/HYPOTHESES.md#L28-L34) mandates identical training data exposure, compute budget, and information access across controls.
   - **Packet & State Contract:** [`p00 §2.2`](../docs/specifications/p00_synthetic_task_schemas.md#L63-L81), [`§2.3`](../docs/specifications/p00_synthetic_task_schemas.md#L87-L89), [`P01 §3 #1`](../docs/specifications/p01_software_architecture_and_interface_spec.md#L121-L123), and [`P01 §4.1`](../docs/specifications/p01_software_architecture_and_interface_spec.md#L140-L144) define `obs_vec_f32 (64d)`, `d_in = 128`, `d_out = 24`, no target field in `ModelInputPacket`, and `StatefulAgent.step(packet, persistent_state_in) -> StepResult`.
   - **Ratified `E00` Fixtures:** [`e00_5_h6 §2.1-2.2`](../docs/specifications/e00_5_h6_probe_fixture_spec.md#L45-L53) samples `(Q_A, Q_B, U_w, V_w, f_w, g_w)` per `world_id` and presents `T_inv` (`P_seen`) *"alongside full labels"*; [`§2.3`](../docs/specifications/e00_5_h6_probe_fixture_spec.md#L63) sets *"No ground-truth label exists for `u_perp`"* (`novel_prim_ood`); [`p00 §3.5`](../docs/specifications/p00_synthetic_task_schemas.md#L181-L184) defines `T_shift` `N_adapt` + `Fresh-Init Single-Task` (`T_shift(t)`) with no label slice inside `64d` `obs_vec_f32`; [`p00 §3.6`](../docs/specifications/p00_synthetic_task_schemas.md#L191-L193) + [`ADR-011 D3-6`](../docs/DECISIONS.md#L144) lock `56 x 56` `Q_mix` leaving zero target dims in `E00.6`.
   - **`BL-04` Replay Payloads:** [`p00_baseline_operational_parity_spec.md §3`](../docs/specifications/p00_baseline_operational_parity_spec.md#L76-L85) specifies `[x_f32(128), y_f32(24)]` (`152f`) + `Head CE` for `ER`/`A-GEM`, and `+logits(24)` (`176f`) for `DER++`.
2. **Mathematically Entailed Implications (`Class 2`):**
   - Because `(f_w, g_w)` is regenerated fresh per `world_id` and `E00.5` `obs_vec_f32` (`16+47+1 = 64d`) carries zero target signal, unlabelled observations carry zero mutual information about held-out world targets; no learner can solve `E00.5` `T_inv`, `T_shift`, or `Fresh-Init` without a lawful supervision channel.
   - Zero unused dimensions exist in `E00.5` (`64d`) or `E00.6` (`56+7+1 = 64d`); embedding labels inside `obs_vec_f32` would violate `d_obs <= 64`, `56 x 56` `Q_mix`, and all `21` verified parity topologies (`[-0.68%, +0.11%]`).
3. **Supported but Underdetermined (`Class 3`):**
   - Choice among dual-op (`adapt` vs `query`), nullable `step(..., feedback=None)`, and tri-op (`query` / `observe` / `adapt`) signatures.
   - Whether `E00.1`-`E00.4` encoding uses observation-only learning (`feedback = None`, decoding `value_proj` / `dst_*_proj`) or also supplies explicit categorical supervision.
   - Whether `E00.6` episodes execute multi-step support-then-query cycles vs single-step prequential cycles.
4. **Entirely Unspecified (`Class 4`):**
   - Feedback timing in `E00.5` `T_shift` and `E00.6`, per-episode step count `K_ep` in `E00.6`, `query_selector (7d)` encoding in `E00.6`, and `meta_tags.band` tag on joint `E00.6` queries.
   - World-fixed vs. world-remapped value prototype basis in `E00.1`-`E00.4`, `E00.1` $\mathcal{E}_{\text{dist}}$ `value_proj` contents, `E00.4` masked nearest-prototype identifiability check under `50%` masking, `item_id` rules outside `E00.3`, `E00.3` Phase 3 `perturbation` tag, and `E00.2`/`E00.4`/`E00.5`/`E00.6` `symbolic_tuple` shapes.
5. **Contradictions Between Authoritative Documents (`Class 5`):**
   - [`RPT-003 §1`](RPT-003_Mathematical_Foundations_of_Latent_State_Systems.md#L24-L43) & [`P01 §4.1`](../docs/specifications/p01_software_architecture_and_interface_spec.md#L140-L144) omit $y_t$, conflicting with [`RPT-003 §2 #2`](RPT-003_Mathematical_Foundations_of_Latent_State_Systems.md#L43), [`e00_5_h6 §2.2`](../docs/specifications/e00_5_h6_probe_fixture_spec.md#L53), and [`parity §3`](../docs/specifications/p00_baseline_operational_parity_spec.md#L76-L85).
   - [`p00 §3.5`](../docs/specifications/p00_synthetic_task_schemas.md#L181) & [`E00_5`](../Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/E00_5_distribution_shift_protocol.md#L10) specify *"gradual bit-flip regression (adapted from Dohare et al. 2024 slowly-changing regression)"*, while [`p00 §2.2/§2.4`](../docs/specifications/p00_synthetic_task_schemas.md#L74-L103), [`metric §2.5`](../docs/specifications/p00_metric_operationalization.md#L59), and [`P01 §3`](../docs/specifications/p01_software_architecture_and_interface_spec.md#L125-L129) only define integer `target_class` and `is_correct`.
   - [`p00 §2.2 L76, L78-79`](../docs/specifications/p00_synthetic_task_schemas.md#L76-L79) & [`§2.4 L100`](../docs/specifications/p00_synthetic_task_schemas.md#L100) omit `"none"` (`band`, `perturbation`) and `"shift"` (`probe_subregime`), conflicting with [`e00_5_h6 §1 Table 1`](../docs/specifications/e00_5_h6_probe_fixture_spec.md#L23) and [`E00_6 L9`](../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L9).

---

## 2. `E00.1`-`E00.6` Information-Flow & Supervision Matrix

`Obs` = `ModelInputPacket`, `Sup` = teaching signal, `Perm?` = feedback permitted?, `Req?` = required?, `Sc?` = scored?, `PSt` = persistent state mutated?, `TSt` = transient state mutated?, `ModP` = weights/adapted parameters mutated?, `Qry?` = `is_query`, `Tim` = timing specified?, `Rep` = target representation specified?, `OpenQ` = open owner decision.

| Exp / Stage | Obs Available | Learning Target Available | Perm? | Req? | Sc? | PSt | TSt | ModP | Qry? | Tim | Rep | Source |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`E00.1` $\mathcal{S}_1$ Encode** | `[e(24), a(8), v(24), mask(7), 0]` | `v(24)` in `obs`; external `y` **OpenQ** (`BL-04`) | **OpenQ** | No *(if `v` decoded)* | No | Yes | Yes | Only adapted (`BL-04`) | `0` | N/A *(in `obs`)* | `24d` in `obs`; cat `y` **OpenQ** | [`p00 §3.1`](../docs/specifications/p00_synthetic_task_schemas.md#L130-L134) |
| **`E00.1` Distractors ($\mathcal{E}_{\text{dist}}$)** | `[e_dist(24), a(8), v?(24), mask(7), 0]` | None *(or dummy `v` **OpenQ**)* | No | No | No | Decay/drift only | Yes (`wipe` at boundary) | Frozen | `0` | N/A | **Unspecified** (`None` vs random `v`) | [`p00 §3.1`](../docs/specifications/p00_synthetic_task_schemas.md#L128-L133) |
| **`E00.1` $\mathcal{S}_{\text{probe}}$** | `[e(24), a(8), 0(24), mask(7), 1]` | **None** | **No** | No | **Yes** (`H1`, `H6`) | Read-only / isolated | Yes | No (`eval`) | `1` | N/A | Oracle `0..15` | [`p00 §3.1`](../docs/specifications/p00_synthetic_task_schemas.md#L132-L133) |
| **`E00.2` Edges `1..T`** | `[u(24), r1(7), v(24), r2(7), hop, 0]` | `v(24)` in `obs`; `BL-04 y` **OpenQ** | **OpenQ** | No | No | Yes | Yes | Only adapted (`BL-04`) | `0` | In `obs` | `24d` node vec; cat `0..23` **OpenQ** | [`p00 §3.2`](../docs/specifications/p00_synthetic_task_schemas.md#L141-L144) |
| **`E00.2` Query `T+1`** | `[u(24), r1(7), 0(24), r2(7), hop, 1]` | **None** | **No** | No | **Yes** (`H2`) | Read-only / isolated | Yes | No | `1` | N/A | Oracle `0..23` | [`p00 §3.2`](../docs/specifications/p00_synthetic_task_schemas.md#L143) |
| **`E00.3` Ph 1 Entrench** | `[e(24), a(8), v(24), 0(7), 0]` | `v(24)` in `obs`; `BL-04 y` **OpenQ** | **OpenQ** | No | No | Yes | Yes | Only adapted | `0` | In `obs` | `24d` vec in `obs` | [`p00 §3.3`](../docs/specifications/p00_synthetic_task_schemas.md#L152-L155) |
| **`E00.3` Ph 2 Perturb** | `[e(24), a(8), v(24), 0(7), 0]` | `v(24)` in `obs`; **never** `perturbation` tag | **OpenQ** *(strictly `0` tag leak)* | No | **Yes** (`AUROC_contra`, `U`, `varsigma`, `ECE`) | **Yes** | Yes | Only adapted | **`0`** | Pre-update assessment + update | `24d` in `obs` + oracle `perturbation` | [`p00 §3.3`](../docs/specifications/p00_synthetic_task_schemas.md#L153-L165), [`E00_3`](../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/E00_3_contradiction_retention_protocol.md#L9-L18) |
| **`E00.3` Ph 3 Probe** | `[e(24), a(8), 0(24), 0(7), 1]` | **None** | **No** | No | **Yes** (`H5`) | No | Yes | No | `1` | N/A | Oracle `v^{(2)}`/`w_j`/`u_k` | [`p00 §3.3`](../docs/specifications/p00_synthetic_task_schemas.md#L154-L155) |
| **`E00.4` Edge Encode** | `[src(20), dst(20), r1..3(18), hop(4), p, 0]` | `dst(20)` in `obs`; `BL-04 y` **OpenQ** | **OpenQ** | No | No | Yes | Yes | Only adapted (`BL-04`) | `0` | In `obs` | `20d` entity vec | [`p00 §3.4`](../docs/specifications/p00_synthetic_task_schemas.md#L173) |
| **`E00.4` Multi-Hop Query** | `[src(20), 0(20), r1..3(18), hop(4), p, 1]` | **None** | **No** | No | **Yes** (`H4`, `H6`) | No (`BL-05-UT = 0 B`) | Yes (`K_iter`) | No | `1` | N/A | Oracle `0..23` (mask check gap) | [`p00 §3.4`](../docs/specifications/p00_synthetic_task_schemas.md#L171-L174) |
| **`E00.5` `t=0` Sanity (`128`)** | `[c_inv(16), stim(47), 1]` + mask | **None** | **No** | No | **Yes** (~6.25% check) | **No** (`N_adapt=0`) | Yes (isolated reload) | No | `1` | N/A | `0..15` (`None` on `ood`) | [`e00_5_h6 §3 #5`](../docs/specifications/e00_5_h6_probe_fixture_spec.md#L83) |
| **`E00.5` `T_inv` (`t=1..20`)** | `[c_inv(16), u(23), v(24), 0]` *(0 target dims)* | **Missing channel:** `"alongside full labels"` (`0..15`) | **Yes** | **Yes** | Optional train trace | **Yes** | Yes | Adapted / `BL-04`; outer $(\theta,\phi,\psi)$ frozen | `0` | Paired w/ `t=1..20` pres | `0..15` (`4 f_w(u)+g_w(v)`) | [`e00_5_h6 §2.1-2.2`](../docs/specifications/e00_5_h6_probe_fixture_spec.md#L45-L53) |
| **`E00.5` `T_shift` (`t=21..T_max`)** | `[c_shift(16), stim(47), 0/1]` *(0 target dims)* | **Missing channel:** shifted labels during `N_adapt` | **Yes** (adapt) / **No** (eval) | **Yes** | **Yes** ($a_{t,t}$, $P_T$, `FWT`) | **Yes** | Yes | Adapted / `BL-04`; `BL-01`/`BL-05` frozen | `0` (adapt) / `1` (eval) | Partial (`metric §2.5` after `N_adapt` window) | **Contradiction** (`regression` vs `target_class: int`) | [`p00 §3.5`](../docs/specifications/p00_synthetic_task_schemas.md#L181-L184), [`metric §2.5`](../docs/specifications/p00_metric_operationalization.md#L59-L61) |
| **`E00.5` `Fresh-Init` Ctrl** | Identical `T_shift(t)` stim on fresh init | Identical `N_adapt` pairs from `T_shift(t)` | **Yes** (fit) -> **No** (eval) | **Yes** | **Yes** | Reset per ckpt `t` | Yes | Trained `N_adapt` steps on `T_shift(t)` only | `0` -> `1` | Same `N_adapt` window | Same as `T_shift` | [`p00 §3.5`](../docs/specifications/p00_synthetic_task_schemas.md#L182), [`P01 §2.1`](../docs/specifications/p01_software_architecture_and_interface_spec.md#L89) |
| **`E00.5` `H6` (`1,2a,3` = `112` + `P_seen`)** | `[c_inv(16), stim(47), 1]` + mask | **None** | **No** | No | **Yes** (`H6` / `R_T`) | **No** (`bundle_sha256` immutable, `N_adapt=0`) | Yes (isolated reload) | **No** | `1` | N/A | `0..15` (`bayes_opt=1.0`) | [`e00_5_h6 §§1-3`](../docs/specifications/e00_5_h6_probe_fixture_spec.md#L17-L83) |
| **`E00.5` `H6` (`2b`: `novel_prim_ood`, `16`)** | `[c_inv(16), u_perp(23), v(24), 1]` | **None** | **No** | No | Calib (`U_t`, `p_max`, drift), **not** label acc | **No** (`N_adapt=0`) | Yes (isolated reload) | **No** | `1` | N/A | **`None`** (`target_class=None`, `bayes_opt=None`) | [`e00_5_h6 §2.3`](../docs/specifications/e00_5_h6_probe_fixture_spec.md#L63), [`§5.1`](../docs/specifications/e00_5_h6_probe_fixture_spec.md#L108) |
| **`E00.6` Episodes `1..600`** | `[Q_mix@factors(56), sel(7), is_q]` *(0 target dims)* | **Missing channel:** labels `0..15` | **Yes** (support) / **No** (query) | **Yes** | **Yes** (`H3`) | **Yes** | Yes | Adapted / `Hope-CMS` | **Undefined** (`0`+`1` vs preq `1`) | **Unspecified** (`OpenQ`) | `0..15` (`bayes_opt`) | [`p00 §3.6`](../docs/specifications/p00_synthetic_task_schemas.md#L189-L195), [`E00_6`](../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L5-L18) |

---

## 3. Adaptation-Interface Comparison (`A`, `B`, `C`, `D`)

Designs compared:
- **A:** Two methods `adapt(packet, feedback, state)` and `query(packet, state)`.
- **B:** Single method `step(packet, state, feedback=None)`.
- **C:** Evaluator protocol-stage dispatch using an explicit `SupervisionPolicy` with stage-specific entrypoints (excluding stateful callbacks).
- **D:** Pure functional tri-op interface aligned to the tripartite thesis: `query(packet, state) -> QueryResult`, `observe(packet, state) -> (DiagResult, state)`, and `adapt(packet, feedback, state) -> (DiagResult, state)`, governed by an explicit `(exp_id, stage)` `SupervisionPolicy`.

| Criterion | A: `adapt` + `query` | B: `step(packet, state, feedback=None)` | C: Stage-Dispatched Policy | D: Tri-Op (`query`, `observe`, `adapt`) |
| :--- | :--- | :--- | :--- | :--- |
| **Obs/Feedback Isolation** | High (`query` takes 0 feedback); awkward for unlabelled `observe` (`E00.1-E00.4`) | Medium (`feedback=None` bypassable unless guarded) | Strong if stage stays outside `ModelInputPacket` | Strongest: `query` & `observe` take 0 `feedback`; `adapt` requires closed `LearningFeedback` |
| **Frozen `P00` Packet Compat** | Keeps 5-field `ModelInputPacket` | Keeps 5-field `ModelInputPacket` | Keeps 5-field `ModelInputPacket` | Keeps 5-field `ModelInputPacket`; fills `P00 §2.3` gap |
| **`P01` State Handoff** | Splits `step` into 2 ops | Minor change (`+ feedback=None`) | Changes `P01 §4.1` dispatch | Replaces overloaded `step()` with 3 pure `PersistentStateBundle` ops |
| **`Fresh-Init` Parity** | High (`N_adapt` `adapt` + `query`) | Needs guard for symmetric `feedback` | High | Exact 1:1 `adapt()` + `query()` across `Fresh-Init` and continual baselines |
| **`BL-01`-`BL-05` Parity** | Ambiguous for `BL-01` during `observe` | Blurs frozen eval vs `BL-04` gradient update | Clean | `BL-01`/`BL-03b`/`BL-05` treat `adapt`/`observe` as `0 B` verified no-ops (`bundle_sha256` constant) |
| **`Hope-CMS` Compat** | Step clock advances on `adapt` | Ambiguous whether `query` ticks `C=(1,10,50)` | Clean if clock in `adapt`/`observe` only | Explicit: `cms_step` ticks in `observe`/`adapt`, frozen during `query` |
| **Session Boundaries** | Preserved | Conflates boundary-before-query vs update | Preserved per stage | Preserved across all 3 pure ops |
| **Serialization (`REMST01`)** | Clean | Clean | Clean (if zero closures) | Clean (`Tier 2` reload checked after any op) |
| **Byte Accounting** | Identical `B_persistent_payload` | Risk of retained feedback temp tensors | Clean if stateless dispatch | Traces `BL-04` `[x, y]` labels directly to `adapt(..., feedback)` billed in `B_tensor` |
| **FLOPs Accounting** | `E00.3 Ph 2` pre-update read blurs | Conflates `FLOPs_inf` and `FLOPs_upd` | Separate counters per stage | `query -> FLOPs_inf`; `observe`/`adapt -> FLOPs_upd` (`observe` returns pre-update `U`, `varsigma` for `E00.3 Ph 2`) |
| **Leakage Prevention** | `is_query` cannot block `feedback` on distractors | `is_query -> None` fails `E00.3 Ph 2` distinction | Policy table blocks illegal stages | Static signature separation + declarative `(exp_id, stage)` `SupervisionPolicy` |
| **Testability / Audit** | Static check cannot separate `observe` vs `adapt` | Runtime-only guard for `feedback` | Clear audit in `src/eval/` | Type-level separation + runtime spy (`test_eval_agent_boundary_isolation`) |

---

## 4. `E00.5` Objective Analysis

Both discrete classification and Dohare-style slowly-changing regression appear in the sources (`p00 §3.5 L181`, `E00_5 L10` vs. `e00_5_h6 L46`, `P01 §3`, `metric §2.5`):
- **Unified `16`-Class Classification (`T_inv` + `T_shift`):** Keeps `d_out = 24` logits, single Cross-Entropy loss across `T_inv`, `T_shift`, `BL-04`, and `Fresh-Init`, unchanged `[x_f32(128), y_f32(24)]` (`152f`/`176f`) parity, and unchanged `QueryEventRecord` (`target_class`, `is_correct`, `p_max`, `entropy`, `ECE`, $a_{t,t}$). Requires updating/re-scoping the literal *"regression"* wording in `p00 §3.5` and `E00_5`.
- **Dual Objective (`16`-Class `T_inv`/Abrupt + Scalar Regression on Gradual `T_shift`):** Preserves Dohare regression phrasing directly, but requires dual `CE` vs. `MSE` loss branches in `BL-04`/`DER++`/`Fresh-Init`, nullable scalar regression fields in `LearningFeedback` and `QueryEventRecord`, and explicit handling of non-comparable accuracy vs. MSE metrics in `P00.6 §2.5`.

---

## 5. `E00.6` Causal Sequence Analysis (`tau = (1, 20, 600)`)

- Existing `p00 §3.6` and `E00_6` define `600` episodes with Fast (`tau = 1`, *"Session-local ephemeral bindings changing every episode"*), Medium (`tau = 20`, `30` blocks), Slow (`tau = 600`), `[Q_mix(56) @ factors, query_selector(7), is_query(1)]`, joint queries combining all 3 bands, and `Hope-CMS` `C=(1, 10, 50)` vs. `Rate-Equalized` `C=(1, 1, 1)`.
- **Causal Impossibility Under Single-Step Prequential Execution:** If an episode is 1 step predicting then revealing `y_t`, ephemeral Fast bindings changing independently per episode cannot be bound before the episode's query is answered.
- **Compatible Multi-Step Support+Query Interpretation:** Running `K_sup >= 1` labelled support steps (`is_query=0`) followed by `K_qry >= 1` query steps (`is_query=1`) inside each of the `600` episodes aligns with both `"Session-local ephemeral bindings"` (`E00_6 L6`) and `is_query (1d)` (`p00 §3.6 L193`), but requires owner ratification of exact `K_sup`, `K_qry`, `session_boundary_before` placement, `query_selector (7d)` bits, `meta_tags.band` on joint queries, and whether `Hope-CMS` $C^{(\ell)}$ ticks per step or per episode.

---

## 6. Baseline Parity Analysis (`E00.1`-`E00.4` vs. `BL-04` & `E00.3` Ph 2)

- **Value/Node Prototype Basis Gap:** `p00 §1.2 L30` specifies world-remapped codebooks, and `p00 §3.2 L141` uses an orthonormal world basis in $\mathbb{R}^{24}$. If value/destination prototype vectors in `value_proj` / `dst_node_proj` / `dst_entity_proj` are randomly rotated per held-out `world_id in 100..149`, frozen outer readout weights $H_\psi$ cannot map retrieved vectors to categorical targets `0..15` / `0..23` without teaching labels or a shared readout prototype basis.
- **`BL-04` Replay Advantage vs. Input-Copy Shortcut:** Supplying `BL-04` with `y_f32(24)` labels (`Head CE`) when candidates see `obs_vec_f32` alone violates [`HYPOTHESES.md §2 #4`](../docs/HYPOTHESES.md#L33). Storing raw `is_query=0` packets (`value_proj != 0`) with `y_f32` teaches the head to copy `value_proj` directly and fails on `is_query=1` (`value_proj=0`).
- **Remaining `E00` Spec Gaps:** `E00.1` $\mathcal{E}_{\text{dist}}$ `value_proj` semantics (`dummy` vs `0`/`None`), `E00.4` `50%` masked Bayes nearest-prototype identifiability check (`bayes_optimal_prob` under `partial_flag=1`), `E00.3` Phase 3 `perturbation` tag, and `item_id` format outside `E00.3` remain undefined.

---

## 7. Remaining Technical Blockers (`ADR-013` / `ADR-014` Audit Record)

In addition to scientific decisions `S1`-`S4` and `E1`:
- **`ByteAuditor` (`ADR-013 §2.C.2` vs `P01 §5`):**
  1. `StorageLike` lacks `.nbytes()` and `TensorLike` lacks `.storage_offset()`, making `(storage_ptr, byte_len)` undercount equal-size disjoint buffer slices (`buf[:16]` vs `buf[16:32]`) and overcount unequal slices while mismatched with NumPy `ctypes.data` views.
  2. No structural traversal specification for `Optimizer.state` dicts (`P01 §5 L184`), declared `mutable_slots()` vs frozen/transient buffers (`L172, L175, L187`), `__slots__`-only classes (`vars()` raises `TypeError`), in-place mutation of nested containers, unsupported tensor dtypes / retained `.grad`, or strict canonical JSON flags.
- **`7` Information-Flow Invariants & `16 -> 17` Test Reconciliation (`ADR-014`):**
  - Wave 1 only verifies Invariants `1` (`EnvStepTruth` outside `ModelInputPacket`) and `4` (`PersistentStateBundle`) structurally on generators/mocks, and checks `contracts/__init__.py` telemetry omission (`Invariant 5`); runtime enforcement of Invariants `2`, `3`, `5`, and `6` (`StatefulAgent.step()` / `baselines/` AST) requires Wave 2.
  - Adding `tests/leakage/test_eval_agent_boundary_isolation.py` increases `Gate G1` suites from `16` to `17` (`10` Wave 1 + `7` Wave 2), yet `ADR-013 §2.D.1` left the `"16"` count untouched in `P01 §7.3 L235` and `Gate G1 L26/L164`, and Wave 2 still lacks an explicit test verifying `VerifierOracleRecord` construction, `E00.3` `(run_id, item_id)` joins, and telemetry disk-read isolation (`Invariant 7`).

---

## 8. Explicit Owner-Decision Register

### Category 1: Scientific Protocol Decisions *(Must Come First)*
1. **`S1`: Online Supervision Channel:** Adopt a closed, pure-functional `LearningFeedback` channel strictly separate from `ModelInputPacket` and `VerifierOracleRecord` (recommended), vs. changing `64d` observation vectors or unsupervised-only execution. *(Clarifies `P00 §2.3`, modifies `P01 §4.1` via owner ADR.)*
2. **`S2`: Supervision Protocol Scope (`E00.1`-`E00.6`):** Decide whether `LearningFeedback` runs strictly on `E00.5` (`T_inv`, `T_shift` `N_adapt`, `Fresh-Init`) + `E00.6` support (`E00.1`-`E00.4` observation-only) **or** symmetrically across all `E00.1`-`E00.6` adaptation/encoding phases (`BL-04` parity alignment). *(Requires `P00 §§3.1-3.6` clarification addendum via owner ADR.)*
3. **`S4`: `E00.5 T_shift` Objective:** Resolve unified `16`-class `target_class` vs. dual `CE` (`T_inv`/abrupt) + scalar Dohare regression `MSE` (gradual `T_shift`). *(Owner ADR resolving `P00 §3.5`/`E00_5` vs `P01 §3`/`metric §2.5`.)*
4. **`S3`: `E00.6` Intra-Episode Sequence & Cadence:** Fix intra-episode `K_sup`/`K_qry` step cadence, `session_boundary_before` resets, `query_selector (7d)`, joint `meta_tags.band`, and `Hope-CMS` step-clock unit (`step` vs `episode`). *(Fills unspecified `P00 §3.6` / `E00_6` hole via owner ADR.)*

### Category 2: Runtime Interface Decisions
5. **`I1`: Pure Agent Interface (`Tri-Op` vs `Dual-Op` vs `Single-Op`):** Select tri-op `query` / `observe` / `adapt` governed by declarative `(exp_id, stage)` `SupervisionPolicy` (recommended) vs. `step(..., feedback=None)`. *(Recorded in revised `ADR-013` -> `P01 v1.2.2`.)*
6. **`I2`: Enum, `None`, `split_tag`, `item_id` Schema Closure:** Pin exact per-protocol `target_class | None` & `bayes_optimal_prob | None` rules, `TaskMetaTags` (`band`, `perturbation`, `h6_regime` vs `probe_subregime`), `E00.4` masked margin verification, and `item_id` / `symbolic_tuple` schemas. *(Recorded in revised `ADR-013` -> `P01 v1.2.2` + `P00` clarification addendum.)*

### Category 3: Evaluation & Baseline Parity Decisions
7. **`E1`: `E00.1`-`E00.4` Value Basis & `BL-04` Masked Replay Parity:** Ratify whether value/node prototypes use a world-shared readout basis or world-remapped bases paired with symmetric supervised labels (`S2`), plus `E00.1` $\mathcal{E}_{\text{dist}}$ semantics.
8. **`E2`: Wave 2 Test Reconciliation:** Update `16 -> 17+` test-group counts across `P01 §7.3` & `Gate G1` and add explicit `VerifierOracleRecord` / `E00.3 (run_id, item_id)` join / telemetry write-only verification to Wave 2.

### Category 4: Accounting & Software Architecture Decisions
9. **`A1`: `ByteAuditor` Complete Spec:** Add `.nbytes()`/`.storage_offset()` view handling, `OptimizerLike` traversal, `mutable_slots()` separation, `__slots__` + nested container checks, dtype/`.grad` rules, and canonical JSON specification inside revised `ADR-013`.
10. **`A2`: Wave 1 Unlock (`ADR-014`):** Keep `ADR-014` held until `S1`-`S4`, `E1`-`E2`, `I1`-`I2`, `A1` -> `ADR-013` (`P01 v1.2.2`) are ratified; verify `Python 3.14.10` CPU `torch` wheel availability under `uv 0.5.9` before unlocking Wave 1 (`ADR-015` remains deferred for Wave 2).

---

## 9. Recommended Order of Ratification & Sufficiency Verdict

1. **Ratify Scientific Clarification ADR (`S1 -> S2 -> S4 -> S3 -> E1`)** while keeping `Implementation Scope: FROZEN`.
2. **Revise and Ratify `ADR-013` (`P01 v1.2.2` + `I1`, `I2`, `E2`, `A1`)** and propagate updates into `P01` and `Gate G1`.
3. **Revise and Ratify `ADR-014` (`Wave 1`, `A2`)** aligned to ratified `P01 v1.2.2` (`28` paths, `10` CPU tests).

**Sufficiency Verdict:** **Not ready to revise `ADR-013` or approve `ADR-014` until `S1`-`S4` and `E1` are explicitly decided by the project owner.**
