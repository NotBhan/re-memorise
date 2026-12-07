# P00.4 Foundation — Associative, Distributed & Attractor Memory

> **Work Package:** `P00.4 — Memory and State Evolution`  
> **Primary Links:** [RQ-01](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/README.md) · [RQ-04](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/README.md) · [GAP-02](../RESEARCH_GAPS.md)

---

## 1. Classical to Modern Continuous Hopfield Networks

Classical binary Hopfield networks store $N$-dimensional patterns via Hebbian outer products with linear capacity $O(N)$ ($C \approx 0.14 N$) due to spurious crosstalk minima.

**Ramsauer et al. (2020, *Hopfield Networks is All You Need*, ICLR 2021)** and **Widrich et al. (NeurIPS 2020, *Modern Hopfield Networks and Attention for Immune Repertoire Classification* / DeepRC)** introduced continuous-state modern Hopfield networks with an exponential energy function:
$$E(\xi) = -\text{lse}(\beta, \mathbf{X}^\top \xi) + \frac{1}{2}\xi^\top \xi + C$$
Whose concave-convex update rule for state query $\xi$ over stored patterns $\mathbf{X} \in \mathbb{R}^{d \times N}$ is:
$$\xi^{\text{new}} = \mathbf{X}\, \text{softmax}(\beta \mathbf{X}^\top \xi)$$

### Key Properties Demonstrated
1. **Exponential Storage Capacity:** Stores $O(c^{d-1})$ patterns with exponentially small retrieval error.
2. **One-Step (or Iterative) Settling:** Retrieves a pattern in a single update step (or refines via multiple steps for metastable states).
3. **Exact Equivalence to Attention:** With $\mathbf{X} = \mathbf{K}^\top$, $\xi = \mathbf{Q}$, and $\beta = 1/\sqrt{d_k}$, modern Hopfield retrieval equals Transformer softmax attention (when combined with value projection $\mathbf{V}$).
4. **Three Fixed-Point Regimes:** Global averaging across all patterns, metastable partial averaging over pattern clusters, and single-pattern fixed points.

---

## 2. Relevance & Architectural Questions for RE:Memorise

- **Attractor Dynamics for Latent Inference (`RQ-04`):** Iterative Hopfield energy minimization provides a principled, **non-autoregressive** computation mechanism: settling from a partial/noisy query $q_t$ to a compositional metastable attractor inside latent space (`H4`, `H6`).
- **Distributed vs. Key-Value Slot Tension (`RQ-01`):**
  - *Key-Value / Pattern Matrix $\mathbf{X}$*: High capacity and sharp retrieval, but requires deciding how many slots to keep, how to evict stale patterns (`RQ-06`), and risks sliding into an external RAG-like lookup buffer (`GAP-02`) if stored vectors never interact or consolidate.
  - *Distributed Weight/Field Substrate*: Compresses patterns into shared weights/attractors with natural generalization, but risks interference/catastrophic forgetting (`RQ-05`).
- **Research Hypothesis Link:** Testing whether **attractor/energy-based latent settling** over a compact structured state $M_t$ outperforms non-iterative feed-forward readouts and matches/exceeds explicit slot lookup under strict memory-byte budgets (`E00.4`, `RQ-08`).
