# Proposed `ADR-014`: `P01 v1.2.2` Environment-to-Verification Interface and Import DAG Reconciliation (`PROPOSED`)

- **Date:** `2026-12-17` (`Day 010` / Working Session Day 8)
- **Status:** **`PROPOSED — AWAITING OWNER APPROVAL`** *(Not accepted; NOT added to [`docs/DECISIONS.md`](../DECISIONS.md); **renumbered from prior `ADR-013` proposal via `R-1` after [`ADR-013`](../DECISIONS.md) ratification (`2026-12-21`)**; **`Implementation Scope: FROZEN`**)*
- **Supersedes (Targeted Scope Upon Approval Only):** Clarifies and reconciles the module interface and AST DAG rules inside [`P01 v1.2.1 — ERRATA RECONCILIATION`](../specifications/p01_software_architecture_and_interface_spec.md) (`§1 L25–26`, `§1.1`, `§3 L124–125`, `§5` byte-auditor structural tensor contract, and `§9`) accepted under [`ADR-012`](../DECISIONS.md). Historical `ADR-012` (`P01 v1.2` at `f7966fb` and `P01 v1.2.1` at `7098eda`) remains preserved untouched.
- **Governance Scope Separation:** Corrects `P01` interfaces and module boundaries only (must next incorporate ratified [`ADR-013`](../DECISIONS.md) scientific rulings and `I1`/`I2`/`A1`/`E2` before owner vote). Does **not** modify `P00` scientific foundations, `H1`–`H6`, `E00` protocols, seed derivation, calibration rules, or baseline parity specs, and does **not** authorize `ADR-015` (Wave 1 implementation). Approving `ADR-014` does not imply approval of `ADR-015`.

---

## 1. Context

Independent architecture review of `P01 v1.2.1` exposed an internal contradiction and two boundary gaps that must be resolved before any Wave 1 implementation proposal (`ADR-015`) can become interface-consistent:

1. **Environment-to-Verifier Contradiction inside `P01 v1.2.1`:**
   - `P01 §1` (`L26`) defines `src/envs/e00_1.py .. e00_6.py` as emitting `(ModelInputPacket, VerifierOracleRecord)`.
   - `P01 §1.1 #3` (`L52`) forbids `src/envs/` from importing `src/verification/`.
   - `P01 §3 #2` (`L124`) and Gate `G1 D2` (`L66`) confine `VerifierOracleRecord` strictly to `src/verification/` (and `src/eval/` logging), forbidding oracle records from entering `src/contracts/`, `src/baselines/`, or `ModelInputPacket`.
   Under static import checks (`test_import_boundaries`), `src/envs/` cannot construct or emit `VerifierOracleRecord` without either pulling `VerifierOracleRecord` into `src/contracts/` (violating `§3` and `G1 D2`) or importing `src/verification/` inside `src/envs/` (violating `§1.1 #3`).
2. **Coexisting Model vs. Telemetry Contracts under `src/contracts/`:**
   - `src/contracts/telemetry.py` holds `QueryEventRecord` (`target_class`, `split_tag`, `probe_subregime`), yet `P01 §1.1 #4` (`L53`) grants `src/baselines/` broad import access to `src/contracts/`, creating an indirect leakage surface unless `src/baselines/` is restricted strictly to model-facing contract submodules.
3. **Incomplete `src/core/` & Wave 2 DAG Specifications:**
   - `P01 §1.1 #2` (`L51`) limits `src/core/` to `src/contracts/` + stdlib/`numpy` (no `torch`), while `§5` (`L172, L187`) expects `src/core/byte_auditor.py` to audit PyTorch `nn.Module` buffers and tensor storage pointers (`storage.data_ptr()`).
   - `P01 §1.1` (`L50–55`) omits explicit inbound/outbound import rules for `src/metrics/` and `src/calibration/`.

---

## 2. Proposed Architecture & Technical Resolution (`Alternative B`)

### A. Environment Output Contract (`EnvStepTruth` vs. `ModelInputPacket` vs. `VerifierOracleRecord`)

Adopt **Alternative B** as the canonical `P01 v1.2.2` handoff boundary:

1. **Ownership & Separation:**
   - **`src/contracts/packets.py`** defines and exports **strictly model-visible `ModelInputPacket`** (5 slots: `session_boundary_before: bool`, `wipe_transient_buffers: bool`, `is_query: bool`, `obs_vec_f32`, `obs_mask_f32`; frozen `__slots__`, closed construction).
   - **`src/envs/common.py`** defines and exclusively owns **`EnvStepTruth`** and closed **`TaskMetaTags`**.
   - **`src/envs/e00_1.py .. e00_6.py`** emit **`(ModelInputPacket, EnvStepTruth)`** deterministically with zero `VerifierOracleRecord` imports or instantiation.
   - **`src/verification/`** exclusively defines, constructs, validates, and owns **`VerifierOracleRecord`** (`VerifierOracleRecord.from_env_truth(...)` / explicit verification factory) and `E00.3` paired `(run_id, item_id)` join validation.
   - **`src/eval/`** orchestrates the step stream, passes **only** `(ModelInputPacket, PersistentStateBundle | None)` into `StatefulAgent.step(...)`, and passes raw step truth fields from `EnvStepTruth` alongside `run_id` and `pred_logits` to `src/verification/` without owning or redefining `VerifierOracleRecord`'s schema.
   - **`src/contracts/telemetry.py`** exclusively owns `RunKey`, `RunManifestRecord`, `BoundaryAuditRecord`, and `QueryEventRecord` (`ADR-004` run provenance and unbundled logging; excluded from `EnvStepTruth` and model inputs).

2. **Verified `EnvStepTruth` & `TaskMetaTags` Field Specification (`P00 §2.2/§2.4` & `e00_5_h6` Grounded):**
   Every field traces directly to [`p00_synthetic_task_schemas.md`](../specifications/p00_synthetic_task_schemas.md), [`e00_5_h6_probe_fixture_spec.md`](../specifications/e00_5_h6_probe_fixture_spec.md), and [`P01 §2.2/§3`](../specifications/p01_software_architecture_and_interface_spec.md) with zero invented defaults or sentinel integers:

   - **`TaskMetaTags` (`@dataclass(frozen=True, slots=True)` in `src/envs/common.py` — strictly closed 4-field schema matching `p00 §2.2 L75–80` and `e00_5 §1 L17–23`; arbitrary extra keys forbidden):**
     - `band: Literal["fast", "med", "slow", "none"]` (`"fast" | "med" | "slow"` for `E00.6` timescale attribution; `"none"` outside `E00.6`)
     - `shift_type: Literal["none", "abrupt", "gradual"]` (`p00 §2.2 L77`)
     - `perturbation: Literal["none", "entrench", "contradiction", "confirmation", "novelty"]` (`p00 §2.2 L78`; `"none"` outside `E00.3`)
     - `h6_regime: Literal["none", "unseen_comb", "novel_prim_struct", "novel_prim_ood", "incomplete_seen", "incomplete_unseen", "cov_shift_seen", "shift"]` (`p00 §2.2 L79` and `e00_5 §1 L17–23`)
   - **`EnvStepTruth` (`@dataclass(frozen=True, slots=True)` in `src/envs/common.py` — strictly `8` explicit fields, no default sentinel values):**
     - `step_idx: int` — zero-based monotonic step index within an episode (`step_idx >= 0`, `p00 §2.2 L71`, `P01 §3 L125`).
     - `session_id: int` — non-negative monotonic session index incrementing across `session_boundary_before` resets (`session_id >= 0`, `p00 §2.2 L72`, `P01 §3 L125`).
     - `item_id: str` — deterministic non-empty item identifier linking paired `E00.3` Phase-2 encounters to Phase-3 probes (`P01 §3 L125, L129`).
     - `symbolic_tuple: tuple[str, ...]` — **ordered, immutable tuple** preserving generator symbol position (`(entity, attr, value)` in `E00.1`/`E00.3`, edge/path order `(src, rel, dst)` or multi-hop nodes in `E00.2`/`E00.4`, `(prim_A, prim_B)` in `E00.5`, `(fast, med, slow)` factors in `E00.6`; `p00 §2.2 L73`; serialized to `list[str]` at telemetry/JSON logging only).
     - `target_class: int | None` — categorical class integer (`0 <= target_class < 24` bounded by readout width `d_out = 24` in `p00_baseline_operational_parity_spec.md §1 L17`, e.g. `0..15` in `E00.1`/`E00.5`/`E00.6`, `0..23` in `E00.2`/`E00.4`). Set to **`None`** (never `-1`) strictly in the two source-documented unlabelled cases: `(i)` `E00.5` Sub-regime 2b (`h6_regime == "novel_prim_ood"`, `e00_5_h6_probe_fixture_spec.md §2.3 L63`: *"No ground-truth label exists for `u_perp`"*), and `(ii)` unscored presentation/distractor steps (`is_query == False`) that have no classification label (such as `E00.1` $\mathcal{E}_{\text{dist}}$ distractors).
     - `bayes_optimal_prob: float | None` — theoretical generative Bayes-optimal target probability in `[0.0, 1.0]` (`1.0` for uniquely identifiable deterministic targets in `E00.1`–`E00.5`; exact analytical Bayes ceiling `hat_mu_bayes_opt` in stochastic `E00.6`, `p00 §3.6 L191`), or `None` when `target_class is None` (requiring explicit handling inside `src/verification/` without fabricating accuracy targets).
     - `meta_tags: TaskMetaTags` — closed 4-field task structure tags defined above (`p00 §2.2 L75–80`).
     - `split_tag: Literal["complete", "incomplete", "target_rev", "target_keep", "novel", "bridge_2hop", "unseen_comp", "invariant", "shift", "unseen_or_incomplete"] | None` — generator-determined evaluation partition classification matching `p00 §2.4 L99` & `e00_5_h6 §5.1 L106` (retained directly from generator pool/role identity so `E00.3` Phase-1/Phase-3 `E_A`/`E_B`/`E_C` items retain `target_rev`/`target_keep`/`novel` without heuristic guesswork; `None` when an observation step belongs to no scored query split).

