# Specification: `P01` Software Architecture & Interface Contracts (`P01 v1.2.1 — ERRATA RECONCILIATION`)

> **Work Package:** `P01` Gate `G1` Pre-Code Preparation (Unlocked via [`ADR-011`](../DECISIONS.md) on `2026-12-11`; Historical `v1.2` Baseline Accepted at `f7966fb` via [`ADR-012`](../DECISIONS.md) on `2026-12-12`; `v1.2.1` Errata Accepted via `ADR-012` Renewed Owner Approval on `2026-12-16`)  
> **Disposition & Approval Status:** **`P01 v1.2.1 — ERRATA RECONCILIATION` (`ACCEPTED AS CURRENT ENGINEERING SPECIFICATION — DESIGN READY WITH EXPLICIT LIMITATIONS`, superseding historical `v1.2` baseline at [`f7966fb`](../DECISIONS.md))**. **`Implementation Scope: FROZEN`** (`ADR-013` deferred; `0` `.py` files authorized).  
> **Governing Baseline:** [`CHARTER.md`](../CHARTER.md), [`DECISIONS.md` (`ADR-000`..`ADR-012`)](../DECISIONS.md), [`p00_baseline_and_evaluation_spec.md`](p00_baseline_and_evaluation_spec.md), [`p00_baseline_operational_parity_spec.md`](p00_baseline_operational_parity_spec.md), [`p00_synthetic_task_schemas.md`](p00_synthetic_task_schemas.md), [`e00_5_h6_probe_fixture_spec.md`](e00_5_h6_probe_fixture_spec.md), [`p00_metric_operationalization.md`](p00_metric_operationalization.md), [`p00_compute_feasibility.md`](p00_compute_feasibility.md)  
> **Revision Posture (`v1.2.1`, Errata Reconciled `2026-12-12`, Renewed Approval `2026-12-16`):** Preserves committed `P01 v1.2` (`commit f7966fb`, original `2026-12-12` `ADR-012` acceptance) as the historical baseline and preserves all `P00` approved research definitions, module architecture, and frozen experimental protocols unchanged. Incorporates four verified post-sign-off errata fixes (`§1` comment, `§2.1` canonical `derive_child_seed` alignment matching all 13 `REM_SEED_V1` golden test vectors, `§5` `B_persistent_payload` heading typo + Memory Byte Parity citation repair replacing misattributed `ADR-005` references, and `§6`/`§7.3` `11` families vs. `21` Table 2.1 topologies and `4 KB` cutoff clarity) without architectural changes. **`Implementation Scope: FROZEN`** (`0` `.py` files in `src/`, `tests/`, `experiments/`; no implementation, training, benchmark execution, or sweep authorized). Execution readiness and empirical validation remain **not established**.

---

## 1. Acyclic Repository Module Contracts (`src/` & `tests/`)

All runtime code built **after** separate explicit implementation authorization enforces strict physical and import-time separation between pure typed schemas (`contracts/`), static infrastructure (`core/`), world generators (`envs/`), evaluated systems (`baselines/`), evaluator-only ground truth (`verification/`), unbundled metrics (`metrics/`), pilot calibration (`calibration/`), and orchestration (`eval/`):

```text
src/
├── contracts/
│   ├── packets.py          # Closed ModelInputPacket (read-only observations; zero oracle fields)
│   ├── state.py            # PersistentStateBundle, TensorSlotEntry, MetadataScalarEntry, MutableInventory
│   └── telemetry.py        # Normalized RunManifestRecord, BoundaryAuditRecord, QueryEventRecord
├── core/
│   ├── seed_derivation.py  # Versioned SHA-256 domain-separated PRNG seed tree & canonical encoders
│   ├── serialization.py    # Deterministic canonical binary encoder/decoder & bundle SHA-256 checksum
│   └── byte_auditor.py     # Unified Memory Byte Parity (B_tensor + B_nonTensor + B_metadata) & attr-diff auditor
├── envs/
│   ├── common.py           # Shared Haar/equiangular generators, PartitionGuard, World/Episode RNG streams
│   └── e00_1.py ... e00_6.py  # Pure deterministic synthetic generators emitting (ModelInputPacket, VerifierOracleRecord)
├── baselines/
│   ├── interfaces.py       # Pure functional StatefulAgent Protocol + declared mutable_slots() contract
│   └── bl_01.py ... bl_05.py  # Registered integer parity wrappers (exact P_exact inside 100K +/- 1%) + Hope-CMS
├── verification/
│   ├── oracle.py           # VerifierOracleRecord scorer + E00.3 paired Phase-2/Phase-3 join validator
│   └── leakage_checks.py   # Runtime t=0 H6 sanity guard, read-only N_adapt=0 probe check & boundary checks
├── metrics/                # Unbundled ADR-004 computations (Retention, Plasticity, BWT, FWT, ECE, AUROC, eta_upd)
├── calibration/            # ADR-007 / ADR-011 pilot_calibration_manifest builder & pre-G1 E00.3 N_nov selector
└── eval/                   # Mediating stream runner connecting envs -> baselines -> verification -> byte_auditor -> telemetry

tests/
├── unit/                   # E00.1..E00.6 shape, equiangular <= 0.35, decoy, Q_mix, and mask-margin checks
├── determinism/            # RNG domain separation, golden SHA-256 seed vectors, world-vs-episode independence
├── leakage/                # Closed ModelInputPacket schema, AST import-boundary graph, oracle exclusion, t=0 chance
├── serialization/          # PersistentStateBundle byte round-trip, same-env exact 0.0 reload, cross-env tolerance
├── accounting/             # Generalized B_tensor/B_nonTensor/B_metadata auditing, buffer/Python-heap/frozen-weight integrity
├── parity/                 # P_exact match on baselines, Charter <= +/-5% ceiling on candidates, BL-04 INFEASIBLE_UNDER_CAP
└── conformance/            # Calibration manifest provenance, confirmatory tuning ban, failure isolation, G1 dry-run
```

