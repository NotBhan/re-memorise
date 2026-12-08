# `RPT-009`: Literature Reconciliation & Alignment Audit (`Output 03`)

- **Document ID:** `RPT-009`
- **Phase:** `P00 — Controlled Literature Reconciliation`
- **Date:** 2026-12-07
- **Status:** Drafted for Owner Review (`Implementation Scope: FROZEN`, `P01` Locked)
- **Companion Deliverables:**
  - `01 — Verified Literature Ledger`: [`VERIFIED_LITERATURE_LEDGER.md`](../docs/literature/VERIFIED_LITERATURE_LEDGER.md)
  - `02 — Architecture Classification`: [`ARCHITECTURE_CLASSIFICATION.md`](../docs/literature/ARCHITECTURE_CLASSIFICATION.md)

---

## 1. Disposition of External Deep Research Report

Following primary-source review and project-owner decision:
- **Original Deep Research Report:** **Rejected** as a `P00` foundation artifact due to compounded citation, architectural, and methodological errors verified against primary sources:
  1. *Misattributed / fabricated citations:* Credits *Engel et al.* for Ramsauer et al. (*Hopfield Networks is All You Need*, `arXiv:2008.02217`, ICLR 2021) + Widrich et al. (NeurIPS 2020); credits *Rae et al.* for Transformer-XL (Zihang Dai et al., `arXiv:1901.02860`, ACL 2019; Rae wrote Compressive Transformers `1911.05507`); credits *Kurach et al.* for Memformer (Qingyang Wu et al., `arXiv:2010.06891`) and mislabels it "Recurrent Transformer-XL"; conflates Ken McRae's 2005 semantic norms with a 2024 Hopfield capacity paper; credits *Siniscalchi et al.* for DeepSeek-R1 (`Daya Guo` et al., `arXiv:2501.12948`, *Nature* 645, `10.1038/s41586-025-09422-z`); attributes `GLM-4.5` to `"Gu et al. (2024)"` / `"arXiv 2024"` / `"marketing blog"` instead of `arXiv:2508.06471` (`GLM-4.5 Team`, Aug 2025); and contradicts itself on `I-JEPA` (`CVPR 2023` verified on CVF Open Access vs. `"ICCV 2023"` in References + unsupported *"Assran et al., JEPA (Springer 2024)"*).
  2. *Architectural errors & omitted literature:* Internally cites *Titans* as both `"NeurIPS'22"` and `"NeurIPS 2025"`, claims Titans' memory RNN *"grows as more input arrives"* (actually bounded-size online fast weights with decay $1-\alpha_t$), describes `Mamba` (`COLM 2024`) as *"a library implementing SSMs"*, conflates static frozen `Engram` lookup params (`27B`) with persistent episodic state (`ADR-003`), and omits *Dohare et al. (Nature 2024)* plasticity loss and *Yang et al. (2026)* SLR.
  3. *Scope, metric & governance violations:* Rewrites `RQ-01` around `"memory in LLMs"` (actual `RQ-01`: non-LLM-centric *"What constitutes a persistent latent state?"*), misstates $\epsilon_{\text{suff}}$ as `"significance level"`, sets arbitrary `>90%` recall for $\delta_{\text{persist}}$ (`ADR-007` violation), proposes a duplicate `"new RQ"` already covered by `RQ-03`, proposes `8–16M` LLM prototypes (`ADR-002` violation) replacing `E00.1`–`E00.6`, and prematurely claims `"no fatal flaws in proceeding to P01"` while declaring itself the `P00` completion gate.
- **Verified Architectural Leads Retained:** `Engram (2601.07372)`, `TTT-KV Binding (2602.21204, ICML 2026)`, `DeepSeek-V3.2 (2512.02556)`, `DeepSeek-V4 (2606.19348)`, `GLM-4.5 (2508.06471) / GLM-4.6`, and `Universal Transformer (1807.03819)` — all individually re-verified against primary `arXiv`/vendor records.

---

## 2. Alignment Mapping to Existing RE:Memorise Framework (Definitions Preserved)

No definitions of `RQ-01`–`RQ-08`, `H1`–`H6`, `GAP-01`–`GAP-05`, `E00.1`–`E00.6`, `BL-01`–`BL-05`, or `ADR-007` are altered. Verified findings map onto the existing structure as follows:

| Verified Literature Finding | Maps to RQ(s) | Maps to Hypothesis / Gap | Experimental Role (`E00` / `BL`) |
| :--- | :--- | :--- | :--- |
| **DeepSeek Engram (`2601.07372`)** — Static $O(1)$ hashed N-gram lookup offloaded to DRAM | `RQ-01`, `RQ-07` | `GAP-01`, `GAP-02` | **Negative Control** (`BL-03` contrast): proves massive static semantic lookup $\neq$ online episodic adaptation. |
| **TTT-KV Binding (`2602.21204`)** — KV-binding TTT reduces to learned linear attention | `RQ-01`, `RQ-02`, `RQ-09` (deferred into `RQ-02`) | `H1`, `H2`, `GAP-01` | **Theoretical Bar:** Any test-time state update must prove capabilities beyond equivalent linear attention / `BL-02`. |
| **DeepSeek-V3.2 (`DSA`), V4 (`CSA/HCA`), `GLM-4.5/4.6`** — MoE + sparse attention (`128K`–`1M`) | `RQ-07`, `RQ-08` | `GAP-01`, `GAP-05` | **Token-Centric Scaling Reference:** Confirms sparse attention extends intra-window length without solving cross-session learning or non-AR inference. |
| **Universal Transformer (`1807.03819`)** — Tied-weight recurrent depth + ACT halting | `RQ-04` | `H4`, `GAP-02` | **Inference Baseline Control (`E00.4`):** Separates iterative representation refinement per query from cross-session persistent state. |
| **Dohare et al. (*Nature* 2024)** — Dead units, rank collapse & Continual Backprop | `RQ-05`, `RQ-02` | `H5`, `GAP-04` | **Core Plasticity Baseline (`E00.5`):** Establishes that persistence without plasticity renewal degrades adaptability. |
| **Titans (`2501.00663` incl. App C)** — Surprise + momentum + weight decay; linear `LMM = Gated DeltaNet` | `RQ-01`, `RQ-02`, `RQ-05` | `H1`, `H2`, `H5`, `GAP-01` | **Primary Adaptive Reference:** Highlights decay $\alpha_t$ & surprise momentum, while exposing unverified behavior under contradictions (`E00.3`) and long-horizon shifts (`E00.5`). |
| **Nested Learning / Hope (`2512.24695` §§7–9)** — Multi-rate `CMS` + self-modifying sequence model | `RQ-03` | `H3`, `GAP-03` | **Multi-Timescale Reference (`E00.6`):** Narrows `GAP-03` claim; tests whether `CMS` gains transfer from AR LMs to non-autoregressive synthetic worlds. |

---

## 3. Five-Property Decomposition of Continual Adaptation

Reconciling `Dohare et al. (2024)`, `Yang et al. (2026)`, `Engram (2026)`, and `TTT-KV (2026)` establishes five distinct properties that must be measured independently (`ADR-004`):
1. **State Persistence:** Does prior information survive session boundaries? (`E00.1`, $\Delta_{\text{persist}}$ vs. $\delta_{\text{persist}}$)
2. **Plasticity:** Can the system incorporate genuinely new information late in a stream? (`E00.5`, $P_{\text{late}}$, $\Delta_{\text{plast}}$, dead units)
3. **Selective Revision:** Can it revise outdated or contradicted facts? (`E00.3`, revised-fact accuracy & $\text{AUROC}_{\text{contra}}$)
4. **Interference Resistance:** Does new learning spare unrelated prior knowledge? (`E00.3` uncontradicted retention, `E00.5` $F_T$ / $\text{BWT}$)
5. **State Stability:** Does the representation remain well-conditioned rather than collapsing or blowing up? (`E00.1`/`E00.4`, $C_{\text{state}}$ paired with inter-query variance)

---

## 4. Scope Containment Verdict (`RQ-09` Deferred per `ADR-008`)

Although separating **state-level adaptation**, **memory-level consolidation**, and **structural learning** (`CHARTER.md`) is conceptually sound, project-owner review confirms introducing an unapproved ninth RQ prematurely expands the programme. Under `ADR-008`, those three learning strata are investigated cleanly within **`RQ-02`**, **`RQ-03`**, and **`RQ-05`**, preserving **`RQ-01`–`RQ-08`** as the canonical 8 Supporting Research Questions (`≥ 4/8 = 50%` 200-day target).