---

### B. Explicit Architectural Information-Flow Invariants (`7` Mandatory Guarantees)

Module import restrictions alone do not stop `src/eval/` from leaking privileged records across `StatefulAgent.step(...)`. All implementations must enforce both **static (AST)** and **runtime** checks for these **seven invariants**:

1. **`EnvStepTruth` never enters `ModelInputPacket`:** Closed `ModelInputPacket` construction rejects any key outside `{session_boundary_before, wipe_transient_buffers, is_query, obs_vec_f32, obs_mask_f32}`.
2. **`EnvStepTruth` never reaches `StatefulAgent.step()`:** Enforced by strict invocation boundary $\operatorname{Inputs}(\text{Agent.step}) = (\text{ModelInputPacket}, \text{PersistentStateBundle} \mid \text{None})$; zero callbacks, closures, or helper arguments expose `EnvStepTruth`.
3. **`VerifierOracleRecord` never reaches `StatefulAgent.step()`:** Same strict invocation boundary $\operatorname{Inputs}(\text{Agent.step}) = (\text{ModelInputPacket}, \text{PersistentStateBundle} \mid \text{None})$; baselines never see step indices, symbolic tuples, targets, or `meta_tags`.
4. **Oracle information never enters `PersistentStateBundle`, serialized state, or agent-owned mutable attributes:** `ByteAuditor` and `REMST01` inspect serialized slot names, metadata keys, and `non_tensor_payload`, while `object_leakage_audit` diffs `vars(agent)` and `vars(submodules)` and `bundle_sha256` asserts `0` state writes on read-only `H6` queries (`N_adapt = 0`).
5. **Baselines cannot import environment, verification, evaluation, calibration, or telemetry internals:** `src/baselines/` AST allowlist permits strictly `src.contracts.packets`, `src.contracts.state`, `src.baselines.interfaces`, and DL/numeric layers (`torch`, `numpy`); `src/contracts.telemetry`, `src/contracts` barrel re-exports of telemetry, `envs/`, `verification/`, `calibration/`, `metrics/`, and `eval/` are banned.
6. **`src/eval/` passes strictly the model-facing packet and permitted persistent state into the agent:** `src/eval/` strips/retains `EnvStepTruth` solely on the evaluator side and never leaks `RunManifestRecord`, `QueryEventRecord`, or `EnvStepTruth` via helper hooks into `StatefulAgent`.
7. **Evaluation and verification retain access to privileged records only on authorized paths:** `VerifierOracleRecord` is created and validated exclusively inside `src/verification/`, and `QueryEventRecord` / telemetry outputs are write-only logs never read back by `src/baselines/`.

