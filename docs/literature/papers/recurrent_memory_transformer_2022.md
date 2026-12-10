# Paper Audit — *Recurrent Memory Transformer* (NeurIPS 2022)

- **Citation:** Aydar Bulatov, Yury Kuratov, Mikhail S. Burtsev. *Recurrent Memory Transformer*. NeurIPS 2022 (DOI: `10.52202/068431-0805`; arXiv:2207.06881).
- **Verified URLs:** [NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/47e288629a6996a17ce50b90a056a0e1-Abstract.html) · [arXiv:2207.06881](https://arxiv.org/abs/2207.06881)

## 1. Core Contributions & Audited Equations (`2207.06881` Segment Recurrence)
- Augments an unmodified $N$-layer Transformer with $m$ learnable **read/write memory tokens** ($H^{\text{mem}}_\tau$) prepended and appended around each segment $\tau$ ($H^0_\tau$):
  $$\tilde{H}_\tau^0 = [H_\tau^{\text{mem}} \circ H_\tau^0 \circ H_\tau^{\text{mem}}], \qquad \bar{H}_\tau^N = \text{Transformer}(\tilde{H}_\tau^0) = [H_\tau^{\text{read}} \circ H_\tau^N \circ H_\tau^{\text{write}}], \qquad H_{\tau+1}^{\text{mem}} := H_\tau^{\text{write}}$$
- Propagates gradients recurrently across consecutive segments via truncated `BPTT` (`BPTT-0..3`) storing only $m$ vectors (`memory_size` vectors across all layers combined) rather than `Transformer-XL`'s per-layer `m x L` hidden caches.

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full PDF`):** Matches `Transformer-XL` (`24.12 ± 0.05` on WikiText-103) using up to `10x` fewer memory vectors (`memory_size=5` vs. `Tr-XL 50`; `0.99 ± 0.002` vs. `0.93 ± 0.02` on Quadratic Equations across 6 segments), sustains `Copy` up to `9` segments / `720` tokens where `Tr-XL` collapses, and further improves WikiText-103 when combined with `Tr-XL` short-term cache.
- **Author Claims / Framing:**
  - Demonstrates that segment-level token memory recurrence enables standard Transformers to process unbounded effective context lengths and store global state separately from local token states.
- **RE:Memorise Interpretation & Limitations:**
  - Remains strictly **token-centric**: memory state is carried via pseudo-token slots inside quadratic segment attention, and learning stops when weights freeze after BPTT training.
  - Excellent **session/segment carry baseline** for testing whether native non-attention latent persistence (`H1`, `RQ-07`) offers better memory efficiency or continual adaptation.