### 1.1 Mechanically Enforced Import-Boundary Graph (`test_import_boundaries`)

An AST static dependency checker executed during `Gate G1` CI rejects any violation of this DAG:
1. `src/contracts/` imports **standard library and array typing primitives only** (zero internal repo imports).
2. `src/core/` imports **only** `src/contracts/` + standard library/numeric array primitives (`numpy`).
3. `src/envs/` imports **only** `src/contracts/`, `src/core/`, and standard library / `numpy` (forbidden from importing `src/baselines/`, `src/verification/`, `src/calibration/`, `src/eval/`, or PyTorch).
4. `src/baselines/` imports **only** `src/contracts/`, `src/baselines/interfaces.py`, and numeric/DL layers (strictly **forbidden** from importing `src/envs/`, `src/verification/`, `src/calibration/`, `src/eval/`, or reading `pilot_calibration_manifest.json`).
5. `src/verification/` imports `src/contracts/`, `src/core/`, and `src/metrics/` (**forbidden** from importing `src/baselines/` internals).
6. `src/eval/` is the sole orchestrator permitted to import `envs/`, `baselines/`, `verification/`, `core/`, `metrics/`, and `calibration/`.

---

## 2. Deterministic PRNG Hierarchy, Canonical Identities & Partitioning

### 2.1 Versioned Byte-Level Seed Derivation (`No Shared RNG Streams`)

Global `random`, `numpy.random`, or `torch.random` state is prohibited. Every random draw uses a standalone local PRNG instance (`PCG64DXSM`) seeded strictly from a deterministic SHA-256 derivation tree:

- **Canonical Byte Framing (`No Delimiter Ambiguity`):** Every string `s` encodes as `bytes_frame(s) = u32_le(len(b)) + b` where `b = s.encode("utf-8")` and `u32_le` is unsigned 32-bit little-endian; signed integers use `i64_le` (`8` bytes); unsigned integers use `u64_le` (`8` bytes). Every root and child hash runs `SHA256_u64(preimage)` returning `int.from_bytes(sha256(preimage).digest()[:8], "little", signed=False)`:
  - `world_seed = SHA256_u64(bframe("REM_SEED_V1") + bframe("WORLD") + bframe(exp_id) + i64_le(world_id))`
  - `init_seed = SHA256_u64(bframe("REM_SEED_V1") + bframe("MODEL_INIT") + bframe(exp_id) + bframe(split) + i64_le(seed_id) + bframe(condition_tag))`
  - `episode_root_seed = SHA256_u64(bframe("REM_SEED_V1") + bframe("EPISODE") + u64_le(base_seed) + bframe(exp_id) + bframe(split) + i64_le(seed_id) + i64_le(world_id) + bframe(condition_tag) + i64_le(episode_id))`
  - `derive_child_seed(parent_seed, domain, version="v1") = SHA256_u64(bframe("REM_SEED_V1") + bframe("CHILD") + u64_le(parent_seed) + bframe(domain) + bframe(version))`
- **Known-Answer Test Vectors (`base_seed=0, exp_id="E00.5", split="pilot", seed_id=0, world_id=100, condition_tag="none", episode_id=0`):**
  - `world_seed = 11831157078061792166` (`0xa430b6ada7b8bba6`)
  - `init_seed = 1692781229813492188` (`0x177df78f4d7b69dc`)
  - `episode_root_seed = 18076322530010751184` (`0xfadbff918eae60d0`)
  - World child streams (`v1`): `world_geometry = 14025414995880297875` (`0xc2a448a100e1c593`), `codebook = 5511393052245151752` (`0x4c7c66c7c8a0d008`), `graph_topology = 6457254142113987545` (`0x599cc66e251fbbd9`), `orthogonal_mixing = 2487117838822278447` (`0x2284047f418a052f`), `invariant_rules = 8852547355196865021` (`0x7ada90eaafd539fd`).
  - Episode child streams (`v1`): `presentation_order = 7392483903329153512` (`0x669760f169ba31e8`), `distractor_sampling = 16585212089752770389` (`0xe62a8285fe3a5755`), `shift_schedule = 8850983284389675868` (`0x7ad5026712f7835c`), `task_specific_randomness = 9621578499583932212` (`0x8586b6ab063c7734`), `fresh_init_task@t=50 = 8011706157675529735` (`0x6f2f4c4d750f4607`).
- **Domain-Separated Child Streams (`derive_child_seed(s_parent, domain, "v1")`):**
  - Under `world_seed` (invariant to `split`, `seed_id`, `condition_tag`, and `episode_id`):
    1. `world_geometry` (coordinate projections, entity/relation bases `Q_A`, `Q_B`)
    2. `codebook` (equiangular prototypes `U_w`, `V_w`, shared `A_w`)
    3. `graph_topology` (DAG structure, branching decoys, held-out multi-hop paths)
    4. `orthogonal_mixing` (`56 x 56` Haar matrix `Q_mix` in `E00.6`)
    5. `invariant_rules` (`(f_w, g_w)` mappings, `T_inv` assignments, `P_seen`/`P_unseen` split)
  - Under `episode_root_seed` (invariant across independent sibling streams; perturbing distractors never perturbs presentation order or shift timing):
    1. `presentation_order` (fact/edge interleaving and batch ordering)
    2. `distractor_sampling` (`E_dist` draws and distractor gaps `G` in `E00.1`)
    3. `shift_schedule` (`T_shift` transitions and Dohare bit-flips in `E00.5`)
    4. `task_specific_randomness` (per-probe mask resampling, Phase-2 shuffling in `E00.3`, `E00.6` stream noise)
- **Model Initialization Scope (`Explicit Rule`):**
  - Outer pretrained parameters `(theta, phi, psi)` are initialized per `(exp_id, split, seed_id, condition_tag)` using `init_seed` and held **identical across all `world_id` instances inside a seed** (`25` pilot or `25` confirmatory worlds) during meta-training/evaluation, isolating world variance from init variance while preventing world-specific weight tuning. Inside `E00.5 Fresh-Init Single-Task` controls (`ADR-011 D3-5`), each fresh probe spawns from `derive_child_seed(episode_root_seed, f"fresh_init_task@t={checkpoint_t}", "v1")` (matching the `t=50` vector above).

