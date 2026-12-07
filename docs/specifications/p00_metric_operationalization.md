# Specification — Metric Operationalization & Calibration Protocol (`Workstream B`)

> **Governance Rule (`ADR-007`):** Thresholds ($\delta_{\text{persist}}$, $\epsilon_{\text{suff}}$, and falsification bounds) must **never** be chosen arbitrarily or tuned against final confirmatory evaluation runs. Every threshold is derived from a pre-registered **Pilot Calibration Split** (`seeds 0–4`, small pilot fixtures) and evaluated untouched on an **Independent Confirmatory Split** (`seeds 5–14`, frozen confirmatory fixtures).

---

## 1. Pilot-to-Confirmatory Calibration Protocol

1. **Null & Baseline Distribution Estimation (Pilot Seeds `0–4`):**
   Run `BL-01` (Stateless), `BL-02` (Recurrent), `BL-04` (Replay Oracle), and random-chance null models on the pilot split to measure:
   - Null mean $\hat{\mu}_{\text{null}}$ and standard deviation $\hat{\sigma}_{\text{null}}$
   - Oracle / upper-bound mean $\hat{\mu}_{\text{oracle}}$ and variance $\hat{\sigma}_{\text{oracle}}$
2. **Minimum Practically Meaningful Effect (MPME):**
   Defined relative to the span $(\hat{\mu}_{\text{oracle}} - \hat{\mu}_{\text{null}})$ and noise floor $\hat{\sigma}_{\text{null}}$:
   $$\text{Threshold} = \max\!\Big(k_{\alpha}\,\frac{\hat{\sigma}_{\text{null}}}{\sqrt{N_{\text{seeds}}}},\; \gamma_{\text{MPME}}\cdot(\hat{\mu}_{\text{oracle}} - \hat{\mu}_{\text{null}})\Big)$$
   where $k_\alpha$ sets statistical separation from null noise (e.g., $k_\alpha = 3.0$ for $>99\%$ one-sided separation) and $\gamma_{\text{MPME}} \in (0, 1)$ specifies the minimum fraction of the null-to-oracle range considered scientifically meaningful prior to seeing confirmatory runs.
3. **Confirmatory Freeze:** Once computed from pilot data, the exact numeric threshold is locked in `experiments/results/pilot_calibration_manifest.json` before confirmatory seeds (`5–14`) are executed.

---

## 2. Operationalized Metric Specifications

### 2.1 Persistence Margin ($\delta_{\text{persist}}$)
- **Mathematical Definition:** Across a session boundary followed by $G$ distractor steps, let $a_{\text{model}}(G)$ be probe accuracy on session-1 queries $\mathcal{Q}_1$ and $a_{\text{BL01}}(G)$ be the matched stateless control accuracy.
  $$\Delta_{\text{persist}}(G) = a_{\text{model}}(G) - a_{\text{BL01}}(G)$$
  $\delta_{\text{persist}}$ is the minimum acceptable positive margin above stateless performance (or equivalently, maximum acceptable degradation relative to $G=0$ persistence).
- **Measurement Procedure:** Train/expose system on $\mathcal{S}_1$, clear all transient input buffers, run $G \in \{0, 5, 20, 50\}$ distractor episodes, evaluate $\mathcal{Q}_1$ without re-presenting $\mathcal{S}_1$.
- **Baseline & Null Behavior:** `BL-01` yields uniform chance ($1/|\mathcal{Y}|$); `BL-02` decays exponentially toward chance as $G$ grows if capacity saturates.
- **Calibration & Threshold Rationale:** Pilot seeds `0–4` measure $\hat{\sigma}_{\text{BL01}}$ and $G=0$ ceiling. $\delta_{\text{persist}}$ requires $\Delta_{\text{persist}}(G) > \max(3\hat{\sigma}_{\text{BL01}}/\sqrt{N}, \text{MPME})$ at $G \ge 20$.
- **Falsification Condition (`H1`):** Fails if $\Delta_{\text{persist}}(G) \le \delta_{\text{persist}}$ (statistically indistinguishable from `BL-01` or below MPME).

