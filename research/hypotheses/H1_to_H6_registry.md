# Hypotheses Falsification Registry (`H1` – `H6`)

| Hypothesis | Statement | Falsification Condition | Experiment | Outcome (`Day 000`) |
| :--- | :--- | :--- | :--- | :---: |
| **`H1`** | Persistent latent representations retain useful information across independent sessions. | Performance degrades to matched stateless control (`BL-01`). | `E00.1` | Untested (`P00`) |
| **`H2`** | State transitions incorporate new observations without full historical sequence replay. | Updates consistently require full-history reconstruction/replay (`BL-04 Oracle`). | `E00.2` | Untested (`P00`) |
| **`H3`** | Multi-timescale state evolution improves continual learning. | Zero measurable gain over matched single-timescale baseline (`BL-02`). | `E00.6` | Untested (`P00`) |
| **`H4`** | Inference operates via iterative latent transformations without AR token steps. | Target inference requires token-based intermediate reasoning chains. | `E00.4` | Untested (`P00`) |
| **`H5`** | Native latent-state system balances retention and adaptation. | Retention improvements destroy plasticity, or plasticity improvements destroy retention. | `E00.3`, `E00.5` | Untested (`P00`) |
| **`H6`** | Persistent state supports generalization to incomplete or unseen observations. | Performance $\le$ relevant nonpersistent-state controls (`BL-01`, `BL-05`). | `E00.1`, `E00.4`, `E00.5` (`Conditional` per `ADR-010`) | Untested (`P00`) |