### 2.2 Canonical Run Identity & Exact Seed/World Partition Guard (`ADR-011 D3-1`)

Every run carries a globally unique **Canonical Run Identity**:
`RunKey = (exp_id: str, split: Literal["meta_train", "pilot", "confirmatory"], seed_id: int, world_id: int, condition_tag: str, episode_id: int)`

| Split | Explicit Allowed `seed_id` Domain | Explicit Allowed `world_id` Domain | Purpose & Statistical Independence Rule |
| :--- | :---: | :---: | :--- |
| **`meta_train`** | `100 <= seed_id <= 999` (`PartitionGuard` rejects `seed_id < 0` or `0 <= seed_id <= 14`) | `0 <= world_id <= 99` | Fits offline outer weights only (`0` overlap with eval worlds/seeds). |
| **`pilot`** | `0 <= seed_id <= 4` (`N_seeds_pilot = 5`) | `100 <= world_id <= 124` (`M_w = 25`) | Calibration & `E00.3` `N_nov` / `E00.5` `gamma_MPME^H6` estimation (`ADR-007`, `ADR-011`). |
| **`confirmatory`** | `5 <= seed_id <= 14` (`N_seeds_conf = 10`) | `125 <= world_id <= 149` (`M_w = 25`) | Frozen-bound confirmatory testing only (zero tuning permitted). |

- **Statistical Aggregation Hierarchy (`Explicit Non-Inflation Rule`):** Reusing `seed_id in 0..4` across `25` pilot worlds creates `125` `(seed, world)` cells, and `seed_id in 5..14` across `25` confirmatory worlds creates `250` `(seed, world)` cells. These **must never be treated as `125` or `250` independent seeds**:
  1. Seed-level summaries (`ADR-007` MPME denominators) average within each `seed_id` across its `25` worlds first, giving **`N_eff = N_seeds`** (`5` in pilot, `10` in confirmatory).
  2. World-clustered estimators (`RPT-015` cluster SEs) compute world means across seeds per `world_id` (`M_w = 25` held-out worlds), keeping repeated checkpoints, episodes, and items inside each `(seed_id, world_id)` trajectory clustered.

### 2.3 Per-Experiment Generator Config Contracts & Invariants (`E00.1`..`E00.6`)

| Exp ID | Generator Config Contract | Verified Construction Invariants (`Raised as SpecViolationError` if Unmet) |
| :--- | :--- | :--- |
| **`E00.1`** | `E00_1Config(world_id, seed_id, episode_id, n_facts in {8,16,24}, distractor_gaps=(0,5,20,50), control_mode)` | `E=32, A=4, V=16, |E_dist|=32`; **`max_{i != j} |<u_i, u_j>| <= 0.35`** (`ADR-011 D3-2`); `value_proj (24d)` zeroed when `is_query=true`. |
| **`E00.2`** | `E00_2Config(world_id, seed_id, episode_id, horizon_T in {12,24,36}, control_mode)` | Acyclic unique 2-hop answers on `V=24, R=3`; **every 2-hop source `u` has >= 1 outgoing decoy edge `(u, r'_1, w')` with `w' != w`**; supports `edge_swap` query permutation (`ADR-011 D3-3`). |
| **`E00.3`** | `E00_3Config(world_id, seed_id, episode_id, k_rep in {3,5}, n_nov in {8,12,16}, control_mode)` | `N_A=8, N_B=16`; shared pool **`A_w` (`|A_w|=4`)** across `E_A, E_B, E_C` (`ADR-011 D2a`); **`n_nov` in `{8,12,16}`** allowed only in `pilot` (`worlds 100-124`) before pre-`G1` lock, single frozen `n_nov_frozen` enforced in `confirmatory` (`worlds 125-149`, `ADR-011 D2b`). |
| **`E00.4`** | `E00_4Config(world_id, seed_id, episode_id, hops in {2,3}, control_mode)` | Multi-branch non-shortcut graph; `kappa < 0.25`; **`dst_entity_proj (20d)` strictly `0.0` whenever `is_query=true`** (`ADR-011 D3-4`). |
| **`E00.5`** | `E00_5Config(world_id, seed_id, episode_id, t_max in {200,500,1000,2000}, h6_allow_state_write=False, n_adapt_probe=0, fresh_init_n_adapt, h6_probe_sampling="per_checkpoint_world_seed", control_mode)` | `Q_A in O(23)`, `Q_B in O(24)`, `T_shift` full `47d` bases (`D1a`). Active checkpoints filter `{0, 50, 200, 500, 1000, 2000}` by `<= t_max` (**`3 x 128 = 384` probe forwards in `t_max=200` pilot; `6 x 128 = 768` in `t_max=2000` confirmatory**). At `t=0`, evaluates the `t=50` sanity set; for `t >= 50`, probes generate deterministically per `(world_seed, checkpoint_t)` with `P_seen`/`P_unseen` partition fixed per `world_id` and independent fresh-instance `N_adapt=0` read-only reload per query. Supports **`Fresh-Init Single-Task`** (`D3-5`). |
| **`E00.6`** | `E00_6Config(world_id, seed_id, episode_id, t_horizon=600, control_mode)` | Factors `tau=(1,20,600)` `[20d;20d;16d]` multiplied by **`56 x 56` Haar `Q_mix`**: generated in **`float64` (`max_{i,j} |(Q_f64^T Q_f64 - I)_{ij}| <= 1e-12`)**, then cast to `float32` enforcing **elementwise max-abs entry norm `max_{i,j} |(Q_f32^T Q_f32 - I)_{ij}| <= 1e-5`** (`ADR-011 D3-6`). |

---

## 3. Normalized Data Contracts & `ADR-004` Telemetry Schemas (`src/contracts/`)

