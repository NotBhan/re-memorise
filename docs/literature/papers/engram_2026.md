# Paper Audit — *Engram: Conditional Memory via Scalable Lookup* (`arXiv:2601.07372`)

- **Citation:** Xin Cheng, Rui Tian, Wangding Zeng, Damai Dai, Qinyu Chen, Bingxuan Wang, Zhenda Xie, Kezhao Huang, Xingkai Yu, Chengqi Deng, et al., Wenfeng Liang. *Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models*. `arXiv:2601.07372` (submitted Jan 12, 2026; v2 Jul 12, 2026).
- **Official Code:** `github.com/deepseek-ai/Engram`

## 1. Mechanism & Audited Equations (`2601.07372v2` Eqs. 1–4)
- **Tokenizer Compression & Multi-Head Hashing (`§2.2, Eq. 1`):** Canonical normalization (`NFKC`, lowercasing) shrinks effective vocabulary by `23.43%` on `128k` tokens. For suffix N-gram $g_{t,n} = (x'_{t-n+1}, \dots, x'_t)$, $K$ deterministic hash heads look up static embedding rows $\mathbf{E}_{n,k}$:
  $$z_{t,n,k} = \varphi_{n,k}(g_{t,n}), \qquad \mathbf{e}_{t,n,k} = \mathbf{E}_{n,k}[z_{t,n,k}]$$
- **RMSNorm Context-Aware Gating (`§2.3, Eqs. 3–4`):** Linear projections $\mathbf{k}_t = \mathbf{W}_K \mathbf{e}_t$, $\mathbf{v}_t = \mathbf{W}_V \mathbf{e}_t$ feed a normalized scalar gate $\alpha_t \in (0, 1)$, followed by depthwise causal convolution (`kernel=4, SiLU`):
  $$\alpha_t = \sigma\!\left(\frac{\mathrm{RMSNorm}(\mathbf{h}_t)^\top \mathrm{RMSNorm}(\mathbf{k}_t)}{\sqrt{d}}\right), \qquad \tilde{\mathbf{v}}_t = \alpha_t \cdot \mathbf{v}_t$$
- Models U-shaped **Sparsity Allocation ($\rho$)** balancing `MoE` compute vs. DRAM-offloaded static lookup (`Engram-27B`: 5.7B static N-gram table out of 26.7B total at 3.8B active params, $\rho = 74.3\%$, layers `[2, 15]`, $N \in \{2, 3\}$, 8 heads).

## 2. Three-Way Evidence Audit
- **Verified Published Results (`Full HTML`):** Under strict iso-parameter (`26.7B`) and iso-FLOPs matching (`262B` tokens), `Engram-27B` beats `MoE-27B` across Multi-Query NIAH (`84.2 -> 97.0`), `FWE` (`73.0 -> 99.3`), QA (`34.5 -> 40.5`), and LongPPL benchmarks. Ablations (`§6.2`) confirm multi-branch fusion, context-aware gating, and tokenizer compression drive gains.
- **Author Claims / Framing:** Conditional lookup provides a complementary sparsity axis to conditional compute (`MoE`) so models do not waste neural depth reconstructing static facts.
- **RE:Memorise Role & Classification (`NEGATIVE CONTROL`):**
  - Engram is **static offline semantic lookup**. Its table weights are frozen after training; it performs **zero test-time learning**, **zero cross-session episodic incorporation**, and **zero continual state evolution**.
  - Serves as a clean **negative-control contrast** against `BL-03` and native continual systems: demonstrates that high-capacity memory lookup does not produce continual adaptation (`ADR-003`).
