# Paper Audit: *Continual Learning Through Synaptic Intelligence* (`SI`, `Zenke, Poole & Ganguli, ICML 2017`)

- **Citation:** Friedemann Zenke, Ben Poole, Surya Ganguli. *Continual Learning Through Synaptic Intelligence*. International Conference on Machine Learning (`ICML 2017`), `arXiv:1703.04200`.
- **Verified URLs:** [arXiv:1703.04200](https://arxiv.org/abs/1703.04200) · [PDF](https://arxiv.org/pdf/1703.04200)

## 1. Core Contributions & Audited Equations (Eqs. 2–10)
- Replaces offline task-boundary Fisher passes (`EWC`) with an **online path-integral** accumulation of each synapse's contribution to lowering task loss (`Eq. 3`):
  $$\int_{t_{\mu-1}}^{t_\mu} g(\theta(t)) \cdot \theta'(t)\,dt = \sum_k \omega_k^\mu, \qquad \omega_k^\mu = -\int_{t_{\mu-1}}^{t_\mu} \frac{\partial L_\mu}{\partial \theta_k} \theta'_k(t)\,dt$$
- **Cumulative Importance (`Eq. 5`):** Normalizes path credit by squared displacement plus damping $\xi$ to prevent division by zero when $\Delta_k^\nu = \theta_k(t_\nu) - \theta_k(t_{\nu-1}) \to 0$:
  $$\Omega_k^\mu = \sum_{\nu < \mu} \frac{\omega_k^\nu}{(\Delta_k^\nu)^2 + \xi}$$
- **Quadratic Surrogate Loss (`Eq. 4`):** Anchors parameter changes near prior endpoint $\tilde{\theta}_k = \theta_k(t_{\mu-1})$:
  $$\tilde{L}_\mu = L_\mu + c \sum_k \Omega_k^\mu (\tilde{\theta}_k - \theta_k)^2$$
- **Theoretical Hessian Link (`Eqs. 6–10`):** Proves for quadratic objectives that the trajectory correlation matrix recovers the diagonal Hessian even when empirical Fisher evaluated strictly at a local minimum vanishes.

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full PDF`):** Evaluated on Split MNIST (`c=0.1, xi=1e-3`), Permuted MNIST (`2000` ReLUs, `c=0.1, xi=0.1`), and Split CIFAR-10/CIFAR-100 CNNs (`c=0.1`). Importance correlation visualizations (Fig. 5) confirm consolidation decorrelates active layer-2 importance sets across sequential tasks.
- **Author Claims / Framing:** Local per-synapse path integrals approximate curvature online without extra gradient passes.
- **RE:Memorise Relevance (`BL-04`, `E00.5`):**
  - Clean online synaptic stiffness baseline contrasting with replay (`DER++`, `A-GEM`) and unit renewal (`CBP`).
  - **Byte-Accounting Implication:** Requires **four per-parameter carried arrays** during online intervals ($\theta_k$ delta, consolidation anchor $\tilde{\theta}_k$, accumulator $\omega_k$, and importance $\Omega_k$, plus previous-boundary step tracking for $\Delta_k$); scoped identically to `EWC` under `p00_baseline_operational_parity_spec.md` (`16 KB` adapter vs. `1.56 MB` full-backbone reference).