1. **`ModelInputPacket` (`Closed Dataclass -- Unknown/Oracle Fields Rejected`):**
   - Exact schema: `{session_boundary_before: bool, wipe_transient_buffers: bool, is_query: bool, obs_vec_f32: float32[64], obs_mask_f32: float32[64]}` (`concat -> d_in = 128` at agent entry; `__slots__`, frozen, rejects arbitrary extra keys at construction).
   - **Boundary Flag Semantics (Identical Across Every Baseline):** Both `session_boundary_before` and `wipe_transient_buffers` are legitimate, explicit session-boundary signals present symmetrically for `BL-01`..`BL-05` and candidate models (`p00_synthetic_task_schemas.md §2.2`). Every model uses them identically to clear intra-session transient caches while preserving only its declared `PersistentStateBundle`. Neither flag leaks split, distraction status, contradiction/novelty role, or H6 regime.
2. **`VerifierOracleRecord` (`src/verification/` Only):**
   - `{step_idx: int, session_id: int, item_id: str, symbolic_tuple: list[str], target_class: int, bayes_optimal_prob: float, meta_tags: {band, shift_type, perturbation, h6_regime}}`. Paired Phase-2/Phase-3 `E00.3` linkage joins via `(run_id, item_id)`.
3. **Normalized `ADR-004` Telemetry Schemas (Explicit `1 : K : M` Cardinality, Unbundled):**
   - **`RunManifestRecord` (`1` record per canonical `RunKey`):** `{run_id: sha256_hex, canonical_key, baseline_id, control_mode, param_count_actual, param_count_target, mutable_byte_cap, feasibility_status: Literal["FEASIBLE", "INFEASIBLE_UNDER_CAP"], calibration_manifest_sha256, spec_hashes, git_sha, software_env}`.
   - **`BoundaryAuditRecord` (`K` records per run, emitted at every `session_boundary_before` or checkpoint):** `{run_id, boundary_idx, step_idx, bytes_tensor, bytes_non_tensor, bytes_metadata, bytes_total, bundle_sha256, frozen_integrity_sha256, kappa_compression_ratio, cosine_state_drift, dead_unit_fraction, effective_feature_rank}`.
   - **`QueryEventRecord` (`M` records per run, one per query):** `{run_id, step_idx, episode_id, query_id, item_id, split_tag, probe_subregime, pred_class, target_class, is_correct, pred_probs_summary: {p_max, entropy, prior_uncertainty_U, surprise_varsigma}, efficiency_tuple_eta_upd: {flops_update, flops_inference, cpu_wall_ms}}`.

---

## 4. `StatefulAgent` Interface, `PersistentStateBundle` & 3-Tier Reload Verification

### 4.1 Unified Functional Agent Contract (`Consistent Across §§1, 3, 4`)

Every model wrapper implements one pure transition signature (`PersistentStateBundle` is passed explicitly as the second argument, never embedded inside `ModelInputPacket`):

```python
StatefulAgent.step(
    packet: ModelInputPacket,
    persistent_state_in: PersistentStateBundle | None,
) -> StepResult  # (pred_logits: float32[24], diag_state_info: DiagInfo, persistent_state_out: PersistentStateBundle)
```

### 4.2 Formal `PersistentStateBundle` Schema & Binary Framing (`src/contracts/state.py`, `src/core/serialization.py`)

- **Structure:** `{schema_version: "1.0.0", agent_id: str, byte_cap_declared: int, tensors: tuple[TensorSlotEntry, ...], metadata: tuple[MetadataScalarEntry, ...], non_tensor_payload: bytes}`, where:
  - `tensors` contains `(name: str, shape: tuple[int, ...], dtype: Literal["float32","float16","int64","int32","bool"], raw_bytes_le: bytes)` sorted strictly lexicographically by `name`;
  - `metadata` contains `(key: str, value_type: Literal["int64","uint64","float64","bool"], encoded_le: bytes)` sorted strictly lexicographically by `key`;
  - `non_tensor_payload` stores canonical UTF-8 JSON for any explicitly declared non-tensor heap objects (must equal `b""` for standard pure-tensor models).
- **Binary Envelope & Checksum:** `serialize(bundle)` emits `b"REMST01\x00" || uint32_le(len(header_json)) || header_json_utf8 || concat(raw_bytes_le)` and computes `bundle_sha256 = SHA256(serialized_bytes)`. `deserialize(bytes)` rejects any magic/schema/length mismatch.

### 4.3 Three-Tier Reload & Boundary Semantics (`ADR-003`)

Instead of conflating serialization correctness with cross-architecture floating-point noise, `P01` conformance enforces three separate checks (`p00_synthetic_task_schemas.md §2.3`):

1. **Tier 1 -- Serialization Round-Trip Integrity (Universal):** For all environments, `serialize(deserialize(raw)) == raw` (`bundle_sha256` identical byte-for-byte, zero dtype truncation or slot reordering).
2. **Tier 2 -- Same-Environment Deterministic Reload Identity (Primary `Gate G1` Requirement):** Under pinned single-thread deterministic CPU execution (`OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1`, identical software/hardware), reloading serialized `persistent_state_out` into a **brand-new `StatefulAgent` instance** holding only frozen outer weights yields **`max |logits_reloaded - logits_continuous| == 0.0`**. In `E00.5 H6` (`128` read-only queries at each active checkpoint), each query reloads `state_ckpt(t)` into an isolated fresh instance (`allow_state_write=False`) and asserts `bundle_sha256(persistent_state_out) == bundle_sha256(state_ckpt(t))`.
3. **Tier 3 -- Cross-Environment Numerical Equivalence (Portability Tolerance):** Only when comparing logs across different BLAS libraries, Python versions, or CPU ISAs (never used as primary `P01` test pass criteria), validate explicit tolerance `max |logits_envB - logits_envA| <= 1e-4` with matching predicted class argmax when margins exceed `1e-3`.

