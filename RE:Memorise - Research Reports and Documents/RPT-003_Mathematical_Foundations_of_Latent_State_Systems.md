# `RPT-003`: Mathematical Foundations of Continual Latent-State Systems

- **Document ID:** `RPT-003`
- **Work Package:** `P00.3`
- **Date:** 2026-12-07
- **Status:** Draft for P00 Review
- **Primary RQs:** `RQ-01`, `RQ-04`, `RQ-06`
- **Linked File:** [`docs/foundations/latent_representations.md`](../docs/foundations/latent_representations.md) · [`research/mathematical_models/formal_definitions.md`](../research/mathematical_models/formal_definitions.md) · [`docs/specifications/p00_metric_operationalization.md`](../docs/specifications/p00_metric_operationalization.md)

---

## 1. Architecture-Agnostic State-Space Formulation

Let an intelligent system interact with a sequence of observations over discrete time $t \in \mathbb{N}$:
$$X_{1:t} = (x_1, x_2, \ldots, x_t), \qquad x_t \in \mathcal{X}$$
Organized into interaction sessions $\mathcal{S}_1, \mathcal{S}_2, \ldots$ separated by session boundaries where ephemeral inputs are cleared.

The system maintains:
1. **Active Latent State:** $z_t \in \mathcal{Z}$ (working dynamical configuration)
2. **Persistent Memory Collection:** $M_t = \{m_t^{(1)}, m_t^{(2)}, \ldots, m_t^{(k)}\} \in \mathcal{M}$ (potentially stratified across $k \ge 1$ timescales or structural partitions)

Governed by three abstract, non-prescriptive operators:
$$\begin{aligned}
z_t &= F_\theta(z_{t-1}, x_t, M_{t-1}) && \text{(State Evolution)} \\
M_t &= G_\phi(M_{t-1}, z_t, x_t) && \text{(Memory Evolution)} \\
\hat{y}_t &= H_\psi(z_t, M_t, q_t) && \text{(Latent Inference under Query } q_t \in \mathcal{Q}\text{)}
\end{aligned}$$

When inference is **iterative** (`H4`), $H_\psi$ executes $R \ge 1$ internal latent refinement steps starting from $u^{(0)} = \text{init}(z_t, q_t)$:
$$u^{(r+1)} = \mathcal{T}_\psi(u^{(r)}, M_t, q_t), \qquad r = 0, \ldots, R-1, \qquad \hat{y}_t = \text{Readout}(u^{(R)})$$
Crucially, intermediate states $u^{(1)}, \ldots, u^{(R-1)}$ remain strictly inside latent space $\mathcal{Z}$ without emission or decoding into discrete intermediate tokens.

---

## 2. Formalization of the Five Core Properties

### Property 1: Persistence
Given session $\mathcal{S}_1$ exposing information $I_1$, followed by an uninformative gap or orthogonal session $\mathcal{S}_2$ of length $\Delta$, let $\mathcal{Q}_1$ be a probe family testing $I_1$. The state pair $(z, M)$ exhibits $\epsilon$-persistence across horizon $\Delta$ iff:
$$\mathbb{E}_{q \in \mathcal{Q}_1}\!\left[\mathcal{L}\big(H_\psi(z_{t_2}, M_{t_2}, q),\, y^*(q)\big)\right] \le \mathbb{E}_{q \in \mathcal{Q}_1}\!\left[\mathcal{L}\big(H_\psi(z_{\text{reset}}, M_{\text{init}}, q),\, y^*(q)\big)\right] - \delta_{\text{persist}}$$
with $\delta_{\text{persist}} > 0$ statistically significant against matched stateless controls (`BL-01`).

### Property 2: Plasticity
Let $\mathcal{D}_t$ be a newly introduced distribution or relation at stream index $t$. Instantaneous adaptation error $e_{\text{adapt}}(t) = \mathbb{E}_{(x,q,y)\sim \mathcal{D}_t}[\mathcal{L}(H_\psi(F_\theta(z, x, M), G_\phi(M, z, x), q), y)]$ satisfies **sustained plasticity** iff $\limsup_{t \to \infty} e_{\text{adapt}}(t) \le e_{\text{bound}} \ll e_{\text{chance}}$, avoiding secular collapse as seen in Dohare et al. (2024).

