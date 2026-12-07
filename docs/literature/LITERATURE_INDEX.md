# RE:Memorise — Verified Literature Index (`P00.0` – `P00.5`)

> **Integrity Standard:** Every entry below has been verified against primary publication records (NeurIPS Proceedings, Nature, PubMed/ScienceDirect, CVPR/Meta Research, PNAS, arXiv). No citations or benchmark claims are fabricated.

---

## 1. Priority Reading Cohort (Charter Part IV)

| ID | Title | Authors | Venue & Year | Verified Identifier / URL | Primary Focus Area | Audit Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **LIT-01** | *Titans: Learning to Memorize at Test Time* | Ali Behrouz, Peilin Zhong, Vahab Mirrokni | NeurIPS 2025 (arXiv:2501.00663, Dec 2024) | `arXiv:2501.00663` · [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a4ca07aa108036f80cbb5b82285fd4b1-Abstract-Conference.html) | Neural long-term memory, test-time surprise + decay | [Audited](papers/titans_2025.md) |
| **LIT-02** | *Nested Learning: The Illusion of Deep Learning Architectures* | Ali Behrouz, Meisam Razaviyayn, Peilin Zhong, Vahab Mirrokni | NeurIPS 2025 (arXiv:2512.24695) | `DOI:10.52202/085713-1565` · [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/4309616aaed8e848009bc4a7ef73b493-Abstract-Conference.html) | Multi-timescale nested optimization, CMS, Hope | [Audited](papers/nested_learning_hope_2025.md) |
| **LIT-03** | *Loss of plasticity in deep continual learning* | Shibhansh Dohare, J. Fernando Hernandez-Garcia, Qingfeng Lan, Parash Rahman, A. Rupam Mahmood, Richard S. Sutton | *Nature* Vol. 632, pp. 768–774, Aug 2024 | `DOI:10.1038/s41586-024-07711-7` · [Nature](https://www.nature.com/articles/s41586-024-07711-7) | Plasticity loss, dead units, Continual Backpropagation | [Audited](papers/loss_of_plasticity_2024.md) |
| **LIT-04** | *Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture* (I-JEPA) | Mahmoud Assran, Quentin Duval, Ishan Misra, Piotr Bojanowski, Pascal Vincent, Michael Rabbat, Yann LeCun, Nicolas Ballas | CVPR 2023 (arXiv:2301.08243) | `arXiv:2301.08243` · [Meta Research](https://ai.meta.com/research/publications/self-supervised-learning-from-images-with-a-joint-embedding-predictive-architecture/) | Non-generative latent representation prediction | [Audited](papers/i_jepa_2023.md) |
| **LIT-05** | *Mamba: Linear-Time Sequence Modeling with Selective State Spaces* | Albert Gu, Tri Dao | ICLR 2024 (arXiv:2312.00752, Dec 2023) | `arXiv:2312.00752` · [arXiv](https://arxiv.org/abs/2312.00752) | Selective SSMs (S6), linear-time recurrent state | [Audited](papers/mamba_2023.md) |
| **LIT-06** | *Recurrent Memory Transformer* | Aydar Bulatov, Yury Kuratov, Mikhail Burtsev | NeurIPS 2022 (arXiv:2207.06881) | `DOI:10.52202/068431-0805` · [NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/47e288629a6996a17ce50b90a056a0e1-Abstract.html) | Segment-level memory token recurrence | [Audited](papers/recurrent_memory_transformer_2022.md) |
| **LIT-07a** | *Modern Hopfield Networks and Attention for Immune Repertoire Classification* (DeepRC) | Michael Widrich, Bernhard Schäfl, Milena Pavlović, Hubert Ramsauer, Lukas Gruber, Markus Holzleitner, Johannes Brandstetter, Geir Kjetil Sandve, Victor Greiff, Sepp Hochreiter, Günter Klambauer | NeurIPS 2020 *(Note: Charter listed `(2021)` while linking this NeurIPS 2020 paper; paired with `LIT-07b`)* | [NeurIPS 2020](https://proceedings.neurips.cc/paper/2020/hash/da4902cb0bc38210839714ebdcf0efc3-Abstract.html) | Associative pattern retrieval in massive MIL | [Audited](papers/modern_hopfield_2020.md) |
| **LIT-07b** | *Hopfield Networks is All You Need* | Hubert Ramsauer, Bernhard Schäfl, Johannes Lehner, Philipp Seidl, Michael Widrich, Thomas Adler, Lukas Gruber, Markus Holzleitner, et al., Sepp Hochreiter | arXiv:2008.02217 (Jul 2020; v3 Apr 2021; ICLR 2021) | `arXiv:2008.02217` · [arXiv](https://arxiv.org/abs/2008.02217) | Continuous Modern Hopfield exponential capacity & attention equivalence | [Audited](papers/modern_hopfield_2020.md) |
| **LIT-08** | *Continual learning: A systematic literature review* | Qinwen Yang, Liyuan Wang, Joerg Wicker, Gillian Dobbie | *Neural Networks* Vol. 195, 108226, Mar 2026 (Epub Oct 2025) | `PMID:41183437` · `DOI:10.1016/j.neunet.2025.108226` · [PubMed](https://pubmed.ncbi.nlm.nih.gov/41183437) | 189-paper SLR (2010–2025), structural/functional CF causes | [Audited](papers/continual_learning_slr_2026.md) |

---

## 2. Foundational & Secondary Reference Corpus (Verified in `P00.0`)

| ID | Title | Authors | Venue & Year | Verified Identifier | Primary Relevance |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LIT-09** | *A Path Towards Autonomous Machine Intelligence* | Yann LeCun | OpenReview Position Paper (v0.9.2, 2022) | [OpenReview](https://openreview.net/forum?id=BZ5a1r-kVsf) | Energy-based models (EBM), JEPA world models, collapse prevention |
| **LIT-10** | *Predictive Representations of State* | Michael L. Littman, Richard S. Sutton, Satinder Singh | NeurIPS 2001 (Vol. 14) | [NeurIPS 2001](https://papers.nips.cc/paper/2001/hash/1e4d36177d71bbb3558e43af9577d70e-Abstract.html) | Predictive State Representations (PSRs) grounded in observable tests |
| **LIT-11** | *Using Fast Weights to Attend to the Recent Past* | Jimmy Ba, Geoffrey Hinton, Volodymyr Mnih, Joel Z. Leibo, Catalin Ionescu | NeurIPS 2016 (arXiv:1610.06258) | [arXiv:1610.06258](https://arxiv.org/abs/1610.06258) | Weight-based short-term associative memory bridging activations and slow weights |
| **LIT-12** | *Hybrid computing using a neural network with dynamic external memory* (DNC) | Alex Graves, Greg Wayne, et al. | *Nature*, Oct 2016 | [Nature 2016](https://www.nature.com/articles/nature20101) | Differentiable external RAM matrix with read/write heads |
| **LIT-13** | *Overcoming catastrophic forgetting in neural networks* (EWC) | James Kirkpatrick, Razvan Pascanu, Neil Rabinowitz, Joel Veness, Guillaume Desjardins, et al. | *PNAS*, 2017 | [PNAS 2017](https://www.pnas.org/doi/10.1073/pnas.1611835114) | Diagonal Fisher regularization baseline against forgetting |
| **LIT-14** | *A Comprehensive Survey of Continual Learning: Theory, Method and Application* | Liyuan Wang, Xingxing Zhang, Hang Su, Jun Zhu | *IEEE TPAMI*, 46(8):5362–5383, Aug 2024 | `PMID:38407999` · `DOI:10.1109/TPAMI.2024.3367329` | Standard CL theory, method taxonomy, evaluation metrics |
| **LIT-15** | *Addressing catastrophic forgetting in class-incremental learning—a survey* | — *(Springer AI Review, May 2026)* | *Artificial Intelligence Review*, May 2026 | `DOI:10.1007/s10462-026-11575-w` | Secondary check: gap in rethinking core representation/decoding foundations vs. wrapper fixes |
| **LIT-16** | *Continual Learning in Medical Imaging: A Systematic Review* | Saqib Qamar, Homod Al-Aloye, Furqan Alam | *Bioengineering* 13(11), Nov 2026 | `PMID:43088037` · `PMCID:PMC13800167` | Reporting quality & external-shift evaluation lessons (only 7/77 tested external shift) |

*(Note: BibTeX entries are stored in [`../../research/literature_reviews/references.bib`](../../research/literature_reviews/references.bib). Deep secondary sweep continues during `P00` Days 001–020.)*
