# Paper Audit: *Maze Learning using a Hyperdimensional Predictive Processing Cognitive Architecture* (`CogNGen`, `Ororbia & Kelly, 2022–2023`)

- **Citation:** Alexander G. Ororbia, M. Alex Kelly. *Maze Learning using a Hyperdimensional Predictive Processing Cognitive Architecture*. Preprint `arXiv:2204.00619` (companion to CogSci 2022 `CogNGen` kernel). *(Promoted on Day 003 from `Abstract Only` to full PDF text audit).*
- **Verified URLs:** [arXiv:2204.00619](https://arxiv.org/abs/2204.00619) · [PDF](https://arxiv.org/pdf/2204.00619)

## 1. Core Contributions & Audited Mechanisms (Eqs. 4–6, 18)
- Unifies **Neural Generative Coding (`NGC`)** (predictive processing circuits with decoupled forward $W^\ell$ and error feedback $E^\ell$ synapses) with **MINERVA 2** vector-symbolic/hyperdimensional episodic memory and self-recurrent working-memory slot buffers (`2` slots x `100` recurrent neurons via Gaussian random projections $Q_i \in \mathbb{R}^{M_d \times D_z}$).
- **NGC Settling & Hebbian Synaptic Update (`Eq. 18`):** Activities settle for $K$ steps with membrane leak $\gamma$ and local multi-factor Hebbian updates ($\gamma_e < 1$ slows error-synapse evolution):
  $$\Delta W = e^\ell \cdot (\phi^{\ell+1}(z^{\ell+1}))^\top, \qquad \Delta E = \gamma_e (\Delta W)^\top$$
- **Normalized Epistemic Reward & Memory Filtering (`Eqs. 4–6`):** Sums squared prediction-error neurons across dynamics layers $r_t^{\text{ep}} = \sum_\ell \sum_j (e_j^\ell)^2 / r_{\max}^{\text{ep}}$ and gates novelty against short-term MINERVA 2 similarity $s_{\text{recall}}$ (`-0.1` if $s_{\text{recall}} > s_\theta$, else $\eta_e r_t^{\text{ep}}$).
- **Dual MINERVA 2 Stores:** Short-term MINERVA 2 clears after each episode; long-term MINERVA 2 (`max 10^6 memories`, sequence window `10`, similarity power `100`, replay mini-batches `256`, random eviction) replays $(z_t, a^{\text{ext}}_t, a^{\text{int}}_t, r_t)$ transitions into motor/procedural NGC circuits.

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full PDF`):** Across 4 sparse-reward Mini-GridWorld tasks (`R6x6` empty room, `MR` multi-room, `Unl` key-door unlock, `Mem` memory cue corridor; last 100 episodes), `CogNGen` matches `RnD` and `BeBold` without using global `x-y` coordinates and outperforms all deep RL baselines on `Mem` (`98.5%` success / `2.96` length ratio vs. `BeBold 48.0%`, `RnD 48.5%`, `DQN 40.0%`).
- **Author Claims / Framing:** Combining local predictive-processing circuits with auto-associative VSA memory achieves sample-efficient learning and memory recall on sparse-reward cognitive tasks.
- **RE:Memorise Relevance (`ADR-002`, `RQ-01`, `RQ-03`, `GAP-01`):**
  - Demonstrates that compact (`512`-unit MLP-scale) CPU-tractable modular circuits with prediction-error curiosity + episodic VSA stores can solve non-linguistic delayed memory tasks.
  - **Audited Limitations (§3 & §5):** Uses environment-supplied observation encoders/decoders rather than learned perception, relies on an explicit bounded transition replay table (`up to 10^6` vectors) inside long-term MINERVA 2, and does not benchmark compressed multi-hop non-associative inference (`E00.4`, $\kappa < 0.25$) or calibrated belief contradiction (`E00.3`).
