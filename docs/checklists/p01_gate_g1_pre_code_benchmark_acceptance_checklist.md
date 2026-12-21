# Pre-Code Gate G1 Benchmark and Acceptance Checklist (`P01 v1.2.1`; Historical `v1.2` at `f7966fb`)

> **Document Role:** Documentation-only pre-code acceptance checklist (`Gate G1` target criteria).
> **Governing Authority:** [`ADR-012`](../DECISIONS.md) (Historically accepted `P01 v1.2` at `f7966fb` on `2026-12-12`; renewed owner approval on `2026-12-16` accepts [`P01 v1.2.1 — ERRATA RECONCILIATION`](../specifications/p01_software_architecture_and_interface_spec.md) as the current engineering specification with disposition `DESIGN READY WITH EXPLICIT LIMITATIONS`, superseding `v1.2`), [`ADR-011`](../DECISIONS.md), and [`p01_software_architecture_and_interface_spec.md`](../specifications/p01_software_architecture_and_interface_spec.md).
> **Authorization & Runtime Posture:** **`Implementation Scope: FROZEN`** (`ADR-013` ratified `2026-12-21` as Scientific Resolution Record only; [`ADR-014`](../proposals/ADR-014_p01_environment_verification_interface_reconciliation.md) [`P01 v1.2.2`] and [`ADR-015`](../proposals/ADR-015_wave1_implementation_proposal.md) [Wave 1] unaccepted proposals; `ADR-016` [Wave 2] deferred; `0` `.py` files in `src/`, `tests/`, `experiments/`). This checklist **does not** execute code or authorize implementation. All runtime, parity, and resource measurements remain **`UNMEASURED`** / **`PENDING`**.

---

## A. Governance Prerequisites

- [ ] **A1. Explicit future implementation authorization:** Obtain a separate, explicit project-owner decision lifting `Implementation Scope: FROZEN` (neither `ADR-011` nor `ADR-012` grants permission to write `.py` code).
- [ ] **A2. Approved implementation ADR:** Record a new approved ADR in [`docs/DECISIONS.md`](../DECISIONS.md) naming the exact implementation scope (for example `Wave 1` contracts/core/envs/tests vs. `Wave 2` baselines/verification/metrics/calibration/eval) before creating any file inside `src/`, `tests/`, or `experiments/`.
- [x] **A3. Authoritative frozen specifications preserved and `v1.2.1` ratified:** Renewed explicit owner ratification recorded on `2026-12-16` in `ADR-012` for [`p01_software_architecture_and_interface_spec.md`](../specifications/p01_software_architecture_and_interface_spec.md) (`P01 v1.2.1 — ERRATA RECONCILIATION`, superseding historical `v1.2` at `f7966fb`). Frozen scientific content and authoritative baselines ([`CHARTER.md`](../CHARTER.md), [`RESEARCH_QUESTIONS.md`](../RESEARCH_QUESTIONS.md), committed [`HYPOTHESES.md`](../HYPOTHESES.md) baseline under `ADR-009` and `ADR-010`, [`p00_metric_operationalization.md`](../specifications/p00_metric_operationalization.md), [`p00_synthetic_task_schemas.md`](../specifications/p00_synthetic_task_schemas.md), [`e00_5_h6_probe_fixture_spec.md`](../specifications/e00_5_h6_probe_fixture_spec.md), [`p00_baseline_operational_parity_spec.md`](../specifications/p00_baseline_operational_parity_spec.md), and `ADR-000` through `ADR-011`) remain unchanged and authoritative.
- [x] **A4. Preservation of user-owned `docs/HYPOTHESES.md` modification:** Confirmed the pre-existing user-owned `+3/-0` working-tree modification in [`docs/HYPOTHESES.md`](../HYPOTHESES.md) remains preserved verbatim, intentionally unstaged, and excluded from commits.
- [ ] **A5. Permitted implementation directories enforced:** Confirm only explicitly authorized directories (`src/`, `tests/`, and later explicitly scoped experiment runners under `experiments/`) receive Python modules after code unlock, enforcing the exact `P01 §1.1` DAG (`contracts/` zero internal imports; `core/` -> `contracts/`; `envs/` -> `contracts/` & `core/` only; `baselines/` -> `contracts/` & `interfaces.py` only; `verification/` -> `contracts/`, `core/`, & `metrics/`; `eval/` as the sole top-level orchestrator importing `envs/`, `baselines/`, `verification/`, `core/`, `metrics/`, and `calibration/`).

---

## B. Environment Lock

*(Status: All runtime installs, lockfiles, and execution timings in this section remain **`UNMEASURED`** / **`PENDING`** under `Implementation Scope: FROZEN`.)*

