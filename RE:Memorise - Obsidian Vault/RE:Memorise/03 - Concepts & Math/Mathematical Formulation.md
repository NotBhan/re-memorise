---
title: Mathematical Formulation
tags:
  - concept
  - math
  - phase/p00
---

# Architecture-Agnostic Mathematical Formulation

## Observations & States
- Observation stream: $X_{1:t} = (x_1, x_2, \ldots, x_t)$
- Internal latent state: $z_t \in \mathcal{Z}$
- Persistent memory states: $M_t = \{m_t^{(1)}, m_t^{(2)}, \ldots, m_t^{(k)}\}$

## Core Operators
$$\begin{aligned}
z_t &= F_\theta(z_{t-1}, x_t, M_{t-1}) && \text{(State Evolution)} \\
M_t &= G_\phi(M_{t-1}, z_t, x_t) && \text{(Memory Evolution)} \\
\hat{y}_t &= H_\psi(z_t, M_t, q_t) && \text{(Latent Inference)}
\end{aligned}$$

For iterative latent inference ([[H4 Non-Autoregressive Latent Inference]]):
$$u^{(0)} = \text{init}(z_t, q_t), \quad u^{(r+1)} = \mathcal{T}_\psi(u^{(r)}, M_t, q_t), \quad \hat{y}_t = \text{Readout}(u^{(R)})$$

## Five Required Formal Properties
1. **Persistence** across session boundaries ([[RQ-01 Persistent Latent State]])
2. **Plasticity** to incorporate genuinely new info ([[RQ-02 Experience Incorporation]], [[RQ-05 Stability-Plasticity Balance]])
3. **Stability** against uncontradicted drift ([[RQ-05 Stability-Plasticity Balance]])
4. **Compositionality** across independent episodes ([[RQ-04 Direct Latent Inference]])
5. **Predictive Sufficiency** ([[Predictive Sufficiency vs Reconstruction]])