### 2.2 Information-Sufficiency Error Bound ($\epsilon_{\text{suff}}$)
- **Mathematical Definition:** Let $R^*(X_{1:t}, \mathcal{Q}_{\ge t})$ be the empirical risk of an unconstrained full-history replay oracle (`BL-04 Oracle`) and $R(z_t, M_t, \mathcal{Q}_{\ge t})$ be the compressed latent-state risk under strict byte cap $\text{bits}(z_t, M_t) \le \kappa \cdot \text{bits}(X_{1:t})$ ($\kappa \ll 1$).
  $$\Delta_{\text{suff}} = R(z_t, M_t, \mathcal{Q}_{\ge t}) - R^*(X_{1:t}, \mathcal{Q}_{\ge t})$$
- **Measurement Procedure:** Evaluate both compressed state model and `BL-04 Oracle` on held-out predictive queries $\mathcal{Q}_{\ge t}$ under matched parameter counts.
- **Baseline & Null Behavior:** `BL-01` establishes upper-bound failure risk $R_{\text{null}}$; `BL-04 Oracle` establishes lower-bound risk $R^*$.
- **Calibration & Threshold Rationale:** $\epsilon_{\text{suff}}$ is calibrated on pilot data as a pre-registered fraction of the $(R_{\text{null}} - R^*)$ risk gap (plus oracle seed variance $\hat{\sigma}_{\text{oracle}}$), ensuring the compressed state retains most of the predictive signal.
- **Falsification Condition (`GAP-05`, `H4`):** Fails if $\Delta_{\text{suff}} > \epsilon_{\text{suff}}$ whenever $\kappa < 1$, indicating lossless raw history is still required.

### 2.3 State Consistency ($C_{\text{state}}$)
- **Mathematical Definition:** Given an invariant fact probe $q_{\text{inv}}$ and irrelevant distractor sequence $X_{\text{dist}}$ of length $G$, let $\phi_t(q_{\text{inv}})$ be the internal readout representation prior to $H_\psi$'s final projection.
  $$C_{\text{state}}(G) = \frac{1}{|\mathcal{Q}_{\text{inv}}|}\sum_{q \in \mathcal{Q}_{\text{inv}}} \frac{\langle \phi_0(q), \phi_G(q) \rangle}{\|\phi_0(q)\|_2 \, \|\phi_G(q)\|_2}$$
- **Measurement Procedure:** Record latent representations immediately after encoding $\mathcal{S}_1$ ($\phi_0$) and after $G$ distractor updates ($\phi_G$), holding query $q$ fixed.
- **Baseline & Null Behavior:** Random-walk drift yields $C_{\text{state}} \to 0$ (or isotropic collapse yields $C_{\text{state}} \to 1$ identically across *all* distinct queries, which is why $C_{\text{state}}$ must be paired with inter-query variance!).
- **Calibration & Threshold Rationale:** Calibrated against intra-class vs. inter-query cosine margin on pilot seeds (`C_state(inv) - C_state(random_pair)` > MPME) so trivial representation collapse cannot pass.
- **Falsification Condition:** Fails if representation drift collapses invariant alignment to random-pair levels or collapses all queries to a constant vector.

### 2.4 Retention ($R_T$)
- **Mathematical Definition:** Following standard continual learning (`Yang et al., 2026`):
  $$F_T = \frac{1}{T-1}\sum_{i=1}^{T-1}\max_{t \in \{i\dots T-1\}}(a_{t,i} - a_{T,i}), \qquad R_T = 1 - \frac{F_T}{\max(a_{\text{peak}}, \epsilon_0)}$$
  paired with uncontradicted collateral retention $a_{\text{uncontradicted}}$ in `E00.3`.
- **Measurement Procedure:** Evaluate accuracy on all prior non-contradicted tasks/facts after every new task/session $t = 1 \dots T$.
- **Baseline & Null Behavior:** Naive sequential SGD (`BL-02`) exhibits rising $F_T$; `EWC` / `A-GEM` establish classical regularization/projection retention curves.
- **Calibration & Threshold Rationale:** Pilot streams measure baseline forgetting $F_T^{\text{SGD}}$ and replay-oracle forgetting $F_T^{\text{replay}}$; MPME requires statistically significant reduction in $F_T$ relative to unmitigated `BL-02`.
- **Falsification Condition (`H5`):** Fails if $F_T$ is indistinguishable from naive unmitigated `BL-02` or if $R_T$ gains only occur by freezing adaptation.