**Static vs. Runtime Test Split (`Wave 1` vs. `Wave 2`):**
- **Wave 1 (`Static AST + Schema + Generator/Contract Unit Tests`, included in `ADR-015`):**
  - Static AST/import checks: `test_import_boundaries.py` (enforces invariants 1 & 5 on `contracts/`, `core/`, `envs/`, plus absence of prohibited Wave 2 directories).
  - Closed schema & generator checks: `test_model_input_schema_closed.py`, `test_e00_task_invariants.py`, `test_partitions_and_run_key.py` (enforces invariants 1 & 7 on generated inputs/truth structures without `VerifierOracleRecord` or `StatefulAgent`).
  - Contract state/serialization accounting checks: `test_state_schema_roundtrip.py`, `test_mutable_state_inventory.py`, `test_frozen_component_integrity.py` (enforces invariant 4 on synthetic/mock bundles).
- **Wave 2 (`Runtime Agent + Verification + Eval Integration Tests`, deferred until post-Wave-1 `ADR-016`):**
  - Runtime invocation & reload isolation checks: **`test_eval_agent_boundary_isolation.py`** (new runtime spy test verifying Invariants 2, 3, 6 inside `src/eval/` -> `StatefulAgent.step()`), `test_h6_t0_chance_sanity.py`, `test_same_env_reload_and_readonly.py`, `test_parameter_and_byte_parity.py`, `test_calibration_manifest_provenance.py`, `test_confirmatory_tuning_prohibition.py`, and `test_failure_isolation.py`.

---

### C. Complete `8`-Package Import DAG & Structural Tensor-Inspection Contract

#### 1. Model-Facing vs. Evaluation Telemetry Separation in `src/contracts/`
- `src/contracts/packets.py`: **`ModelInputPacket` only** (model-facing).
- `src/contracts/state.py`: **`PersistentStateBundle`, `TensorSlotEntry`, `MetadataScalarEntry`, `MutableInventory`** (model-facing).
- `src/contracts/telemetry.py`: **`RunKey`, `RunManifestRecord`, `BoundaryAuditRecord`, `QueryEventRecord`** (evaluation/accounting-only; **never** re-exported inside `src/contracts/__init__.py` and **strictly banned** from `src/baselines/` imports).

#### 2. `src/core/byte_auditor.py` Structural Tensor Inspection Contract (`Zero torch Import`)
To satisfy `P01 §1.1 #2` (`src/core/` imports `contracts/` + stdlib/`numpy` only, zero `import torch`) **without weakening `P01 §5` persistent-byte accounting**:
- `byte_auditor.py` defines explicit runtime-checkable `typing.Protocol` interfaces (`TensorLike`, `StorageLike`, `ModuleBufferHolderLike`) instead of importing `torch`:
  - **Accepted tensor/array objects:**
    1. Any object providing callable `.numel() -> int`, `.element_size() -> int`, `.dtype` (or type name matching `float32=4 B`, `float16=2 B`, `int64=8 B`, `int32=4 B`, `bool=1 B`), and storage pointer identity via `.untyped_storage().data_ptr()` (falling back to `.storage().data_ptr()`).
    2. `numpy.ndarray` objects inspected via `.size`, `.itemsize`, `.dtype`, and `ctypes.data` / `nbytes`.
  - **Shared-storage deduplication:** Live `B_tensor` sums `numel * element_size` once per unique `(storage_ptr, byte_len)` key; canonical `serialize()` rejects any shared storage aliasing across distinct `PersistentStateBundle.tensors` slot names (`UnaccountedStateError` / `SerializationError`).
  - **Module attribute/buffer inspection:** Inspects `.named_buffers()`, `.named_parameters()`, `vars(agent)`, and `vars(submodule)` structurally for `object_leakage_audit` and `frozen_components_snapshot`.
  - **Strict Fail-Closed on Unsupported Objects:** Any mutable object retained on an agent or bundle slot that fails the `TensorLike` protocol, fixed-width `MetadataScalarEntry` (`int64/uint64/float64 = 8 B`, `bool = 1 B`), or serialized UTF-8 `non_tensor_payload` **MUST raise `UnaccountedStateError`** immediately (`0` silent skipping, `0` `sys.getsizeof` estimation).

