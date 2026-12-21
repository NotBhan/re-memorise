# Proposed `ADR-015`: Controlled Wave 1 Core & Synthetic Harness Authorization (`PROPOSED`)

> **Status:** **`PROPOSED — AWAITING OWNER APPROVAL`** *(Not accepted; does NOT lift `Implementation Scope: FROZEN`; NOT recorded in [`docs/DECISIONS.md`](../DECISIONS.md); **renumbered from prior `ADR-014` proposal via `R-1` (`2026-12-21`); explicitly dependent on prerequisite chain [`ADR-013`](../DECISIONS.md) (ratified) -> [`ADR-014`](ADR-014_p01_environment_verification_interface_reconciliation.md) (`PROPOSED`) -> `P01 v1.2.2` propagation**)*  
> **Proposal Date:** `2026-12-17` (`Day 010` / Working Session Day 8; Renumbered to `ADR-015` on `2026-12-21` via `R-1` and awaiting alignment to revised `ADR-014` / `P01 v1.2.2`)  
> **Governing Baseline:** Ratified [`ADR-013`](../DECISIONS.md) (`2026-12-21`), proposed [`ADR-014`](ADR-014_p01_environment_verification_interface_reconciliation.md) (`P01 v1.2.2` environment-to-verification interface & DAG reconciliation — must be revised and approved first), [`P01 v1.2.1 — ERRATA RECONCILIATION`](../specifications/p01_software_architecture_and_interface_spec.md) (`ADR-012` at `7098eda`, superseding `v1.2` at `f7966fb`), [`ADR-011`](../DECISIONS.md), and [`p01_gate_g1_pre_code_benchmark_acceptance_checklist.md`](../checklists/p01_gate_g1_pre_code_benchmark_acceptance_checklist.md).  
> **Scope Separation Rule:** Approving `ADR-014` (spec reconciliation) does **not** approve `ADR-015` (Wave 1 code unlock). Approving or completing Wave 1 (`ADR-015`) does **not** authorize `VerifierOracleRecord`, baseline construction (`BL-01`..`BL-05`, `Hope-CMS`), calibration sweeps, confirmatory evaluation, hypothesis testing, or Wave 2 (`ADR-016`).

---

## 1. Purpose and Activation Boundary

This proposal defines the bounded software scope for **Wave 1 (`P01 v1.2.2` Model-Facing Contracts, Core Determinism/Structural-Accounting Infrastructure, and Deterministic Synthetic Task Generators)** so a separate explicit owner decision after `ADR-014` approval can unlock Wave 1 infrastructure without implicitly unlocking `VerifierOracleRecord`, baselines, calibration, or evaluation sweeps.

Until two separate explicit owner decisions record (1) acceptance of **`ADR-014`** (`P01 v1.2.2`) and subsequently (2) acceptance of **`ADR-015`** (`Wave 1`) inside [`docs/DECISIONS.md`](../DECISIONS.md):
- **`Implementation Scope: FROZEN`** remains in full effect.
- Zero `.py` files, environment installs (`uv sync` / `uv.lock`), dataset generations, or `pytest` runs are authorized.

### Information-Flow Boundary & Deferred `VerifierOracleRecord` (`Per Proposed ADR-014 / P01 v1.2.2`)
- `src/contracts/packets.py` defines **strictly model-visible `ModelInputPacket`** (plus closed `__slots__` checks rejecting unknown/oracle keys).
- `src/contracts/__init__.py` never re-exports `src/contracts/telemetry.py`, keeping model-facing contracts (`packets.py`, `state.py`) strictly isolated from evaluation telemetry (`telemetry.py`).
- `src/envs/common.py` defines and exclusively owns environment-local **`EnvStepTruth`** and closed **`TaskMetaTags`**. `src/envs/e00_1.py`..`e00_6.py` emit **`(ModelInputPacket, EnvStepTruth)`** deterministically (`P01 v1.2.2 §1 & §3`), without importing or constructing `VerifierOracleRecord`.
- **`VerifierOracleRecord` remains strictly confined to `src/verification/`** (prohibited during Wave 1 alongside `src/eval/`), preserving invariant $\operatorname{Inputs}(\text{Agent.step}) = (\text{ModelInputPacket}, \text{PersistentStateBundle} \mid \text{None})$.

---

## 2. Exact Permitted File Paths (`Wave 1` Only: `28` Explicit Files — Scope Unchanged)

