# `RPT-005`: Comparative Architecture Audit - Published Evidence vs. Claims

- **Document ID:** `RPT-005`
- **Work Package:** `P00.5`
- **Date:** 2026-12-07
- **Status:** Draft for P00 Review
- **Companion Matrix:** [`docs/literature/COMPARATIVE_MATRIX.md`](../docs/literature/COMPARATIVE_MATRIX.md)

---

## 1. Purpose of the Audit

Per Charter Part V (**Research Integrity**), RE:Memorise must treat existing architectures as **baselines and sources of mechanisms**, not assumed building blocks, and must explicitly separate:
- `[VERIFIED SOURCE]` What the primary paper actually evaluated and reported,
- `[AUTHOR CLAIM]` What conceptual framing the authors propose, and
- `[INTERPRETATION]` What gaps remain relative to RE:Memorise's tripartite ambition (`Persistence`, `Adaptation`, `Latent Inference`).

---

## 2. Cross-Architecture Tripartite Scorecard

| Architecture | Persistence Across Sessions | Continual Adaptation (Replay-Free) | Non-Autoregressive Latent Inference | Primary Substrate |
| :--- | :---: | :---: | :---: | :--- |
| **Transformer (Standard)** | ❌ Ephemeral KV window | ❌ Frozen weights at test time | ❌ Autoregressive token loop | Token attention |
| **RMT (Bulatov et al., 2022)** | ⚠️ Segment carry via $m$ tokens | ❌ Frozen after BPTT | ❌ Transformer token attention | Token-carried memory slots |
| **Mamba / S6 (Gu & Dao, 2023)** | ⚠️ Sequence hidden state $h_t$ | ❌ Frozen weights after training | ⚠️ Sequential state step, evaluated in AR LM | Selective linear SSM |
| **Titans `MAC`/`MAG`/`MAL` (2025)** | ✅ Long-stream test-time $\mathcal{M}_t$ | ⚠️ Within-stream test-time updates | ❌ Attention hybrids (`SW-Attn` / `Attn`) | Attention + neural memory MLP |
| **Titans `LMM` (2025)** | ✅ Standalone $\mathcal{M}_t$ state | ⚠️ Single-stream gradient updates | ⚠️ Sequence step readout, tested on LM/NIAH | Deep test-time MLP memory |
| **Nested Learning / `Hope` (2025)** | ✅ Multi-rate CMS hierarchy | ✅ Self-modifying multi-rate updates | ⚠️ Tested on AR LM & long-context token benchmarks | Multi-level nested optimization |
| **I-JEPA (Assran et al., 2023)** | ❌ Static offline encoder | ❌ Offline EMA training only | ✅ Latent representation prediction | ViT context/target latent predictor |
| **Modern Hopfield / DeepRC (2020)** | ⚠️ Static stored pattern matrix | ❌ Offline gradient learning | ✅ Single/iterative energy attractor settling | Continuous Hopfield energy |
| **Continual Backprop (Dohare, 2024)** | ⚠️ Tracks online non-stationarity | ✅ Indefinite plasticity via unit renewal | ❌ Standard feed-forward / RL pass | Standard MLP/CNN + CBP |
| **DNC (Graves et al., 2016)** | ⚠️ Episodic external RAM matrix | ❌ BPTT-trained controller | ⚠️ Sequential controller read/write steps | RNN + external RAM |

---

## 3. Core Audit Conclusions

1. **No Existing Audited System Simultaneously Validates All Three Tripartite Properties Under Non-Autoregressive Controls:**
   - Architectures demonstrating **test-time continual updates** (`Titans`, `Hope`) were designed and evaluated primarily in **autoregressive language / token sequence settings**.
   - Architectures demonstrating **non-generative latent prediction / attractor inference** (`I-JEPA`, `Modern Hopfield`) were evaluated in **static offline datasets** without multi-session continual adaptation or contradiction handling.
   - Continual learning interventions solving **plasticity decay** (`Continual Backpropagation`) optimize non-stationary *adaptability* rather than *persistent cross-session relational retention*.
2. **Essential Baseline Selection for `P01+`:**
   - `Mamba`-style selective SSM & `GRU` form the **Recurrent Hidden-State Control (`BL-02`)**.
   - `Titans LMM`-style surprise+decay fast-weight memory and `Hope CMS`-style multi-rate blocks serve as crucial **Test-Time / Multi-Timescale Reference Mechanisms** to test under non-autoregressive synthetic conditions (`E00.1`–`E00.6`).
   - `Modern Hopfield` settling and `JEPA`-style latent discrepancy provide direct candidate mechanisms for `H4` (`E00.4`) and `RQ-06` (`E00.3`).
