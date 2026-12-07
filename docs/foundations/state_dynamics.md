# P00.4 Foundation — State-Space Models & Dynamical State Evolution

> **Work Package:** `P00.4 — Memory and State Evolution`  
> **Primary Links:** [RQ-01](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/README.md) · [RQ-02](../../Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/README.md) · [RQ-06](../../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/README.md)

---

## 1. Recurrent & State-Space Foundations

Classical state-space models map input $x(t)$ through a latent state $h(t) \in \mathbb{R}^N$ to output $y(t)$:
$$h'(t) = \mathbf{A} h(t) + \mathbf{B} x(t), \qquad y(t) = \mathbf{C} h(t)$$
Discretized with step size $\Delta$:
$$h_t = \bar{\mathbf{A}} h_{t-1} + \bar{\mathbf{B}} x_t, \qquad y_t = \mathbf{C} h_t$$

### Selective State-Space Computation (`Mamba`, Gu & Dao, 2023)
- Linear Time-Invariant (LTI) SSMs (such as S4) achieve $O(N)$ sequence scaling via convolutions, yet fail content-based reasoning (e.g., selective copying, induction heads) because $(\mathbf{A}, \mathbf{B}, \mathbf{C}, \Delta)$ do not depend on $x_t$.
- **Mamba (S6)** makes $\Delta(x_t), \mathbf{B}(x_t), \mathbf{C}(x_t)$ input-dependent, enabling selective retention ($\Delta \to 0$ preserves $h_{t-1}$) or flushing ($\Delta$ large overwrites state with $\mathbf{B}x_t$), combined with a hardware-aware parallel scan.
- **Crucial RE:Memorise Distinction (`ADR-003`):** Selective SSMs demonstrate efficient **within-sequence** compressed state evolution with $O(1)$ inference step cost. However, standard Mamba parameters are **frozen after pretraining**; $h_t$ is a transient sequence buffer, *not* a continual lifelong memory that consolidates knowledge across sessions or avoids catastrophic forgetting when weights are updated.

---

## 2. Critical Dynamical Design Questions for RE:Memorise

1. **Deterministic vs. Probabilistic vs. Hybrid Transitions (`P00 Central Problem`):**
   - *Deterministic* ($z_t = F_\theta(z_{t-1}, x_t)$): Low compute and clean gradient paths, but lacks intrinsic uncertainty representation (`RQ-06`) and struggles with multimodal futures.
   - *Probabilistic* ($q(z_t \mid z_{t-1}, x_t)$, state-space filtering / Kalman / variational latent states): Explicitly tracks epistemic covariance/entropy, enabling contradiction and staleness detection, at higher inference cost.
   - *Hybrid* (deterministic state skeleton + stochastic/energy-based latent variable or precision weights): Strong candidate for balancing `RQ-06` uncertainty tracking with `RQ-08` CPU efficiency.
2. **Stability, Collapse, and Divergence Prevention:**
   - Unbounded recurrent updates explode ($\|\bar{\mathbf{A}}\| > 1$) or collapse to zero ($\|\bar{\mathbf{A}}\| < 1$ without input drive).
   - Contractive spectral bounds, residual gating, adaptive decay ($\alpha_t \in (0,1)$), and variance-covariance regularizers (inspired by JEPA/VICReg) must be audited formally in `P01`.
3. **Continuous vs. Event-Triggered Updates:**
   - Updating persistent state $M_t$ on every minor observation causes capacity thrashing and drift; updating only on **predictive surprise** (large $\|x_t - \hat{x}_t\|$ or latent energy spike) or **episode boundaries** offers selective consolidation (`RQ-02`).
