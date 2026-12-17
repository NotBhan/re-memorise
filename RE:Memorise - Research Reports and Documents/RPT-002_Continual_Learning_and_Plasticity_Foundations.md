# `RPT-002`: Continual Learning, Catastrophic Forgetting, and Loss of Plasticity Foundations

- **Document ID:** `RPT-002`
- **Work Package:** `P00.2`
- **Date:** 2026-12-07
- **Status:** Draft for P00 Review
- **Primary RQs:** `RQ-02`, `RQ-05`, `RQ-06`

---

## 1. Taxonomic Framing of Continual Learning

Synthesizing **Yang, Wang, Wicker, & Dobbie (2026)** (*Neural Networks*, 195:108226, surveying 189 papers 2010–2025) and **Wang et al. (2024)** (*IEEE TPAMI* 46(8):5362–5383), RE:Memorise distinguishes four operational continual learning regimes:
1. **Task-Incremental (TIL):** Explicit task identity given at inference.
2. **Domain-Incremental (DIL):** Fixed inference structure under drifting input distributions.
3. **Class-Incremental (CIL):** Expanding concept/label universe without test-time task IDs.
4. **Task-Free / Online Continual Learning:** Unsegmented observation streams where neither boundaries nor batch epochs exist.

RE:Memorise targets **Online / Multi-Session Continual Learning** (`#4`), where discrete interaction sessions have gaps/resets of transient buffers, yet no explicit task oracle tells the system which past knowledge will be queried next.

---

## 2. Structural & Functional Causes of Catastrophic Forgetting (`[VERIFIED SOURCE]`)

From **Yang et al. (2026)**:
- **Structural Causes:**
  1. *Parameter Overlap:* Shared weights updated on observation $t$ directly perturb pathways needed for $k < t$.
  2. *Representation Drift:* Sequential gradient steps warp intermediate feature manifolds, breaking alignment between older stored features and downstream readouts.
- **Functional Causes:**
  1. *Unbounded Gradient Interference:* Standard loss minimization imposes zero constraint orthogonalizing updates relative to preserved directions.
  2. *Task Discrepancy & Asymmetric Negative Transfer:* Divergent objectives push representations along competing directions.

Traditional mitigations exhibit clear limitations relative to RE:Memorise:
- **Replay (`BL-04`):** Violates `H2` if it requires storing/replaying complete histories; bounded buffers fail on rare early memories or high-dimensional streams.
- **Regularization (`EWC`, Kirkpatrick et al., 2017):** Penalizing deviations via diagonal Fisher matrix $F_i$ slows forgetting, yet accumulating quadratic penalties progressively freezes capacity.
- **Parameter Isolation:** Avoids interference only via structural growth or explicit routing, struggling when knowledge must *compose* across experiences (`Property 4`).

---

## 3. Loss of Plasticity: The Second Half of the Dilemma (`[VERIFIED SOURCE]`)

**Dohare et al. (*Nature*, 2024)** proved empirically that conventional deep networks trained via backpropagation steadily lose their ability to adapt to new tasks over extended streams:
- On Continual ImageNet binary classification sequences, performance declined from ~89% early to ~77% by task 2000 (equivalent to a shallow linear model).
- On class-incremental CIFAR-100, units became inactive (<1% activation rate; "dead units" climbing dramatically under standard SGD/backprop).
- **Crucial Optimizer Warning:** Popular stationary-training tricks like **Adam** and **Dropout** frequently *accelerate* plasticity loss in continual non-stationary regimes.
- **Mitigations Tested by Dohare et al.:** $L^2$ regularization, Shrink-and-Perturb, and **Continual Backpropagation (CBP)**, which monitors unit age $a_l > m$ and utility $u_l$, continually reinitializing a small fraction $\rho$ of lowest-utility units.

---

## 4. The Retention–Plasticity Tension for RE:Memorise (`[INTERPRETATION]`)

> **Core Scientific Insight (`GAP-04`):** Protecting stability (e.g., EWC) induces rigidity/plasticity loss; restoring plasticity via random unit reinitialization (CBP) risks erasing specialized pathways holding older episodic/semantic memories if applied indiscriminately.

Therefore, `RQ-05` (`H5`) cannot be addressed by looking at forgetting *or* plasticity alone. Our experimental suite explicitly couples:
- **`E00.5` (Distribution Shift):** Measures both **Plasticity Trajectory** (late-stream adaptation speed) and **Forgetting Measure / BWT** simultaneously.
- **`E00.3` (Contradiction):** Distinguishes *intentional revision* of invalidated facts from *collateral forgetting* of uncontradicted facts.
