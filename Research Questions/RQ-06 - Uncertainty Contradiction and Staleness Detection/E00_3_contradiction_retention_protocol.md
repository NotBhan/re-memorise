# `E00.3` Protocol — Retention After Contradictory Information

> **Priority Note:** `E00.3` directly tests whether persistent memory can *adapt and revise beliefs* rather than blindly accumulate or overwrite unrelated knowledge (`RQ-06`, `RQ-05`).

1. **Research Objective:** Measure selective belief revision, collateral forgetting, and calibrated contradiction detection when incoming observations contradict entrenched high-confidence facts.
2. **Hypothesis Mapping:** Tests **`H5`** (Retention–adaptation balance); informs **`RQ-06`**, **`RQ-05`**. *(Per `ADR-010` Option B, `E00.3` does not test `H6`; Phase-2 unseen items $N_{\text{nov}}$ act strictly as non-contradictory negative contrast for $\text{AUROC}_{\text{contra}}$, keeping $N_{\text{nov}}$ symbolic pending owner fixture selection.)*
3. **Synthetic Task Specification:**
   - **Phase 1 (Entrenchment):** Present $N_A=8$ target facts $(e_i, a, v_i^{(1)})$ repeated $K_{\text{rep}} \in \{3, 5\}$ times (low prior uncertainty) alongside $N_B=16$ unrelated facts $(f_j, b, w_j)$ and $N_{\text{nov}}$ unseen novel facts reserved for Phase 2.
   - **Phase 2 (Controlled Perturbation):** Inject: (a) **Contradictions** $(e_i, a, v_i^{(2)})$ with $v_i^{(2)} \neq v_i^{(1)}$; (b) **Confirmations** repeating $(f_j, b, w_j)$; and (c) **Genuine Novelty** $(g_k, c, u_k)$ never seen in Phase 1.
   - **Phase 3 (Probe):** Query revised facts $e_i$ (must return $v_i^{(2)}$), unrelated facts $f_j$ (must still return $w_j$), and novel facts $g_k$.
4. **Data Generation Procedure:** Seeded entity-attribute generator ensuring disjoint entity IDs across groups $A, B, C$ drawn from the shared equiangular `R^24` world codebook and shared attribute pool $\mathcal{A}_w$ (avoiding group-specific `(a, b, c)` attribute leaks flagged in `RPT-015 §2.2`), with randomized Phase-2 stream interleaving (`N_nov` symbolic per `ADR-010` / `RPT-015`).
5. **Training & Evaluation Separation:** Outer transition weights pre-fit on disjoint training worlds (`0–99`); pilot calibration runs on `world_ids 100–124` (`seeds 0–4`) and confirmatory evaluation runs on `world_ids 125–149` (`seeds 5–14`). No gradient access to Phase-3 ground truth during Phase 2.
6. **Baselines:** `BL-02` (Recurrent GRU/SSM), `BL-03` (External KV slot bank — tests naive append vs. stale-slot conflict), `BL-04` (Replay + `EWC` / `A-GEM`).
7. **Negative Controls:**
   - **No-Contradiction Control:** Phase 2 omits contradictions to measure baseline drift on $B$.
   - **Random-Surprise Control:** Replace internal surprise/uncertainty detector with uniform random noise to verify $\text{AUROC}_{\text{contra}}$ exceeds chance.
8. **Random Seeds:** Pilot `seeds 0–4`; confirmatory `seeds 5–14`.
9. **Metrics:** Revised Fact Accuracy ($A \to v^{(2)}$), Uncontradicted Retention ($B \to w_1$), Contradiction Separation $\text{AUROC}_{\text{contra}}$ (Contradiction vs. Confirmation vs. Novelty), Calibration ($\text{ECE}$), Update Efficiency.
10. **Falsification Criteria:** `H5`/`RQ-06` is falsified if: (i) model fails to revise $A \to v^{(2)}$ (over-stability), (ii) revising $A$ degrades unrelated $B$ to `BL-02` unmitigated forgetting levels, or (iii) $\text{AUROC}_{\text{contra}}$ fails to beat random-surprise control.
11. **Reproducibility Requirements:** Exact phase transition logs, per-step surprise/uncertainty traces, seed manifests, and raw JSON outputs.
