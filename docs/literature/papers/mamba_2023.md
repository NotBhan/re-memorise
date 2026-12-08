# Paper Audit — *Mamba: Linear-Time Sequence Modeling with Selective State Spaces* (2023 / COLM 2024)

- **Citation:** Albert Gu, Tri Dao. *Mamba: Linear-Time Sequence Modeling with Selective State Spaces*. **COLM 2024** (`arXiv:2312.00752`, v1 Dec 2023; v2 May 2024; initially reviewed at ICLR 2024).
- **Verified URLs:** [arXiv:2312.00752](https://arxiv.org/abs/2312.00752) · [OpenReview (`ALrtqnmuyA`)](https://openreview.net/forum?id=ALrtqnmuyA)

## 1. Core Contributions & Equations
- Replaces Linear Time-Invariant (LTI) SSMs with **Selective SSMs (S6)** whose discretization step $\Delta(x_t)$ and input/output matrices $\mathbf{B}(x_t), \mathbf{C}(x_t)$ are functions of the current input $x_t$, allowing the model to selectively retain or flush hidden state information.
- Pairs S6 with a hardware-aware parallel scan in GPU SRAM (recomputing intermediate states during backpropagation) and a simplified homogeneous block replacing separate attention + MLP interleaving.

## 2. Three-Way Evidence Audit
- **Verified Published Results:**
  - Solves selective copy and induction heads where LTI SSMs fail; ablations (Tables 6–8) show selective $\Delta$ is the single most impactful parameter (synergizing with selective $\mathbf{B}, \mathbf{C}$).
  - Scales linearly $O(N)$ in sequence length with $4\text{--}5\times$ higher inference throughput than attention Transformers of comparable size; Mamba-3B outperforms equal-size Transformers on language modeling benchmarks tested in the paper.
- **Author Claims / Framing:**
  - Selective SSMs serve as a general linear-time sequence backbone capable of content-based reasoning up to 1M-length sequences.
- **RE:Memorise Interpretation & Limitations:**
  - **Essential negative distinction (`ADR-003`):** Mamba proves input-dependent gating over a fixed-dimension latent state $h_t$ works well for sequence modeling, *not* continual learning. Its weights are frozen at inference, and fixed state dimension creates strict capacity bounds over unbounded lifespans.
  - Serves as the canonical **Recurrent Hidden-State Baseline** in `P00` §6 (`E00.1`, `E00.2`).
