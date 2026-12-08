# Specification — Compute Feasibility Assessment (`P00.0`)

> **Verification Date:** 2026-12-07  
> **Rule:** Hardware numbers below were directly inspected in this environment (`lscpu`, `free -h`, `nvidia-smi`, `python3 --version`, `uv --version`).

---

## 1. Verified Local Hardware & Software Profile

| Component | Measured Specification | Implication for RE:Memorise |
| :--- | :--- | :--- |
| **CPU** | `AMD Ryzen 7 5800H with Radeon Graphics` (8 physical cores / 16 threads, x86_64, AVX2/FMA) | Fast vectorized CPU execution for small/medium PyTorch or NumPy tensor workloads; supports multi-seed parallel runs across worker threads. |
| **Memory** | `14 GiB` physical RAM (`~8.9 GiB` available under desktop + Obsidian load) + `14 GiB` swap | Plenty of headroom for synthetic tasks (`<1 GiB` per run); prohibits loading multi-billion-parameter LLMs locally (aligned with Charter §6!). |
| **Discrete GPU** | **None detected** (`nvidia-smi: command not found`) | **Hard Constraint:** All `P01`–`P03` experiments must be strictly CPU-feasible. Custom Triton/CUDA fused scan kernels (such as Mamba's GPU SRAM scan) cannot run natively as GPU benchmarks; CPU PyTorch reference scans/loops must serve for small synthetic experiments. |
| **Runtime** | Linux, `Python 3.14.10`, `uv 0.5.9`, `git`, `gh` CLI | Clean reproducible virtual environment isolation (`uv`) when `P01` unlocks `src/`. |

---

## 2. CPU-First Experimental Sizing Budget (`P01` – `P03`)

To enable rapid hypothesis-falsification cycles within a **200-day research horizon** without GPU dependence:

| Budget Dimension | Target Bound per Experimental Condition | Rationale |
| :--- | :--- | :--- |
| **Model Parameter Count** | $10^4$ to $5 \times 10^5$ parameters (10K–500K) | Trains and evaluates cleanly in seconds-to-minutes per seed on 8-core Ryzen 7 CPU. |
| **Persistent State Footprint** | $64$ to $4096$ float32 dims ($0.25\text{ KB}$ – $16\text{ KB}$) | Forces genuine compression (`GAP-05`) and clean state-efficiency comparisons (`RQ-08`). |
| **Stream Horizon (`E00.5`)** | $500$ to $5000$ synthetic steps/tasks | Long enough to induce Dohare et al.-style plasticity loss & catastrophic forgetting while finishing in $<5\text{ min}$ per seed on CPU. |
| **Multi-Seed Reproducibility** | `5` pilot seeds (`0–4`) + `10` confirmatory seeds (`5–14`) per `ADR-009` / `ADR-010` | Frozen split separation without prohibitive compute queues (power remains unit-of-analysis dependent). |

---

## 3. Conclusion on Compute Feasibility

**Feasible (`PASS`):** Because Charter Part II §6 explicitly forbids beginning with large language datasets and mandates small controlled synthetic environments, the local `AMD Ryzen 7 5800H` / `14 GiB RAM` CPU workstation is **well-matched** to `P00`–`P03` scientific investigations, provided model scales remain inside the $10\text{K}$–$500\text{K}$ parameter regime and raw datasets remain synthetic.
