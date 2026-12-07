# Paper Audit — *Continual learning: A systematic literature review* (Yang et al., *Neural Networks* 2026)

- **Citation:** Qinwen Yang, Liyuan Wang, Joerg Wicker, Gillian Dobbie. *Continual learning: A systematic literature review*. *Neural Networks*, Vol. 195, Article 108226, March 2026 (Epub Oct 20, 2025).
- **Verified Identifiers:** `PMID: 41183437` · `DOI: 10.1016/j.neunet.2025.108226` · [PubMed](https://pubmed.ncbi.nlm.nih.gov/41183437) · [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0893608025011074)

## 1. Scope & Methodology
- Systematic Literature Review (SLR) covering continual learning publications from **2010 to 2025** across five major databases and 13 core venues, curating **189 peer-reviewed papers** (with companion repository `github.com/yyy24601/awesome-continual-learning`).

## 2. Key Contributions & Findings Relevant to RE:Memorise
1. **Unified Taxonomy:** Refines classifications across learning settings (task-incremental, domain-incremental, class-incremental, task-free/online) and method families (regularization, replay, dynamic/isolated architecture, prompt/adapter-based).
2. **Structural & Functional Causes of Catastrophic Forgetting:** Moves past superficial benchmark comparisons to isolate *structural* drivers (**parameter overlap**, **representation drift**) and *functional* drivers (**stability-plasticity imbalance**, **task discrepancy / asymmetric negative transfer**).
3. **Overlooked Research Areas Identified:**
   - Need for more principled theoretical framings of forgetting beyond ad-hoc empirical patches.
   - Standard methods often add mechanisms *around* conventional static pipelines (complemented by Springer AI Review May 2026, `10.1007/s10462-026-11575-w`, noting the gap in rethinking core representation and decoding foundations themselves).
   - Gap in unified evaluation across non-stationary settings, uncertainty modeling, and real-world deployment robustness.

## 3. RE:Memorise Interpretation
- Directly validates the framing of **P00.2** and **GAP-01 / GAP-04**: treating forgetting as structural representation drift + parameter overlap explains why RE:Memorise must investigate *latent-state geometry and multi-timescale separation* rather than purely bolting replay buffers onto static backbones.
- Cautionary benchmark takeaway (also reinforced by **Qamar et al., *Bioengineering* Nov 2026**, `PMID:43088037`, where only 7/77 studies tested external shifts): continual learning claims must explicitly test out-of-distribution/domain shifts (`E00.5`) rather than narrow closed splits.
