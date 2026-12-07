# `RQ-02` Child Note — Update Dynamics and Triggering Mechanisms

| Update Regime | Mechanism | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Continuous Recurrent Step** | $z_t = F_\theta(z_{t-1}, x_t)$ at every step | Differentiable via BPTT; captures fine trajectories | Capacity thrashing on noisy/uninformative steps |
| **Selective Input Gating** | Input-dependent $\Delta(x_t)$ (`Mamba`) | Filters noise; preserves state when $\Delta \to 0$ | Relies on offline frozen projection weights |
| **Surprise-Driven Test-Time GD** | $M_t = (1-\alpha_t)M_{t-1} + S_t$, $S_t = \eta_t S_{t-1} - \theta_t \nabla \ell$ (`Titans`) | Focuses writes on unexpected inputs; momentum captures context flow | Requires inner-loop loss $\ell$ definition and decay tuning |
| **Event-Triggered Consolidation** | Fast state $z_t$ continuous; slow $M_t$ updated only on boundary or surprise threshold | Protects slow knowledge from frequent drift | Hard thresholding creates non-differentiable triggers |