- [ ] **B1. Python interpreter lock:** Verify exact Python `3.14.10` runtime inside the active project environment (matching the verified host profile in [`p00_compute_feasibility.md`](../specifications/p00_compute_feasibility.md)).
- [ ] **B2. CPU-only PyTorch pin:** Lock CPU-only PyTorch wheel (`torch`), verifying zero GPU/CUDA dependency (`nvidia-smi` absent on target host) and deterministic single-thread CPU execution support.
- [ ] **B3. NumPy pin:** Lock exact `numpy` release providing `PCG64DXSM` (`numpy.random.Generator(numpy.random.PCG64DXSM(...))`) and deterministic `float64`/`float32` linear algebra.
- [ ] **B4. `pytest` pin:** Lock exact `pytest` test runner version executing all `16` mandatory `Gate G1` test groups in `tests/`.
- [ ] **B5. `psutil` pin:** Lock exact `psutil` version used externally by the evaluator to record OS process RSS (`B_process`, MB) alongside `/proc/self/status`.
- [ ] **B6. `uv` environment and lockfile:** Generate and commit an immutable `uv` environment specification (`pyproject.toml` and `uv.lock`, host tool version `uv 0.5.9` noted in `P01 §8`) only after implementation authorization is granted.
- [ ] **B7. Exact dependency versions and platform metadata:** Record exact resolved versions (`python`, `torch`, `numpy`, `pytest`, `psutil`, BLAS/MKL/OpenBLAS backend, Linux kernel, CPU model `AMD Ryzen 7 5800H`, `14 GiB` RAM) in a committed lock/manifest record (`currently UNMEASURED`).
- [ ] **B8. Reproducibility and environment manifest requirements:** Enforce `OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1`, and recording of `git_sha` plus `software_env` inside every `RunManifestRecord` and `pilot_calibration_manifest.json` (`runtime measurements currently UNMEASURED`).

---

## C. Determinism and Seed Verification

*(Target test modules once unlocked: `tests/determinism/test_rng_domain_separation.py`, `test_seed_derivation_vectors.py`, `test_world_seed_independence.py`.)*

- [ ] **C1. Canonical byte framing (`REM_SEED_V1`) verified:** Confirm global `random`, `numpy.random`, and `torch.random` are unused; all draws use local `PCG64DXSM` instances seeded from `SHA256_u64` (`int.from_bytes(sha256(preimage).digest()[:8], "little", signed=False)`) with length-prefixed UTF-8 strings (`u32_le(len(b)) + b`), `i64_le`, and `u64_le`.
- [ ] **C2. All `13` `REM_SEED_V1` known-answer test vectors pass bit-exact:** Under input `(base_seed=0, exp_id="E00.5", split="pilot", seed_id=0, world_id=100, condition_tag="none", episode_id=0)`:
  - `world_seed == 11831157078061792166` (`0xa430b6ada7b8bba6`)
  - `init_seed == 1692781229813492188` (`0x177df78f4d7b69dc`)
  - `episode_root_seed == 18076322530010751184` (`0xfadbff918eae60d0`)
  - `world.world_geometry == 14025414995880297875` (`0xc2a448a100e1c593`)
  - `world.codebook == 5511393052245151752` (`0x4c7c66c7c8a0d008`)
  - `world.graph_topology == 6457254142113987545` (`0x599cc66e251fbbd9`)
  - `world.orthogonal_mixing == 2487117838822278447` (`0x2284047f418a052f`)
  - `world.invariant_rules == 8852547355196865021` (`0x7ada90eaafd539fd`)
  - `ep.presentation_order == 7392483903329153512` (`0x669760f169ba31e8`)
  - `ep.distractor_sampling == 16585212089752770389` (`0xe62a8285fe3a5755`)
  - `ep.shift_schedule == 8850983284389675868` (`0x7ad5026712f7835c`)
  - `ep.task_specific_randomness == 9621578499583932212` (`0x8586b6ab063c7734`)
  - `ep.fresh_init_task@t=50 == 8011706157675529735` (`0x6f2f4c4d750f4607`)
