# Specification — Baseline Families, `E00.1`–`E00.6` Protocols & Evaluation Metrics

> **Work Package:** `P00.6`  
> **Linked Charter Sections:** Part II §6 (*P00 experimental foundations*) & §7 (*Evaluation framework*)  
> **Rule:** Defined prior to implementing any models (`ADR-000`, `ADR-004`).

---

## 1. Mandatory Controlled Baseline Families

Every experimental evaluation (`E00.1`–`E00.6`) must compare candidate native latent-state systems against matched controls from these five baseline families:

| Baseline ID | Family | Mechanism Represented | Purpose of Control |
| :--- | :--- | :--- | :--- |
| **`BL-01`** | **Stateless Feed-Forward / Windowed Model** | Maps current query/input $x_t, q_t$ without cross-session state | Lower bound proving cross-session persistence (`H1`, `H6`). |
| **`BL-02`** | **Recurrent Hidden-State Model** (GRU / Selective SSM-like cell) | Fixed-size recurrent hidden state $h_t$ carried without continual parameter adaptation or multi-timescale consolidation | Tests whether plain sequence recurrence suffices vs. structured continual memory (`H1`, `H3`, `H5`). |
| **`BL-03`** | **External Episodic Memory Model** (Key-Value slot bank / DNC-like store) | Appends explicit observation vectors and retrieves via attention/similarity | Tests memory-efficiency, compositionality, and non-retrieval trade-offs (`RQ-07`, `RQ-08`). |
| **`BL-04`** | **Replay-Based Continual Learner** (Experience Replay / + EWC or CBP) | Retains a bounded buffer of past raw samples $(x, y)$ and interleaves gradient updates | Tests whether replay-free latent updates (`H2`) can approach/match replay under equal memory-byte caps. |
| **`BL-05`** | **Latent-Prediction Baseline** (Non-continual JEPA / PSR predictor) | Predicts target latent representations offline without multi-session continual adaptation | Isolates the benefit of continual memory adaptation on top of latent representation prediction (`H4`, `H6`). |

### Parity & Fairness Controls

- **Parameter Parity:** Candidate model and controls matched within $\le \pm 5\%$ trainable parameters (`P_target = 100,000`, verified integer topologies within `[-0.68%, +0.11%]` in [`p00_baseline_operational_parity_spec.md`](p00_baseline_operational_parity_spec.md) and [`RPT-020`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-020_Day003_Baseline_Operational_Parity_Spec.md)).
- **Memory Byte Parity:** When comparing latent state $(z_t, M_t)$ against replay (`BL-04`) or external KV slots (`BL-03`), total persistent state byte footprint (`sizeof(float32) * state_dims` under unified joint byte accounting, `Charter Part II §7` / `ADR-003` state separation, including ring buffers, `r_{t-1}`, adapted test-time weights, and replay/Fisher buffers across `0.25 / 1 / 4 / 16 KB`) is explicitly matched or plotted as a capacity-efficiency frontier, with exact per-method packing and `<= 1 KB` `BL-04` infeasibility boundaries specified in [`p00_baseline_operational_parity_spec.md`](p00_baseline_operational_parity_spec.md).
- **Data & Seed Parity (`ADR-009` / `ADR-010`):** Identical deterministic synthetic episodes evaluated with `5` pilot seeds (`0–4`: debugging, calibration, protocol validation) and `10` confirmatory seeds (`5–14`: frozen evaluation). *(Alignment note: `10` confirmatory seeds do not automatically establish adequate statistical power; precision and error bounds still depend on sampling units, cross-world variance, and uncertainty estimation.)*

---

## 2. Controlled Experimental Suite (`E00.1` – `E00.6`)