If and only if approved by the project owner **after `ADR-014` (`P01 v1.2.2`) acceptance**, file creation is restricted strictly to these **`28` explicit file paths** (`0` undeclared helper files or packages):

1. **Environment Lockfiles (`2` files, Root):**
   - `pyproject.toml`
   - `uv.lock`
2. **Typed Data Contracts (`4` files, `src/contracts/` — zero internal repo imports):**
   - `src/contracts/__init__.py` (`packets` & `state` exports only; must NOT expose `telemetry.py`)
   - `src/contracts/packets.py` (`ModelInputPacket` only and closed `__slots__` checks; zero `VerifierOracleRecord` or oracle fields)
   - `src/contracts/state.py` (`PersistentStateBundle`, `TensorSlotEntry`, `MetadataScalarEntry`, `MutableInventory`)
   - `src/contracts/telemetry.py` (`RunKey`, `RunManifestRecord`, `BoundaryAuditRecord`, `QueryEventRecord` schemas for `ADR-004` accounting/logging only; strictly blocked from `src/baselines/`)
3. **Static Determinism, Serialization & Structural Accounting Core (`4` files, `src/core/` — imports `src/contracts/`, stdlib, and `numpy` only; zero `import torch`):**
   - `src/core/__init__.py`
   - `src/core/seed_derivation.py` (`REM_SEED_V1`, `bframe`, `SHA256_u64`, `derive_child_seed`, `world_seed`, `init_seed`, `episode_root_seed`)
   - `src/core/serialization.py` (`REMST01` deterministic binary encoder/decoder, `bundle_sha256`)
   - `src/core/byte_auditor.py` (Memory Byte Parity `B_persistent_payload = B_tensor + B_metadata + B_nonTensor` vs. `B_serialized`, structural `TensorLike` / `ModuleBufferHolderLike` `Protocol` without importing `torch`, fail-closed `UnaccountedStateError`, binary `object_leakage_audit`, `frozen_components_snapshot`)
4. **Deterministic Synthetic Task Generators (`8` files, `src/envs/` — imports `src/contracts/packets.py`, `src/core/`, stdlib, and `numpy` only; zero `src/contracts/telemetry.py`, zero `src/contracts/state.py`, zero `torch`, zero `src/verification/`, zero `VerifierOracleRecord`):**
   - `src/envs/__init__.py`
   - `src/envs/common.py` (`PartitionGuard`, Haar/equiangular generators, world/episode RNG streams, `EnvStepTruth`, `TaskMetaTags`)
   - `src/envs/e00_1.py` (`E00_1Config` & deterministic `E00.1` generator emitting `(ModelInputPacket, EnvStepTruth)`)
   - `src/envs/e00_2.py` (`E00_2Config` & deterministic `E00.2` generator emitting `(ModelInputPacket, EnvStepTruth)`)
   - `src/envs/e00_3.py` (`E00_3Config` & deterministic `E00.3` generator emitting `(ModelInputPacket, EnvStepTruth)`)
   - `src/envs/e00_4.py` (`E00_4Config` & deterministic `E00.4` generator emitting `(ModelInputPacket, EnvStepTruth)`)
   - `src/envs/e00_5.py` (`E00_5Config` & deterministic `E00.5` generator emitting `(ModelInputPacket, EnvStepTruth)`)
   - `src/envs/e00_6.py` (`E00_6Config` & deterministic `E00.6` generator emitting `(ModelInputPacket, EnvStepTruth)`)
5. **Wave 1 CPU Verification Suite (`10` explicit test modules under `tests/`, configuring `pythonpath = ["src"]` in `pyproject.toml` so zero extra `tests/__init__.py` files are needed):**
   - `tests/unit/test_partitions_and_run_key.py`
   - `tests/unit/test_e00_task_invariants.py`
   - `tests/determinism/test_seed_derivation_vectors.py`
   - `tests/determinism/test_rng_domain_separation.py`
   - `tests/determinism/test_world_seed_independence.py`
   - `tests/leakage/test_import_boundaries.py`
   - `tests/leakage/test_model_input_schema_closed.py`
   - `tests/serialization/test_state_schema_roundtrip.py`
   - `tests/accounting/test_mutable_state_inventory.py`
   - `tests/accounting/test_frozen_component_integrity.py`

*(Exact count preserved unchanged: `2` root lockfiles + `16` files under `src/{contracts,core,envs}` + `10` test files under `tests/` = `28` explicit file paths.)*

---

## 3. Explicit Prohibited Paths and Actions