- [ ] **C3. Domain separation enforced:** Verify delimiter collisions are impossible via length-prefixed binary framing and child domains (`v1`) derive strictly from independent preimages.
- [ ] **C4. World-seed independence (`test_world_seed_independence`):** Confirm identical `(exp_id, world_id)` produces byte-identical `world_geometry`, `codebook`, `graph_topology`, `orthogonal_mixing` (`Q_mix`), and `invariant_rules` regardless of `split`, `seed_id`, `condition_tag`, or `episode_id`.
- [ ] **C5. Init-seed sharing semantics:** Confirm outer pretrained parameters `(theta, phi, psi)` initialize from `init_seed` per `(exp_id, split, seed_id, condition_tag)` and remain identical across all `25` worlds inside a seed, while `E00.5 Fresh-Init Single-Task` controls derive each checkpoint init seed via `derive_child_seed(episode_root_seed, f"fresh_init_task@t={checkpoint_t}", "v1")` (per `P01 §2.1`).
- [ ] **C6. Episode and child-stream independence (`test_rng_domain_separation`):** Confirm changing distractor gap `G`, presentation order, or probe sub-sampling never mutates sibling streams (`world_geometry`, `codebook`, `invariant_rules`, `shift_schedule`).
- [ ] **C7. Deterministic replay:** Confirm re-running any canonical `RunKey` yields bit-identical observations, logits, telemetry counts, and final `bundle_sha256`.

---

## D. Schema and Boundary Verification

*(Target test modules once unlocked: `tests/unit/test_partitions_and_run_key.py`, `tests/leakage/test_import_boundaries.py`, `test_model_input_schema_closed.py`, `test_h6_t0_chance_sanity.py`.)*

- [ ] **D1. Closed `ModelInputPacket` schema:** Verify `ModelInputPacket` contains strictly `{session_boundary_before: bool, wipe_transient_buffers: bool, is_query: bool, obs_vec_f32: float32[64], obs_mask_f32: float32[64]}` (`concat -> d_in = 128` at agent entry), uses frozen `__slots__`, and rejects any extra or oracle-derived keys at construction.
- [ ] **D2. Model input vs. verifier oracle separation:** Verify `VerifierOracleRecord` (`{step_idx, session_id, item_id, symbolic_tuple, target_class, bayes_optimal_prob, meta_tags}`) exists solely inside `src/verification/` and `src/eval/` logging, never entering `src/baselines/` or `ModelInputPacket`.
- [ ] **D3. Canonical `RunKey` and `1:K:M` telemetry schemas:** Verify unique `RunKey = (exp_id, split, seed_id, world_id, condition_tag, episode_id)` plus normalized `RunManifestRecord` (`1` per run), `BoundaryAuditRecord` (`K` per boundary/checkpoint), and `QueryEventRecord` (`M` per query).
- [ ] **D4. World and seed partition enforcement (`ADR-011 D3-1`):** Confirm `PartitionGuard` enforces `meta_train` (`seed_id in 100..999`, `world_id in 0..99`), `pilot` (`seed_id in 0..4`, `world_id in 100..124`), and `confirmatory` (`seed_id in 5..14`, `world_id in 125..149`), raising `PartitionViolationError` on any cross-split violation and preserving `N_eff = N_seeds` (`5` pilot / `10` confirmatory) plus `M_w = 25` world clustering without `(seed, world)` cell inflation.
- [ ] **D5. Import-boundary AST DAG (`test_import_boundaries`):** Pass static AST check enforcing `P01 §1.1`: `src/contracts/` has zero internal repo imports; `src/core/` imports only `contracts/` (+ stdlib/`numpy`); `src/envs/` imports only `contracts/` and `core/` (zero `baselines/`, `verification/`, `calibration/`, `eval/`, or `torch`); `src/baselines/` imports only `contracts/` and `interfaces.py` (never reads `envs/`, `verification/`, `calibration/`, `eval/`, or `pilot_calibration_manifest.json`); `src/verification/` imports only `contracts/`, `core/`, `metrics/`; and only `src/eval/` orchestrates and imports `envs/`, `baselines/`, `verification/`, `core/`, `metrics/`, and `calibration/` (internal imports inside `metrics/` and `calibration/` stay acyclic and isolated from `envs/`/`baselines/`).
- [ ] **D6. Zero oracle leakage into model-visible inputs:** Confirm `split_tag`, `h6_regime`, `perturbation`, `band`, `shift_type`, `world_id`, phase counters, and repetition flags are absent from `ModelInputPacket`, `session_boundary_before`/`wipe_transient_buffers` semantics are identical across all baselines, and `E00.5` `t=0` probes start at uniform chance (`~6.25%`).

---

## E. Serialization and State Accounting

*(Target test modules once unlocked: `tests/serialization/test_state_schema_roundtrip.py`, `test_same_env_reload_and_readonly.py`, `tests/accounting/test_mutable_state_inventory.py`, `test_frozen_component_integrity.py`.)*