Boundary state resets (`BL-02b NoConv` vs `Conv4 +192f`, `BL-03a` `r_{t-1}` wipe across `session_boundary_before`, `BL-01`/`BL-03b`/`BL-05`/`BL-05-UT` `0 B` persistent bundle) follow [`p00_baseline_operational_parity_spec.md §2.2`](p00_baseline_operational_parity_spec.md).

---

## 5. Generalized Persistent-State vs. Heap & Process Accounting (`Memory Byte Parity`)

To prevent heap allocator jitter, serialization header framing, transient working tensors, or process RSS from contaminating **Memory Byte Parity** capacity comparisons ([`CHARTER.md` Part II §7](../CHARTER.md), [`ADR-003`](../DECISIONS.md), and [`p00_baseline_operational_parity_spec.md §1.3 & §3`](p00_baseline_operational_parity_spec.md); note [`ADR-005`](../DECISIONS.md) governs 200-Day Research Scope Prioritization), `ByteAuditor` (`src/core/byte_auditor.py`) separates **five distinct byte quantities**:

| Category | Exact Formula / Scope | Role (`Memory Byte Parity` Capacity vs. Leakage vs. Compute) |
| :--- | :--- | :--- |
| **1. Persistent Tensor State (`B_tensor`)** | Exact `sum(tensor.numel() * tensor.element_size())` over unique physical storages (`storage.data_ptr()`) for declared `z_t`, `M_t`, `Delta_theta_adapt`, carried regularization/optimizer buffers `S_t`, writable `nn.Module.buffers`, and tensor replay items (`float32` = `4 * numel`). | **Primary persistent mutable budget term.** |
| **2. State Metadata & Non-Tensor Objects (`B_metadata + B_nonTensor`)** | `B_metadata = sum(fixed_le_bytes)` (`int64/uint64/float64 = 8 B`, `bool = 1 B`); `B_nonTensor = len(non_tensor_payload)` (canonical UTF-8 JSON bytes; must equal `0 B` for pure-tensor architectures). | **Included inside persistent mutable budget (`B_persistent_payload`)** alongside `B_tensor`. |
| **3. Serialized State Bundle (`B_serialized`)** | `len(serialize(bundle)) = 12 B magic/len + len(header_json_utf8) + B_persistent_payload`. | Audited for serialization integrity; envelope header logged separately so framing strings do not shrink `256 B` caps. |
| **4. Transient Working Memory** | Intra-step forward activations, autograd graphs released post-update, and temporary buffers cleared on `wipe_transient_buffers == true`. | **Excluded** from `C_byte` persistent cap (`0` cross-session carry enforced via Tier 2 fresh-instance reload `0.0`). |
| **5. Process RSS (`B_process`)** | OS process resident set size measured externally by `psutil` / `/proc/self/status`. | **Compute feasibility & concurrency headroom only (`§8`); NEVER used inside persistent mutable byte accounting.** |

- **Governing Memory Byte Parity Compliance Inequality (`B_persistent_payload`):**
  $$B_{\text{persistent\_payload}}(t) = B_{\text{tensor}}(t) + B_{\text{metadata}}(t) + B_{\text{nonTensor}}(t) \le C_{\text{byte}}, \qquad C_{\text{byte}} \in \{256, 1024, 4096, 16384\}$$
- **Binary Structural Leakage Diagnostic Only (`object_leakage_audit`):** Diffing `vars(agent)` and `vars(submodules)` before and after `step()` acts strictly as a **binary structural leak detector** verifying zero undeclared attributes, dynamic lists/dicts, or Python reference retention (`UnaccountedStateError` if violated). Python heap deltas (`sys.getsizeof`, `gc` counts, allocator fragmentation, container header bytes) are **never** substituted for `B_persistent_payload` or counted toward `C_byte`.
- **Six Explicit Object Accounting Rules:**
  1. *Shared Tensor References:* Intentional aliasing across views is deduplicated once per `(storage.data_ptr(), byte_len)` during live auditing, while canonical `serialize()` rejects aliasing across distinct tensor slots so capacities cannot be hidden.
  2. *Container Overhead:* CPython `dict`/`list`/`tuple` wrapper headers are excluded once flattened into typed `TensorSlotEntry`/`MetadataScalarEntry`; arbitrary Python objects kept on the agent must serialize into `non_tensor_payload` and bill full UTF-8 byte length to `B_nonTensor`.
  3. *Optimizer State:* Meta-training optimizer state is destroyed before evaluation. Any test-time optimizer tensors/scalars updated across steps (`BL-04`, `Hope-CMS`, test-time adaptors) MUST reside in `PersistentStateBundle.tensors`/`metadata` and count toward `B_persistent_payload`.
  4. *Replay Storage (`ER`, `DER++`, `A-GEM`):* Replay sample floats count in `B_tensor`; reservoir counters (`n_seen`, `write_idx`, `2 x 8 = 16 B`) count in `B_metadata` (remaining within existing `4 KB`/`16 KB` headrooms of `p00_baseline_operational_parity_spec.md §3`).
  5. *RNG State:* Environment PRNG generators stay inside `src/envs/` (`0 B` billed to agent). Any agent utilizing internal stochasticity at evaluation time (`BL-04` reservoir sampling) either computes deterministic hashes from declared step counter `n_seen` (`B_metadata`) or stores its full generator state inside `metadata`/`nonTensor`.
  6. *Framework Buffers (`nn.Module.buffers`):* Mutable persistent buffers (`r_{t-1}`, `Mamba` `conv_state`, `DNC` `L_t/p_t/u_t`) count in `B_tensor`; read-only buffers (positional encodings, `Engram` static LUT) are verified bit-identical under `frozen_components_snapshot` (covering all non-mutable parameters, non-mutable buffers, frozen empty optimizer dicts, and agent config attributes).
- **`BL-04` Joint Capacity Enforcement:** When `(C_byte, plastic_scope)` violates `B_persistent_payload(t) <= C_byte`, `RunManifestRecord` records `INFEASIBLE_UNDER_CAP` without bypassing accounting (`Full-Backbone` requires `control_mode = "full_backbone_uncapped"`).

