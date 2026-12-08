# `RPT-000`: P00.0 Research Intake and Evidence Recovery Report

- **Document ID:** `RPT-000`
- **Milestone:** `P00.0` (Research Intake & Evidence Recovery)
- **Date:** 2026-12-07 (`Day 000`)
- **Status:** Established Baseline (`v1.0`)
- **Authors:** RE:Memorise Research Collaboration

---

## 1. Executive Summary

This report documents the initial intake, workspace verification, bibliographic provenance audit, compute constraint measurement, research assumptions register, and governance baseline for **RE:Memorise** under Phase `P00 — Scientific Foundation`. Per the Research Charter and `ADR-000`, zero production model code or neural training is authorized during `P00`; all computational claims begin from verified primary sources and explicitly framed falsifiable hypotheses.

---

## 2. Initial Workspace & Tooling Provenance

At project initialization (`2026-12-07T20:37+05:30`):
- **Pre-existing Directory:** `RE:Memorise - Obsidian Vault/RE:Memorise/.obsidian/` (with `graph`, `backlink`, `canvas`, `outgoing-link`, `tag-pane`, `properties`, `daily-notes`, `templates`, `bases`, `bookmarks`, and `outline` core plugins enabled, registered in local Obsidian configuration).
- **Version Control:** Local repository was uninitialized (`not a git repository`); GitHub user `NotBhan` authenticated via `gh` CLI without a pre-existing `re-memorise` remote repository.
- **Sibling Initiative Context:** Parent initiative **Refined Engine** includes `re-inference` and `re-reason`, establishing the disciplined phase-gated documentation, ADR, and CPU-first benchmark governance conventions adapted here (`ADR-001`, `ADR-002`).

---

## 3. Verified Literature Inventory & Provenance Check

Every priority citation from Charter Part IV was independently checked against primary publication records before entry into [`LITERATURE_INDEX.md`](../docs/literature/LITERATURE_INDEX.md):

| Ref | Verified Primary Record | Provenance Check Outcome |
| :--- | :--- | :--- |
| **Titans (2025)** | Behrouz, Zhong, & Mirrokni, NeurIPS 2025 (`arXiv:2501.00663`) | `[VERIFIED SOURCE]` — Exact abstract, equations (§3.1 surprise, momentum, decay), and Table 4 ablations recovered. |
| **Nested Learning (2025)** | Behrouz, Razaviyayn, Zhong, & Mirrokni, NeurIPS 2025 (`DOI:10.52202/085713-1565`, `arXiv:2512.24695`) | `[VERIFIED SOURCE]` — Exact abstract, Hope + CMS formulation, and 760M/1.3B empirical comparison table recovered. |
| **Loss of Plasticity (2024)** | Dohare et al., *Nature* 632:768–774 (`DOI:10.1038/s41586-024-07711-7`, `PMC11338828`) | `[VERIFIED SOURCE]` — Exact Continual ImageNet / CIFAR-100 / regression findings and CBP algorithm recovered. |
| **I-JEPA (2023)** | Assran et al., CVPR 2023 (`arXiv:2301.08243`), paired with LeCun (2022) OpenReview | `[VERIFIED SOURCE]` — Exact non-generative latent prediction objective and EMA target mechanism verified. |
| **Mamba (2023/2024)** | Gu & Dao, COLM 2024 (`arXiv:2312.00752`) | `[VERIFIED SOURCE]` — Exact selection mechanism ($\Delta, B, C$), Tables 6–8 ablations, and $O(N)$ scaling verified (`OpenReview: ALrtqnmuyA`). |
| **RMT (2022)** | Bulatov, Kuratov, & Burtsev, NeurIPS 2022 (`arXiv:2207.06881`) | `[VERIFIED SOURCE]` — Exact memory-token recurrence and Transformer-XL comparisons verified. |
| **Modern Hopfield (2020/2021)** | Widrich et al., NeurIPS 2020 (`DeepRC`) & Ramsauer et al., `arXiv:2008.02217` (ICLR 2021) | `[VERIFIED SOURCE]` — Caught minor Charter label discrepancy (`2021` label on NeurIPS `2020` link); both primary sources indexed accurately. |
| **Continual Learning SLR (2026)** | Yang, Wang, Wicker, & Dobbie, *Neural Networks* 195:108226 (`PMID:41183437`, `DOI:10.1016/j.neunet.2025.108226`) | `[VERIFIED SOURCE]` — Exact 189-paper 2010–2025 systematic review identifying structural/functional causes of forgetting recovered. |

Additional foundational works verified and indexed: `Littman et al. (2001)` (PSRs), `Ba et al. (2016)` (Fast Weights), `Graves et al. (2016)` (DNC), `Kirkpatrick et al. (2017)` (EWC), `Wang et al. (2024)` (IEEE TPAMI CL Survey), `Qamar et al. (Nov 2026)` (*Bioengineering* SLR), and `Artificial Intelligence Review (May 2026)` CIL survey.

---

## 4. Compute Constraints & Feasibility Summary

Direct hardware measurement establishes:
- **CPU:** `AMD Ryzen 7 5800H` (8 cores / 16 threads)
- **RAM:** `14 GiB` (`~8.9 GiB` available)
- **GPU:** None (`nvidia-smi` absent)
- **Python Environment:** `Python 3.14.10`, `uv 0.5.9`

**Decision (`ADR-002`):** All `P01`–`P03` evaluations must use compact synthetic environments (`10K–500K` parameters, `64–4096` latent float32 dims) that complete multi-seed sweeps on CPU in minutes rather than relying on CUDA kernels or language-scale pretraining.

---

## 5. Initial Research Assumptions & Risk Register

| ID | Explicit Research Assumption | Risk if Violated | Mitigation |
| :--- | :--- | :--- | :--- |
| **`ASM-01`** | Small synthetic worlds isolate memory/persistence mechanics cleanly before language complexity. | Mechanisms tested on synthetic tasks might fail to scale to noisy naturalistic distributions. | Document external validity boundaries honestly (`RPT-008`); treat synthetic pass as *necessary*, not sufficient for general intelligence claims. |
| **`ASM-02`** | State persistence, adaptation, and latent inference can be measured separately via controlled baselines. | Coupling effects may obscure which mechanism drives gains. | Enforce `BL-01`–`BL-05` ablations and unbundled metrics (`ADR-004`). |
| **`ASM-03`** | 200 real-life days with CPU compute can thoroughly test ≥ 4 of 8 RQs (`RQ-01`, `RQ-02`, `RQ-04`, `RQ-05`). | Scope creep across all 8 RQs or premature architecture building dilutes experimental depth. | Strict Tier 1/2/3 roadmap (`ADR-005`, `RPT-007`) and hard `P00` Gate before coding. |