- [ ] **E1. `REMST01` binary envelope round-trip:** Confirm `PersistentStateBundle` (`{schema_version="1.0.0", agent_id, byte_cap_declared, tensors, metadata, non_tensor_payload}`) sorts tensor slots and metadata keys lexicographically, serializes as `b"REMST01\x00" || uint32_le(len(header_json)) || header_json_utf8 || concat(raw_bytes_le)`, computes `bundle_sha256`, and satisfies `serialize(deserialize(raw)) == raw` across all baselines.
- [ ] **E2. Exact same-environment restoration (`Tier 2`):** Under pinned single-thread deterministic CPU execution (`OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1`), verify fresh-instance reload yields `max |logits_reloaded - logits_continuous| == 0.0`, and `E00.5 H6` read-only queries assert identical `bundle_sha256(persistent_state_out) == bundle_sha256(state_ckpt(t))` (`N_adapt = 0`).
- [ ] **E3. Cross-environment portability tolerance (`Tier 3`):** Document and check `max |logits_envB - logits_envA| <= 1e-4` (with matching predicted argmax when margins `> 1e-3`) only for cross-BLAS/cross-platform portability diagnostics, never relaxing Tier 2 primary `Gate G1` exact identity.
- [ ] **E4. Memory Byte Parity persistent payload accounting (`B_persistent_payload`):** Verify `B_persistent_payload(t) = B_tensor(t) + B_metadata(t) + B_nonTensor(t) <= C_byte` (`C_byte in {256, 1024, 4096, 16384}`) per `Charter Part II §7`, `ADR-003`, and `p00_baseline_operational_parity_spec.md §1.3 & §3` (note `ADR-005` governs 200-Day Scope Prioritization, not memory caps).
- [ ] **E5. Tensor and non-tensor state rules:** Confirm `B_tensor` deduplicates unique live physical storages `(storage.data_ptr(), byte_len)` during live auditing while `serialize()` rejects aliased slot names, and `B_nonTensor = len(non_tensor_payload)` equals `0 B` for pure-tensor architectures.
- [ ] **E6. Metadata and container accounting:** Confirm scalar metadata bills fixed little-endian width (`int64/uint64/float64 = 8 B`, `bool = 1 B`); CPython container wrapper headers are excluded once flattened into typed slots, while arbitrary retained Python objects must serialize into `non_tensor_payload` and bill full UTF-8 bytes to `B_nonTensor`.
- [ ] **E7. Optimizer buffers, replay items, and RNG state:** Verify meta-training optimizer state is destroyed prior to evaluation; any test-time carried optimizer state, replay buffers, or reservoir counters (`n_seen`, `write_idx`, `2 x 8 = 16 B`) reside inside `PersistentStateBundle` and bill to `B_persistent_payload`; any eval-time stochasticity uses deterministic hashes of `n_seen` or bills its full PRNG state into `metadata`/`nonTensor`.
- [ ] **E8. Binary object/reference leakage audit and frozen component integrity:** Pass `object_leakage_audit` (diffing `vars(agent)` and `vars(submodules)` pre/post `step()`, raising `UnaccountedStateError` on undeclared dynamic attributes or containers) and `frozen_components_snapshot` (verifying zero mutation across non-mutable parameters, non-mutable `nn.Module.buffers`, frozen empty optimizers, and config attributes).
- [ ] **E9. Strict separation from `B_serialized`, transient memory, and process RSS:** Confirm framing header bytes (`B_serialized` = `12 B + len(header_json_utf8) + B_persistent_payload`), transient intra-step activations cleared by `wipe_transient_buffers`, Python heap `sys.getsizeof`/`gc` deltas, and OS `B_process` RSS are never mixed into persistent `B_persistent_payload` budget compliance checks.

---

## F. Synthetic-World Acceptance (`E00.1` to `E00.6`)

*(Frozen scientific definitions in `CHARTER.md`, `RESEARCH_QUESTIONS.md`, `HYPOTHESES.md`, and `ADR-009` calibration rules remain immutable. Target test module once unlocked: `tests/unit/test_e00_task_invariants.py` plus task-specific leakage checks.)*

### `E00.1`: Cross-Session State Persistence (`H1`, `H6`; `RQ-01`, `RQ-07`)
- [ ] `E=32` world entities, `A=4` attributes, `V=16` values, disjoint distractor pool `|E_dist|=32` (`N_facts in {8, 16, 24}`, `G in {0, 5, 20, 50}`).
- [ ] **`ADR-011 D3-2` Equiangular Codebook Constraint:** Verify deterministic entity codebook satisfies `max_{i != j} |<u_i, u_j>| <= 0.35` so Bayes nearest-prototype recovery stays `100%` identifiable under `50%` coordinate masking.
- [ ] Verify `value_proj (24d)` zeroed when `is_query=true`, zero "distractor flag" leakage, hard buffer wipe across boundaries, and runnable **State-Scramble** plus **Distractor-Only** controls.

