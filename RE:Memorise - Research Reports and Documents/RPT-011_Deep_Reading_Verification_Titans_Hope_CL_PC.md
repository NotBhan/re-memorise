# `RPT-011`: Deep Reading Verification — Titans Appendix C, Hope §§7–8, Continual Learning & Predictive Coding

- **Document ID:** `RPT-011`
- **Date:** 2026-12-07
- **Status:** Verified Primary-Source Report (`P00` Freeze Intact; `Implementation Scope: FROZEN`)

---

## 1. `Titans` Appendix C (`arXiv:2501.00663`)

Extracted directly from `arXiv:2501.00663` HTML (`Appendix C: Long-term Memory Module (LMM) as a Sequence Model`):

1. **Exact Equations (Eqs. 32–33):** For a linear matrix memory $\mathcal{M}_t = W_t \in \mathbb{R}^{d_{\text{in}} \times d_{\text{in}}}$ minimizing associative loss $\ell(\mathcal{M}; x_t) = \frac{1}{2}\|\mathcal{M}_t \mathbf{k}_t - \mathbf{v}_t\|_2^2$:
   $$\mathcal{M}_t = \texttt{diag}(1 - \alpha_t)\mathcal{M}_{t-1} + S_t, \qquad S_t = \texttt{diag}(\eta_t)S_{t-1} - \texttt{diag}(\theta_t)\big(\mathcal{M}_{t-1}\mathbf{k}_t^\top \mathbf{k}_t - \mathbf{v}_t^\top \mathbf{k}_t\big)$$
2. **Exact Mathematical Equivalences Proven in Appendix C:**
   - **Gated DeltaNet (`Yang et al., 2024`):** Setting $\eta_t = 0$ makes linear `LMM` identical to Gated DeltaNet ($\mathbf{S}_{t+1} = \mathbf{S}_t(\mathbf{I}-\theta_t \mathbf{k}_t \mathbf{k}_t^\top) + \theta_t \mathbf{v}_t \mathbf{k}_t^\top$ with weight decay). `LMM` generalizes it via momentum ($\eta_t > 0$), deep MLP memory, and inter-chunk non-linear recurrence.
   - **Longhorn (`Liu et al., 2024`):** Uses implicit online update $\delta_t = \frac{\theta_t}{1+\theta_t \mathbf{k}_t \mathbf{k}_t^\top}$ without an explicit forget gate, risking faster capacity overflow.
   - **TTT (`Sun et al., 2024`):** Lacks both a forget/weight-decay mechanism and past-surprise momentum ($\eta_t$), and had not evaluated deep non-linear memory ablations with layer-wise parameters.
3. **RE:Memorise Audit Takeaway:** `Titans` establishes that forgetting decay ($\alpha_t$) and momentum ($S_t$) matter empirically inside long sequence streams, yet its inner loss remains pairwise key-value regression rather than cross-session belief revision (`E00.3`) or non-autoregressive multi-hop latent settling (`E00.4`).

---

## 2. `Nested Learning / Hope` Sections 7–8 (`arXiv:2512.24695`)

Extracted directly from `arXiv:2512.24695` HTML (`Section 7: Continuum Multi-Timescale Memory System` & `Section 8: Hope`):

