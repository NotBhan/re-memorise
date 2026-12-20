# `RPT-022`: Day 013 Scientific Decision Dossier (`RPT-021` Rulings and ADR Renumbering Map)

- **Report ID:** `RPT-022`
- **Date:** `2026-12-20` (Calendar Day 013 of 200; Working Session Day 9)
- **Document Role:** Standalone scientific decision dossier only (governance preparation, not an accepted ADR, not a specification propagation, and not implementation authorization)
- **Active Engineering Baseline (Unchanged):** `P01 v1.2.1 — ERRATA RECONCILIATION` (`ADR-012` Renewed Owner Approval, `2026-12-16`, commit `7098eda`; historical `P01 v1.2` preserved at `f7966fb`)
- **Implementation Posture:** `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`)
- **Repository Path Note:** Written at `docs/reports/RPT-022_scientific_decision_dossier.md` per explicit Day 013 task boundary (outside the existing `RE:Memorise - Research Reports and Documents/` directory that holds `RPT-000` to `RPT-021`). No existing registry, map, log, or Vault file was edited to register this location.

---

## 1. Executive decision summary

This dossier records the project owner's Day 013 rulings on the five scientific items raised in [`RPT-021`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md) (`S1`, `S2`, `S4`, `S3`, and `E1`) and provides the ADR renumbering migration map for `ADR-012` to `ADR-016`. It stops strictly before formal ADR ratification, `P01 v1.2.2` drafting, proposal renumbering, or Wave 1 unlocking.

Source inspection directly against `RPT-021`, `P00` specifications, child `E00.1`-`E00.6` protocols, `P01 v1.2.1`, and `Gate G1` established three critical verification findings:

1. **`S1` is unambiguous.** `RPT-021 §8 #1` explicitly recommends a closed, pure-functional `LearningFeedback` channel separate from `ModelInputPacket`, `VerifierOracleRecord`, and evaluation metadata/telemetry. The owner ruling `APPROVE` covers this architectural separation direction; field-level typing and `P01` contract edits remain `PROPOSED`.
2. **`S4` and `E1` lack a single recommended alternative inside `RPT-021`.** Neither `RPT-021 §4`/`§8 #3` (`S4`) nor `RPT-021 §6`/`§8 #7` (`E1`) designates one recommended option, and frozen `P00` documents either contradict each other (`E00.5` classification vs. gradual regression wording with no defined scalar target) or conflict with one candidate option (`E1` `world-shared` basis vs. `p00 §1.2` `world-remapped` wording; `E1` `world-remapped` + labels depends on unratified `S2`). Per the Day 013 instruction not to fabricate missing technical details, both `S4` and `E1` record directional owner approval with exact specification selection retained as pending clarification.
3. **`S2` remains unratified and `S3` remains directional only.** `S2` holds status `CONDITIONAL — NOT RATIFIED` with no scope selected between `E00.5`/`E00.6`-only supervision and symmetric `E00.1`-`E00.6` supervision. `S3` holds status `DIRECTION APPROVED — DETAILS PENDING`, leaving `K_sup`, `K_qry`, `session_boundary_before`, `query_selector (7d)`, joint `meta_tags.band`, and the `Hope-CMS` clock unit unspecified.

**No existing repository file was modified.** Historical `ADR-012`, active `P01 v1.2.1`, frozen `P00` specifications, unaccepted proposal files, and the unstaged `+3/-0` user-owned edit in [`docs/HYPOTHESES.md`](../HYPOTHESES.md) remain untouched. Confirmatory worlds `125-149` were not accessed.

---

## 2. Owner rulings and exact ratification status

| Item | Subject | Owner Ruling | Verified Source Specificity in `RPT-021` & `P00` | Exact Status After `RPT-022` |
| :---: | :--- | :---: | :--- | :--- |
| **`S1`** | Separate `LearningFeedback` channel | `APPROVE` | `RPT-021 §8 #1` explicitly marks one recommended option: closed, pure-functional `LearningFeedback` separate from `ModelInputPacket` and `VerifierOracleRecord`. | **`APPROVED`** *(architectural separation direction only; field-level schema & `P01` edit remain `PROPOSED`)* |
| **`S2`** | Supervision scope (`E00.1`-`E00.6`) | `CONDITIONAL` | `RPT-021 §8 #2` presents two options without a single recommendation; frozen `P00` specs are silent on `E00.1`-`E00.4` labels while `BL-04` lists `[x, y]`. | **`CONDITIONAL — NOT RATIFIED`** *(no scope chosen; explicit owner condition open)* |
| **`S4`** | `E00.5 T_shift` objective | `APPROVE` | `RPT-021 §4` and `§8 #3` list unified `16`-class `CE` and dual `CE` + scalar Dohare regression `MSE` without marking either recommended; `P00` defines no scalar regression target or `MSE` metric for `E00.5`. | **`APPROVED` (directional; exact objective pending clarification)** *(do not fabricate unified vs. dual selection or regression math)* |
| **`S3`** | `E00.6` intra-episode sequence & cadence | `DIRECTION` | `RPT-021 §5` and `§8 #4` identify causal impossibility under 1-step prequential execution and leave all five protocol items unspecified. | **`DIRECTION APPROVED — DETAILS PENDING`** *(multi-step support-then-query concept only; exact values unratified)* |
| **`E1`** | `E00.1`-`E00.4` value basis & `E00.1` `E_dist` | `APPROVE` | `RPT-021 §6` and `§8 #7` list `world-shared` readout basis vs. `world-remapped` bases with symmetric `S2` labels without marking either recommended; `E00.1` `E_dist` `value_proj` is unspecified. | **`APPROVED` (directional; exact basis & `E_dist` spec pending clarification)** *(coupled to unratified `S2` and `p00 §1.2`)* |
| **ADR numbering** | `ADR-012` to `ADR-016` sequence | `RENUMBER` | Target sequence preserves `ADR-012` historically, assigns `ADR-013` to this dossier's record (pending ratification), and shifts unaccepted proposals (`ADR-014`, `ADR-015`, deferred `ADR-016`). | **`APPROVED` as target migration sequence** *(map produced in §7; execution deferred, no files renamed or edited)* |

All proposed ADR text, conceptual interfaces, and migration steps in this dossier remain `PROPOSED` and are not part of the active `P01 v1.2.1` baseline.

---

## 3. Technical analysis of `S1`-`S4` and `E1`

### 3.1 `S1`: `LearningFeedback` channel (`APPROVED` direction)