### `E00.2`: Sequential Observation Incorporation (`H2`; `RQ-02`, `RQ-07`)
- [ ] Directed acyclic graph on `V=24` orthonormal node vectors and `R=3` relation types over `T in {12, 24, 36}` single-edge isolated sessions with unique 2-hop answers (`forward` and `reversed` bridge arrival orders).
- [ ] **`ADR-011 D3-3` Branching Decoy Constraint:** Verify every tested 2-hop source `u` has `>= 1` outgoing decoy edge `(u, r'_1, w')` with `w' != w` and distinct relation-conditioned targets.
- [ ] **`ADR-011 D3-3` Edge-Swap / Shuffled-Binding Control:** Verify held-out `r_1` vs. `r_2` permutation at query time alongside `dst_node_proj` zeroing (`is_query=1.0`), **Order-Only / Last-Step**, and **Frozen-Update** controls plus $O(1)$ update FLOP slope verification.

### `E00.3`: Selective Belief Revision and Contradiction Detection (`H5`; `RQ-06`, `RQ-05`, strictly not `H6` per `ADR-010`)
- [ ] `N_A=8` revised facts (`K_rep in {3, 5}` Phase-1 repetitions), `N_B=16` collateral facts, zero Phase-1 exposure for `N_nov` Phase-2 novel facts (`E_C`), paired Phase-2/Phase-3 tracking via `(run_id, item_id)`, zero phase counters/repetition tags in `model_input`, and **No-Contradiction** control.
- [ ] **`ADR-011 D2a` Shared Attribute Pool:** Verify all attributes `(a_i, b_j, c_k)` sample uniformly from shared world pool `A_w` (`|A_w|=4`) across `E_A, E_B, E_C` (blocking the legacy `attr_proj (8d)` shortcut).
- [ ] **`ADR-011 D2b` Symbolic `N_nov` in `[8, 16]` & Pilot-Only Selection Procedure:** Confirm `N_nov` remains symbolic (`C_nov = [8, 12, 16]`), pilot sweep runs **strictly on `worlds 100-124` (`seeds 0-4`)** with zero access to `worlds 125-149`, and `src/calibration/` executes the frozen pre-registered `P01 §7.2` selector across required `E00.3` comparators `{BL-02a, BL-02b, BL-02c, BL-02d, BL-03a, BL-04 feasible}` at `C_byte in {4 KB, 16 KB}` (`>= 23/25` worlds, `5/5` seeds, `< 5 min/seed` CPU budget, `max_b hat_sigma_seed <= 0.25`, `E_B` `4 KB` anti-saturation check on `{BL-02c/d, BL-03a}` above `1/16 + 3*hat_sigma_eb_seed/sqrt(5)`, empirical world-clustered median `SE_cluster(n)` across `{BL-02c/d, BL-03a}` within `delta_SE = 0.0015` of `SE_min`, parsimony tie-break `8 -> 12 -> 16`, halt via `CalibrationSelectionFailure` if `E_elig` empty) and freezes `n_nov_frozen` in `pilot_calibration_manifest.json` prior to `Gate G1` confirmatory runs.

### `E00.4`: Compressed Non-Autoregressive Latent Inference (`H4`, `H6`; `RQ-04`, `RQ-01`, `RQ-07`)
- [ ] Compositional graphs (`H_hops in {2, 3}`), strict capacity ratio `kappa = bits(z_t, M_t) / bits(X_{1:t}) < 0.25`, multi-branch non-shortcut topology holding out compositional paths from Phase-1 atomic edge exposure, and internal `K_iter in {1, 2, 4, 8}` recurrent passes with intermediate tokens prohibited.
- [ ] **`ADR-011 D3-4` Query Vector Enforcement:** Verify `dst_entity_proj (20d)` equals strictly `0.0` whenever `is_query=true` (`partial_flag=1` paired with `50%` masked `obs_mask_f32` dims where applicable).
- [ ] Verify **Zero-Iteration / Untrained-State** (`K_iter=0` or `M_t=0`) and **Capacity-Matched Single-Pass (`K_iter=1`)** controls plus `ADR-009` `epsilon_suff`.