---

## 6. Parameter Parity Alignment (`<= +/- 5%` Governing vs `+/- 1%` Realized Baselines)

Clarifying the two distinct tolerances in [`p00_baseline_and_evaluation_spec.md §1`](p00_baseline_and_evaluation_spec.md) and [`p00_baseline_operational_parity_spec.md`](p00_baseline_operational_parity_spec.md):
1. **Charter Governing Parity Ceiling (`All Future Candidate & Baseline Systems`):** Total outer trainable parameters remain within **`<= +/- 5%`** of `P_target = 100,000` (**`[95,000, 105,000]`**).
2. **Realized Registered Baseline Parity (`Exact P_exact in [99,320, 100,111]`, `[-0.68%, +0.11%]`):** Every registered `P00` baseline in [`p00_baseline_operational_parity_spec.md §2`](p00_baseline_operational_parity_spec.md) already satisfies the tighter **`+/- 1%`** (`[99,000, 101,000]`) band; `tests/parity/` asserts **exact integer equality** (`count_params(model) == P_exact`) across all `11` registered baseline/control families (`BL-01`, `BL-02a`, `BL-02b`, `BL-02c`, `BL-02d`, `BL-03a`, `BL-03b`, `BL-04`, `BL-05`, `BL-05-UT`, `Hope-CMS`), spanning all `21` Table 2.1 parameterized configurations, and never relaxes `P_exact`:
   - `BL-01`: `100,069` | `BL-02a` (`h=64/96/128`): `99,983 / 99,923 / 99,981` | `BL-02b` (`NoConv` / `Conv4`): `99,940..100,039` / `99,984..100,041` | `BL-02c/d` (`d_mat=8..64`): `99,565..99,694` | `BL-03a` (`KV-NoLink` / `Full-DNC`): `100,099` | `BL-03b` (`Engram`): `99,947` | `BL-04` (Shared trunk): `100,111` | `BL-05` (`JEPA`): `100,019` | `BL-05-UT` (`4x107`): `99,320` | `Hope-CMS` (`d_cms=182`): `99,952`.

---

## 7. `Gate G1` Calibration Provenance, `E00.3` Selection Algorithm & Mandatory Tests

### 7.1 Immutable `pilot_calibration_manifest.json` Provenance (`ADR-007`, `ADR-011`)

Before any confirmatory run (`seeds 5-14`, `worlds 125-149`), `src/calibration/` generates an immutable manifest signed with:
- `software_git_sha`, `seed_derivation_version = "REM_SEED_V1"`,
- `spec_sha256_map` (SHA-256 digests of `p00_metric_operationalization.md`, `p00_synthetic_task_schemas.md`, `e00_5_h6_probe_fixture_spec.md`, `p00_baseline_operational_parity_spec.md`, and this spec),
- `pilot_run_ids` (exact `run_id` hashes for all `seeds 0-4` / `worlds 100-124` pilot episodes),
- Frozen `ADR-009` bounds, frozen `E00.5` `gamma_MPME^H6` + `Delta_1factor` (`N_eff = N_seeds = 5` across seed summaries), and frozen `n_nov_frozen in {8, 12, 16}` (`E00.3`).
Any mismatch against `spec_sha256_map` or missing `pilot_calibration_manifest.json` aborts confirmatory evaluation with `CalibrationProvenanceError`.

### 7.2 Pre-Registered `E00.3` Pilot `N_nov` Selection Algorithm (`Zero Discretion`)

Executed strictly on pilot **`seeds 0-4` (`N_seeds = 5`)**, **`worlds 100-124` (`M_w = 25`)** over candidate set `C_nov = [8, 12, 16]` (never referencing `AUROC` point height so fixture chasing is impossible). Let $A_{s,w}(b, n) = \text{AUROC}_{\text{contra vs nov}}$ inside episode `(seed s, world w)` for required comparator $b \in \{\text{BL-02a}, \text{BL-02b}, \text{BL-02c}, \text{BL-02d}, \text{BL-03a}, \text{BL-04 feasible}\}$ (`C_byte in {4 KB, 16 KB}`):

- **Exact Estimators & Statistical Units (`ADR-007` + `RPT-015` Aligned):**
  - **Seed-Level Cross-Seed Std (`hat_sigma_seed`, `N_eff = N_seeds = 5`):** Within each seed $s \in \{0..4\}$, average first across valid pilot worlds $\bar{A}_s(b, n) = \frac{1}{|W_{\text{valid}}|} \sum_{w \in W_{\text{valid}}} A_{s,w}(b, n)$, then compute:
    $$\hat{\sigma}_{\text{seed}}(b, n) = \sqrt{\frac{1}{N_{\text{seeds}} - 1}\sum_{s=0}^{4}\big(\bar{A}_s(b, n) - \bar{A}_\cdot(b, n)\big)^2}$$
  - **World-Clustered SE (`SE_cluster(n)`, `M_w = |W_valid|` World Units):** Within each pilot world $w \in W_{\text{valid}}$, compute world mean $\bar{A}_{\cdot, w}(b, n) = \frac{1}{5}\sum_{s=0}^4 A_{s,w}(b, n)$, then compute the direct empirical world-cluster SE (capturing both within-world noise and empirical between-world heterogeneity $\hat{\tau}_w$, while logging $\hat{\tau}_w^2$ separately in telemetry):
    $$\widehat{\text{SE}}_{\text{cluster}}(b, n) = \sqrt{\frac{1}{|W_{\text{valid}}|(|W_{\text{valid}}| - 1)}\sum_{w \in W_{\text{valid}}}\big(\bar{A}_{\cdot, w}(b, n) - \bar{A}_{\cdot, \cdot}(b, n)\big)^2}, \qquad \text{SE}_{\text{cluster}}(n) = \operatorname{median}_{b \in \{\text{BL-02c/d}, \text{BL-03a}\}} \widehat{\text{SE}}_{\text{cluster}}(b, n)$$
    *(Median aggregation prevents a single broken comparator from skewing world precision.)*