### 2.5 Plasticity ($P_T$)
- **Mathematical Definition:** Following `Dohare et al. (Nature, 2024)`, track instantaneous adaptation accuracy $a_{t,t}$ on newly introduced tasks/shifts across stream index $t \in \{1 \dots T_{\max}\}$ ($T_{\max} \ge 500$):
  $$P_{\text{late}} = \frac{1}{W}\sum_{t=T_{\max}-W+1}^{T_{\max}} a_{t,t}, \qquad \Delta_{\text{plast}} = P_{\text{late}} - P_{\text{early}}$$
  alongside dead-unit fraction (units active $<1\%$ of steps) and effective feature rank.
- **Measurement Procedure:** Run long non-stationary stream (`E00.5`), measuring accuracy on each new shift immediately after its adaptation window.
- **Baseline & Null Behavior:** Standard backprop/Adam exhibits negative $\Delta_{\text{plast}}$ (secular degradation toward shallow/chance accuracy); `CBP` maintains $\Delta_{\text{plast}} \approx 0$.
- **Calibration & Threshold Rationale:** Pilot horizon determines early-stream variance $\hat{\sigma}_{\text{early}}$; $\Delta_{\text{plast}}$ must stay within $\pm k_\alpha \hat{\sigma}_{\text{early}}$ without collapsing toward chance.
- **Falsification Condition (`H5`):** Fails if $\Delta_{\text{plast}}$ shows statistically significant secular decline across late shifts.

### 2.6 Predictive Sufficiency ($S_{\text{pred}}$)
- **Mathematical Definition:** Held-out accuracy / negative MSE on unseen compositional queries (`E00.4`) and incomplete cues (`H6`), normalized against `BL-01` (floor) and `BL-04 Oracle` (ceiling) at fixed compression ratio $\kappa$.
- **Measurement Procedure:** Present disjoint facts across sessions $\mathcal{S}_1, \mathcal{S}_2$, compress into $(z_t, M_t)$, and evaluate unseen multi-hop queries without raw history access.
- **Baseline & Null Behavior:** Single-pass readout ($K_{\text{iter}}=1$) and `BL-05` (non-continual latent predictor) establish non-iterative and non-continual baselines.
- **Calibration & Threshold Rationale:** Pilot seeds determine variance of $K_{\text{iter}}=1$ vs. $K_{\text{iter}}>1$ and `BL-05`; requires outperforming `BL-01`, `BL-05`, and $K_{\text{iter}}=1$ beyond pilot MPME.
- **Falsification Condition (`H4`, `H6`):** Fails if latent prediction under compression fails to beat `BL-05` or requires intermediate token generation.

### 2.7 Uncertainty & Contradiction Calibration ($U_t$, $\text{ECE}$, $\text{AUROC}_{\text{contra}}$)
- **Mathematical Definition:**
  - Expected Calibration Error ($\text{ECE}$) over confidence bins $B_m$: $\text{ECE} = \sum_m \frac{|B_m|}{N}|\text{acc}(B_m) - \text{conf}(B_m)|$.
  - Contradiction separation ($\text{AUROC}_{\text{contra}}$): ROC area separating contradiction observations ($A = v_2$ after entrenched $A = v_1$) from benign confirmations ($B = w_1$) using internal surprise $\varsigma_t$ and prior uncertainty $U_{t-1}$.
- **Measurement Procedure:** Record confidence/uncertainty and surprise scalars at every observation step in `E00.3` and `E00.5`.
- **Baseline & Null Behavior:** Uncalibrated deterministic point models yield $\text{AUROC}_{\text{contra}} \approx 0.5$ or elevated $\text{ECE}$ on distribution shifts.
- **Calibration & Threshold Rationale:** Pilot runs establish baseline $\text{ECE}$ and chance $\text{AUROC}=0.5 \pm \hat{\sigma}$; target requires $\text{AUROC}_{\text{contra}}$ statistically above $0.5$ + MPME and lower $\text{ECE}$ than uncalibrated `BL-02`.
- **Falsification Condition (`RQ-06`):** Fails if internal uncertainty/surprise cannot separate contradiction from confirmation better than chance.

### 2.8 State Update Efficiency ($\eta_{\text{upd}}$)
- **Mathematical Definition:** Compute and memory cost per observation update $(F_\theta, G_\phi)$:
  $$\eta_{\text{upd}} = \big(\text{FLOPs}_{\text{update}},\; t_{\text{CPU\_ms}},\; \text{bytes}_{\text{state}}\big)$$
  reported as an unbundled 3-tuple (`ADR-004`), paired with accuracy-per-KB (`State Efficiency`) and accuracy-per-kFLOP.