### `E00.5`: Continual Learning Under Distribution Shifts (`H5`; conditional `H6` under `ADR-010` + `ADR-011 D1`)
- [ ] `T_max = 200` pilot (`3` active checkpoints `{0, 50, 200}` -> `384` H6 probe forwards) and `T_max in {500, 1000, 2000}` confirmatory (`6` checkpoints `{0, 50, 200, 500, 1000, 2000}` -> `768` forwards at `2000`), full `47d` `Q_A in O(23)` / `Q_B in O(24)` rotated bases across `T_shift` (no unused-coordinate shortcut), and zero shift-boundary flags in `model_input`.
- [ ] **`ADR-011 D3-5` Fresh-Init Single-Task Control:** Verify checkpoint-level freshly initialized single-task training (`N_adapt` steps on `T_shift(t)`) alongside **Frozen-Weights** and **Full-Reset** controls.
- [ ] **`ADR-011 D1` H6 Probe Fixture Requirements (`e00_5_h6_probe_fixture_spec.md`):**
  - Separated four-regime design (`Option 1A`: `unseen_comb`, `novel_prim_struct` inside `8d` unused core complement `W_sig_A \ span(U_w)` at `alpha in [0.75, 0.85]`, `novel_prim_ood` calibration control inside `W_ood_A`, and balanced per-slice `incomplete_seen`/`incomplete_unseen` at `rho_mask in {0.25, 0.50}` with identifiability margin `>= 0.15`).
  - `128` deterministic read-only queries per active checkpoint (`32 + 16 + 16 + 32 + 32`, `Option 2A`), evaluating `t=50` sanity probe set at `t=0` (`~6.25%` chance check).
  - Isolated per-query fresh-instance snapshot replay (`h6_allow_state_write=False`, `N_adapt=0`, unchanged `bundle_sha256`), strict exclusion of `split_tag = "unseen_or_incomplete"` and `h6_regime` from `ModelInputPacket`.
  - Pilot-only calibration of `gamma_MPME^H6` on `seeds 0-4` (`worlds 100-124`) alongside the Single-Factor Ablation Control (`Delta_1factor` against `P_1factor = 0.25`) preserving `N_eff = N_seeds = 5` strictly for seed-level summary means before confirmatory `seeds 5-14`.

### `E00.6`: Multi-Timescale State Evolution (`H3`; `RQ-03`, `RQ-08`, `RQ-09` deferred per `ADR-008`)
- [ ] `T=600` sequential episodes mixing `tau_fast=1` (`20d`), `tau_med=20` (`20d`, `30` blocks), and `tau_slow=600` (`16d`) latent factors with known Bayes-optimal ceiling `hat_mu_bayes_opt`.
- [ ] **`ADR-011 D3-6` Fixed `56 x 56` Orthogonal Mixing Matrix (`Q_mix`):** Verify `Q_mix` is sampled deterministically per world in `float64` with `max_{i,j} |(Q_f64^T Q_f64 - I)_{ij}| <= 1e-12`, cast to `float32` enforcing elementwise max-abs entry norm `max_{i,j} |(Q_f32^T Q_f32 - I)_{ij}| <= 1e-5`, and applied uniformly across steps to block coordinate-slicing shortcuts.
- [ ] Verify **Rate-Equalized Control** (`C^(1) = C^(2) = C^(3)`) and frozen `ADR-009` `delta_CMS` calibration rule.

---

## G. Baseline Integration (`BL-01` to `BL-05` and `Hope-CMS`)

*(Status: All implementation, topology builds, and parity checks in this section remain **`PENDING`** / **`UNBUILT`** under `Implementation Scope: FROZEN`.)*