1. **Hard Eligibility Filter (`Must Pass All Four to Stay in E_elig`):**
   - *(a) Run Integrity:* At least `23 / 25` pilot worlds (`92%`, `|W_valid| >= 23`) and `5 / 5` seeds complete cleanly without NaNs/failures across all required `E00.3` comparators (`<= 2` deterministic isolated failures max).
   - *(b) CPU Budget Margin:* Mean pilot per-seed wall time stays below the `ADR-002` `5 min/seed` ceiling (`p00_compute_feasibility.md §2`).
   - *(c) Seed Stability Check:* `max_b hat_sigma_seed(b, n) <= 0.25` and `|W_valid| >= 23` so world-clustered $\text{SE}_{\text{cluster}}(n)$ is finite and stable.
   - *(d) Anti-Saturation Guard (`E_B` Collateral Capacity Check):* Under the tightest active `E00.3` persistent-state cap (`C_byte = 4 KB` across non-replay stateful models `BL-02c/d`, `BL-03a`), seed-level Phase-3 accuracy on uncontradicted collateral pool `E_B` clears chance (`1/16`) by `> 3 * hat_sigma_eb_seed / sqrt(5)`.
2. **If `E_elig` Is Empty:** Halt `Gate G1` immediately with `CalibrationSelectionFailure` (do **not** silently fall back to `8/12/16` or tune on `worlds 125-149`).
3. **Diminishing-Returns & Parsimony Rule (`0.0015` Tolerance Justified by `RPT-015 §3.2`):**
   - Compute `SE_min = min_{n in E_elig} SE_cluster(n)`.
   - In [`RPT-015 §3.2`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-015_E00_3_N_nov_Sampling_and_Precision_Analysis.md#L63-L72), the full `{8 -> 16}` analytical clustered-SE spread at `AUC = 0.80` (`tau_w in [0.05, 0.10]`) spans only `[0.0015, 0.0018]` (`< 5%` of total `SE ~ 0.030`), whereas a coarser `0.005` tolerance would exceed the entire `{8..16}` spread and force `n = 8` blindly. Setting tolerance `delta_SE = 0.0015` selects higher `N_nov` iff extra novel items reduce `SE_cluster(n)` meaningfully beyond `0.0015`:
     select the **smallest `n in E_elig`** satisfying `SE_cluster(n) - SE_min <= 0.0015`.
   - **Deterministic Tie-Breaking (`Parsimony Aligned: 8 -> 12 -> 16`):** Any floating tie within `1e-9` breaks strictly in order **`8 -> 12 -> 16`** toward minimal persistent capacity pressure (`RPT-015 §3.3`), matching the smallest-`n` rule cleanly without contradiction. Freeze `n_nov_frozen` in `pilot_calibration_manifest.json` before `Gate G1`, and never modify this selection algorithm after observing confirmatory `worlds 125-149`.

### 7.3 Mandatory `Gate G1` Test Suite (`16` Required Test Groups in `tests/`)

| Group | Test Name | Requirement Established (`Automatic G1 Failure if Any Fails`) |
| :--- | :--- | :--- |
| `unit` | `test_e00_task_invariants` | Shapes (`d_obs=64`), `E00.1` `<= 0.35`, `E00.2` decoy + `Edge-Swap`, `E00.3` uniform `A_w` (`|A_w|=4`), `E00.4` `dst_entity_proj==0` & `kappa < 0.25`, `E00.5` `W_sig \ span(U_w)` + `384`/`768` counts + mask margin `>= 0.15`, `E00.6` `float64`/`float32` `Q_mix`. |
| `unit` | `test_partitions_and_run_key` | Valid `Canonical RunKey` partitions (`100..999` / `0..4` / `5..14` seeds; `0..99` / `100..124` / `125..149` worlds); raises `PartitionViolationError` on any violation. |
| `determinism` | `test_rng_domain_separation` | Perturbing distractor count `G`, presentation shuffle, or probe count does **not** alter sibling streams (`invariant_rules`, `codebook`, `shift_schedule`). |
| `determinism` | `test_seed_derivation_vectors` | Verifies golden SHA-256 little-endian `uint64` vectors for `REM_SEED_V1` encoding and delimiter isolation. |
| `determinism` | `test_world_seed_independence` | Identical `(exp_id, world_id)` yields byte-identical `world_geometry`, `codebook`, `Q_mix`, and `(f_w, g_w)` regardless of `split`, `seed_id`, or `episode_id`. |
| `leakage` | `test_import_boundaries` | AST dependency audit confirms acyclic module imports (`baselines` cannot import `envs`, `verification`, `calibration`, or `eval`). |
| `leakage` | `test_model_input_schema_closed` | Unknown/oracle-derived keys (`split_tag`, `h6_regime`, `perturbation`, `world_id`) are rejected at `ModelInputPacket` construction. |
| `leakage` | `test_h6_t0_chance_sanity` | All evaluated systems score uniform chance (`~6.25%`) on `P_seen`, `unseen_comb`, and `incomplete_*` at `E00.5 t=0` prior to `T_inv`. |
| `serialization` | `test_state_schema_roundtrip` | `PersistentStateBundle` binary round-trip preserves exact fields, sorted order, dtypes, and `bundle_sha256` across all agents. |
| `serialization` | `test_same_env_reload_and_readonly` | Pinned CPU fresh-instance reload yields `max |diff| == 0.0`; `E00.5` `H6` queries assert unchanged `bundle_sha256` (`N_adapt = 0`). |
| `accounting` | `test_mutable_state_inventory` | Inventories `B_persistent_payload = B_tensor + B_metadata + B_nonTensor`; catches unregistered PyTorch `register_buffer`, replay items, counters, or undeclared Python attribute/reference leaks via binary `object_leakage_audit` (`UnaccountedStateError`, excluding heap jitter and `B_process` RSS). |
| `accounting` | `test_frozen_component_integrity` | Asserts zero mutation across all non-mutable parameters, non-mutable buffers, empty frozen optimizers, and agent attributes pre/post step. |
| `parity` | `test_parameter_and_byte_parity` | All `11` registered `BL` families (`21` Table 2.1 topologies) match `P_exact` (`[-0.68%, +0.11%]`); candidates stay in `[95000, 105000]`; `BL-04 <= 1 KB` (and `EWC`/`SI`/`A-GEM adp+head` at `4 KB`) emit `INFEASIBLE_UNDER_CAP`. |
| `conformance` | `test_calibration_manifest_provenance` | Validates `software_git_sha`, `spec_sha256_map`, `seed_derivation_version`, and `pilot_run_ids`; blocks confirmatory split on any mismatch. |
| `conformance` | `test_confirmatory_tuning_prohibition` | Enforces single `n_nov_frozen` and forbids reading `worlds 125-149` inside calibration or pilot runners. |
| `conformance` | `test_failure_isolation` | Guarantees an invalid world, NaN episode, or failed baseline halts cleanly without contaminating sibling runs or overwriting frozen manifests. |

---

## 8. CPU & Memory Feasibility Evidence vs. Unmeasured Projections (`ADR-002`)

- **Verified Host Profile (Directly Measured in [`p00_compute_feasibility.md`](p00_compute_feasibility.md) on `2026-12-07`):**
  - `CPU`: `AMD Ryzen 7 5800H` (`8` physical cores / `16` hardware threads, AVX2/FMA)
  - `Memory`: `14 GiB` physical RAM (`~8.9 GiB` measured free headroom under desktop + Obsidian load)
  - `GPU`: None (`nvidia-smi` absent) | `Runtime`: Linux, `Python 3.14.10`, `uv 0.5.9`
- **Explicit Audit Gap -- Workload Benchmarks Currently UNMEASURED:** Because `Implementation Scope` remains **`FROZEN`** (`0` `.py` files in `src/`, `tests/`, `experiments/`), **zero runtime benchmark data exists** for:
  - Peak RSS (`B_process`) per experiment (`E00.1`..`E00.6`),
  - Peak RSS during `E00.5` `T_max = 2000` + `768`-probe `H6` forward workload,
  - Actual per-seed CPU wall-clock execution time (`< 5 min/seed` stays a target budget, not measured evidence),
  - Maximum stable concurrent worker count `W_max` and aggregate concurrent RAM headroom.
- **Unbenchmarked Concurrency Policy (`Default Sequential W = 1 Until Measured`):** Workers default strictly to **`W = 1` sequential execution** under pinned single-thread BLAS (`OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1`). Parallel multi-seed execution (`W > 1`) is blocked until a post-unlock `Gate G1` dry-run logs measured `peak_rss_mb` and `seed_wall_ms` on the full `E00.5` (`T_max=2000`, `768` probes) workload and sets:
  $$W_{\max} = \max\!\Big(1,\; \min\!\big(\text{physical\_cores},\; \lfloor 0.70 \times \text{avail\_ram\_mb} / \text{measured\_peak\_rss\_mb} \rfloor\big)\Big)$$

> *(Separation of Proof Levels: Specification consistency != Software conformance [`Gate G1`] != Experimental execution != Scientific validation of `H1`..`H6`.)*

---

## 9. Revision History

| Version | Date | Status / Baseline | Sections Touched & Summary (`Zero Architectural or P00 Protocol Changes in v1.2.1`) |
| :---: | :---: | :--- | :--- |
| **`v1.0`** | `2026-12-11` | Initial Pre-Code Draft | Initial `P01` software architecture, module contracts, PRNG, serialization, and `Gate G1` design (`Implementation Scope: FROZEN`). |
| **`v1.1`** | `2026-12-11` | Engineering Review Revision | Added `REM_SEED_V1` byte framing, canonical `RunKey`, unified `StatefulAgent.step`, 3-tier reload contract, AST DAG checks, `REMST01`, normalized telemetry, `E00.3` pilot selector, `E00.5` probe schedule, `E00.6` `float64`/`float32` `Q_mix` norms, benchmarked `W_max`, and `16` `Gate G1` test groups. |
| **`v1.2`** | `2026-12-11` | **Historical Signed-Off Baseline** (Commit [`f7966fb`](../DECISIONS.md), Accepted via `ADR-012` on `2026-12-12`) | Audits 1 to 4 clarification pass (`B_persistent_payload` vs `B_serialized` vs `B_process` RSS, binary `object_leakage_audit`, exact `hat_sigma_seed` / `SE_cluster` / `0.0015` tolerance, `13` literal `REM_SEED_V1` golden vectors, and `W=1` unmeasured CPU default). Signed off by `ADR-012` under Option B (`DESIGN READY WITH EXPLICIT LIMITATIONS`). |
| **`v1.2.1`** | `2026-12-12` / Approved `2026-12-16` | **`P01 v1.2.1 — ERRATA RECONCILIATION`** (**Accepted Current Engineering Baseline** via `ADR-012` Renewed Owner Approval on `2026-12-16`; supersedes historical `v1.2` at `f7966fb`) | Post-sign-off errata fixes only (zero architectural or protocol edits): `Header/Preamble`, `§1` (`byte_auditor.py` comment), `§2.1` (lines 75 & 88 child-seed notation aligned to canonical `derive_child_seed` matching all `13` verified vectors), `§5` (`B_persistent_payload` heading typo fixed; misattributed `ADR-005` citations replaced with `Charter Part II §7` / `ADR-003` / `p00_baseline_operational_parity_spec.md` Memory Byte Parity), `§6` & `§7.3` (clarified `11` registered families spanning `21` Table 2.1 topologies plus `4 KB` `EWC`/`SI`/`A-GEM adp+head` `INFEASIBLE_UNDER_CAP` coverage), and added `§9 Revision History`. `Implementation Scope: FROZEN` (`ADR-013` deferred). |