All modules and activities below remain **`FROZEN` and prohibited** throughout Wave 1 (`0` `.py` files permitted):
- **Prohibited Directories (`src/` & `experiments/`):**
  - `src/baselines/` (`interfaces.py`, `bl_01.py`..`bl_05.py`, `Hope-CMS`)
  - `src/verification/` (`oracle.py`, `VerifierOracleRecord`, `leakage_checks.py`)
  - `src/metrics/`
  - `src/calibration/` (`pilot_calibration_manifest.json` generation, `n_nov_frozen` selection)
  - `src/eval/`
  - `experiments/`
- **Deferred Gate `G1` & Runtime Isolation Test Modules (Wave 2, prohibited in Wave 1):**
  - `tests/leakage/test_h6_t0_chance_sanity.py`
  - `tests/leakage/test_eval_agent_boundary_isolation.py` *(runtime `StatefulAgent.step()` boundary check proposed in `ADR-014`)*
  - `tests/serialization/test_same_env_reload_and_readonly.py`
  - `tests/parity/test_parameter_and_byte_parity.py`
  - `tests/conformance/test_calibration_manifest_provenance.py`
  - `tests/conformance/test_confirmatory_tuning_prohibition.py`
  - `tests/conformance/test_failure_isolation.py`
- **Prohibited Models, Oracle Code & Research Activities:**
  - Implementing or mocking `VerifierOracleRecord` inside `src/contracts/`, `src/envs/`, or any Wave 1 shared interface.
  - Implementing, parameterizing, or training `BL-01`, `BL-02a..d`, `BL-03a..b`, `BL-04`, `BL-05`, `BL-05-UT`, or `Hope-CMS`.
  - Accessing or evaluating `confirmatory` `worlds 125–149` (`seeds 5–14`).
  - Executing pilot calibration sweeps (`n_nov` in `{8, 12, 16}`, `gamma_MPME^H6`, `Delta_1factor`), model training runs, baseline parity benchmarks, CPU/RSS concurrency profiling (`W_max`), or `H1`–`H6` hypothesis testing.
  - Modifying frozen `P00` files (`CHARTER.md`, `RESEARCH_QUESTIONS.md`, `HYPOTHESES.md`, `p00_metric_operationalization.md`, `p00_synthetic_task_schemas.md`, `e00_5_h6_probe_fixture_spec.md`, `p00_baseline_operational_parity_spec.md`, `p00_baseline_and_evaluation_spec.md`, `p00_compute_feasibility.md`, `p00_research_foundation.md`, `Research Questions/*/E00_*.md` protocols, `ADR-000`–`ADR-012`), altering accepted `P01`, or staging/altering the pre-existing unstaged `+3/-0` edit in `docs/HYPOTHESES.md`.

---

## 4. Dependency & Environment Installation Restrictions

1. **Pinned Toolchain (`Reconciled with P01 v1.2.1/v1.2.2 §8` & `Gate G1 Section B`):**
   - Package manager & lock tool: **`uv 0.5.9`** (matching `P01 §8`: `Runtime: Linux, Python 3.14.10, uv 0.5.9`).
   - Interpreter: **`Python 3.14.10`**.
   - CPU-only PyTorch (`torch`, zero CUDA/GPU dependencies; locked in `pyproject.toml` / `uv.lock` strictly for Wave 1 accounting test fixtures and future Wave 2 parity readiness while remaining banned from `src/core/` and `src/envs/` imports).
   - NumPy (`numpy`) supporting `PCG64DXSM` and deterministic `float64`/`float32` linear algebra.
   - `pytest` and `psutil`.
2. **Execution Discipline:**
   - Install dependencies only into a local project `.venv` managed by `uv 0.5.9`, never altering global/system Python packages.
   - Enforce single-thread BLAS variables (`OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1`) and **`W = 1` sequential execution** (`W > 1` strictly forbidden during Wave 1).
   - No environment creation, package installation, or `uv.lock` generation is permitted while `ADR-015` stays `PROPOSED`.

---

## 5. One-to-One Mapping of Wave 1 Acceptance Tests (`10` Permitted Modules)

All `10` permitted test modules must pass on pinned CPU (`Python 3.14.10`, `uv 0.5.9`, `OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1`, `W = 1`) with **`0` skipped, xfailed, or relaxed assertions**:

| # | Permitted Test Path | Target Wave 1 Modules | Exact Acceptance Criteria (`P01 v1.2.2` per `ADR-014` & Gate `G1`) |
| :---: | :--- | :--- | :--- |
| 1 | `tests/unit/test_partitions_and_run_key.py` | `src/contracts/telemetry.py`, `src/envs/common.py` | Canonical `RunKey` uniqueness and strict `PartitionGuard` (`meta_train` `100..999`/`0..99`, `pilot` `0..4`/`100..124`, `confirmatory` `5..14`/`125..149`); raises `PartitionViolationError` on any overlap or negative/eval-seed leak into `meta_train`. |
| 2 | `tests/unit/test_e00_task_invariants.py` | `src/envs/common.py`, `src/envs/e00_1.py`..`e00_6.py` | Validates `(ModelInputPacket, EnvStepTruth)` emission, closed `TaskMetaTags`, immutable ordered `symbolic_tuple`, `d_obs=64`, `E00.1` codebook `max_{i != j} |<u_i,u_j>| <= 0.35`, `E00.2` branching decoys + `edge_swap`, `E00.3` uniform shared `A_w` (`|A_w|=4`), `E00.4` `dst_entity_proj == 0.0` at query (`kappa < 0.25`), `E00.5` full `47d` `T_shift` + `W_sig \ span(U_w)` + `128`/ckpt (`384`/`768`) counts + mask margin `>= 0.15` + `target_class=None` for `novel_prim_ood`, `E00.6` `56 x 56` `Q_mix` (`f64 <= 1e-12`, `f32 <= 1e-5`), with zero `VerifierOracleRecord`. |
| 3 | `tests/determinism/test_seed_derivation_vectors.py` | `src/core/seed_derivation.py` | Exact match for `bframe`, `SHA256_u64`, `derive_child_seed`, `fresh_init_task@t={checkpoint_t}`, and all `13` literal `REM_SEED_V1` golden `uint64` / hex test vectors (`P01 §2.1`, Gate `G1 C2`). |
| 4 | `tests/determinism/test_rng_domain_separation.py` | `src/core/seed_derivation.py`, `src/envs/*` | Perturbing distractor count `G`, presentation order, or probe sub-sampling never mutates sibling child streams (`world_geometry`, `codebook`, `invariant_rules`, `shift_schedule`, `task_specific_randomness`); global `random`/`numpy.random`/`torch.random` unused. |
| 5 | `tests/determinism/test_world_seed_independence.py` | `src/core/seed_derivation.py`, `src/envs/*` | Identical `(exp_id, world_id)` yields byte-identical `world_geometry`, `codebook`, `graph_topology`, `Q_mix`, and `(f_w, g_w)` regardless of `split`, `seed_id`, `condition_tag`, or `episode_id`. |
| 6 | `tests/leakage/test_import_boundaries.py` | AST scan of all `src/` | Confirms complete `ADR-014` DAG: `src/contracts/` has `0` internal imports (`__init__.py` omits `telemetry`, `0` `VerifierOracleRecord`), `src/core/` imports `contracts/` + stdlib/`numpy` only (`0` `import torch`), `src/envs/` imports `contracts/packets.py` + `core/` + stdlib/`numpy` only (`0` `contracts/telemetry.py`, `contracts/state.py`, `torch`, `baselines`, `verification`, `calibration`, `metrics`, `eval`), and all `6` prohibited Wave 2 directories hold `0` `.py` files. |
| 7 | `tests/leakage/test_model_input_schema_closed.py` | `src/contracts/packets.py`, `src/envs/common.py` | Confirms `ModelInputPacket` uses frozen `__slots__`, contains strictly `{session_boundary_before, wipe_transient_buffers, is_query, obs_vec_f32[64], obs_mask_f32[64]}`, rejects unknown keys and any `EnvStepTruth`/`VerifierOracleRecord` fields (`split_tag`, `h6_regime`, `perturbation`, `world_id`, `step_idx`, `session_id`, `item_id`, `symbolic_tuple`, `target_class`, `bayes_optimal_prob`), and verifies `EnvStepTruth` never contaminates `ModelInputPacket`. |
| 8 | `tests/serialization/test_state_schema_roundtrip.py` | `src/contracts/state.py`, `src/core/serialization.py` | Confirms `PersistentStateBundle` lexicographic ordering, `REMST01` header framing, `bundle_sha256` computation, and bit-identical `serialize(deserialize(raw)) == raw` round-trips across synthetic bundles (rejecting mismatched magic/lengths, aliased slots, and undeclared oracle payload). |
| 9 | `tests/accounting/test_mutable_state_inventory.py` | `src/contracts/state.py`, `src/core/byte_auditor.py` | Verifies structural `TensorLike` / `StorageLike` protocol (`B_persistent_payload = B_tensor + B_metadata + B_nonTensor`, `int64/uint64/float64 = 8 B`, `bool = 1 B`) vs. excluded `B_serialized` envelope bytes, transient buffers, and `B_process`; verifies unique `(storage_ptr, byte_len)` deduplication and fail-closed `UnaccountedStateError` on unsupported mutable objects and undeclared `object_leakage_audit` attributes. |
| 10 | `tests/accounting/test_frozen_component_integrity.py` | `src/core/byte_auditor.py` | Verifies structural `frozen_components_snapshot` detects unauthorized mutation across non-mutable parameters, non-mutable `nn.Module.buffers`, frozen empty optimizers, and config attributes using synthetic PyTorch fixtures (`ByteAuditor` itself importing zero `torch`; strictly zero `BL-01`..`BL-05` models). |