- [ ] **G1. Registered baselines coverage (`Pending`):** Implement and verify all `11` registered baseline/control families (`21` Table 2.1 topology configurations per [`p00_baseline_operational_parity_spec.md §2.1`](../specifications/p00_baseline_operational_parity_spec.md)): `BL-01` (Stateless 3-Hidden ResMLP), `BL-02a` (GRU `h=64/96/128`), `BL-02b` (Mamba `NoConv` default and `Conv4` `+192f` buffer control), `BL-02c` (`DeltaNet` `d_mat=8..64`), `BL-02d` (`TTT-KV` `d_mat=8..64`), `BL-03a` (`KV-NoLink` slot bank / `Full-DNC`), `BL-03b` (`Engram` static lookup control), `BL-04` (Shared CL trunk running `ER` / `DER++` / `A-GEM` / `EWC` / `SI` / `CBP`), `BL-05` (`JEPA` non-continual latent predictor), `BL-05-UT` (`Universal Transformer` depth-only `4x107`), and `Hope-CMS` (`d_cms=182`).
- [ ] **G2. Parameter-count parity (`Pending`):** Enforce the governing Charter tolerance of **`<= +/- 5%`** around `P_target = 100,000` (`[95,000, 105,000]`) for every candidate and baseline model, AND assert exact registered integer `P_exact` equality (`[-0.68%, +0.11%]` across all `11` registered families / `21` Table 2.1 rows in `[99,320, 100,111]` per `P01 §6`) inside `tests/parity/test_parameter_and_byte_parity.py`.
- [ ] **G3. Configuration registration (`Pending`):** Confirm every baseline run emits accurate `baseline_id`, `control_mode`, `param_count_actual`, `param_count_target`, and `mutable_byte_cap` in `RunManifestRecord`.
- [ ] **G4. Interface conformance (`Pending`):** Confirm every baseline implements the pure functional `StatefulAgent.step(packet, persistent_state_in) -> (pred_logits[24], diag_state_info, persistent_state_out)` contract and declares exact `mutable_slots()`.
- [ ] **G5. State accounting (`Pending`):** Confirm `ByteAuditor` verifies `B_persistent_payload(t) <= C_byte`, detects `object_leakage_audit` violations, bills `Conv4`/`r_{t-1}`/`L_t, p_t, u_t`/replay/reservoir counters accurately, and marks `(BL-04 all methods, C_byte <= 1 KB)` as well as `(EWC / SI / A-GEM adp+head, C_byte = 4 KB)` as `INFEASIBLE_UNDER_CAP` per `p00_baseline_operational_parity_spec.md §3` without silent cap expansion.
- [ ] **G6. Reset and reload behavior (`Pending`):** Confirm `BL-01`, `BL-03b`, `BL-05`, and `BL-05-UT` carry `0 B` persistent state bundles across sessions, `BL-02b` / `BL-03a` clear intra-session buffers cleanly on `wipe_transient_buffers`, and every stateful model passes Tier 1 round-trip and Tier 2 `0.0` reload identity.

---

## H. CPU and RSS Feasibility

*(Status: All runtime values below are **`UNMEASURED`**; desktop hardware specs [`AMD Ryzen 7 5800H`, `8` physical cores / `16` threads, `14 GiB` RAM, `~8.9 GiB` free headroom] do **not** establish workload capacity.)*

- [ ] **H1. Begin strictly with `W = 1` sequential execution:** Pin single-thread BLAS (`OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1`) and execute initial `Gate G1` dry-runs sequentially (`W = 1`).
- [ ] **H2. Measure peak RSS (`UNMEASURED`):** Record actual external OS peak RSS (`B_process`, MB) via `psutil` / `/proc/self/status` individually for `E00.1` through `E00.6`, including the full `E00.5` `T_max = 2000` + `768`-probe forward sweep.
- [ ] **H3. Measure wall-clock time (`UNMEASURED`):** Record actual per-seed and per-checkpoint CPU wall-clock execution time (`seed_wall_ms`) to test against the `ADR-002` `5 min/seed` target budget.
- [ ] **H4. Record workload-specific resource consumption (`UNMEASURED`):** Persist measured peak RSS, CPU wall time, and RAM safety margin per baseline and experiment inside dry-run telemetry logs before any multi-seed sweep.
- [ ] **H5. Determine concurrency only after profiling (`UNMEASURED`):** Enable `W > 1` parallel workers only after measured dry-run telemetry computes `W_max = max(1, min(physical_cores, floor(0.70 * avail_ram_mb / measured_peak_rss_mb)))`.
- [ ] **H6. No capacity inference from hardware specs alone:** Never deduce safe worker count `W`, swap margin, or runtime completion time solely from host specs (`14 GiB` RAM / `8` cores) without measured execution profiles.

---

## I. Gate G1 Acceptance Criteria

No checklist box in Sections A through I may be marked complete without direct verification evidence. Every transition across `Gate G1` must track these **five separate evidence levels** without conflation:

| Level | Gate Question | Required Evidence Artifact | Current Status |
| :---: | :--- | :--- | :--- |
| **1** | **Specification complete** | Historical `v1.2` (`f7966fb`) accepted `2026-12-12`; [`P01 v1.2.1 — ERRATA RECONCILIATION`](../specifications/p01_software_architecture_and_interface_spec.md) approved via [`ADR-012`](../DECISIONS.md) Renewed Approval (`2026-12-16`), superseding `f7966fb` (`A3` & `A4` verified; `A1` & `A2` pending future ADR) | **`v1.2.1` Spec Approved (Supersedes `v1.2` `f7966fb`); Code Frozen (`Path B`)** |
| **2** | **Implementation complete** | Explicit unlock ADR (`ADR-015` Wave 1 / `ADR-016` Wave 2, following ratified `ADR-013` scientific record and proposed `ADR-014`) + completed modules in `src/` & `tests/` matching `§1` layout (`0` undeclared shortcuts) | **Blocked (`Implementation Scope: FROZEN`, `0` `.py` files)** |
| **3** | **Tests passed** | Green execution logs covering all `16` mandatory `Gate G1` test groups in `tests/` + measured `W = 1` CPU/RSS dry-run | **UNMEASURED / Pending Unlock (`ADR-015` unaccepted / `ADR-016` deferred)** |
| **4** | **Independent audit passed** | Fresh audit verifying AST DAG, no oracle leakage, exact `P_exact`, real `REMST01` / Memory Byte Parity bytes, and `pilot_calibration_manifest.json` integrity | **UNMEASURED / Pending Tests** |
| **5** | **Gate G1 accepted** | Project-owner Gate `G1` sign-off ADR locking `n_nov_frozen` & `gamma_MPME^H6` and authorizing `confirmatory` runs (`worlds 125-149`) | **UNACCEPTED / Pending Levels 2 to 4** |

