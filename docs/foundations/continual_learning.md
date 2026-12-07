# P00.2 Foundation — Continual Learning & Loss of Plasticity

> **Work Package:** `P00.2 — Continual Learning Foundations`  
> **Primary Links:** [RQ-02](../../Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/README.md) · [RQ-05](../../Research%20Questions/RQ-05%20-%20Stability-Plasticity%20and%20Knowledge%20Preservation/README.md) · [H5](../HYPOTHESES.md) · [GAP-04](../RESEARCH_GAPS.md)

---

## 1. Learning Regimes & Taxonomic Boundaries

Following **Yang, Wang, Wicker, & Dobbie (2026)** (*Neural Networks*, 195:108226, systematic review of 189 peer-reviewed CL studies 2010–2025) and **Wang et al. (2024, IEEE TPAMI)**, continual learning settings must be clearly distinguished rather than lumped together:

1. **Task-Incremental Learning (TIL):** Sequential tasks with explicit task identifiers available at inference.
2. **Domain-Incremental Learning (DIL):** Input distribution shifts over time while the output/inference structure remains constant.
3. **Class-Incremental Learning (CIL):** New semantic categories/concepts arrive sequentially, evaluated without task IDs at test time.
4. **Online / Task-Free Continual Learning:** Non-stationary data stream without clean task boundaries or offline epoch passes — the primary natural regime for RE:Memorise.

---

## 2. The Two Failure Modes of Continual Neural Systems

RE:Memorise treats **catastrophic forgetting** and **loss of plasticity** as dual, interacting failure modes of the stability-plasticity dilemma:

### A. Catastrophic Forgetting (Stability Failure)
Identified structurally and functionally in **Yang et al. (2026)**:
- **Structural causes:** Parameter overlap (shared weights overwritten by new task gradients) and **representation drift** (internal feature geometry shifts so previously separated regions collide or lose readout alignment).
- **Functional causes:** Unbounded gradient updates orthogonal or antagonistic to previous optimal manifolds, aggravated by task discrepancy and asymmetric negative transfer.
- **Classical mitigations:**
  - *Regularization* (e.g., **EWC**, Kirkpatrick et al. 2017: $\mathcal{L}(\theta) = \mathcal{L}_B(\theta) + \sum_i \frac{\lambda}{2} F_i (\theta_i - \theta_{A,i}^*)^2$) — anchors sensitive parameters via diagonal Fisher information, but risks excessive rigidity as tasks accumulate.
  - *Experience Replay / Rehearsal* — stores or generates past observations; effective empirically, yet conflicts directly with **H2** (incorporation without full historical replay) and carries O($T$) storage scaling if unconstrained.
  - *Parameter Isolation / Dynamic Expansion* — allocates disjoint modules; avoids interference at the cost of unbounded growth or task-routing difficulty.

### B. Loss of Plasticity (Adaptation Failure)
Established rigorously by **Dohare, Hernandez-Garcia, Lan, Rahman, Mahmood, & Sutton (Nature, 2024)**:
- **Empirical Finding:** Standard deep networks trained continually via backpropagation gradually lose their ability to learn new tasks — e.g., on Continual ImageNet binary tasks, performance degraded from ~89% early to ~77% by task 2000 (comparable to a shallow/linear network), accompanied by widespread unit inactivation ("dead units"), weight-magnitude growth, and rank collapse.
- **Implication for RE:Memorise:** Merely maintaining a persistent state or freezing weights against forgetting **does not guarantee continual adaptability**. Optimizers like Adam and regularizers like Dropout can even *exacerbate* plasticity loss under non-stationary streams, whereas $L^2$ regularization, Shrink-and-Perturb, and **Continual Backpropagation** (selectively reinitializing low-utility mature units) restore plasticity.
- **Unresolved Tension (`RQ-05` / `GAP-04`):** Continual backpropagation reinitializes units to restore *future* learning plasticity, potentially discarding specialized state needed for *past* retention. RE:Memorise must investigate architectures where **plasticity renewal** and **retained knowledge** coexist across decoupled or multi-timescale mechanisms.

---

## 3. Core Metrics Adopted by RE:Memorise
Consistent with **ADR-004** (no composite score), continual learning evaluations track:
- **Average Accuracy ($A_T$)** across all seen tasks/sessions up to step $T$
- **Forgetting Measure ($F_T$)** — maximum prior performance minus current performance on past tasks
- **Backward Transfer ($\text{BWT}$)** — impact of learning new experience $t$ on prior tasks $k < t$
- **Forward Transfer ($\text{FWT}$)** — zero-shot or accelerated benefit of accumulated state on new tasks $k > t$
- **Plasticity Trajectory** — accuracy on newly introduced tasks as stream index $t \to \infty$, distinguishing initial competence from late-stream rigidity
