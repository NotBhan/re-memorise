# Paper Audit — *Engram: Conditional Memory via Scalable Lookup* (`arXiv:2601.07372`)

- **Citation:** Xin Cheng, Rui Tian, Wangding Zeng, Damai Dai, Qinyu Chen, Bingxuan Wang, Zhenda Xie, Kezhao Huang, Xingkai Yu, Chengqi Deng, et al., Wenfeng Liang. *Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models*. `arXiv:2601.07372` (submitted Jan 12, 2026; v2 Jul 12, 2026).
- **Official Code:** `github.com/deepseek-ai/Engram`

## 1. Mechanism & Architecture
- Augments a Transformer MoE backbone with **Engram**, a modernized hashed $N$-gram embedding table executing constant-time $O(1)$ static conditional lookups.
- Models the trade-off between neural computation (`MoE`) and static lookup memory (`Engram`) via a **Sparsity Allocation** U-shaped scaling law.
- Because addressing is deterministic from input token $N$-grams, large lookup tables (`27B` parameters) can live in host DRAM and be prefetched asynchronously during execution.

## 2. Three-Way Evidence Audit
- **Verified Published Results:** Under strict iso-parameter and iso-FLOPs matching, a 27B-parameter Engram-augmented model improves over pure MoE baselines on MMLU (`+3.4`), CMMLU (`+4.0`), BBH (`+5.0`), ARC-Challenge (`+3.7`), HumanEval (`+3.0`), MATH (`+2.4`), and Multi-Query NIAH (`84.2 → 97.0`). Offloading local pattern retrieval frees early Transformer layers for global reasoning.
- **Author Claims / Framing:** Conditional lookup provides a complementary sparsity axis to conditional compute (`MoE`) so models do not waste neural depth reconstructing static facts.
- **RE:Memorise Role & Classification (`NEGATIVE CONTROL`):**
  - Engram is **static offline semantic lookup**. Its table weights are frozen after training; it performs **zero test-time learning**, **zero cross-session episodic incorporation**, and **zero continual state evolution**.
  - Serves as a clean **negative-control contrast** against `BL-03` and native continual systems: demonstrates that high-capacity memory lookup does not produce continual adaptation (`ADR-003`).