### Ten Mandatory Technical Evidence Domains for `Gate G1` (`All Pending Implementation Unlock`)

- [ ] **I1. Unit tests:** `test_e00_task_invariants` and `test_partitions_and_run_key` pass cleanly (`0` skipped or relaxed assertions).
- [ ] **I2. Interface conformance:** All `11` registered baseline/control families (`21` Table 2.1 topology configs) plus `StatefulAgent.step` pass contract type, signature, and closed `ModelInputPacket` checks.
- [ ] **I3. Determinism:** `test_rng_domain_separation`, `test_seed_derivation_vectors` (all `13` `REM_SEED_V1` golden vectors), and `test_world_seed_independence` pass bit-for-bit.
- [ ] **I4. Leakage resistance:** `test_import_boundaries`, `test_model_input_schema_closed`, `test_h6_t0_chance_sanity`, and `test_confirmatory_tuning_prohibition` pass cleanly.
- [ ] **I5. Serialization:** `test_state_schema_roundtrip` and `test_same_env_reload_and_readonly` (`max |diff| == 0.0` + unchanged probe `bundle_sha256`) pass cleanly across all baselines.
- [ ] **I6. Memory accounting:** `test_mutable_state_inventory` (`B_persistent_payload` + binary `object_leakage_audit`) and `test_frozen_component_integrity` pass cleanly across all mutable-byte caps.
- [ ] **I7. Synthetic task invariants:** Generator property checks pass for all six ratified `ADR-011` hardened controls across `E00.1` to `E00.6`.
- [ ] **I8. Baseline parity:** `test_parameter_and_byte_parity` passes exact `P_exact` across all `11` families (`21` Table 2.1 topologies), `<= +/- 5%` Charter bounds, and `INFEASIBLE_UNDER_CAP` checks (`all BL-04 at <= 1 KB`, plus `EWC`/`SI`/`A-GEM adp+head` at `4 KB`).
- [ ] **I9. CPU and RSS feasibility:** Measured `W = 1` sequential dry-runs log actual `peak_rss_mb` and `seed_wall_ms` (`< 5 min/seed` check) across `E00.1` to `E00.6` and `E00.5` `768`-probe workload before computing `W_max`.
- [ ] **I10. Reproducible execution manifests:** Valid signed `pilot_calibration_manifest.json` exists matching exact `spec_sha256_map`, `software_git_sha`, `seed_derivation_version = "REM_SEED_V1"`, `pilot_run_ids`, frozen `n_nov_frozen`, and pilot `gamma_MPME^H6` + `Delta_1factor`, plus clean `test_calibration_manifest_provenance` and `test_failure_isolation`.

---

## J. Explicit Non-Goals (Out of Scope for Pre-Code Sign-Off and `Gate G1`)

- **No `H1` to `H6` empirical conclusions:** Passing `Gate G1` proves software conformance and calibration provenance only; it provides **zero** empirical evidence for or against hypotheses `H1` to `H6`.
- **No confirmatory experimental sweeps:** Execution on `confirmatory` worlds `125-149` (`seeds 5-14`) stays prohibited until `Gate G1` is formally accepted after Levels 2 to 4 pass.
- **No `P02` transition:** Neither `ADR-012` nor completing `Gate G1` software unit tests authorizes moving into `P02` architecture exploration or confirmatory hypothesis testing without an explicit phase-gate transition.
- **No automatic code-freeze removal:** Creating this checklist, signing off `P01 v1.2` (`ADR-012`), approving `P01 v1.2.1 — ERRATA RECONCILIATION` (`2026-12-16`), ratifying `ADR-013` (`2026-12-21`, scientific record only), or closing `P00` (`ADR-011`) does **not** lift `Implementation Scope: FROZEN`. Separate explicit owner authorization in an approved ADR (`ADR-015` Wave 1 / `ADR-016` Wave 2, currently unaccepted/deferred) is mandatory before creating any `.py` file inside `src/`, `tests/`, or `experiments/`.
