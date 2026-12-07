# Paper Audit — *Recurrent Memory Transformer* (NeurIPS 2022)

- **Citation:** Aydar Bulatov, Yury Kuratov, Mikhail S. Burtsev. *Recurrent Memory Transformer*. NeurIPS 2022 (DOI: `10.52202/068431-0805`; arXiv:2207.06881).
- **Verified URLs:** [NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/47e288629a6996a17ce50b90a056a0e1-Abstract.html) · [arXiv:2207.06881](https://arxiv.org/abs/2207.06881)

## 1. Core Contributions & Mechanism
- Augments an unmodified Transformer with $m$ learnable **memory tokens** prepended/appended to segment inputs.
- Splits long sequences into segments; output embeddings of the memory tokens from segment $s$ become the input memory tokens for segment $s+1$, allowing gradients during training to flow recurrently across segments via BPTT.

## 2. Three-Way Evidence Audit
- **Verified Published Results:**
  - Matches Transformer-XL on language modeling (WikiText-103, enwik8) with small memory sizes and outperforms Transformer-XL on long-dependency synthetic algorithmic tasks (copy, reverse, associative retrieval, quadratic equations) when sequences exceed single-segment limits.
- **Author Claims / Framing:**
  - Demonstrates that segment-level token memory recurrence enables standard Transformers to process unbounded effective context lengths and store global state separately from local token states.
- **RE:Memorise Interpretation & Limitations:**
  - Remains strictly **token-centric**: memory state is carried via pseudo-token slots inside quadratic segment attention, and learning stops when weights freeze after BPTT training.
  - Excellent **session/segment carry baseline** for testing whether native non-attention latent persistence (`H1`, `RQ-07`) offers better memory efficiency or continual adaptation.
