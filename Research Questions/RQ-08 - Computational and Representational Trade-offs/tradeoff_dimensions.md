# `RQ-08` Child Note — Quantified Trade-off Dimensions (`ADR-004`)

Every `P01+` evaluation records unbundled computational and representational trade-offs:

1. **State Efficiency (`bits / KB`):** Predictive accuracy per kilobyte of persistent state $(z_t, M_t)$ vs. KV cache / replay buffer (`BL-03`, `BL-04`).
2. **Update Efficiency:** Forward/backward FLOPs and CPU milliseconds required by $(F_\theta, G_\phi)$ to incorporate one new observation vs. re-encoding context windows.
3. **Inference Compute:** FLOPs and CPU latency of $K_{\text{iter}}$ latent refinement steps ($H_\psi$) vs. $K_{\text{tok}}$ autoregressive token steps.
4. **Capacity vs. Interference Frontier:** Accuracy decay curve as distinct facts $N \to \infty$ under fixed state dimensionality.
5. **Calibration Reliability:** ECE and uncertainty-error correlation under distribution shifts (`E00.3`, `E00.5`).
6. **Hardware Constraint Note:** On CPU-only hardware (`Ryzen 7 5800H`, `ADR-002`), theoretical asymptotic scaling ($O(N)$ vs. $O(N^2)$) must be tracked via exact operation counts alongside CPU wall-clock timings, without extrapolating unverified GPU Triton speedups.