### Property 3: Stability (Retention)
Under $K$ subsequent non-contradictory updates $X_{t+1:t+K}$ drawn from disjoint tasks/facts, retention drift on previously acquired non-contradicted query distribution $\mathcal{Q}_{\text{old}}$ is bounded:
$$\text{Forgetting}(t, K) = \max_{\tau \le t} a_{\tau, \text{old}} - a_{t+K, \text{old}} \le \delta_{\text{forget}}$$

### Property 4: Compositionality
Suppose fact/relation $r_1$ is observed exclusively in session $\mathcal{S}_a$ and fact/relation $r_2$ exclusively in session $\mathcal{S}_b$ ($a \neq b$, never co-occurring in a shared observation window). For compositional query $q = r_1 \bowtie r_2$, $(z, M)$ exhibits cross-session compositionality iff $H_\psi(z_t, M_t, q)$ exceeds both isolated-session accuracy and random/heuristic baselines without replaying $\mathcal{S}_a$ during $\mathcal{S}_b$.

### Property 5: Predictive Sufficiency
Inspired by **Littman, Sutton, & Singh (2001, PSRs)** and **LeCun (2022, JEPA)**, $(z_t, M_t)$ need not invertibly reconstruct $X_{1:t}$. Let $R^*(X_{1:t}, \mathcal{Q}_{\ge t})$ be the Bayes-optimal expected risk given full history access. $(z_t, M_t)$ is $\epsilon$-predictively sufficient with compression ratio $\kappa$ iff:
$$\mathbb{E}_{q \in \mathcal{Q}_{\ge t}}\!\left[\mathcal{L}\big(H_\psi(z_t, M_t, q),\, y^*(q)\big)\right] - R^*(X_{1:t}, \mathcal{Q}_{\ge t}) \le \epsilon_{\text{suff}}, \qquad \text{with } \text{bits}(z_t, M_t) \le \kappa \cdot \text{bits}(X_{1:t}),\ \kappa \ll 1$$

---

## 3. Uncertainty, Surprise & Contradiction Formalization (`RQ-06`)

Let predictive latent expectation prior to observing $x_t$ be $\hat{s}_t = \text{Pred}_\psi(z_{t-1}, M_{t-1}, c_t)$, and the encoded observation be $s_t = \text{Enc}(x_t)$ (following JEPA latent discrepancy). Define:
- **Latent Predictive Surprise:** $\varsigma_t = D(s_t, \hat{s}_t)$ (or gradient magnitude $\|\nabla_M \ell(M_{t-1}; x_t)\|$ as in Titans).
- **Epistemic Uncertainty ($U_t(q)$):** Either predictive variance across probabilistic latent ensemble/covariance $\text{Var}[H_\psi(z_t, M_t, q)]$ or energy flatness around attractor $u^{(R)}$.
- **Contradiction vs. Novelty Distinction (`RQ-06`):**
  - *Novelty:* High $\varsigma_t$ on a query region $q$ where prior uncertainty $U_{t-1}(q)$ was **high** (no confident prior commitment).
  - *Contradiction:* High $\varsigma_t$ on a query region $q$ where prior uncertainty $U_{t-1}(q)$ was **low** (high-confidence prior expectation violated).
  *Note:* This operational distinction is an explicit `[HYPOTHESIS]` proposed for experimental evaluation in `E00.3`.

---

## 4. Six Mandatory Conceptual Boundaries

| Term | Formal Role in $(F_\theta, G_\phi, H_\psi)$ | Critical Boundary |
| :--- | :--- | :--- |
| **Persistent State** | $(z_t, M_t)$ retained between $\mathcal{S}_i$ and $\mathcal{S}_{i+1}$ | Passive persistence $\neq$ continual adaptation. |
| **Continual Parameter Adaptation** | Online modification of weights inside $G_\phi$ / $\mathcal{M}_t$ | Test-time plasticity $\neq$ stable multi-session consolidation. |
| **Episodic Memory** | Specific event-bound traces $m^{\text{epi}}_t$ | Preserves specificity, risks capacity bloat or stale lookup. |
| **Semantic Memory** | Slow generalized invariant structure $m^{\text{sem}}_t$ | Preserves cross-episode rules, risks rigidity if unrevised. |
| **Latent-State Inference** | Iterative evolution inside $H_\psi(z_t, M_t, q_t)$ | Independent of intermediate autoregressive token chains (`H4`). |
| **Predictive State Representation** | Sufficient statistics predicting future query outcomes | Replaces lossless historical reconstruction (`Property 5`). |