**Source verification:**
- [`docs/specifications/p00_synthetic_task_schemas.md §2.2`](../specifications/p00_synthetic_task_schemas.md#L63-L81) defines `model_input` with strictly five fields (`session_boundary_before`, `wipe_transient_buffers`, `is_query`, `obs_vec_f32`, `obs_mask_f32`) and zero target slot.
- [`docs/specifications/p00_synthetic_task_schemas.md §2.3`](../specifications/p00_synthetic_task_schemas.md#L87-L89) specifies a stateless functional call `(obs_vec_f32, obs_mask_f32, is_query, persistent_state_in) -> (pred_logits, diag_state_info, persistent_state_out)` without a supervision argument.
- [`docs/specifications/p01_software_architecture_and_interface_spec.md §3 #1 & §4.1`](../specifications/p01_software_architecture_and_interface_spec.md#L121-L144) lock `ModelInputPacket` to the five observation fields (`d_in = 128` after concat) and define `StatefulAgent.step(packet, persistent_state_in) -> StepResult` with no label input.
- [`docs/specifications/e00_5_h6_probe_fixture_spec.md §2.2`](../specifications/e00_5_h6_probe_fixture_spec.md#L53) explicitly states that `P_seen` pairs are presented during `T_inv` (`t = 1..20`) "alongside full labels."
- [`docs/specifications/p00_baseline_operational_parity_spec.md §3`](../specifications/p00_baseline_operational_parity_spec.md#L76-L85) bills `BL-04` replay items as `[x_f32(128), y_f32(24)]` (`152f`) for `ER`/`A-GEM` and `+logits(24)` (`176f`) for `DER++`, plus `Head CE`.
- [`RPT-003 §1` vs. `§2 Property 2`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-003_Mathematical_Foundations_of_Latent_State_Systems.md#L23-L43) omits `y_t` from `(F_theta, G_phi, H_psi)` while defining instantaneous adaptation error over `(x, q, y) ~ D_t`.
- [`RPT-021 §1 & §8 #1`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L25-L26) confirms zero spare dimensions exist inside `E00.5` (`16+47+1 = 64d`) or `E00.6` (`56+7+1 = 64d`), and that held-out world mappings `(Q_A, Q_B, U_w, V_w, f_w, g_w)` regenerate fresh per `world_id`.

**Approved four-channel architectural separation:**
1. `ModelInputPacket`: strictly model-visible observation packet (five closed fields; unchanged from `P00 §2.2` and `P01 §3 #1`).
2. `LearningFeedback`: separately typed, closed supervision channel carrying only the teaching signal legitimately available to the learner during authorized adaptation steps.
3. `VerifierOracleRecord`: verifier-only ground truth used exclusively for independent scoring, diagnostics, and paired join checks.
4. Evaluation metadata and telemetry (`RunKey`, `RunManifestRecord`, `BoundaryAuditRecord`, `QueryEventRecord`, `split_tag`, `probe_subregime`, `meta_tags`): bookkeeping and `ADR-004` unbundled logging records isolated from all three runtime channels above.

**Required information-flow boundary (normative constraints under `S1`):**
- Supervision must never be smuggled into `ModelInputPacket` (preserving `d_obs <= 64`, `56 x 56` `Q_mix`, and `P00 §2.2`).
- Verifier-only ground truth (`VerifierOracleRecord`, including `symbolic_tuple`, `bayes_optimal_prob`, `meta_tags`, `split_tag`, `step_idx`, `session_id`, and `novel_prim_ood` diagnostics) must never become model-visible.
- `LearningFeedback` may be delivered only when a declarative protocol-specific supervision policy permits it (for example, never on `is_query == True` evaluation probes, never on `E00.5` `H6` `N_adapt = 0` queries, and never on `E00.1` distractors).
- The agent must not receive evaluation-only metadata (`RunKey`, `split_tag`, `h6_regime`, `perturbation`, `band`, `shift_type`, `world_id`, phase counters, or repetition counts) through `LearningFeedback`.
- Persistent state (`PersistentStateBundle`, fast weights, buffers, carried optimizer tensors) must not acquire verifier-only information through indirect updates, hidden attributes, or callbacks.

**Conceptual interface and trust boundary (`PROPOSED`, not implemented):**
- At the conceptual layer, `src/eval/` acts as the sole mediating caller. It strips privileged truth fields before constructing a model-facing call, invokes inference/read-only steps with `(ModelInputPacket, PersistentStateBundle)` only, and invokes permitted supervised adaptation steps with `(ModelInputPacket, LearningFeedback, PersistentStateBundle)` only when the active `(exp_id, stage)` policy authorizes supervision.
- `LearningFeedback` is produced on the authorized environment-to-evaluator path from legitimate task supervision (never by copying `VerifierOracleRecord` wholesale) and cannot carry `meta_tags`, `split_tag`, `item_id`, `symbolic_tuple`, `bayes_optimal_prob`, or `step_idx`.
- Selecting between the concrete Python method signatures (`query`/`observe`/`adapt` tri-op, `adapt`/`query` dual-op, or `step(..., feedback=None)`) belongs to `I1` inside future `ADR-014` (`P01 v1.2.2`), not `S1`. Nothing here defines concrete field types or authorizes code.

---

### 3.2 `S2`: Supervision scope (`CONDITIONAL — NOT RATIFIED`)

No supervision scope is selected. Both alternatives remain open pending an explicit owner ruling.

**Alternatives under evaluation:**
- **Alternative A (`E00.5` + `E00.6`-only supervision):** Deliver `LearningFeedback` strictly during `E00.5` (`T_inv`, `T_shift` `N_adapt`, `Fresh-Init Single-Task`) and `E00.6` support steps. Keep `E00.1`-`E00.4` observation-only (`LearningFeedback` absent; learners decode `value_proj` / `dst_node_proj` / `dst_entity_proj` directly from `obs_vec_f32`).
- **Alternative B (symmetric supervision across `E00.1`-`E00.6`):** Deliver `LearningFeedback` symmetrically during the encoding/adaptation phases of all six protocols (`E00.1` `S_1`, `E00.2` edges `1..T`, `E00.3` Phase 1 and Phase 2 without `perturbation` tag, `E00.4` atomic edges, `E00.5` `T_inv`/`T_shift`/`Fresh-Init`, and `E00.6` support), while keeping all `is_query == True` probes and `E00.1` `E_dist` distractors unsupervised.

**Exact frozen-protocol evidence required to resolve `S2`:**

| Protocol | `obs_vec_f32` Target Content | Exact Source Text | Explicit Supervision Clause? | Open Conflict / Gap |
| :--- | :--- | :--- | :---: | :--- |
| **`E00.1`** | `value_proj (24d)` present when `is_query=0`; zeroed when `is_query=1` | [`p00 §3.1`](../specifications/p00_synthetic_task_schemas.md#L130-L134), [`E00_1`](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/E00_1_persistence_protocol.md#L5-L11) | No explicit external `y` label mentioned | [`parity §4 L101`](../specifications/p00_baseline_operational_parity_spec.md#L101) requires `BL-04 (ER)` (`[x, y]` + `Head CE`), which has no external `y` unless `S2` adds it. |
| **`E00.2`** | `dst_node_proj (24d)` present when `is_query=0`; zeroed when `is_query=1` | [`p00 §3.2`](../specifications/p00_synthetic_task_schemas.md#L141-L144), [`E00_2`](../../Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/E00_2_sequential_incorporation_protocol.md#L5-L8) | No explicit external `y` label mentioned | [`parity §4 L102`](../specifications/p00_baseline_operational_parity_spec.md#L102) requires `BL-04 (ER/DER++)` on `E00.2`. |
| **`E00.3`** | `value_proj (24d)` present in Phase 1 and Phase 2 (`is_query=0`); zeroed in Phase 3 (`is_query=1`) | [`p00 §3.3`](../specifications/p00_synthetic_task_schemas.md#L152-L155), [`E00_3 L12`](../../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/E00_3_contradiction_retention_protocol.md#L8-L13) | Explicitly forbids Phase-3 ground truth during Phase 2 (`E00_3 L12`); no external `y` specified | Phase 2 is actively scored (`AUROC_contra`, `U`, `varsigma`, `ECE`) while `is_query=0`; `BL-04` (`ER/DER++/EWC/A-GEM/CBP`) appears in [`parity §4 L103`](../specifications/p00_baseline_operational_parity_spec.md#L103). |
| **`E00.4`** | `dst_entity_proj (20d)` present during atomic edge encoding (`is_query=0`); zeroed on query (`is_query=1`) | [`p00 §3.4`](../specifications/p00_synthetic_task_schemas.md#L171-L174), [`E00_4`](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/E00_4_compressed_inference_protocol.md#L5-L8) | No explicit external `y` label mentioned | `BL-04 Oracle` appears in `E00_4 L8` and `p00 §3.4 L174`, while [`parity §4 L104`](../specifications/p00_baseline_operational_parity_spec.md#L104) lists `BL-01`, `BL-02a/b`, `BL-03a`, `BL-05`, `BL-05-UT` (omitting `BL-04` byte-capped). |
| **`E00.5`** | `0` target dims inside `[c(16), stim(47), is_query(1)]` | [`e00_5_h6 §2.2`](../specifications/e00_5_h6_probe_fixture_spec.md#L53), [`p00 §3.5`](../specifications/p00_synthetic_task_schemas.md#L181-L183), [`E00_5`](../../Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/E00_5_distribution_shift_protocol.md#L9-L17) | **Yes** (`P_seen` "alongside full labels"; `T_shift` `N_adapt`; `Fresh-Init` `N_adapt`) | Legitimate supervision is entailed; target representation (`CE` vs. `MSE`) is open under `S4`. |
| **`E00.6`** | `0` target dims inside `[Q_mix@factors(56), sel(7), is_query(1)]` | [`p00 §3.6`](../specifications/p00_synthetic_task_schemas.md#L191-L194), [`E00_6`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L5-L12) | Implicitly required (`target_class in {0..15}`, `tau=1` ephemeral bindings) | Exact support/query cadence is open under `S3`. |

**Five required scientific evaluations:**
1. *Which protocols legitimately provide learning feedback:* `E00.5` (`T_inv`, `T_shift` `N_adapt`, `Fresh-Init`) and `E00.6` support steps strictly require external supervision because `obs_vec_f32` carries zero target coordinates (`RPT-021 §1`). `E00.1`-`E00.4` already embed the target vector (`value_proj`, `dst_node_proj`, or `dst_entity_proj`) inside non-query observations, so external categorical labels are not mathematically forced unless `BL-04` parity or `E1` world-remapped readout requires them.
2. *Experimental treatment vs. implementation convenience:* Supervision is part of the experimental treatment whenever a protocol tests supervised continual learning (`E00.5`, `E00.6`, and `BL-04` replay baselines). Adding labels to `E00.1`-`E00.4` solely to make `BL-04` easier to implement would alter the observation-to-target information structure; keeping `E00.1`-`E00.4` unsupervised while still feeding `y_f32(24)` to `BL-04` would violate [`HYPOTHESES.md §2 #4`](../HYPOTHESES.md#L33).
3. *Baseline parity and equivalent information access:* Under [`HYPOTHESES.md §2 #4`](../HYPOTHESES.md#L33), candidate models and non-oracle baselines must receive identical information access. Alternative A requires either restricting `BL-04` in `E00.1`-`E00.4` to self-supervised/observation-reconstruction updates using `value_proj` / `dst_*_proj` (zero external `y_f32` labels) or removing `BL-04` from `E00.1`-`E00.4` (a change to `parity §4`). Alternative B gives identical `LearningFeedback` to both candidate and `BL-04`/recurrent baselines, which introduces a raw input-copy risk whenever `value_proj != 0` and `y_f32` are paired in the same step (`RPT-021 §6`).
4. *Effect on experimental interpretation:* Under Alternative A, `E00.1`-`E00.4` evaluate unsupervised/observational state persistence, edge binding, contradiction detection, and latent retrieval directly from dense entity-attribute-value vectors. Under Alternative B, `E00.1`-`E00.4` shift toward supervised pair-association learning, potentially changing whether `H1`, `H2`, and `H4` measure latent world-model encoding vs. supervised readout calibration, and altering `E00.3` Phase 2 surprise semantics if explicit target labels reinforce or reveal contradiction before pre-update scoring (`U`, `varsigma`).
5. *New experimental condition check:* Yes, **Alternative B introduces an explicit supervised-label condition in `E00.1`-`E00.4` that is not currently specified in `p00_synthetic_task_schemas.md §§3.1-3.4` or `E00_1`-`E00_4`**, and interacts directly with `E1` (value-basis choice). Conversely, **Alternative A requires reconciling `parity §3` (`Head CE`, `y_f32(24)`) for `BL-04` inside `E00.1`-`E00.3`**, because `BL-04` currently assumes supervised `[x, y]` tuples.

**Explicit unresolved owner condition (`CONDITIONAL — NOT RATIFIED`):**
Resolving `S2` requires an explicit owner ruling addressing both: (a) whether `E00.1`-`E00.4` remain strictly observation-only (with an explicit amendment defining how `BL-04` executes without privileged `y_f32` labels, paired with `E1` feasibility), or adopt symmetric `LearningFeedback` across `E00.1`-`E00.6` (with an explicit `P00` addendum controlling the `value_proj != 0` copy shortcut and `E00.3` Phase-2 pre-update order); and (b) alignment with `E1` (§3.5). Until that condition is met, `S2` is **not ratified**.

---

### 3.3 `S4`: `E00.5 T_shift` objective (`APPROVED` direction; exact objective pending clarification)

**Source verification of the exact contradiction:**
- **Sources mentioning "regression" or Dohare slowly-changing regression:**
  - [`Research Questions/RQ-05 .../E00_5_distribution_shift_protocol.md L10`](../../Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/E00_5_distribution_shift_protocol.md#L10): `"Abrupt permutation/rule shifts every K_abrupt steps + gradual bit-flip regression (adapted from Dohare et al. 2024 slowly-changing regression)."`
  - [`docs/specifications/p00_baseline_and_evaluation_spec.md §2 L37`](../specifications/p00_baseline_and_evaluation_spec.md#L37): `"inspired by Dohare et al. 2024 slowly-changing regression / shifting relational rules"`.
  - [`RE:Memorise - Research Reports and Documents/RPT-006_Research_Gaps_and_Experimental_Agenda.md L38`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-006_Research_Gaps_and_Experimental_Agenda.md#L38): `"extending Dohare et al.'s slowly-changing regression motif"`.
  - [`docs/specifications/p00_synthetic_task_schemas.md §3.5 L181`](../specifications/p00_synthetic_task_schemas.md#L181): `"Dohare-style gradual bit-flip drift"` (uses `"drift"`, not `"regression"`).
- **Sources specifying discrete `16`-class classification and accuracy only:**
  - [`docs/specifications/p00_synthetic_task_schemas.md §2.2 L74 & §2.4 L101-103`](../specifications/p00_synthetic_task_schemas.md#L74-L103): integer `target_class`, `pred_class`, `is_correct: true`. No scalar regression target field exists.
  - [`docs/specifications/e00_5_h6_probe_fixture_spec.md §2.1 L45-46`](../specifications/e00_5_h6_probe_fixture_spec.md#L45-L46): `16`-class mapping `y(u, v) = 4 f_w(u) + g_w(v) in {0, ..., 15}`.
  - [`docs/specifications/p00_metric_operationalization.md §2.5 L58-61`](../specifications/p00_metric_operationalization.md#L58-L61): defines `a_{t,t}` as `"instantaneous adaptation accuracy"`, plus `P_late` and `Delta_plast`. No `MSE` metric is defined in `§2.5` or `§3` (`E00.5`). *(Note: `§2.6` mentions `"accuracy / negative MSE"` only generically for `S_pred`, and `p00_baseline_and_evaluation_spec.md §3 L55` lists `"accuracy or MSE"` generically across all experiments.)*
  - [`docs/specifications/p00_baseline_operational_parity_spec.md §3 L76 & L82`](../specifications/p00_baseline_operational_parity_spec.md#L76-L82): `y_f32(24)`, `Head CE`. (`DER++` uses `MSE` for logit distillation against stored logits, not for a scalar regression ground-truth target.)
  - [`docs/specifications/p01_software_architecture_and_interface_spec.md §3 L125 & L129`](../specifications/p01_software_architecture_and_interface_spec.md#L125-L129): `target_class: int`, `is_correct`, `p_max`, `entropy`.

**Check against `RPT-021`:**
- [`RPT-021 §4 L92-96`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L92-L96) and [`§8 #3 L133`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L133) compare two options without marking either one `(recommended)`:
  1. **Unified `16`-class classification (`CE` for both `T_inv` and `T_shift`):** Preserves `d_out = 24`, single `CE` loss across `T_inv`, `T_shift`, `BL-04`, and `Fresh-Init`, unchanged `[x_f32(128), y_f32(24)]` (`152f`/`176f`) replay packing, and unchanged `QueryEventRecord` (`target_class`, `is_correct`, `p_max`, `entropy`, `ECE`, `a_{t,t}`). Requires an explicit amendment re-scoping the literal `"regression"` wording in `E00_5 L10` (and `p00_baseline_and_evaluation_spec.md L37` / `RPT-006 L38`).
  2. **Dual objective (`16`-class `CE` on `T_inv`/abrupt + scalar regression `MSE` on gradual `T_shift`):** Preserves the literal `"gradual bit-flip regression"` phrasing in `E00_5 L10`, but introduces a new target type, loss branch (`CE` vs. `MSE`), nullable scalar fields in `LearningFeedback` and `QueryEventRecord`, and non-comparable accuracy vs. `MSE` metrics requiring amendment to `p00_metric_operationalization.md §2.5`, `p00_synthetic_task_schemas.md §2.2/§2.4`, `p00_baseline_operational_parity_spec.md §3`, and `P01 §3`.

**Does the frozen protocol define a scalar regression target?**
**No.** Zero scalar target formula, output dimension, noise variance, flip rate, or `MSE` loss/threshold is defined anywhere in `E00_5_distribution_shift_protocol.md`, `p00_synthetic_task_schemas.md`, `p00_metric_operationalization.md`, or `P01 v1.2.1`. *(The primary Dohare et al. 2024 paper file was not re-read during this Day 013 turn; this finding rests strictly on RE:Memorise protocol text.)*

**Exact recording of owner `APPROVE` ruling:**
Because `RPT-021` does **not** unambiguously pick one option for `S4`, the owner's `APPROVE` ruling cannot safely be turned into unified `16`-class `CE` or dual `CE + MSE` without guessing the owner's intent. This dossier records **`S4` as `APPROVED` in principle (resolve the `E00.5` objective contradiction explicitly before `P01 v1.2.2`), with exact selection between Unified `16`-class `CE` and Dual `CE + MSE` marked `PENDING CLARIFICATION`.** No regression target, loss term, or new label channel is added.

---

### 3.4 `S3`: `E00.6` intra-episode sequence and supervision details (`DIRECTION APPROVED — DETAILS PENDING`)

**Approved conceptual direction:** `RPT-021 §5` establishes that a single-step prequential cycle (predict then reveal `y_t`) is causally impossible for `tau_fast = 1` ("Session-local ephemeral bindings changing every episode", `E00_6 L6`), because the ephemeral binding cannot be known before the episode's query is answered. The conceptual direction approved by the owner is a **multi-step support-then-query episode structure** (at least one labelled support step followed by at least one query step per episode), keeping all five concrete protocol details **unratified**.

| # | Item | Existing `P00` Definition | Existing `P01` Representation | Proposed Direction (`DIRECTION` Only) | Source Evidence | Remaining Ambiguity | Resolution Path |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **`K_sup` and `K_qry`** | Unspecified. Defines `T=600` episodes with `tau=(1, 20, 600)` and `is_query (1d)`. | Unspecified (`E00_6Config` has `t_horizon=600` only; no `K_sup`/`K_qry`). | Intra-episode `K_sup >= 1` labelled support steps (`is_query=0`) followed by `K_qry >= 1` query steps (`is_query=1`). | [`p00 §3.6 L191-193`](../specifications/p00_synthetic_task_schemas.md#L191-L193), [`E00_6 L5-9`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L5-L9), [`P01 §2.3 L115`](../specifications/p01_software_architecture_and_interface_spec.md#L115), [`RPT-021 §5 L104`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L104) | Exact integer counts (`K_sup`, `K_qry`), whether `K_sup`/`K_qry` vary or stay fixed across the `600` episodes, and CPU budget impact on `< 5 min/seed`. | **Requires owner ruling** (changes task protocol & step budget). |
| 2 | **`session_boundary_before`** | `E00_6 L6` calls `tau=1` "Session-local ephemeral bindings changing every episode"; `p00 §2.2` includes `session_boundary_before` and `wipe_transient_buffers`. | `P01 §3 #1 L123` mandates identical boundary-reset semantics across baselines. | Place hard session boundary resets at episode boundaries (before each episode's support block), not between support and query of the same episode (otherwise `tau=1` transient context disappears prematurely). | [`E00_6 L6`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L6), [`p00 §2.2 L64-65`](../specifications/p00_synthetic_task_schemas.md#L64-L65), [`P01 §3 #1 L123`](../specifications/p01_software_architecture_and_interface_spec.md#L123), [`RPT-021 §5 L104`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L104) | Whether intra-episode support-to-query clears `wipe_transient_buffers`, and whether `tau=1` bindings must survive a boundary reset (`persistent state`) vs. transient working state. | **Requires owner ruling** (directly affects what `H3` vs. `H1` isolates). |
| 3 | **`query_selector (7d)`** | `p00 §3.6 L193` names the 7-dim slice `query_selector (7d)` inside `64d` `obs_vec_f32`; no encoding scheme is defined. | Absent beyond `d_obs=64` check. | Define a fixed, non-leaky `7d` encoding specifying which band(s) or factor combination is queried (consistent across support and query, zero oracle tags). | [`p00 §3.6 L193`](../specifications/p00_synthetic_task_schemas.md#L193), [`RPT-021 §1 L32 & §5 L104`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L32) | Exact bit/basis layout (e.g., 3-bit band indicator + 4-bit slot, one-hot over 7 query types, or dense vector), and what `query_selector` holds on support steps (`is_query=0`). | **Requires owner ruling** (or reconciled spec reviewed by owner; no existing definition to reconcile faithfully). |
| 4 | **Joint `meta_tags.band` semantics** | `p00 §2.2 L76` defines `"fast \| med \| slow"` (omits `"joint"` and `"none"`); `E00_6 L9` states queries "require combining Fast + Medium + Slow constraints simultaneously." | `P01 §3 #2 L125` repeats `meta_tags: {band, shift_type, perturbation, h6_regime}` without enum values. | Preserve unbundled band attribution inside verifier/telemetry metadata without leaking `band` to `ModelInputPacket`. | [`p00 §2.2 L76`](../specifications/p00_synthetic_task_schemas.md#L76), [`E00_6 L9`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L9), [`P01 §3 #2 L125`](../specifications/p01_software_architecture_and_interface_spec.md#L125), [`RPT-021 §1 L32, L37`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L32-L37) | Whether joint queries get a new enum literal (`"joint"`), a multi-label set/tuple, or separate per-band probes plus `"none"` outside `E00.6`. | **Requires owner ruling** (changes closed `TaskMetaTags` enum and `ADR-004` reporting axes; interacts with `I2`). |
| 5 | **`Hope-CMS` clock unit (`step` vs. `episode`)** | `E00_6 L14` specifies `C^(1)=C^(2)=C^(3)` Rate-Equalized control; `parity §2.1 L63` lists `C=(1,10,50)` vs. `(1,1,1)` with amortized `FLOPs/Step`. | Unspecified whether `C=(1,10,50)` increments per `support/adapt step`, per `observe+adapt step`, or once per `episode` (and frozen on `query`). | Keep the CMS update clock strictly frozen during read-only `is_query=1` evaluation probes, and document the chosen tick unit identically across `Hope-CMS` and Rate-Equalized controls. | [`E00_6 L14`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L14), [`parity §2.1 L63`](../specifications/p00_baseline_operational_parity_spec.md#L63), [`RPT-021 §3 L82 & §5 L104`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L82) | `step` vs. `episode` tick unit (if `C=(1,10,50)` ticks per episode, slow band updates 12 times in 600 episodes; if per step with `K_sup > 1`, update count multiplies by `K_sup`). | **Requires owner ruling** (changes effective timescale ratios vs. `tau=(1, 20, 600)` and `FLOPs_upd`). |

None of the five items above can be resolved by silent reconciliation because no authoritative `P00` or `P01` value exists. No values for `K_sup`, `K_qry`, `query_selector`, `band`, or the CMS clock unit are fixed here.

---

### 3.5 `E1`: `E00.1`-`E00.4` value basis (`APPROVED` direction; exact basis & `E_dist` spec pending clarification)

**Source verification:**
- [`docs/specifications/p00_synthetic_task_schemas.md §1.2 L30`](../specifications/p00_synthetic_task_schemas.md#L30): `"built from world-remapped orthogonal or equiangular codebook vectors so frozen outer weights cannot memorize surface token indices."`
- [`E00_1 L9`](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/E00_1_persistence_protocol.md#L9): `"zero shared entities or attribute mappings"` on held-out worlds `100-149`.
- [`p00 §3.1 L128-133`](../specifications/p00_synthetic_task_schemas.md#L128-L133): `E=32`, `A=4`, `V=16`, disjoint `|E_dist|=32`, `obs_vec_f32 = [entity_proj(24d), attr_proj(8d), value_proj(24d), cue_mask(7d), is_query(1d)]`. Does **not** specify what `value_proj (24d)` contains on `E_dist` distractor steps.
- [`p00 §3.2 L141`](../specifications/p00_synthetic_task_schemas.md#L141): `V=24` nodes with `"orthonormal world basis in R^24"` and `R=3` relation types.
- [`E00_3 L11`](../../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/E00_3_contradiction_retention_protocol.md#L11) & [`p00 §3.3 L151-158`](../specifications/p00_synthetic_task_schemas.md#L151-L158): disjoint entity IDs across `E_A, E_B, E_C` from the shared equiangular `R^24` world codebook and shared attribute pool `A_w` (`|A_w|=4`, `ADR-011 D2a`).
- [`p00 §3.4 L173`](../specifications/p00_synthetic_task_schemas.md#L173): `[src_entity_proj(20d), dst_entity_proj(20d), rel_hop1..3(18d), hop_count_onehot(4d), partial_flag(1d), is_query(1d)]`; `dst_entity_proj` zeroed at query time (`ADR-011 D3-4`).
- [`RPT-021 §6 & §8 #7 L108-112, L141`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L108-L112): presents both options without marking either `(recommended)`:
  1. **Option 1 (`world-shared` readout/value prototype basis):** Keep the `value_proj` / `dst_node_proj` / `dst_entity_proj` readout prototype matrix shared across worlds (`0-149`) while still remapping entity/query bases per world.
  2. **Option 2 (`world-remapped` bases paired with symmetric supervised labels):** Keep all codebooks world-remapped per `world_id` and supply symmetric `LearningFeedback` class labels `0..15` / `0..23` during encoding (requires `S2` Alternative B).

**Scientific rationale, cross-world generalization, shortcuts, and incompatibilities:**
- *Why the gap exists:* If value/destination prototype vectors in `value_proj`, `dst_node_proj`, or `dst_entity_proj` are randomly rotated per held-out `world_id in 100..149`, frozen outer readout weights `H_psi` (which map trunk states to fixed categorical indices `0..15` or `0..23`) have zero mutual information connecting a newly rotated vector to its integer class index unless either the readout prototype basis is shared across worlds (`Option 1`) or teaching labels are delivered per world (`Option 2`).
- *Cross-world generalization implications:* Under `Option 1`, frozen outer weights learn a consistent output coordinate frame across worlds while still forcing models to bind world-remapped `entity_proj` / `src_entity_proj` keys to values in persistent state (`E00.1`-`E00.4` remain observation-only compatible). Under `Option 2`, models must adapt world-specific output associations at test time, turning `E00.1`-`E00.4` into supervised few-shot label-to-entity adaptation tasks.
- *Potential identity shortcuts and leakage:*
  - Under `Option 1`, if entity embeddings were also shared, outer weights could memorize entity-value pairs; keeping `entity_proj` / `src_entity_proj` / `rel_proj` strictly world-remapped blocks entity memorization, though models can memorize the fixed `value_proj -> class_index` decoder mapping (which is intentional only for output semantics, not fact storage).
  - Under `Option 2`, supplying `y_f32(24)` alongside non-query packets where `value_proj != 0` creates a raw input-copy shortcut (`RPT-021 §6 L111`): `BL-04` or any learner can learn to map `value_proj -> y` directly during encoding, achieving low training loss without storing entity bindings, then fail on `is_query=1` where `value_proj=0`.
- *`E00.1` `E_dist` `value_proj` semantics:* Unspecified in `P00`. `p00 §3.1 L131` requires distractor sessions to match encoding format with zero `"distractor flag"` leakage. Setting `value_proj = 0` on distractors while `value_proj != 0` on `S_1` facts would leak a trivial distractor indicator (`norm(value_proj) == 0`). Conversely, populating `value_proj` with random/dummy vectors from the world value pool could inject spurious fact updates or drift unless specified explicitly. Exact `E_dist` `value_proj` semantics remain **pending clarification**.
- *Implications per protocol:*
  - **`E00.2`:** `V=24` nodes appear in *both* `src_node_proj (24d)` and `dst_node_proj (24d)` (`p00 §3.2 L141-143`). Using a `world-shared` basis for `dst_node_proj` alone breaks symmetry with `src_node_proj` unless the whole node basis is shared (conflicting directly with `p00 §1.2 L30` and `E00_2 L7`) or the readout evaluates similarity/retrieval against world-provided candidate prototypes rather than fixed class indices.
  - **`E00.3`:** Interacts with ratified `ADR-011 D2a` (`shared A_w`, `|A_w|=4`). Value codes `v_i^(1)`, `v_i^(2)`, `w_j`, `u_k` must remain identically encoded across `E_A`, `E_B`, and `E_C` so no value-basis mismatch reveals contradiction vs. novelty.
  - **`E00.4`:** `src_entity_proj (20d)` and `dst_entity_proj (20d)` also share the entity space (same symmetry conflict as `E00.2` if only `dst_entity_proj` is shared). `50%` masking identifiability (`partial_flag=1`) under compressed `kappa < 0.25` and `ADR-011 D3-4` (`dst_entity_proj = 0` at query) remain unverified mathematically (`RPT-021 §1 L33`).
- *Incompatibility with frozen `P00`:* `Option 1` (`world-shared` basis) conflicts with a literal reading of `p00 §1.2 L30` (`"world-remapped"`) and `E00_1 L9` (`"zero shared entities or attribute mappings"`), and introduces source-vs-destination basis asymmetry in `E00.2` and `E00.4` if applied naively to outputs alone. `Option 2` (`world-remapped` + labels) depends directly on unratified `S2` Alternative B, which is not authorized by `P00`.

**Exact recording of owner `APPROVE` ruling:**
Because `RPT-021` does **not** select one recommended option for `E1`, `E1` is recorded as **`APPROVED` in principle (resolve the readout-basis and `E_dist` parity gap explicitly before `P01 v1.2.2`), with exact choice between `world-shared` readout basis, `world-remapped` + symmetric `S2` labels, or world-independent cosine/prototype scoring (flagged as an extra candidate option for owner review), plus `E00.1` `E_dist` `value_proj` semantics, marked `PENDING CLARIFICATION`.** No projection semantics are invented and no frozen `P00` protocol is altered.

---

## 4. Source-backed evidence ledger and unavailable items

| Topic | Source Document & Exact Location | Verification State | Key Finding Verified Directly |
| :--- | :--- | :---: | :--- |
| Tripartite & fairness rules | [`CHARTER.md §4`](../CHARTER.md#L43-L61), [`DECISIONS.md ADR-003`](../DECISIONS.md#L37-L45), [`HYPOTHESES.md §2 #4`](../HYPOTHESES.md#L28-L34) | Verified | Persistence, Adaptation, and Inference stay separate; non-oracle controls get equal information access. |
| `ModelInputPacket` & pure step | [`p00 §2.2-2.3`](../specifications/p00_synthetic_task_schemas.md#L63-L89), [`P01 §3 #1 & §4.1`](../specifications/p01_software_architecture_and_interface_spec.md#L121-L144) | Verified | Five fields only, zero target slot, no `feedback` argument in `StatefulAgent.step`. |
| `E00.5` labels & `H6` OOD | [`e00_5_h6_probe_fixture_spec.md §2.1-2.3`](../specifications/e00_5_h6_probe_fixture_spec.md#L41-L63) | Verified | `P_seen` given "alongside full labels"; `y(u,v)=4 f_w(u)+g_w(v)`; `novel_prim_ood` has no ground-truth label. |
| `E00.5` regression wording | [`E00_5 L10`](../../Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/E00_5_distribution_shift_protocol.md#L10), [`p00 §3.5 L181`](../specifications/p00_synthetic_task_schemas.md#L181), [`p00_baseline_and_evaluation_spec.md L37`](../specifications/p00_baseline_and_evaluation_spec.md#L37), [`RPT-006 L38`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-006_Research_Gaps_and_Experimental_Agenda.md#L38) | Verified | Mentions Dohare-style gradual bit-flip regression/drift, yet defines zero scalar target formula or `MSE` metric. |
| `E00.5` metric & parity | [`p00_metric_operationalization.md §2.5 L58-61`](../specifications/p00_metric_operationalization.md#L58-L61), [`parity §3 L76-82`](../specifications/p00_baseline_operational_parity_spec.md#L76-L82) | Verified | Accuracy `a_{t,t}` and `Head CE` (`y_f32(24)`) only; `DER++` `MSE` is logit distillation, not scalar target regression. |
| `E00.3` Phase 2 & `A_w` | [`p00 §3.3 L151-158`](../specifications/p00_synthetic_task_schemas.md#L151-L158), [`E00_3 L8-13`](../../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/E00_3_contradiction_retention_protocol.md#L8-L13) | Verified | Shared `A_w` (`|A_w|=4`), `E00_3 L12` bans Phase-3 ground truth during Phase 2, Phase 2 is scored despite `is_query=0`. |
| `E00.6` `Q_mix` & bands | [`p00 §3.6 L191-194`](../specifications/p00_synthetic_task_schemas.md#L191-L194), [`E00_6 L5-14`](../../Research%20Questions/RQ-03%20-%20Multi-Timescale%20Knowledge%20Consolidation/E00_6_multitimescale_protocol.md#L5-L14), [`parity §2.1 L63`](../specifications/p00_baseline_operational_parity_spec.md#L63) | Verified | `56 x 56` `Q_mix` leaves zero target dims in `64d`; `tau=(1,20,600)`; `C=(1,10,50)` vs `(1,1,1)` clock unit absent. |
| `E00.1`-`E00.4` bases & `BL-04` | [`p00 §1.2 L30`](../specifications/p00_synthetic_task_schemas.md#L30), [`§§3.1-3.4`](../specifications/p00_synthetic_task_schemas.md#L128-L174), [`parity §4 L101-106`](../specifications/p00_baseline_operational_parity_spec.md#L101-L106), [`E00_1`](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/E00_1_persistence_protocol.md#L5-L11)-[`E00_4`](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/E00_4_compressed_inference_protocol.md#L5-L8) | Verified | World-remapped bases stated; `E00.2`/`E00.4` reuse same node/entity space for src and dst; `parity §4 L104` omits `BL-04` byte-capped while `E00_4 L8` includes `BL-04 Oracle`. |
| Mathematical operators | [`RPT-003 §1 L23-27 & §2 L43`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-003_Mathematical_Foundations_of_Latent_State_Systems.md#L23-L43) | Verified | `§1` omits `y_t`; `§2 Property 2` includes `(x, q, y) ~ D_t`. |
| Unapproved proposals | [`ADR-013 proposal`](../proposals/ADR-013_p01_environment_verification_interface_reconciliation.md), [`ADR-014 proposal`](../proposals/ADR-014_wave1_implementation_proposal.md), [`Gate G1 checklist`](../checklists/p01_gate_g1_pre_code_benchmark_acceptance_checklist.md) | Verified | Both proposals remain `PROPOSED — AWAITING OWNER APPROVAL`; `Gate G1` still lists `16` test groups and stale `ADR-013` unlock wording. |
| Single recommended option for `S4` or `E1` | `RPT-021 §4, §6, §8 #3, §8 #7` | **Unavailable in source** | `RPT-021` marks `(recommended)` only on `S1` and `I1`, not on `S2`, `S4`, `S3`, or `E1`. Cannot derive which option the owner intended without guessing. |
| `E00.5` scalar regression formula & `E00.6` intra-episode params & `E00.1` `E_dist` `value_proj` | `P00` specs & `E00_1`-`E00_6` | **Unavailable in source** | No authoritative definitions exist anywhere in the inspected repository specs. |
| Primary Dohare et al. (2024) paper file | `docs/literature/papers/` (not re-read this turn) | **Not re-verified this turn** | Cited indirectly via `E00_5`, `RPT-006`, and `p00_metric_operationalization.md`; primary paper details were not copied or assumed here. |

---

## 5. Consolidated information-flow model and threat analysis

The diagram separates established `P00` boundaries from `PROPOSED` `P01` runtime channels (`S1` conceptual direction; not yet in `P01 v1.2.1` and not experimentally validated).

```mermaid
flowchart LR
  ENV["1. Environment Generator (E00.1-E00.6)"] -->|"model_input only (5 closed fields)"| OBS["2. ModelInputPacket (P00 established)"]
  ENV -.->|"authorized adaptation steps only (S1 PROPOSED)"| SUP["3. LearningFeedback (S1 PROPOSED; S2 OPEN)"]
  ENV -->|"raw truth fields (P01 v1.2.2 PROPOSED)"| VER["4. VerifierOracleRecord (P00/P01 verifier-only)"]
  EVAL["5. Eval Metadata and RunKey (P00/P01)"] --> VER
  EVAL --> TEL["7. Telemetry and Audit Records (write-only)"]
  OBS --> AGENT["StatefulAgent Runtime (P01)"]
  SUP -.->|"gated by SupervisionPolicy (PROPOSED)"| AGENT
  AGENT <-->|"read/write within C_byte"| STATE["6. PersistentStateBundle (P00/P01)"]
  AGENT -->|"pred_logits and diag only"| VER
  VER -->|"unbundled scores and diagnostics"| TEL
```

### Seven information-flow classes and governance origin

| # | Information Class | Contents | Governance Origin | Permitted Consumers |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Environment-generated information | World codebooks, graphs, rules, step sequence, truth labels | Established `P00` (`p00 §1-3`) | Environment internals; strips into classes 2, 3 (when permitted), and 4 inside evaluator |
| 2 | Model-visible observations | `ModelInputPacket` (5 fields, `d_obs=64` + `obs_mask_f32=64`) | Established `P00 §2.2` / `P01 §3 #1` | `StatefulAgent` (all baselines symmetrically) |
| 3 | Permitted learning supervision | Closed teaching target only, gated by `(exp_id, stage)` policy | **`PROPOSED` (`S1` direction; `S2`/`S4`/`S3` pending)** | `StatefulAgent` adaptation path only during authorized non-query steps |
| 4 | Verifier-only ground truth | `step_idx`, `session_id`, `item_id`, `symbolic_tuple`, `target_class`, `bayes_optimal_prob`, `meta_tags` | Established `P00 §2.2` / `P01 §3 #2` (owner layer `PROPOSED` in future `ADR-014`) | `src/verification/` scorer and paired-join validator only |
| 5 | Evaluation metadata | `RunKey`, `split_tag`, `probe_subregime`, `control_mode`, calibration manifest | Established `P00 §2.4` / `P01 §2.2 & §3 #3` | `src/eval/`, `src/calibration/` (pilot only), `src/verification/` |
| 6 | Persistent state | `z_t`, `M_t`, `Delta_theta_adapt`, carried `S_t`, metadata scalars, `non_tensor_payload` | Established `P00 §2.1` / `P01 §4.2 & §5` | `StatefulAgent` across steps/sessions within `C_byte` (`0 B` write on `H6` probes) |
| 7 | Telemetry and audit records | `RunManifestRecord`, `BoundaryAuditRecord`, `QueryEventRecord` (`1:K:M`) | Established `P00 §2.4` / `P01 §3 #3` (`ADR-004`) | Write-only logs and post-run analysis (`src/metrics/`), never read by agents |

### Prohibited information paths (threat matrix)

| Prohibited Path | Concrete Risk / Failure Mode | Constraint Basis (`P00` vs. `P01`) | Current Verification Status |
| :--- | :--- | :--- | :---: |
| **Environment truth -> Agent without authorized channel** | Evaluator passes `EnvStepTruth` or helper closures directly into `StatefulAgent.step()`. | `P00 §2.3` isolation; `P01` future `ADR-014` runtime boundary (`Invariant 2`). | **Specified/proposed only** (`0` `.py` files; unvalidated) |
| **Verifier truth -> `LearningFeedback`** | Copying `VerifierOracleRecord` (including `perturbation`, `h6_regime`, `symbolic_tuple`, `novel_prim_ood` targets) into teaching feedback. | `S1` approved direction + `P00 §2.2` / `E00_3 L12` / `e00_5_h6 §3 #4`. | **Conceptual only** (`PROPOSED`; unvalidated) |
| **Verifier truth -> Persistent state** | Leaking targets, phase counters, or oracle attributes into `PersistentStateBundle`, `nn.Module.buffers`, or `vars(agent)`. | `P00 §2.1, §2.3`; `P01 §4.3, §5` (`object_leakage_audit`, `bundle_sha256` read-only check). | **Specified only** (`ByteAuditor` gaps tracked in `A1`) |
| **Oracle fields -> `ModelInputPacket`** | Adding `split_tag`, `perturbation`, `h6_regime`, `band`, `shift_type`, `world_id`, or target dims inside `64d` `obs_vec_f32` or extra dataclass keys. | Established `P00 §2.2` & `P01 §3 #1` (`__slots__`, closed construction). | **Specified only** (no runtime test yet) |
| **Evaluation metadata -> Model features** | Exposing `RunKey`, `split_tag`, `probe_subregime`, `control_mode`, or `pilot_calibration_manifest.json` to baseline routing or conditioning. | Established `P00 §2.2, §2.4` & `P01 §1.1 #4`. | **Specified only** (`src/contracts/telemetry.py` isolation still `PROPOSED` in future `ADR-014`) |
| **Baseline information-access asymmetry** | Giving `BL-04` external `y_f32(24)` labels when candidate models receive `obs_vec_f32` only (or giving candidates `LearningFeedback` withheld from `BL-01`/`BL-05`/`Fresh-Init`). | Established `HYPOTHESES.md §2 #4` & `E00_5` `ADR-010` `(b)`. | **Open blocker (`S2` unratified)** |
| **Telemetry -> Indirect supervision channel** | Reading `QueryEventRecord` (`is_correct`, `target_class`, `split_tag`) or `BoundaryAuditRecord` back from disk or memory during evaluation. | `P01 §1.1 #4` + `RPT-021 §7` (Wave 2 disk-read isolation test missing from `P01 v1.2.1`). | **Gap open (`E2` deferred)** |

None of the seven invariants or threats above is experimentally validated or runtime-tested. Specification status does not establish leakage resistance.

---

## 6. Unresolved conditions and deferred details

### A. Open scientific items blocking `ADR-013` ratification and `ADR-014` drafting

1. **`S2` (`CONDITIONAL — NOT RATIFIED`):** Owner must choose Alternative A (`E00.5`+`E00.6` only + `BL-04` amendment for `E00.1`-`E00.4`) or Alternative B (symmetric `E00.1`-`E00.6` supervision + `value_proj` input-copy guard + `E00.3` Phase 2 pre-update ordering).
2. **`S4` (`PENDING CLARIFICATION`):** Owner must confirm exact selection between unified `16`-class `CE` (re-scoping `"regression"` text in `E00_5 L10`) and dual `CE` + scalar regression `MSE` (requiring new scalar target definition and metric schema amendment).
3. **`S3` (`DIRECTION APPROVED — DETAILS PENDING`):** Five open values remain unratified: `K_sup`/`K_qry`, `session_boundary_before` reset placement, `query_selector (7d)` encoding, joint `meta_tags.band` enum/structure, and `Hope-CMS` clock unit (`step` vs. `episode`).
4. **`E1` (`PENDING CLARIFICATION`):** Owner must select `world-shared` readout basis (resolving `p00 §1.2 L30` and `E00.2`/`E00.4` src-dst symmetry), `world-remapped` + symmetric `S2` labels (coupled to `S2`), or a world-independent prototype/cosine readout rule; plus define `E00.1` `E_dist` `value_proj` semantics (`0` leaks distractor identity vs. dummy vectors).

### B. Engineering and validation items explicitly deferred outside `RPT-022` (from `RPT-021 §7-§8`)

- **`I1`:** Concrete agent method signature (`query`/`observe`/`adapt` tri-op recommended in `RPT-021 §8 #5` vs. dual-op vs. `step(..., feedback=None)`).
- **`I2`:** Per-protocol `target_class | None` and `bayes_optimal_prob | None` rules (correcting blanket `is_query == False -> None` because `E00.3` Phase 2 is scored), `TaskMetaTags` (`"none"`, `"shift"`), `E00.4` `50%` masked margin check, `E00.3` Phase 3 `perturbation` tag, and `item_id` / `symbolic_tuple` shapes.
- **`E2`:** Reconcile `16 -> 17+` test-group counts across `P01 §7.3` and `Gate G1` (`B4`, Level 3), plus explicit Wave 2 tests for `VerifierOracleRecord` construction, `E00.3 (run_id, item_id)` join, and telemetry write-only isolation.
- **`A1`:** Complete `ByteAuditor` protocol specification (`StorageLike.nbytes()`, `TensorLike.storage_offset()`, `Optimizer.state` traversal, `mutable_slots()`, `__slots__`-only classes, nested container mutation, unsupported dtype/`.grad`, and canonical JSON flags).
- **`A2`:** Wave 1 unlock proposal (`ADR-015` under target sequence) plus read-only check of `Python 3.14.10` CPU-only `torch` wheel availability under `uv 0.5.9`.

---

## 7. ADR renumbering migration map (map only; not executed)

### 7.1 Target ADR sequence (owner ruling: `RENUMBER`)

| Target Number | Purpose | Former Number | Status After `RPT-022` | Action in Future Approved Pass |
| :---: | :--- | :---: | :--- | :--- |
| **`ADR-012`** | Historical `P01 v1.2` (`f7966fb`) & `P01 v1.2.1` (`7098eda`) approval | `ADR-012` | **Accepted (immutable historical record)** | **Preserve untouched** (never rewrite, renumber, amend, or supersede) |
| **`ADR-013`** | Scientific decisions arising from `RPT-021` (`S1`-`S4`, `E1`, numbering) | *(New)* | **Dossier only; `PROPOSED — NOT YET RATIFIED`** | Drafted in §8 below; append to `docs/DECISIONS.md` only after open items clear & owner ratifies |
| **`ADR-014`** | `P01 v1.2.2` environment-to-verification interface & DAG reconciliation | `ADR-013` | **Renumbered proposal; not accepted** | Atomic rename & content update only after `ADR-013` ratified |
| **`ADR-015`** | Controlled Wave 1 core & synthetic harness authorization (`28` paths / `10` tests; re-verify post-`ADR-014`) | `ADR-014` | **Renumbered proposal; not accepted** | Atomic rename & content update only after `ADR-014` ratified |
| **`ADR-016`** | Future Wave 2 authorization (baselines, verification, metrics, calibration, eval) | `ADR-015` | **Deferred** | Reference placeholder only; no proposal file yet |

### 7.2 Cross-reference and conflict inventory (verified via repository-wide grep)

**Critical filename collision warning:** `docs/proposals/ADR-014_wave1_implementation_proposal.md` already occupies `ADR-014`. A future renumbering pass must rename **in reverse order** (`ADR-014` -> `ADR-015` first, then `ADR-013` -> `ADR-014`, then optionally create `ADR-013` record file if desired) using `git mv` in a single atomic commit.

**Category A: Historical immutable records (do not rewrite in place; note superseding mapping prospectively only)**

| File | Exact Lines | Existing Reference | Conflict / Handling Rule |
| :--- | :---: | :--- | :--- |
| [`docs/DECISIONS.md`](../DECISIONS.md#L203-L208) | `203, 207, 208` | `ADR-012` Renewed Owner Approval (`2026-12-16`) calls future implementation-unlock ADR `ADR-013` (deferred). | **Historical conflict.** `ADR-012` is immutable and must NOT be edited. Resolve prospectively via an explicit numbering-note clause inside future approved `ADR-013` (stating `ADR-012`'s deferred unlock pointer maps to `ADR-015`, after `ADR-013` scientific and `ADR-014` interface ADRs). |
| [`docs/specifications/p01_software_architecture_and_interface_spec.md`](../specifications/p01_software_architecture_and_interface_spec.md#L4) | `4, 283` | Preamble and `v1.2.1` `§9 Revision History` row cite `ADR-013` deferred. | Leave `v1.2.1` row historical; update Preamble only when `P01 v1.2.2` is formally approved (citing `ADR-014` / `ADR-015`). |
| [`RE:Memorise - Research Reports and Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L1) | Filename + `1, 6, 7, 13, 116, 119, 122, 124, 137-138, 145-146, 153-156` | Filename contains `ADR013`; body refers to `ADR-013` (interface), `ADR-014` (Wave 1), `ADR-015` (Wave 2). | Historical Day 010 audit report; preserve verbatim to keep `f91ca16` provenance intact (map forward from `RPT-022` / future index note). |
| [`logs/phase_log.md`](../../logs/phase_log.md#L9) | `9` | `2026-12-16` row logs `ADR-013` deferred. | Append-only history; never rewrite. Add new row only when an ADR is formally approved. |
| [`logs/daily_summary.md`](../../logs/daily_summary.md#L25-L26) | `25, 26` | Day 009 (`ADR-013` deferred) and Day 010 (`ADR-013`/`ADR-014` proposals). | Append-only history; preserve verbatim. |
| [`logs/research_log.md`](../../logs/research_log.md#L167-L179) | `167, 169, 172, 175, 178, 179` | Day 009 and Day 010 narrative entries citing `ADR-013`/`014`/`015`. | Append-only history; preserve verbatim. |
| [`RE:Memorise - Obsidian Vault/RE:Memorise/00 - Governance & Charter/ADR-012 Day 005 Design Sign-Off and Code Freeze.md`](../../RE:Memorise%20-%20Obsidian%20Vault/RE:Memorise/00%20-%20Governance%20&%20Charter/ADR-012%20Day%20005%20Design%20Sign-Off%20and%20Code%20Freeze.md#L20) | `20` | Vault mirror of historical `ADR-012` citing `ADR-013` deferred. | Preserve historical note unchanged. |
| [`RE:Memorise - Obsidian Vault/RE:Memorise/00 - Governance & Charter/P00 Completion Gate.md`](../../RE:Memorise%20-%20Obsidian%20Vault/RE:Memorise/00%20-%20Governance%20&%20Charter/P00%20Completion%20Gate.md#L14) | `14` | Summary referencing `2026-12-16` deferring `ADR-013`. | Historical snapshot; append a forward-pointing note only after `ADR-013` ratification. |
| [`RE:Memorise - Obsidian Vault/RE:Memorise/06 - Research Journal/2026-12-16 - Day 009 - P01 v1.2.1 Approval and Governance Closure.md`](../../RE:Memorise%20-%20Obsidian%20Vault/RE:Memorise/06%20-%20Research%20Journal/2026-12-16%20-%20Day%20009%20-%20P01%20v1.2.1%20Approval%20and%20Governance%20Closure.md#L25) | `25, 35` | Journal citing `ADR-013` deferred as Wave 1 unlock. | Historical journal; preserve verbatim. |
| [`RE:Memorise - Obsidian Vault/RE:Memorise/06 - Research Journal/2026-12-17 - Day 010 - Gate G1 Audit and ADR-013 ADR-014 Proposals.md`](../../RE:Memorise%20-%20Obsidian%20Vault/RE:Memorise/06%20-%20Research%20Journal/2026-12-17%20-%20Day%20010%20-%20Gate%20G1%20Audit%20and%20ADR-013%20ADR-014%20Proposals.md#L2) | Filename + `2, 14, 27-28, 33, 36, 38, 41` | Journal filename & body citing `ADR-013`/`ADR-014`/`ADR-015`. | Historical journal; preserve verbatim. |

**Category B: Active proposals and live tracking pointers (update only in a future approved renumbering pass)**

| File | Exact Lines | Required Future Mapping Change |
| :--- | :---: | :--- |
| [`docs/proposals/ADR-013_p01_environment_verification_interface_reconciliation.md`](../proposals/ADR-013_p01_environment_verification_interface_reconciliation.md) | Filename + `1, 6, 12, 74, 78, 119, 133, 136, 142, 144` | Rename to `ADR-014_...`; shift `ADR-013` -> `ADR-014`, `ADR-014` (Wave 1) -> `ADR-015`, `ADR-015` (Wave 2) -> `ADR-016`, and line 136 `ADR-000`–`ADR-012` -> `ADR-000`–`ADR-013` (`ADR-012` on L5 stays `ADR-012`). Add dependency on ratified `ADR-013` scientific record. |
| [`docs/proposals/ADR-014_wave1_implementation_proposal.md`](../proposals/ADR-014_wave1_implementation_proposal.md) | Filename + `1, 3-6, 12, 14, 18, 28, 80, 106, 114, 121, 133, 140, 146, 148, 156` | Rename **first** to `ADR-015_...`; shift `ADR-013` -> `ADR-014`, `ADR-014` (Wave 1) -> `ADR-015`, `ADR-015` (Wave 2) -> `ADR-016`, and line 133 `ADR-000`–`ADR-013` -> `ADR-000`–`ADR-014`. Reconcile Wave 1 link to `ADR-014_...` and add prerequisite chain `ADR-013 -> ADR-014 -> ADR-015`. |
| [`docs/checklists/p01_gate_g1_pre_code_benchmark_acceptance_checklist.md`](../checklists/p01_gate_g1_pre_code_benchmark_acceptance_checklist.md#L5) | `5, 163, 164, 188` *(plus `B4` L26 for `16 -> 17+` & `A5`/`D2`/`D5`)* | Update stale unlock references from `ADR-013` deferred to `ADR-015` (Wave 1) / `ADR-016` (Wave 2), noting `ADR-013` scientific & `ADR-014` interface ADRs precede unlock. |
| [`AGENTS.md`](../../AGENTS.md#L3) | `3, 22, 68` | Update live phase/status header and tree comment (`ADR-013` scientific, `ADR-014` interface, `ADR-015` Wave 1, `ADR-016` Wave 2). |
| [`docs/AGENTS.md`](../AGENTS.md#L18) | `18` | Update `proposals/` table entry filenames and status descriptions. |
| [`README.md`](../../README.md#L4) | `4, 6, 93` | Update active status banner and strict phase-gate note pointing to `ADR-015` for Wave 1 unlock after `ADR-013`/`ADR-014`. |
| [`docs/RESEARCH_STATUS.md`](../RESEARCH_STATUS.md#L3) | `3, 4, 6, 7` | Update header links and proposal status to reflect `RPT-022` and `ADR-013`–`ADR-016`. |
| [`RE:Memorise - Research Reports and Documents/README.md`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/README.md#L32) | `32` | Preserve `RPT-021` link verbatim; optionally add status cross-note referencing `RPT-022` (`docs/reports/`). |
| [`RE:Memorise - Obsidian Vault/RE:Memorise/Welcome.md`](../../RE:Memorise%20-%20Obsidian%20Vault/RE:Memorise/Welcome.md#L20) | `20, 21, 75` | Update live callout pointing to `ADR-015` unlock chain and future latest journal link. |

*(No occurrences of `ADR-016` currently exist anywhere in the repository; `ADR-016` is a new placeholder ID for deferred Wave 2.)*

---

## 8. Proposed `ADR-013` text (`PROPOSED — NOT YET RATIFIED`)

> **Warning:** The block below is a draft proposal for future owner review. It is **not** appended to [`docs/DECISIONS.md`](../DECISIONS.md), **not** accepted, does **not** alter `P01 v1.2.1`, and does **not** lift `Implementation Scope: FROZEN`.

```markdown
## ADR-013: Scientific Decisions on Supervision Channels, E00.5/E00.6 Semantics, and ADR Sequence (PROPOSED — NOT YET RATIFIED)
- **Date:** [Pending formal ratification date; dossier drafted 2026-12-20, Day 013]
- **Status:** PROPOSED — NOT YET RATIFIED (Implementation Scope: FROZEN)
- **Companion Dossier:** docs/reports/RPT-022_scientific_decision_dossier.md (following RPT-021)
- **Context:** Adversarial audit RPT-021 established that P00 and P01 v1.2.1 omit a runtime teaching-signal channel for E00.5 (T_inv, T_shift N_adapt, Fresh-Init), E00.6, and BL-04, carry conflicting E00.5 classification vs. regression wording, leave E00.6 intra-episode causality under-specified, and leave E00.1-E00.4 value-basis parity ambiguous. Historical ADR-012 (P01 v1.2 at f7966fb and P01 v1.2.1 at 7098eda) remains preserved untouched; its historical 2026-12-16 reference to deferred "ADR-013" as a code-unlock ADR is mapped prospectively to ADR-015 (Wave 1) and ADR-016 (Wave 2) without rewriting ADR-012.
- **Decisions:**
  1. **S1 — Separate LearningFeedback Channel (APPROVED direction):** Establish a four-channel boundary keeping ModelInputPacket (five observation fields only), LearningFeedback (closed, policy-gated teaching signal only), VerifierOracleRecord (verifier-only ground truth), and evaluation metadata/telemetry strictly separate. Supervision may never enter ModelInputPacket, verifier truth may never become model-visible or enter PersistentStateBundle, and evaluation metadata may never travel through LearningFeedback. Concrete method signatures remain deferred to ADR-014 (I1).
  2. **S2 — Supervision Scope Across E00.1-E00.6 (CONDITIONAL — NOT RATIFIED):** No scope is ratified. Owner must explicitly select either (A) E00.5/E00.6-only supervision with a BL-04 parity amendment for E00.1-E00.4, or (B) symmetric E00.1-E00.6 supervision with a P00 addendum mitigating the value_proj input-copy shortcut and E00.3 Phase 2 pre-update scoring order.
  3. **S4 — E00.5 T_shift Objective (APPROVED direction; exact choice PENDING CLARIFICATION):** Resolve the E00.5 wording mismatch explicitly before P01 v1.2.2 by selecting either unified 16-class CE (re-scoping "regression" prose in E00_5 L10) or dual CE + scalar regression MSE (defining the currently absent scalar target and metric schema). No regression target is introduced by this record.
  4. **S3 — E00.6 Multi-Step Episode Direction (DIRECTION APPROVED — DETAILS PENDING):** Adopt the conceptual multi-step support-then-query episode direction to resolve tau_fast=1 causality. Exact values for K_sup, K_qry, session_boundary_before reset placement, query_selector (7d), joint meta_tags.band semantics, and Hope-CMS clock unit (step vs. episode) remain unratified pending owner rulings.
  5. **E1 — E00.1-E00.4 Value Basis (APPROVED direction; exact spec PENDING CLARIFICATION):** Resolve the readout-basis and E00.1 E_dist value_proj gap explicitly before P01 v1.2.2 without inventing projection semantics or silently overriding p00 §1.2 ("world-remapped") or E00.2/E00.4 src-dst basis symmetry.
  6. **ADR Renumbering Sequence (APPROVED target sequence; execution deferred):**
     - ADR-012: Historical P01 v1.2 / v1.2.1 approval (unchanged).
     - ADR-013: This scientific decision record (pending ratification after S2, S4, S3, E1 open items close).
     - ADR-014: P01 v1.2.2 interface and DAG reconciliation (formerly proposed ADR-013; unaccepted).
     - ADR-015: Controlled Wave 1 authorization (formerly proposed ADR-014; unaccepted).
     - ADR-016: Future Wave 2 authorization (deferred).
- **Non-Escalation & Code Freeze:** This record does NOT modify P01 v1.2.1, does NOT authorize ADR-014 or ADR-015, does NOT lift Implementation Scope: FROZEN (0 .py files in src/, tests/, experiments/), and does NOT validate H1-H6 or any leakage invariant experimentally.
```

---

## 9. Downstream documents that must NOT yet be updated

Do **not** edit, rename, append to, or propagate changes into any of the following until the owner reviews `RPT-022`, resolves the open items in §6A, and separately ratifies `ADR-013`:

1. **Governance and active baseline:** `docs/DECISIONS.md` (`ADR-012` immutable), `docs/specifications/p01_software_architecture_and_interface_spec.md` (`P01 v1.2.1`), `docs/checklists/p01_gate_g1_pre_code_benchmark_acceptance_checklist.md`.
2. **Existing unaccepted proposals:** `docs/proposals/ADR-013_p01_environment_verification_interface_reconciliation.md` and `docs/proposals/ADR-014_wave1_implementation_proposal.md`.
3. **Frozen `P00` specifications and protocols:** `docs/CHARTER.md`, `docs/RESEARCH_QUESTIONS.md`, `docs/HYPOTHESES.md` (preserve unstaged `+3/-0` diff verbatim), `docs/specifications/p00_metric_operationalization.md`, `docs/specifications/p00_synthetic_task_schemas.md`, `docs/specifications/e00_5_h6_probe_fixture_spec.md`, `docs/specifications/p00_baseline_operational_parity_spec.md`, `docs/specifications/p00_baseline_and_evaluation_spec.md`, `docs/specifications/p00_compute_feasibility.md`, and `Research Questions/RQ-*/E00_*.md`.
4. **Historical reports and logs:** `RE:Memorise - Research Reports and Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md`, `RE:Memorise - Research Reports and Documents/README.md`, `logs/research_log.md`, `logs/daily_summary.md`, `logs/phase_log.md`.
5. **Repo maps, status, and Obsidian Vault:** `AGENTS.md`, `docs/AGENTS.md`, `README.md`, `docs/RESEARCH_STATUS.md`, `RE:Memorise - Obsidian Vault/RE:Memorise/Welcome.md`, Vault `ADR-012` / `P00 Completion Gate` notes, and Day 009/Day 010 journals.
6. **Protected code directories:** `src/`, `tests/`, `experiments/` (must remain at `0` `.py` files), plus any environment files (`pyproject.toml`, `uv.lock`, `.venv`).

---

## 10. Final governance status statement

- **Artifact produced:** `docs/reports/RPT-022_scientific_decision_dossier.md` only.
- **Proposed `ADR-013`:** `PROPOSED — NOT YET RATIFIED` (`S1` `APPROVED` direction; `S2` `CONDITIONAL — NOT RATIFIED`; `S4` `APPROVED` directional with exact objective pending clarification; `S3` `DIRECTION APPROVED — DETAILS PENDING`; `E1` `APPROVED` directional with exact basis and `E_dist` spec pending clarification).
- **Historical `ADR-012` & active baseline:** Unchanged. `P01 v1.2.1 — ERRATA RECONCILIATION` (`ADR-012`, `7098eda`) remains the active engineering specification. Historical `P01 v1.2` (`f7966fb`) remains preserved.
- **Proposals:** `ADR-014` (currently `docs/proposals/ADR-013_...`) and `ADR-015` (currently `docs/proposals/ADR-014_...`) remain unaccepted; `ADR-016` (Wave 2) remains deferred.
- **Implementation freeze:** `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`). Zero runtime tests, calibration sweeps, package installs, or confirmatory world (`125-149`) reads were performed.
- **Protected state:** Pre-existing unstaged `+3/-0` edit in `docs/HYPOTHESES.md` remains untouched and excluded from Git operations.
- **Hard stop:** Work stops at this dossier and its read-only audit. Do not draft `P01 v1.2.2`, rename/edit `ADR-014`, or prepare Wave 1 (`ADR-015`) until the project owner separately resolves §6A and ratifies `ADR-013`.