| Exp ID | Title | Primary RQs & Hypotheses | Synthetic Environment Concept (Small, Non-Linguistic) | Pass / Falsification Criterion |
| :--- | :--- | :--- | :--- | :--- |
| **`E00.1`** | **Persistence Across Independent Processing Sessions** | `RQ-01`, `H1`, `H6` | Multi-session relational/fact binding separated by uninformative distractor gaps and explicit session resets of working buffers. | Latent state beats `BL-01` across gaps of $K$ distractor episodes without re-presenting session-1 inputs; falsified if accuracy collapses to `BL-01`. |
| **`E00.2`** | **Incorporation of Sequential Observations** | `RQ-02`, `H2` | Sequential entity-attribute or graph-edge revelations across $T$ isolated steps, queried compositionally at $T+1$. | Incorporates sequential updates strictly better than single-step baselines without replaying $X_{1:T-1}$; falsified if full replay is required. |
| **`E00.3`** | **Retention After Contradictory Information** | `RQ-06`, `RQ-05`, `H5` | Controlled belief-revision stream where fact $A$ is reinforced, fact $B$ is unrelated, and $A \to A'$ contradicts $A$ while $B$ must remain intact. | Revises $A \to A'$ cleanly while retaining unrelated $B$ and signaling elevated prediction surprise/uncertainty on $A'$; falsified if $B$ suffers catastrophic forgetting or $A$ resists update. |
| **`E00.4`** | **Retrieval & Inference from Compressed Representations** | `RQ-04`, `RQ-01`, `H4`, `H6` | Multi-hop relational or incomplete-cue queries over compressed latent state ($H_\psi$ allowed $K_{\text{iter}}$ latent refinement passes, zero intermediate tokens). | Iterative latent refinement ($K_{\text{iter}} > 1$) beats single-pass readout ($K_{\text{iter}} = 1$) and generalizes to unseen compositional pairs; falsified if iterative latent steps yield zero gain. |
| **`E00.5`** | **Continual Learning Under Distribution Changes** | `RQ-05`, `H5` (`H6` Conditional per `ADR-010`) | Long stream ($>500$–$2000$ synthetic tasks/regimes) with abrupt and gradual distribution shifts (inspired by Dohare et al. 2024 slowly-changing regression / shifting relational rules). | Tracks new regime without secular **loss of plasticity** (late-stream adaptation error stays bounded) while minimizing forgetting of invariant structure; direct `H6` evidence requires `ADR-010` preconditions `(a)–(d)` (`obs_mask_f32`, `BL-01`/`BL-05` parity, zero adaptation, isolated `split_tag = "unseen_or_incomplete"`). |
| **`E00.6`** | **Multi-Timescale State Evolution** | `RQ-03`, `H3` | Hierarchical environment mixing fast ephemeral state (session-local), medium episodic bindings, and slow invariant generative rules. | Multi-timescale system beats parameter-matched single-timescale (`BL-02`) on both rapid adaptation and slow rule retention; falsified if no measurable benefit emerges. |

---

## 3. Unbundled Evaluation Metrics Framework (ADR-004)

**Rule:** Never collapse these metrics into a single composite score. Always report per-metric distributions (mean $\pm$ std across $\ge 5$ pilot seeds and $\ge 10$ confirmatory seeds). Full mathematical definitions, null-model behaviors, pilot-vs-confirmatory calibration rules (`ADR-007`), and falsification thresholds are specified in [`p00_metric_operationalization.md`](p00_metric_operationalization.md).

| Metric | Symbol / Operational Definition | Target Capability |
| :--- | :--- | :--- |
| **Average Accuracy** | $A_T = \frac{1}{T}\sum_{i=1}^T a_{T,i}$ (mean performance across all seen sessions/tasks $1\dots T$) | Overall continual utility |
| **Forgetting Measure** | $F_T = \frac{1}{T-1}\sum_{i=1}^{T-1} \max_{t \in \{i\dots T-1\}} (a_{t,i} - a_{T,i})$ | Retention degradation |
| **Retention** | $1 - \text{normalized } F_T$, plus retained accuracy on disjoint uncontradicted facts | Stability |
| **Plasticity** | $a_{t,t}$ trajectory as $t$ increases ($t=1 \dots T_{\max}$) on newly introduced tasks/shifts | Plasticity preservation |
| **Backward Transfer (BWT)** | $\frac{1}{T-1}\sum_{i=1}^{T-1}(a_{T,i} - a_{i,i})$ (positive = later learning helps earlier tasks; negative = forgetting) | Stability / cross-task interference |
| **Forward Transfer (FWT)** | $\frac{1}{T-1}\sum_{i=2}^{T}(a_{i-1,i} - \bar{b}_i)$ (zero-shot / adaptation speedup vs. naive init $\bar{b}_i$) | Generalization & compositionality |
| **State Consistency** | Cosine / CKA / readout stability of invariant state projections under irrelevant distractor steps | Representation stability |
| **Predictive Accuracy** | Task/query accuracy or MSE of $\hat{y}_t = H_\psi(z_t, M_t, q_t)$ on held-out and incomplete queries | Latent inference quality |
| **State Efficiency** | Useful bits / correct queries retained per KB of persistent state $(z_t, M_t)$ | Compression efficiency |
| **Update Efficiency** | FLOPs and CPU wall-clock time per observation update $(F_\theta, G_\phi)$ & per inference query $H_\psi$ | Computational trade-off |
| **Calibration** | Expected Calibration Error (ECE) / Brier score & correlation between state uncertainty/surprise and actual error | Epistemic reliability (`RQ-06`) |
