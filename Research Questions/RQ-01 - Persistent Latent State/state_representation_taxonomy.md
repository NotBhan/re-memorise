# `RQ-01` Child Note — Taxonomy of Persistent Latent State Representations

| Topology | Mathematical Form | Capacity Scaling | Primary Failure Mode | Precedent |
| :--- | :--- | :--- | :--- | :--- |
| **Single Dense Vector** | $z_t \in \mathbb{R}^d$ | $O(d)$ linear capacity | Interference & overwriting across long distractor gaps | GRU, `Mamba` $h_t$ |
| **Token-Slot Memory** | $[m_1, \dots, m_k] \in \mathbb{R}^{k \times d}$ | $O(kd)$ slots | Fixed slot bottleneck; token-attention coupling | `RMT` |
| **Test-Time Neural Weights** | $\mathcal{M}_t$ (MLP / matrix params) | Non-linear parametric capacity | Gradient interference & weight drift without decay | `Titans LMM`, `Fast Weights` |
| **Continuous Attractor Set** | $\mathbf{X}_t \in \mathbb{R}^{d \times N}$ | Exponential in $d$ (Hopfield) | Linear memory growth $N$ without merge/eviction | `Modern Hopfield` |
| **Predictive Test Vector** | $p(\text{tests} \mid h_t)$ | Bounded by core test rank | Linear assumptions on nonlinear streams | `PSRs` (Littman et al., 2001) |

## Five Properties Required (`RPT-003`)
1. **Persistence** across idle/distractor resets
2. **Plasticity** to incorporate new facts
3. **Stability** against uncontradicted drift
4. **Compositionality** across sessions
5. **Predictive Sufficiency** (compressing past observations into task-relevant invariants, not raw transcripts)