#### 3. Complete `8`-Package Acyclic Import Graph (`Strict Topological Order: L4 -> L3 -> L2 -> L1 -> L0`)

| Layer | Package | Exact Allowed Internal + External Imports | Explicitly Forbidden Imports |
| :---: | :--- | :--- | :--- |
| **L0** | `src/contracts/` | Stdlib & typing primitives (`numpy.typing`/scalar annotations only; `__init__.py` must NOT expose `telemetry.py`) | Any internal `src.*` module, `torch`, `envs`, `baselines`, `verification`, `metrics`, `calibration`, `eval` |
| **L1** | `src/core/` | `src.contracts.{packets,state,telemetry}`, stdlib, `numpy` (structural tensor protocols only) | **`torch`**, `envs`, `baselines`, `verification`, `metrics`, `calibration`, `eval` |
| **L2** | `src/envs/` | `src.contracts.packets`, `src.core.*`, stdlib, `numpy` (`PartitionGuard` validates `(split, seed_id, world_id)` primitives directly) | **`src.contracts.telemetry`**, **`src.contracts.state`**, **`torch`**, `baselines`, `verification`, `metrics`, `calibration`, `eval`, `VerifierOracleRecord` |
| **L2** | `src/baselines/` | **`src.contracts.packets`, `src.contracts.state`, `src.baselines.interfaces`** + DL/numeric libs (`torch`, `numpy`), stdlib | **`src.contracts.telemetry`**, **`src.envs`**, **`src.verification`**, **`src.metrics`**, **`src.calibration`**, **`src.eval`**, `pilot_calibration_manifest.json` |
| **L2** | `src/metrics/` | `src.contracts.telemetry`, stdlib, `numpy` *(Wave 2 only)* | **`torch`**, `envs`, `baselines`, `verification`, `calibration`, `eval` |
| **L3** | `src/verification/` | `src.contracts.{packets,telemetry}`, `src.core.*`, `src.metrics.*`, stdlib, `numpy` *(Wave 2 only; sole owner of `VerifierOracleRecord`)* | **`envs`**, **`baselines`**, **`calibration`**, **`eval`**, `torch` |
| **L3** | `src/calibration/` | `src.contracts.telemetry`, `src.core.*`, `src.metrics.*`, stdlib, `numpy` *(Wave 2 only)* | **`envs`**, **`baselines`**, **`verification`**, **`eval`**, reading `worlds 125–149` |
| **L4** | `src/eval/` | `src.contracts.*`, `src.core.*`, `src.envs.*`, `src.baselines.*`, `src.verification.*`, `src.metrics.*`, `src.calibration.*`, stdlib, `numpy`, `torch`, `psutil` *(Wave 2 only)* | Confirmatory tuning or passing `EnvStepTruth` / `VerifierOracleRecord` / telemetry to `StatefulAgent.step()` |

- **Acyclicity Verification:** Every allowed edge decreases strict topological rank `L(k) -> L(< k)`, except intra-package `baselines/interfaces.py`. Cycles are impossible.

---

### D. Exact Proposed Changes Upon Owner Approval (`P01 v1.2.2` & `Gate G1` — NOT Applied Yet)

If the owner approves `ADR-014`, apply strictly these documentation updates (`Implementation Scope` remains **`FROZEN`**):

