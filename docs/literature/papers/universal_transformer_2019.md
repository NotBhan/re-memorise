# Paper Audit — *Universal Transformers* (`Dehghani et al., ICLR 2019`)

- **Citation:** Mostafa Dehghani, Stephan Gouws, Oriol Vinyals, Jakob Uszkoreit, Łukasz Kaiser. *Universal Transformers*. ICLR 2019 (`arXiv:1807.03819`, submitted Jul 2018; v3 Mar 2019).

## 1. Core Contributions & Audited Equations (`1807.03819v3` Eqs. 6–7, ACT Listing 1–2)
- Replaces distinct Transformer layers with **weight-tied recurrent self-attention + transition steps across depth $t = 1 \dots T$** over $m$ positions $H^t \in \mathbb{R}^{m \times d}$, keeping trainable parameter count strictly invariant to step count $T$.
- **2D Position + Timestep Coordinate Embeddings (`Eqs. 6–7`):** Sums sinusoidal position ($1 \le i \le m$) and depth-step ($1 \le t \le T$) signals:
  $$P^t_{i, 2j} = \sin(i / 10000^{2j/d}) + \sin(t / 10000^{2j/d}), \qquad P^t_{i, 2j+1} = \cos(i / 10000^{2j/d}) + \cos(t / 10000^{2j/d})$$
- **Per-Position ACT Dynamic Halting (`Listing 1–2`):** Predicts halting gate $p = \sigma(w^\top s + b)$ per position (`threshold` $\in (0, 1)$), copying halted state vectors forward unchanged until all positions halt or $t = T_{\max}$ is reached.

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full PDF`):** Achieves `0/20` failed tasks on bAbI (`0.21%` mean error with ACT vs. `15.2%` / `10/20` failed on standard Transformer), learns deeper ponder times for multi-fact chains (`3.8 ± 2.2` on 3-fact vs. `2.3 ± 0.8` on 1-fact tasks), improves LAMBADA (`PPL 130` / `0.32` acc vs. Transformer `142` / `0.19`), and gains `+0.9 BLEU` over fixed Transformers on WMT14 En-De.
- **RE:Memorise Role & Classification (`INFERENCE BASELINE`):**
  - Cleanly isolates **iterative representation refinement** (`H4` / `RQ-04`) inside a single query pass from **cross-session state persistence** (`RQ-01`) and **continual adaptation** (`RQ-02` / `RQ-05`).
  - Essential control candidate for `E00.4`: demonstrates what iterative depth alone can solve without cross-session persistent memory.
