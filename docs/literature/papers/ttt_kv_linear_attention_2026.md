# Paper Audit — *Test-Time Training with KV Binding Is Secretly Linear Attention* (`arXiv:2602.21204`)

- **Citation:** Junchen Liu, Sven Elflein, Or Litany, Zan Gojcic, Ruilong Li. *Test-Time Training with KV Binding Is Secretly Linear Attention*. **ICML 2026** (`PMLR 306:76116–76135`, `arXiv:2602.21204`, submitted Feb 24, 2026; v4 May 12, 2026; [PMLR](https://proceedings.mlr.press/v306/liu26ai.html)).

## 1. Methodological Contribution
- Analyzes Test-Time Training (TTT) layers that adapt fast inner weights via key-value binding loss during sequence processing.
- Demonstrates behavioral anomalies contradicting the claim that KV-binding TTT performs genuine test-time memorization as online meta-learning.
- Proves mathematically that a broad class of KV-binding TTT layers reduces to a **learned linear attention operator**, enabling fully parallel execution without inner gradient optimization loops.

## 2. Three-Way Evidence Audit
- **Verified Published Results:** Derives equivalence between KV-binding TTT updates and parallel linear attention operators, simplifying architecture and matching task performance at higher throughput.
- **Author Claims / Framing:** Many architectures marketed as "online test-time memorization" are functionally reparameterized linear attention mechanisms over the current sequence.
- **RE:Memorise Role & Relevance:**
  - Directly reinforces our `Titans Appendix C` finding (`linear LMM with \eta_t=0 = Gated DeltaNet`).
  - Sets a **higher scientific bar** for RE:Memorise (`RQ-01`, `RQ-02`, `RQ-05`): updating an inner matrix during inference does not prove genuine continual consolidation unless the system demonstrates persistence, selective revision (`E00.3`), and multi-session plasticity (`E00.5`) **beyond equivalent linear attention / recurrent controls (`BL-02`)**.