1. **`docs/specifications/p01_software_architecture_and_interface_spec.md` (`v1.2.1 -> v1.2.2`):**
   - **`§1` (`L16–26`):** Note `src/contracts/__init__.py` excludes `telemetry.py` re-exports; update `src/envs/common.py` comment to include `EnvStepTruth, TaskMetaTags` and `src/envs/e00_1.py .. e00_6.py` comment to `# Pure deterministic synthetic generators emitting (ModelInputPacket, EnvStepTruth)`.
   - **`§1.1` (`L50–56`):**
     - Clarify rule 2: `src/core/` imports `src/contracts/` + stdlib/`numpy` only (uses structural `Protocol` tensor inspection with zero `import torch`).
     - Update rule 3 (`envs/`): `src/envs/` imports **only** `src/contracts/packets.py`, `src/core/`, stdlib, and `numpy` (forbidden from importing `src/contracts/telemetry.py`, `src/contracts/state.py`, `src/baselines/`, `src/verification/`, `src/calibration/`, `src/metrics/`, `src/eval/`, `torch`, or `VerifierOracleRecord`).
     - Tighten rule 4 (`baselines/` allowlist): `src/baselines/` imports **only** `src/contracts/packets.py`, `src/contracts/state.py`, `src/baselines/interfaces.py`, and numeric/DL layers (strictly **forbidden** from importing `src/contracts/telemetry.py`, `src/envs/`, `src/verification/`, `src/metrics/`, `src/calibration/`, `src/eval/`, or reading `pilot_calibration_manifest.json`).
     - Update rule 5 (`verification/`): `src/verification/` imports `src/contracts/{packets,telemetry}.py`, `src/core/`, and `src/metrics/` only (forbidden from importing `src/envs/`, `src/baselines/`, `src/calibration/`, `src/eval/`, or `torch`).
     - Update rule 6 (`eval/`): orchestrates `EnvStepTruth` from `envs/` into `verification/`'s `VerifierOracleRecord` factory; passes strictly `(ModelInputPacket, PersistentStateBundle | None)` into `StatefulAgent.step()`.
     - Add rules 7–8 specifying exact `src/metrics/` (`contracts/telemetry`, stdlib, `numpy`) and `src/calibration/` (`contracts/telemetry`, `core/`, `metrics/`, stdlib, `numpy`) DAG constraints.
   - **`§3 #2` (`L124–125`):** Define both `EnvStepTruth` (`src/envs/common.py`, closed 8 fields grounded in `P00 §2.2/§2.4` and `e00_5_h6` with ordered immutable `symbolic_tuple: tuple[str, ...]`, closed `TaskMetaTags`, `target_class: int | None`, `bayes_optimal_prob: float | None`, and `split_tag: Literal[...] | None`) and `VerifierOracleRecord` (`src/verification/` Only, constructed/validated solely inside `src/verification/` via `src/eval/` handoff; preserves `target_class: int | None`, `bayes_optimal_prob: float | None`, `list[str]` telemetry projection, and `(run_id, item_id)` Phase-2/Phase-3 `E00.3` linkage).
   - **`§5` (`L172, L181–187`):** State `ByteAuditor` enforces the zero-`torch` structural `TensorLike` / `ModuleBufferHolderLike` protocol failing closed on unsupported mutable objects with `UnaccountedStateError`.
   - **`§7.3` (`L244–245`):** Update `test_import_boundaries` requirement to assert `src/contracts/telemetry.py` isolation from `baselines/` and complete 8-package DAG; add Wave 2 runtime boundary check (`test_eval_agent_boundary_isolation`).
   - **`§9 Revision History`:** Add `v1.2.2` entry linked to `ADR-014`.
2. **`docs/checklists/p01_gate_g1_pre_code_benchmark_acceptance_checklist.md`:**
   - Update **`A5` (`L15`)**, **`D2` (`L66`)**, and **`D5` (`L69`)** to match `P01 v1.2.2` (`EnvStepTruth` in `envs/`, `VerifierOracleRecord` owned solely by `verification/`, exact `baselines` contract submodule allowlist `packets.py` + `state.py` excluding `telemetry.py`, zero `torch` in `core/`/`envs/`, rules 7–8 for `metrics/` & `calibration/`, plus Wave 2 runtime spy check note).
3. **`docs/DECISIONS.md`:** Append approved `ADR-014` record without modifying historical `ADR-000`–`ADR-013`.

---

## 3. Governance Non-Escalation & Consequences

- **`Implementation Scope: FROZEN`** remains unchanged under `ADR-014`.
- Does **not** modify `CHARTER.md`, `RESEARCH_QUESTIONS.md`, `HYPOTHESES.md`, `p00_metric_operationalization.md`, `p00_synthetic_task_schemas.md`, `e00_5_h6_probe_fixture_spec.md`, `p00_baseline_operational_parity_spec.md`, `E00_1`–`E00_6` protocols, `13` `REM_SEED_V1` golden vectors, or calibration rules.
- Does **not** approve [`ADR-015_wave1_implementation_proposal.md`](ADR-015_wave1_implementation_proposal.md) (`PROPOSED — AWAITING OWNER APPROVAL`) or authorize Wave 2 (`ADR-016`).