---

## 6. Failure Handling & Rollback

- Any failing invariant, AST import violation, SHA-256 mismatch, oracle-leakage error, or unpinned dependency halts progression immediately.
- Bugs inside Wave 1 files must either be fixed cleanly within the `28` permitted Wave 1 file paths above or rolled back completely by removing/reverting `pyproject.toml`, `uv.lock`, `src/contracts/`, `src/core/`, `src/envs/`, and the `10` Wave 1 `tests/` files to the pre-unlock commit.
- **Rollback Boundary Guarantee:** No repair or Git rollback under Wave 1 may modify, overwrite, stage, or discard any frozen `P00` scientific specification, accepted `P01`, `docs/DECISIONS.md` (`ADR-000`–`ADR-014`), `Research Questions/*/E00_*.md` protocol, or the pre-existing `+3/-0` user-owned unstaged edit in [`docs/HYPOTHESES.md`](../HYPOTHESES.md).

---

## 7. Exit Criteria & Evidence Required Before Any Wave 2 Decision

1. **Wave 1 Exit Criteria:**
   - Prior approval of **`ADR-014`** and propagated `P01 v1.2.2` verified before Wave 1 start.
   - Reproducible `pyproject.toml` and `uv.lock` generated under `uv 0.5.9` and `Python 3.14.10`.
   - All `16` permitted modules in `src/{contracts,core,envs}` and all `10` test modules in Section 5 passing cleanly (`0` skipped/relaxed assertions) under `OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1`, and `W = 1`.
   - Zero `VerifierOracleRecord` definitions anywhere inside `src/contracts/` or `src/envs/`.
   - All prohibited directories (`src/baselines/`, `src/verification/`, `src/metrics/`, `src/calibration/`, `src/eval/`, `experiments/`) and all deferred Wave 2 test files still absent (`0` `.py` files).
   - `docs/HYPOTHESES.md` untouched (`+3/-0`) and frozen `P00`/`P01` documents unchanged.
2. **Evidence Required Before Owner Decision on Wave 2 (`ADR-016`):**
   - Complete unedited `pytest` output across all `10/10` Wave 1 test modules.
   - AST DAG audit report confirming full `ADR-014` boundary compliance (`0` `torch` in `src/core/` & `src/envs/`, `0` `src/contracts.telemetry` in `baselines/` imports).
   - Exact resolved dependency & BLAS backend inventory (`Python 3.14.10`, `uv 0.5.9`, CPU-only `torch`, `numpy`, `pytest`, `psutil`).
   - Synthetic task invariant report over `pilot` `worlds 100–124` (`0` reads of `worlds 125–149`).

---

## 8. Explicit Non-Escalation Clause (`Wave 1 != Wave 2`)

**Approving `ADR-014` does NOT approve `ADR-015`. Approving or completing Wave 1 (`ADR-015`) does NOT authorize Wave 2, baseline construction, calibration, confirmatory evaluation, or hypothesis testing.** Passing Wave 1 validates deterministic infrastructure and synthetic generators only; it establishes **zero** baseline parity (`BL-01`..`BL-05` + `Hope-CMS`), CPU/RSS concurrency bounds (`W_max`), `pilot_calibration_manifest.json` outputs (`n_nov_frozen`, `gamma_MPME^H6`), or empirical evidence for `H1`–`H6`. Lifting `Implementation Scope: FROZEN` on `src/baselines/`, `src/verification/`, `src/metrics/`, `src/calibration/`, `src/eval/`, or `experiments/` requires a **separate, explicit project-owner decision recorded in an approved future ADR (`ADR-016`)**.
