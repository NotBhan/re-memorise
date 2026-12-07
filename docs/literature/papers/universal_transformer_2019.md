# Paper Audit — *Universal Transformers* (`Dehghani et al., ICLR 2019`)

- **Citation:** Mostafa Dehghani, Stephan Gouws, Oriol Vinyals, Jakob Uszkoreit, Łukasz Kaiser. *Universal Transformers*. ICLR 2019 (`arXiv:1807.03819`, submitted Jul 2018; v3 Mar 2019).

## 1. Mechanism & Architecture
- Replaces distinct stacked Transformer layers with **weight-tied recurrent self-attention + transition steps across depth**, optionally paired with per-position Adaptive Computation Time (ACT) halting.
- Refines token representations iteratively within a single forward pass rather than across time or external sessions.

## 2. Three-Way Evidence Audit
- **Verified Published Results:** Outperforms standard fixed-depth Transformers on algorithmic sequence tasks (copying, string manipulation, logical inference) and matches/improves language/translation benchmarks such as LAMBADA and WMT14 En-De where recurrent depth generalizes to longer inputs.
- **RE:Memorise Role & Classification (`INFERENCE BASELINE`):**
  - Cleanly isolates **iterative representation refinement** (`H4` / `RQ-04`) inside a single query pass from **cross-session state persistence** (`RQ-01`) and **continual adaptation** (`RQ-02` / `RQ-05`).
  - Essential control candidate for `E00.4`: demonstrates what iterative depth alone can solve without cross-session persistent memory.