- **Measurement Procedure:** Profile exact arithmetic operation counts and single-thread/fixed-thread CPU wall-clock milliseconds on `AMD Ryzen 7 5800H` across sequence lengths $T$.
- **Baseline & Null Behavior:** Prompt/replay re-encoding (`BL-04`) scales $O(T)$–$O(T^2)$ per step; fixed-state recurrent updates scale $O(1)$ per step.
- **Calibration & Threshold Rationale:** Pilot profiling measures CPU timing noise variance across 100 warmup-excluded steps; scaling slopes are compared via log-log regression over $T$.
- **Falsification Condition (`H2`, `RQ-08`):** Fails if update cost scales super-linearly with history length $T$ (indicating hidden full-history replay).


---

## 3. Proposed Pre-Registered Calibration Rules (`Pending Owner Freeze Sign-Off`)

Under `ADR-007`, exact numeric thresholds are **not** hard-coded prior to running pilot seeds (`0–4`) on `P01` synthetic worlds. Instead, the following **deterministic calibration rules** (statistical separation factor $k_\alpha$ and Minimum Practically Meaningful Effect fraction $\gamma_{\text{MPME}}$) are proposed for owner freeze review prior to `P01`:

| Experiment | Target Bound | Proposed Formula (Computed on Pilot `seeds 0–4`, Frozen Before Confirmatory `seeds 5–14`) | Confirmatory Pass Criterion |
| :--- | :--- | :--- | :--- |
| **`E00.1`** | $\delta_{\text{persist}}$ | $\delta_{\text{persist}} = \max\!\big(3.0 \cdot \hat{\sigma}_{\text{BL01}}/\sqrt{N},\; 0.25 \cdot (\hat{\mu}_{\text{oracle}} - \hat{\mu}_{\text{BL01}})\big)$ | $\Delta_{\text{persist}}(G \ge 20) > \delta_{\text{persist}}$ and beats state-scramble control ($p < 0.01$) |
| **`E00.2`** | Replay-Free Margin | $\delta_{\text{bridge}} = \max\!\big(3.0 \cdot \hat{\sigma}_{\text{frozen}}/\sqrt{N},\; 0.20 \cdot (\hat{\mu}_{\text{BL04\_oracle}} - \hat{\mu}_{\text{frozen}})\big)$ | Early-late bridge accuracy exceeds frozen-update control by $> \delta_{\text{bridge}}$ with $O(1)$ update slope |
| **`E00.3`** | Contradiction & Revision | $\gamma_{\text{MPME}} = 0.25$ on revised-fact accuracy above chance; $\text{AUROC}_{\text{contra}} > \max(0.5 + 3.0\hat{\sigma}_{\text{rand}}, 0.65)$ | Revises $A \to v^{(2)}$, retains unrelated $B$ within pilot no-contradiction drift, $\text{AUROC}_{\text{contra}}$ passes |
| **`E00.4`** | $\epsilon_{\text{suff}}$ | $\epsilon_{\text{suff}} = \min\!\big(0.25 \cdot (\hat{\mu}_{\text{BL04\_oracle}} - \hat{\mu}_{\text{BL01}}) + 2.0\hat{\sigma}_{\text{oracle}},\; \text{pilot } K=1 \text{ gap}\big)$ | $\Delta_{\text{suff}} \le \epsilon_{\text{suff}}$ at $\kappa < 0.25$ and $K_{\text{iter}}>1$ beats width-matched $K_{\text{iter}}=1$ |
| **`E00.5`** | Plasticity & Retention | $\Delta_{\text{plast}}$ remains within $\pm 3.0\hat{\sigma}_{\text{early}}$ of pilot early tasks; $F_T < F_T^{\text{BL02}} - \text{MPME}$ | Avoids both `BL-02`/`EWC` late plasticity collapse and `CBP`/reset forgetting collapse |
| **`E00.6`** | Multi-Timescale Gain | $\delta_{\text{CMS}} = \max\!\big(3.0 \cdot \hat{\sigma}_{\text{rate\_eq}}/\sqrt{N},\; 0.15 \cdot (\hat{\mu}_{\text{bayes\_opt}} - \hat{\mu}_{\text{single}})\big)$ | Joint 3-band accuracy exceeds Rate-Equalized Control & best single-rate `BL-02` by $> \delta_{\text{CMS}}$ |