1. **Section 7 — Continuum Memory System (CMS, Eqs. 70–74):**
   - Replaces the static Transformer MLP block with a chain of frequency-stratified blocks $\texttt{MLP}^{(f_1)}, \dots, \texttt{MLP}^{(f_k)}$ where block $\ell$ updates only when $i \equiv 0 \pmod{C^{(\ell)}}$:
     $$\boldsymbol{\theta}_{i+1}^{(f_\ell)} = \boldsymbol{\theta}_i^{(f_\ell)} - \begin{cases}\sum_{t=i-C^{(\ell)}}^{i}\eta_t^{(\ell)} f(\boldsymbol{\theta}_t^{(f_\ell)}; \bm{x}_t) & \text{if } i \equiv 0 \pmod{C^{(\ell)}}\\ 0 & \text{otherwise}\end{cases}$$
   - Defines three CMS wiring topologies (**Nested**, **Sequential**, and **Independent Head-wise** aggregation) plus **Ad-hoc Level Stacking (§7.3)** initializing CMS blocks from pretrained LLM weights (`Llama3-8B/3B` in §9.1).
   - Argues forgetting is mitigated via a **time-dimension loop**: knowledge forgotten in fast block $\texttt{MLP}^{(f_s)}$ remains in slower block $\texttt{MLP}^{(f_{s'})}$ ($s' < s$) and feeds back into initial states.
2. **Section 8 — `Hope` (Self-Referential Titans + CMS, Eqs. 76–97):**
   - Unlike standard Transformers with frozen projections $W_{\bm{k}}, W_{\bm{v}}, W_{\bm{q}}$, `Hope` makes every projection and gating map adaptive in-context ($\mathcal{M}_\square$ for $\square \in \{\bm{k}, \bm{v}, \bm{q}, \eta, \alpha, \text{memory}\}$), generating its own targets $\hat{\bm{v}}_{\square, t} = \mathcal{M}_{\square, t-1}(\bm{v}_t)$ and applying delta+decay updates:
     $$\mathcal{M}_{\square, t} = \mathcal{M}_{\square, t-1}(\alpha_t \mathbf{I} - \eta_t \bm{k}_t \bm{k}_t^\top) - \eta_t \nabla \mathcal{L}_{\mathcal{M}_{\square, t-1}}(\mathcal{M}_{\square, t-1}; \bm{k}_t, \hat{\bm{v}}_{\square, t})$$
     followed by the CMS MLP chain.
3. **Claims vs. Experimental Reality (§9):**
   - `Hope` demonstrates gains over `ICL`, `EWC`, `InCA`, `Titans`, and `Transformer++` on text class-incremental benchmarks (CLINC, Banking, DBpedia via `Llama-3` + 15B continual tokens) and autoregressive language modeling (`760M/1.3B` on FineWeb-Edu).
   - **Open Gaps:** Tested exclusively in language/token-sequence pipelines; leaves **non-autoregressive latent inference (`H4`)**, **Dohare-style long-horizon plasticity decay (`E00.5`)**, and **explicit contradiction vs. novelty calibration (`E00.3`)** untested.

---

## 3. Secondary Continual-Learning & Predictive-Coding Verification

| Paper | Exact Authors & Venue | Verified Contribution | Limitation / Role for RE:Memorise |
| :--- | :--- | :--- | :--- |
| **`GEM` (`1706.08840`)** | David Lopez-Paz, Marc'Aurelio Ranzato (NeurIPS 2017) | Introduces `BWT`/`FWT` transfer metrics and multi-constraint QP gradient projection using episodic buffers. | QP scales poorly with task count $t$; relies on raw sample buffer (`A-GEM` simplifies to 1 constraint). |
| **`DER++` (`2004.07211`)** | Pietro Buzzega, Matteo Boschini, Angelo Porrello, Davide Abati, Simone Calderara (NeurIPS 2020) | *Dark Experience Replay*: mixes sample rehearsal with logit distillation along optimization trajectory for task-free General CL (`GCL`). | Strong **`BL-04` replay baseline** under gradual/abrupt shifts (`E00.5`), though reliant on stored past inputs/logits. |
| **`Synaptic Intelligence` (`1703.04200`)** | Friedemann Zenke, Ben Poole, Surya Ganguli (ICML 2017) | Estimates synapse importance online along training path integrals without requiring task-boundary Fisher passes like `EWC`. | Regularization still accumulates parameter stiffness over long horizons, risking loss of plasticity (`E00.5`). |
| **`Predictive Coding Survey` (`2308.07870`)** | Tommaso Salvatori, Ankur Mali, Christopher L. Buckley, Thomas Lukasiewicz, Rajesh P. N. Rao, Karl Friston, Alexander Ororbia (2023) | Synthesizes PC variational free-energy minimization, asynchronous local updates, and gradient equivalence to backprop. | Standard PC minimizes raw sensory reconstruction errors unless restricted to abstract latent targets (`JEPA`); continual forgetting across sessions remains open. |
