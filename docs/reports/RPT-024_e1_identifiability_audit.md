# `RPT-024`: Adversarial Mathematical Audit of `E1` Value Encoding and Identifiability

- **Report ID:** `RPT-024`
- **Date:** `2026-12-20`
- **Document Role:** Independent mathematical and scientific audit of the `E1` mutual-information argument in [`RPT-023`](RPT-023_scientific_resolution_analysis.md) (no architecture selection, no ADR ratification, no spec edit, no implementation)
- **Audited Sources:** [`RPT-023`](RPT-023_scientific_resolution_analysis.md), [`RPT-022`](RPT-022_scientific_decision_dossier.md), [`RPT-021`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md), [`p00_synthetic_task_schemas.md`](../specifications/p00_synthetic_task_schemas.md), [`p00_baseline_operational_parity_spec.md`](../specifications/p00_baseline_operational_parity_spec.md), [`p01_software_architecture_and_interface_spec.md`](../specifications/p01_software_architecture_and_interface_spec.md) (`P01 v1.2.1`), [`E00_1`](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/E00_1_persistence_protocol.md) to [`E00_4`](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/E00_4_compressed_inference_protocol.md), [`RPT-003`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-003_Mathematical_Foundations_of_Latent_State_Systems.md), and [`formal_definitions.md`](../../research/mathematical_models/formal_definitions.md)
- **Governance Posture:** `Implementation Scope: FROZEN` (`0` `.py` files in `src/`, `tests/`, `experiments/`); active baseline unchanged (`P01 v1.2.1 — ERRATA RECONCILIATION`, `ADR-012`).
- **Method:** Pure mathematical derivation and source audit. No numerical simulation is substituted for proof.

---

## 1. Executive conclusion

**Central question:** Does independent per-world Haar rotation without labels actually make fixed-head class decoding impossible under the complete permitted learning and inference conditions, or does `RPT-023`'s argument establish only marginal information loss when the rotation is unknown?

**Short answer:** `RPT-023`'s equation $I(k; \mathbf{v}_k^{(w)}) = 0$ is valid **marginally** under explicit assumptions (including an unstated equal-norm requirement), and it **does** imply impossibility of global class-index recovery after unlabeled adaptation **only if** four extra conditions hold jointly across the full world stream: (i) random uniform column permutation $\pi_w$ or an $S_V$-symmetric Gram matrix $G_0$, (ii) uniform class priors $p(k)$, (iii) vertex/index-exchangeable relational and episode structure, and (iv) no canonical index ordering leaked by presentation order. Because `RPT-023 §4.2` omits several of these conditions, conflates `"and/or"` between rotation and permutation, and does not separate entity codebooks ($E > d+1$, where $S_E$-symmetric distinct Gram matrices cannot exist in $\mathbb{R}^d$) from value/node codebooks ($V \le d$), **`RPT-023` overstates what it actually proves.**

### Required verdicts on the five conclusion questions

| Question | Required Status | Audit Verdict |
| :--- | :---: | :--- |
| **1. Is the current $I(k; \mathbf{v}_k^{(w)}) = 0$ argument mathematically correct under its stated assumptions?** | **`ESTABLISHED UNDER EXPLICIT ASSUMPTIONS`** | Valid marginally for a single vector when $Q_w \sim \operatorname{Haar}(O(d))$, $Q_w \perp (k, D_{\text{meta}})$, and all canonical prototypes have equal Euclidean norm $\|\mathbf{e}_k\|_2 = r$ (note equal norm was unstated in `RPT-023`). |
| **2. Does that result establish impossibility of identity recovery after unlabeled adaptation?** | **`NOT ESTABLISHED`** | Marginal zero mutual information $I(k; \mathbf{v}_k^{(w)}) = 0$ does not entail joint zero mutual information $I(k; \mathcal{O}_w) = 0$ over an unlabeled stream. Full-stream impossibility additionally requires $\pi_w \sim \operatorname{Unif}(S_V)$ or $S_V$-symmetric $G_0$, shuffled observation order, uniform $p(k)$, and exchangeable relational/graph structure. Moreover, impossibility applies only to **global index $k$**, never to relative identity, unlabeled codebook sets, or vector retrieval. |
| **3. Does the current `E1` conclusion overstate what has been proven?** | **`ESTABLISHED`** | `RPT-023 §4.2` overstates by: (a) omitting the equal-norm condition, (b) writing `"and/or columns are randomly permuted"` without proving Gram-matrix symmetry when only $Q_w$ acts, (c) omitting uniform-prior and graph-exchangeability conditions, and (d) not distinguishing `E00.2`'s orthonormal $V=24$ basis from unspecified value norms/symmetries in `E00.1`/`E00.3`/`E00.4` and overcomplete entity sets ($E > 25$ in $\mathbb{R}^{24}$). |
| **4. Can the `E1` question be resolved from existing frozen specifications?** | **`SPECIFICATION INSUFFICIENT`** | Frozen `P00` does not specify the distribution of `Q_w` for `E00.1`-`E00.4`, equal prototype norms, whether `symbol pool permutation` (`p00 §1.1 L25`) permutes `target_class` vs. geometry only, Gram symmetry of `B_0`, vertex exchangeability of `E00.2`/`E00.4` graphs, whether `Y` in `RPT-003` is a class index or vector, `E00.1` `E_dist` `value_proj` semantics, or `BL-04` parity rules under `S2`. |
| **5. Which exact owner decisions, if any, remain necessary?** | **`ESTABLISHED`** | Seven explicit owner decisions remain necessary (see §12). No encoding design is selected or recommended here. |

---

## 2. Exact `E1` problem reconstruction

The ten elements below are extracted directly from the frozen `P00` specs, `P01 v1.2.1`, `E00_1`-`E00_4`, `RPT-003`, `formal_definitions.md`, `RPT-021`, `RPT-022`, and `RPT-023`. Every gap is marked explicitly.

1. **What constitutes an entity/value identity ($k$):**
   - `E00.1`: $E=32$ entities, $A=4$ attributes, $V=16$ categorical values (`p00 §3.1 L128`), plus disjoint $|\mathcal{E}_{\text{dist}}|=32$. `VerifierOracleRecord` expects integer `target_class` (`p00 §2.2 L74`, `P01 §3 L125`, range `0..15` per `RPT-021 §2 L49`).
   - `E00.2`: $V=24$ graph nodes, $R=3$ relations (`p00 §3.2 L141`). Expected `target_class` range `0..23` (`RPT-021 §2 L51`).
   - `E00.3`: Disjoint entity pools $\mathcal{E}_A$ (`N_A=8`), $\mathcal{E}_B$ (`N_B=16`), $\mathcal{E}_C$ (`N_nov in [8,16]`), shared $\mathcal{A}_w$ (`|A_w|=4`, `ADR-011 D2a`); value cardinality `V=16` implied by `1/16` anti-saturation chance check in `P01 §7.2 L227` (not explicitly stated as `V=16` in `p00 §3.3` or `E00_3`).
   - `E00.4`: Entity count $E$ and value/target class count are **UNSPECIFIED** in `p00 §3.4` and `E00_4` (`RPT-021 §2 L56` lists `0..23`, while `p00 §3.4 L173` sets `src_entity_proj (20d)` and `dst_entity_proj (20d)`).
2. **How the canonical value representation ($\mathbf{e}_k$) is constructed:**
   - **UNSPECIFIED** for `E00.1`, `E00.3`, and `E00.4` value/entity vectors (`p00 §1.2 L30` says only `"world-remapped orthogonal or equiangular codebook vectors"`).
   - `E00.1` entities (not values) enforce $\max_{i \neq j} |\langle u_i, u_j \rangle| \le 0.35$ in $\mathbb{R}^{24}$ via Hadamard-subsampled or equiangular optimization (`p00 §3.1 L129`, `ADR-011 D3-2`); **prototype norm $\|\mathbf{e}_k\|_2$ is not written explicitly**, though cosine inner-product notation presupposes unit norm.
   - `E00.2`: Nodes explicitly use an `"orthonormal world basis in R^24"` (`p00 §3.2 L141`), fixing $\|\mathbf{e}_k\|_2 = 1$ and $G_0 = I_{24}$.
   - `E00.3`: Entities use `"the shared equiangular R^24 world codebook"` (`E00_3 L11`); **value vector construction is UNSPECIFIED**.
3. **How world-specific transformations ($Q_w$) are sampled:**
   - **UNSPECIFIED for `E00.1`-`E00.4` values/entities.** Haar orthogonal sampling $Q \in O(d)$ is explicitly specified in `P00` only for `E00.5` (`Q_A in O(23)`, `Q_B in O(24)`, `e00_5_h6 §2.1 L42`) and `E00.6` (`56 x 56` `Q_mix`, `p00 §3.6 L192`, `ADR-011 D3-6`). `RPT-023 §4.2 L107` **assumed** $Q_w \sim \operatorname{Haar}(O(d))$ as the formalization of `p00 §1.2 L30` (`"world-remapped"`).
   - `p00 §1.1 L25` also names `"symbol pool permutation"` inside `world_seed`, leaving ambiguous whether permutation $\pi_w$ relabels canonical prototypes relative to `target_class` or only permutes entity/symbol assignment before rotating.
4. **Whether $Q_w$ is fixed within a world:**
   - **YES** (`p00 §1.1 L25`: `world_seed` fixes static world codebook; `P01 §2.1 L77-82`: `world_geometry` and `codebook` derive from `world_seed`, invariant across `split`, `seed_id`, `condition_tag`, and `episode_id`).
5. **Whether transformations are independent across worlds:**
   - **YES (by design)** (`p00 §1.1 L21, L25`: worlds `0-99`, `100-124`, `125-149` are disjoint with zero shared entities/codebooks/topologies; `P01 §2.1 L66`: independent `SHA256_u64` `world_seed` per `(exp_id, world_id)`).
6. **Whether the learner knows the transformation distribution:**
   - Meta-training exposes `worlds 0-99` (`p00 §1.1 L21`), so an optimal outer learner can learn the *marginal distribution* of $Q_w$ and canonical $B_0$ (if shared before rotation), **not** the specific held-out draw $Q_w$ for `w in 100..149`.
7. **Whether the learner observes multiple transformed values from the same world:**
   - **YES.** `E00.1` presents $N_{\text{facts}} \in \{8, 16, 24\}$ triples in $\mathcal{S}_1$ (`p00 §3.1 L130`); `E00.2` presents $T \in \{12, 24, 36\}$ edges (`p00 §3.2 L141`); `E00.3` presents `N_A=8` ($K_{\text{rep}} \in \{3, 5\}$), `N_B=16`, and `N_nov` items (`p00 §3.3 L151-153`); `E00.4` presents multi-session atomic edges (`p00 §3.4 L171-173`).
8. **Whether the learner can retain information across episodes:**
   - **Across sessions within an episode/run: YES** (`PersistentStateBundle` survives `session_boundary_before`, bounded by `C_byte in {256, 1024, 4096, 16384}` B, `P01 §4.2, §5`).
   - **Across distinct `episode_id` runs of the same `world_id`: NO** (fresh run initialized from `init_seed`, `P01 §2.1 L89`, no cross-run carry).
9. **Whether labels, supervision, paired observations, or relational structure are available:**
   - *External class labels:* **UNSPECIFIED** in `E00.1`-`E00.4` (`S2` is `CONDITIONAL — NOT RATIFIED`). Only `BL-04` parity (`parity §3 L76`) cites `[x_f32(128), y_f32(24)]` (`Head CE`).
   - *Paired observations within a packet:* **YES** (e.g., `(entity_proj, attr_proj, value_proj)` in `E00.1`/`E00.3`; `(src, rel1, dst)` in `E00.2`/`E00.4` when `is_query == 0`).
   - *Relational structure:* **YES** in `E00.2` (DAG with branching decoys, `ADR-011 D3-3`), `E00.3` (repeated `(e, a)` pairs, Phase 1/2), and `E00.4` (multi-branch compositional graph, `ADR-011 D3-4`). In `E00.1`, triples are conflict-free (`p00 §3.1 L130`), giving entity-attribute-value pairing but no inter-value graph edges.
10. **What the fixed-head decoder receives and what remains fixed across worlds:**
    - Outer weights $(\theta, \phi, \psi)$, including the `d_out = 24` readout head (`parity §1 L17`), are fixed across all 25 worlds inside a seed (`P01 §2.1 L89`).
    - At query time (`is_query == 1`), `value_proj` / `dst_node_proj` / `dst_entity_proj` is zeroed (`p00 §3.1-3.4`). The readout receives `(z_t, M_t, q_t)` (abstractly $\hat{y}_t = H_\psi(z_t, M_t, q_t)$, `RPT-003 §1 L26`, `formal_definitions.md L8`).
    - **UNSPECIFIED:** Whether $\mathcal{Y}$ in `RPT-003` represents fixed integer class indices `0..V-1` or continuous prototype vectors in $\mathbb{R}^{d_{\text{val}}}$.

---

## 3. Assumption ledger

| ID | Assumption | Stated in `P00`/`P01`? | Stated in `RPT-023 §4.2`? | Needed For |
| :---: | :--- | :---: | :---: | :--- |
| **A-1** | $Q_w \sim \operatorname{Haar}(O(d))$ independent across worlds `0-99` vs. `100-149` | **No** (only `E00.5`/`E00.6` specify Haar) | Yes (`L107`) | Marginal $I(k; \mathbf{v}_k^{(w)}) = 0$ |
| **A-2** | $Q_w \perp k$ (rotation does not depend on target class) | Implicit (`world_seed` independent) | Implicit | Marginal $I(k; \mathbf{v}_k^{(w)}) = 0$ |
| **A-3** | Equal Euclidean norm $\|\mathbf{e}_k\|_2 = r$ for all $k$ | Only `E00.2` (`orthonormal`) | **No (unstated!)** | Marginal $I(k; \mathbf{v}_k^{(w)}) = 0$ |
| **A-4** | Target `k` is mapped via independent $\pi_w \sim \operatorname{Unif}(S_V)$ **OR** canonical Gram matrix $G_0 = B_0^\top B_0$ satisfies $\operatorname{Aut}(G_0) = S_V$ (plus unordered observation set) | Only `E00.2` ($G_0 = I_{24}$); `p00 §1.1` mentions `"symbol pool permutation"` ambiguously | Conflated as `"and/or"` (`L111`) | Joint $I(k; \mathcal{S}_w, \mathbf{v}_k^{(w)}) = 0$ |
| **A-5** | Presentation order is randomized (does not emit index `0, 1, ..., V-1` sequentially) | Implicit (`P01 §2.1 L84` `presentation_order`) | **No (unstated!)** | Joint $I(k; \mathcal{O}_w) = 0$ |
| **A-6** | Uniform marginal class prior $p(k) = 1/V$ (identical frequency profile across classes) | **No** (`E00.1`-`E00.4` omit uniformity proof; `E00.5` only proves uniform `1/16`) | **No (unstated!)** | Joint $I(k; \mathcal{O}_w) = 0$ |
| **A-7** | Vertex/index-exchangeable relational, graph, and phase generation (node roles uncorrelated with index $k$) | **No** (DAG node labeling rule unspecified in `E00.2`/`E00.4`) | **No (unstated!)** | Joint $I(k; \mathcal{O}_w) = 0$ with relations |
| **A-8** | Zero external labels (`LearningFeedback = None`) during eval world `w` | Ambiguous (`S2` open; `BL-04` mentions `[x, y]`) | Yes (`L107`) | Unlabeled regime |
| **A-9** | Fixed outer readout head maps to global integer index `k` (`0..V-1`), not world-local vector | Implicit in `target_class: int` / `Head CE` / `P01 §3` | Yes (`L108`) | Fixed-head decoding barrier |

---

## 4. Mathematical audit of marginal and conditional mutual information

Let canonical prototypes be columns of $B_0 = [\mathbf{e}_0, \dots, \mathbf{e}_{V-1}] \in \mathbb{R}^{d \times V}$, assumed distinct ($\mathbf{e}_i \neq \mathbf{e}_j$ for $i \neq j$). Let $D_{\text{meta}}$ denote all observations from meta-training worlds $0\text{-}99$, let $Q_w \in O(d)$ be world $w$'s orthogonal map, and let $\pi_w \in S_V$ be an optional column permutation matrix $P_{\pi_w}$ with $(P_\pi)_{j,k} = \delta_{j,\pi(k)}$. Consider two distinct generative conventions:
- **Model M1 (pure rotation, no index permutation):** $B_w = Q_w B_0$, $\mathbf{v}_k^{(w)} = Q_w \mathbf{e}_k$.
- **Model M2 (rotation plus independent uniform permutation):** $B_w = Q_w B_0 P_{\pi_w}$, $\mathbf{v}_k^{(w)} = Q_w \mathbf{e}_{\pi_w(k)}$, $\pi_w \sim \operatorname{Unif}(S_V)$ independent of $Q_w$.

*(Note: A third degenerate convention, labeling `target_class` with the pre-permutation canonical column index $\pi_w(k)$ instead of post-permutation index $k$, reduces algebraically to Model M1 with shuffled presentation order.)*

### 4.1 Quantity A: Marginal mutual information $I(k; \mathbf{v}_k^{(w)})$

**Theorem 1 (Marginal Haar invariance).** Under assumptions **A-1, A-2, A-3** ($\|\mathbf{e}_k\|_2 = r > 0$ for all $k$, $Q_w \sim \operatorname{Haar}(O(d))$ independent of $(k, D_{\text{meta}})$), both M1 and M2 satisfy:
$$I\big(k;\; \mathbf{v}_k^{(w)}\big) = I\big(k;\; \mathbf{v}_k^{(w)} \mid D_{\text{meta}}\big) = 0.$$

**Proof.** Fix any $k \in \{0, \dots, V-1\}$. In M1, since $\|\mathbf{e}_k\|_2 = r$ and $O(d)$ acts transitively on the sphere $S^{d-1}(r)$, pick any $g_k \in O(d)$ with $g_k \mathbf{u}_r = \mathbf{e}_k$, where $\mathbf{u}_r = (r, 0, \dots, 0)^\top$. By right-invariance of Haar measure on the compact group $O(d)$ ($Q_w g_k \stackrel{d}{=} Q_w$):
$$\operatorname{Law}(\mathbf{v}_k^{(w)} \mid k, D_{\text{meta}}) = \operatorname{Law}(Q_w g_k \mathbf{u}_r) = \operatorname{Law}(Q_w \mathbf{u}_r) = \operatorname{Unif}(S^{d-1}(r)).$$
Because the conditional distribution is independent of $k$, $\mathbf{v}_k^{(w)} \perp k \mid D_{\text{meta}}$, so $I(k; \mathbf{v}_k^{(w)} \mid D_{\text{meta}}) = 0$. The same holds in M2 by conditioning first on $\pi_w$ and integrating out $\pi_w$. $\square$

**Sharp failure modes of Theorem 1:**
- **Unequal norms (A-3 violated):** Because $\|Q_w \mathbf{e}_k\|_2 = \|\mathbf{e}_k\|_2$ is $O(d)$-invariant, if norms differ across $k$, then by the data-processing inequality $I(k; \mathbf{v}_k^{(w)}) \ge I(k; \|\mathbf{e}_k\|_2) > 0$.
- **Non-Haar $Q_w$ (A-1 violated):** If $Q_w$ concentrates on a proper subgroup of $O(d)$ (e.g., signed coordinate permutations or a restricted cone), marginal densities differ across $k$ unless every $\mathbf{e}_k$ lies in a single orbit of that subgroup.

**Verdict on `RPT-023`'s marginal claim:** **`ESTABLISHED UNDER EXPLICIT ASSUMPTIONS`** (`A-1`, `A-2`, `A-3`).

### 4.2 Quantity B: Conditional mutual information $I(k; \mathbf{v}_k^{(w)} \mid Q_w)$

**Theorem 2 (Conditional invertibility).** Assume canonical prototypes $\{\mathbf{e}_0, \dots, \mathbf{e}_{V-1}\}$ are distinct and deterministic given $D_{\text{meta}}$.
- **Under M1 (no independent $\pi_w$):** Because $Q_w \in O(d)$ is bijective ($Q_w^\top Q_w = I_d$), $\mathbf{e}_k = Q_w^\top \mathbf{v}_k^{(w)}$ is a deterministic bijection of $(\mathbf{v}_k^{(w)}, Q_w)$, so $H(k \mid \mathbf{v}_k^{(w)}, Q_w) = 0$ and:
  $$I\big(k;\; \mathbf{v}_k^{(w)} \mid Q_w\big) = H(k \mid Q_w) = H(k) = \log_2 V \quad (\text{uniform } k).$$
- **Under M2 (independent $\pi_w \sim \operatorname{Unif}(S_V)$):** Knowing $Q_w$ reveals $\mathbf{e}_{\pi_w(k)} = Q_w^\top \mathbf{v}_k^{(w)}$, which still carries zero information about $k$ because $\pi_w(k) \mid k \sim \operatorname{Unif}(\{0, \dots, V-1\})$:
  $$I\big(k;\; \mathbf{v}_k^{(w)} \mid Q_w\big) = 0, \qquad I\big(k;\; \mathbf{v}_k^{(w)} \mid Q_w, \pi_w\big) = H(k) = \log_2 V.$$

Thus, rotating by $Q_w$ **never destroys** identity information microscopically (it is an exact isometry: $I(k; \mathbf{v}_k^{(w)} \mid Q_w) = H(k)$ under M1). Marginal zero information arises solely from marginalizing out the unknown nuisance variable $Q_w$ (and/or $\pi_w$).

---

## 5. Unsupervised adaptation and identifiability analysis

Now suppose a learner observes a **full unlabeled stream** $\mathcal{O}_w = (\mathbf{x}_1, \dots, \mathbf{x}_T)$ from world $w$ containing multiple transformed prototypes from $B_w$ (no external class integer $k$), and then receives a query whose answer corresponds to prototype $\mathbf{v}_k^{(w)}$.

### 5.1 Separating five non-equivalent recovery targets

| Target | Definition | Identifiable Without Labels Under M1 ($Q_w$ Only)? | Identifiable Without Labels Under M2 ($Q_w$ + $\pi_w$)? |
| :--- | :--- | :--- | :--- |
| **1. Transformation $Q_w$** | Exact matrix $Q_w \in O(d)$ | Up to $\operatorname{Aut}(G_0)$ and orthogonal complement $O(d - \operatorname{rank}(B_{\text{obs}}))$. **Unique** if $\operatorname{rank} = d$ (or $d-1$ in $SO(d)$) and $\operatorname{Aut}(G_0) = \{I\}$ (known $B_0$). | Up to $\operatorname{Aut}(G_0)$ and complement (if $\operatorname{Aut}(G_0) = \{I\}$ and $B_0$ known, $Q_w$ *is* recoverable from the unlabeled set by rigid point-set matching, though column index $k$ is still lost!). |
| **2. Unlabeled codebook set $\mathcal{S}_w$** | Unordered set $\{\mathbf{v}_0^{(w)}, \dots, \mathbf{v}_{V-1}^{(w)}\} \subset \mathbb{R}^d$ | **Yes** (from repeated draws via clustering / slot storage). | **Yes** (identical set). |
| **3. Relative identity relationships** | Equality $\mathbf{v}_i^{(w)} = \mathbf{v}_j^{(w)}$, inner products $\langle \mathbf{v}_i^{(w)}, \mathbf{v}_j^{(w)} \rangle$, distances, graph topology | **Yes** ($O(d)$ preserves all Gram entries and equality exactly). | **Yes** (exact $O(d)$-invariance and $S_V$-equivariance). |
| **4. Globally consistent class identity $k$** | Exact integer $k \in \{0, \dots, V-1\}$ matching `VerifierOracleRecord.target_class` | **Only if** $\operatorname{Aut}(G_0) \neq S_V$, OR $p(k)$ non-uniform, OR order/roles leak $k$. **Impossible** if $\operatorname{Aut}(G_0) = S_V$ + A-5/A-6/A-7. | **Impossible** under A-5/A-6/A-7 (even if $Q_w$ itself is recovered!). |
| **5. Mapping to fixed class-head outputs** | Function $\hat{f}(\mathcal{O}_w, q) \mapsto k$ matching global index $k$ | Equivalent to Target 4. | Equivalent to Target 4. |

These five targets are **strictly non-equivalent**. Recovering Target 2 or Target 3 does **not** imply Target 4, and under M1 with asymmetric $G_0$, recovering Target 1 **does** unlock Targets 4 and 5 without any labels!

### 5.2 Exact Gram-matrix symmetry theorem (exposing `RPT-023`'s `"and/or"` gap)

**Theorem 3 (Joint set identifiability under M1 vs. M2).** Let $G_0 = B_0^\top B_0 \in \mathbb{R}^{V \times V}$ be the canonical Gram matrix, and let $\operatorname{Aut}(G_0) = \{\pi \in S_V : P_\pi^\top G_0 P_\pi = G_0\}$. Assume **A-1, A-2, A-5, A-6, A-7** (shuffled presentation order, uniform $p(k)$, exchangeable relations), and let $\mathcal{S}_w = \{\mathbf{v}_0^{(w)}, \dots, \mathbf{v}_{V-1}^{(w)}\}$ be the unordered set of prototypes observed in world $w$.

1. **Sufficient symmetry under M1 ($B_w = Q_w B_0$, no $\pi_w$):** If $\operatorname{Aut}(G_0) = S_V$, then for every $\pi \in S_V$, the map $B_0 \mathbf{x} \mapsto B_0 P_\pi \mathbf{x}$ is a linear isometry on $\operatorname{col}(B_0)$ (since $(B_0 P_\pi)^\top (B_0 P_\pi) = P_\pi^\top G_0 P_\pi = G_0$) and extends to some $R_\pi \in O(d)$ satisfying $R_\pi B_0 = B_0 P_\pi$. By right-invariance of Haar measure ($Q_w R_\pi \stackrel{d}{=} Q_w$):
   $$\operatorname{Law}(\mathcal{S}_w, \mathbf{v}_k^{(w)} \mid k) = \operatorname{Law}(\{Q_w R_\pi \mathbf{e}_j\}_j, Q_w R_\pi \mathbf{e}_k) = \operatorname{Law}(\mathcal{S}_w, \mathbf{v}_{\pi(k)}^{(w)} \mid \pi(k)).$$
   Choosing $\pi(k) = k'$ proves $I(k; \mathcal{S}_w, \mathbf{v}_k^{(w)}) = 0$ for all $k, k'$.
2. **Failure under M1 when $\operatorname{Aut}(G_0) \subsetneq S_V$:** Because $B_w^\top B_w = (Q_w B_0)^\top (Q_w B_0) = G_0$ is **strictly invariant** to $Q_w$, observing all vectors in world $w$ lets an unbounded learner reconstruct the exact Gram matrix of the observed set up to an unknown permutation and match it against the canonical $G_0$ (learned from `worlds 0-99`). Whenever $\operatorname{Aut}(G_0) = \{I\}$ (generic non-symmetric frame), **exact index $k$ is 100% identifiable from $\mathcal{S}_w$ with zero labels**, giving $I(k; \mathcal{S}_w, \mathbf{v}_k^{(w)}) = \log_2 V$ even though Theorem 1 gives marginal $I(k; \mathbf{v}_k^{(w)}) = 0$!
3. **Impossibility of $\operatorname{Aut}(G_0) = S_V$ for overcomplete codebooks ($N > d + 1$):** Any $S_N$-symmetric Gram matrix of $N$ distinct unit vectors takes the form $G_0 = (1-c)I_N + c \mathbf{1}\mathbf{1}^\top$ with $c < 1$ (distinctness requires $\|\mathbf{e}_i - \mathbf{e}_j\|_2^2 = 2(1-c) > 0$). Its eigenvalues are $1 - c > 0$ (multiplicity $N - 1$) and $1 + (N-1)c$ (multiplicity $1$). Hence $\operatorname{rank}(G_0) \ge N - 1$. Embedding $G_0$ in $\mathbb{R}^d$ requires $\operatorname{rank}(G_0) \le d$, i.e., **$N \le d + 1$**.
   - Consequently, for **`E00.1` entities ($E=32 > 25$ in $\mathbb{R}^{24}$; Welch bound $\sqrt{8/(24 \times 31)} \approx 0.1037 \ll 0.35$)** and **`E00.3` entities ($E \in [32, 40] > 25$ in $\mathbb{R}^{24}$; Welch bound at $40$ is $\sqrt{16/(24 \times 39)} \approx 0.1307$)**, **no distinct $S_E$-symmetric Gram matrix exists in $\mathbb{R}^{24}$**. Under M1 without $\pi_w$, entity indices are generically fingerprintable from inner products! (Wait: do not confuse entities with values: in `E00.1`/`E00.3`, `target_class` is a **value** index $V = 16 \le 24$, and in `E00.2`, nodes have $V = 24 = d$, where exact orthonormal $G_0 = I_{24}$ **does** achieve $\operatorname{Aut}(G_0) = S_{24}$.)
4. **Sufficiency under M2 (independent uniform $\pi_w$):** If $\pi_w \sim \operatorname{Unif}(S_V)$ permutes column indices independently of $Q_w$ and `target_class` is $k$ (not $\pi_w(k)$), then $I(k; \mathcal{S}_w, \mathbf{v}_k^{(w)}) = 0$ holds **even when** $\operatorname{Aut}(G_0) = \{I\}$, because the template match recovers template column $j = \pi_w(k)$, which is independent of $k$.
5. **Non-uniform priors (`A-6` violated) and ordered streams (`A-5` violated):** If $p(k)$ is non-uniform across `k`, empirical frequencies inside a long stream $\mathcal{O}_w$ yield $I(k; \mathcal{O}_w) > 0$ even under M2. If $\mathcal{O}_w$ presents vectors in canonical index order `0, 1, ..., V-1`, step position reveals $k$ trivially regardless of $Q_w$ or $\pi_w$.

---

## 6. Relational-information analysis

Assume **A-1 through A-6** hold (so raw vectors and frequencies carry zero information about global index $k$). Does adding relational structure, graph edges, repeated entities, or cross-episode structure restore identifiability?

### 6.1 Exchangeable vs. non-exchangeable relational generation `[MATH DEDUCTION]`

- **Case 1 (Vertex/value-exchangeable generation; `A-7` holds):** If the probability of observing any graph topology, fact pool, or sequence pattern is invariant under relabeling indices $k \mapsto \pi(k)$ for all $\pi \in S_V$, then $\operatorname{Law}(\mathcal{O}_w, \text{target } k) = \operatorname{Law}(\mathcal{O}_w, \text{target } \pi(k))$. **Joint mutual information stays $I(k; \mathcal{O}_w) = 0$** for global index $k$. Relational structure restores **only relative identity** (Target 3: matching bridge node $w$ in `u -> w -> v`, detecting contradiction `(e, a, v1)` vs. `(e, a, v2)`).
- **Case 2 (Non-exchangeable graph/role structure; `A-7` violated):** If node/value indices correlate with structural roles in the generated graph (for example, a DAG generated in fixed topological order `0 < 1 < ... < 23` without permuting node labels $\pi_w \in S_{24}$), then in-degree, out-degree, source/sink status, or path depth carry **nonzero mutual information** about $k$ ($I(k; \mathcal{O}_w) > 0$), even when $Q_w \sim \operatorname{Haar}(O(24))$ and $G_0 = I_{24}$!

### 6.2 Protocol-by-protocol relational structure check (`E00.1`-`E00.4`)

| Protocol | Relational / Cross-Step Structure Present | Breaks Global Index Symmetry Without $\pi_w$? | Restores Relative Identity? |
| :--- | :--- | :--- | :--- |
| **`E00.1`** | Conflict-free `(e_i, a_j, v_k)` triples (`N_facts in {8,16,24}`) + `G` `E_dist` distractors | Only if value frequencies $p(v_k)$ are non-uniform, or `E_A`/`S_1` entity indices are unshuffled (`E=32 > 25` Gram fingerprint). No inter-value graph edges. | **Yes** (`e_i` repeated between `S_1` and `S_probe`; exact cosine match). |
| **`E00.2`** | Directed DAG ($V=24$, $R=3$) with branching decoys (`ADR-011 D3-3`), forward/reversed bridge order | **Yes, if** DAG topological order correlates with node index `0..23` (source vs. bridge vs. sink degree asymmetry)! Exchangeability is **UNSPECIFIED** in `p00 §3.2`. | **Yes** (`dst` of edge 1 == `src` of edge 2 identifies bridge node `w` regardless of $Q_w$). |
| **`E00.3`** | Repeated Phase-1 `(e, a, v^(1))` ($K_{\text{rep}} \in \{3,5\}$), Phase-2 contradiction/confirm/novel, shared `A_w` | Entity pools `E_A/E_B/E_C` (`32..40 > 25`) have non-$S_E$-symmetric Gram matrices if unpermuted; Phase-2 frequency/repetition could correlate with `v_k` only if generator biases value indices across `v^(1)` vs `v^(2)`. | **Yes** (same `(e, a)` repeated with equal or unequal `v` identifies confirmation vs. contradiction regardless of $Q_w$). |
| **`E00.4`** | Compositional multi-hop chains (`H_hops in {2, 3}`), multi-branch non-shortcut topology, `50%` masked queries | **Yes, if** hop-layer roles (`src` vs. mid vs. `dst` sink) correlate with entity index `0..E-1`! Exchangeability and `E` are **UNSPECIFIED** in `p00 §3.4`. | **Yes** (`dst` of hop $m$ == `src` of hop $m+1$ is $O(d)$-invariant). |

### 6.3 Learner-visible vs. verifier-reserved information

```mermaid
flowchart LR
  subgraph GEN["World Generator (world_id w)"]
    B0["Canonical B_0, graph rules"]
    QW["World map Q_w, optional pi_w"]
    BW["World codebook B_w = Q_w B_0 P_pi"]
    B0 --> BW
    QW --> BW
  end
  subgraph LRN["Learner-Visible Channel (Unlabeled)"]
    OBS["obs_vec_f32 stream O_w (shuffled)"]
    REL["Relative Gram and graph structure (O(d)-invariant)"]
    MEM["PersistentStateBundle (z_t, M_t)"]
    OBS --> REL
    OBS --> MEM
    REL --> MEM
  end
  subgraph VER["Verifier-Reserved Channel"]
    IDX["Global target_class k and B_w"]
    SCORE["Scorer: class index match vs. prototype match"]
    IDX --> SCORE
  end
  BW -->|"vectors only, no Q_w, no k"| OBS
  BW -->|"full codebook + index k"| IDX
  MEM -->|"predicted logits or vector"| SCORE
```

---

## 7. Decoder-family comparison

| Decoder Family | Available Information | What Can Change at Test Time | Identifiable: Global Index $k$? | Identifiable: Relative / Vector Retrieval? | Does `RPT-023` Overgeneralize Here? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Fixed classifier, no adaptation** (e.g., `BL-01`, frozen `BL-05`) | Single query packet `(obs_vec, obs_mask, is_query)`; no world history | Nothing (weights & state fixed) | **No** under **A-1, A-2, A-3** (Theorem 1 strictly applies) | **No** (no stored world facts) | **No** (marginal theorem holds directly, noting unstated equal norm A-3) |
| **2. Fixed classifier, adaptive representation** (e.g., `BL-02a/b` carrying latent $z_t$) | Full unlabeled stream $\mathcal{O}_w$ up to query | Encoder/recurrent state $z_t$ (`head` weights fixed) | **No** *iff* **A-1 to A-7** hold (Theorem 3). **Yes** if asymmetric $G_0$ (M1), non-uniform $p(k)$, or non-exchangeable graph roles exist. | **Yes** (subject to `C_byte` capacity) | **Yes** (Theorem 1 alone does not cover $\mathcal{O}_w$) |
| **3. Adaptive state, fixed output semantics** (e.g., `BL-02c/d`, `BL-03a` retrieving stored $\mathbf{v}_k^{(w)}$ into fixed class head) | Full unlabeled stream $\mathcal{O}_w$ | Persistent memory $M_t$ / slot bank (`head` maps fixed slot/direction $j \mapsto k$) | Same exact barrier as Family 2: **No** under **A-1 to A-7**; **Yes** under broken A-4/A-5/A-6/A-7. | **Yes** (retrieves $\hat{\mathbf{v}}_k^{(w)} \approx \mathbf{v}_k^{(w)}$ accurately) | **Yes** (same gap: marginal MI != joint stream MI) |
| **4. Classifier updated via permitted supervision** (e.g., `BL-04`, test-time adapter under `S1`+`S2` Scope B) | Stream $\mathcal{O}_w$ **plus** `LearningFeedback` containing $k$ | Head/adapter/memory weights + replay buffers (within `C_byte`) | **Yes** ($I(k; (\mathbf{v}_k^{(w)}, k)) = \log_2 V$); exposes `value_proj -> y` copy shortcut if unmasked | **Yes** | No (`RPT-023` exempted supervised Scope B) |
| **5. Verifier-side nearest-prototype decoder** (Option 3 analytical candidate) | Stream $\mathcal{O}_w$ (unlabeled); verifier holds $B_w$ | Latent state $(z_t, M_t)$ predicting $\hat{\mathbf{v}} \in \mathbb{R}^{d_{\text{val}}}$ | Global index $k$ is **never required from the learner**; verifier maps $\hat{\mathbf{v}} \mapsto \arg\max_j \cos(\hat{\mathbf{v}}, \mathbf{v}_j^{(w)})$ | **Yes** (fully $O(d)$-equivariant & $S_V$-invariant) | No (avoids global-index barrier entirely, while shifting readout task) |

---

## 8. Separate `E00.1`-`E00.4` protocol assessments

### 8.1 `E00.1`: Cross-session persistence (`E=32`, `A=4`, `V=16`, `|E_dist|=32`)
- **Relevant value representation:** `value_proj (24d)` encoding `V=16` categorical values (`p00 §3.1 L128, L133`). Entity slot `entity_proj (24d)` holds `E=32` vectors (`max |<u_i, u_j>| <= 0.35`, `ADR-011 D3-2`).
- **Transformation assumptions:** `p00 §1.2 L30` says `"world-remapped"`; `Q_w`, value norm, value orthogonality, and $\pi_w$ are **UNSPECIFIED**. (Entities have $E=32 > 25$, so an $S_{32}$-symmetric Gram matrix cannot exist in $\mathbb{R}^{24}$.)
- **Available observations:** `N_facts in {8, 16, 24}` triples in `S_1` + `G in {0, 5, 20, 50}` `E_dist` sessions + `S_probe` (`value_proj = 0`).
- **Available relational structure:** Entity-attribute-value pairing only (no graph edges connecting distinct values).
- **Supervision availability:** Unspecified (`S2` open); `BL-04 (ER)` cited in `parity §4 L101`.
- **Decoder requirements:** Predicts value `0..15` at `S_probe` (`value_proj=0`).
- **Identity identifiable without labels?** **Global value index $k$:** **No** under **A-1 to A-7** (`SPECIFICATION INSUFFICIENT` because value norms, $Q_w$, $\pi_w$, and uniform `p(v_k)` are unstated). **Relative value retrieval:** **Yes**.
- **Does `E1` apply?** **Yes.**
- **Current spec sufficient to decide?** **No (`SPECIFICATION INSUFFICIENT`).**

**Dedicated `E00.1` `E_dist` `value_proj` audit:**
- `p00 §3.1 L128, L131` defines `|E_dist| = 32` disjoint distractor entities `"matching encoding format with zero 'distractor flag' leakage"`. It omits what `value_proj (24d)` contains on distractor steps.
- If `value_proj == 0` on `E_dist`, then `||value_proj||_2 == 0` with `is_query == 0` is a deterministic distractor flag ($I(\text{is\_distractor}; \text{model\_input}) = 1$ bit).
- If `value_proj` draws from a disjoint distractor subspace orthogonal to $\operatorname{span}(V_w)$, learned subspace projection leaks distractor identity.
- No default distractor representation is invented or ratified here; owner specification is required.

### 8.2 `E00.2`: Sequential incorporation (`V=24`, `R=3`, `T in {12, 24, 36}`)
- **Relevant value representation:** `dst_node_proj (24d)` shares the exact `V=24` orthonormal node basis with `src_node_proj (24d)` (`p00 §3.2 L141-143`). Here $G_0 = I_{24}$ ($\operatorname{Aut}(G_0) = S_{24}$) and $\|\mathbf{e}_k\|_2 = 1$ **are** explicitly fixed!
- **Transformation assumptions:** `"orthonormal world basis in R^24"` (`Q_w` distribution and $\pi_w$ vs. DAG topological ordering **UNSPECIFIED**).
- **Available observations:** `T` isolated single-edge sessions (`is_query=0`) + 1-hop / 2-hop queries (`dst_node_proj=0`).
- **Available relational structure:** Directed acyclic graph with branching decoys (`ADR-011 D3-3`), forward & reversed bridges, and `edge_swap` query control.
- **Supervision availability:** Unspecified (`S2` open); `BL-04 (ER/DER++)` cited in `parity §4 L102`.
- **Decoder requirements:** Predicts target node `0..23` while matching intermediate bridge node `w` between `dst` of edge 1 and `src` of edge 2.
- **Identity identifiable without labels?** **Global node index $k$:** **No** *if* `Q_w ~ Haar(O(24))` **and** DAG topology is vertex-exchangeable (`A-7`) with shuffled edge order (`A-5`). **Potentially YES** if DAG ordering assigns low indices to sources and high indices to sinks! **Relative node identity (bridge `w`):** **Yes** (strictly $O(24)$-invariant).
- **Does `E1` apply?** **Yes**, and uniquely acute because `src` and `dst` share one `24d` vector space, breaking Option 1 (`world-shared` `dst` only).
- **Current spec sufficient to decide?** **No (`SPECIFICATION INSUFFICIENT`).**

### 8.3 `E00.3`: Contradiction detection and revision (`N_A=8`, `N_B=16`, `N_nov in [8, 16]`, `|A_w|=4`)
- **Relevant value representation:** `value_proj (24d)` (`p00 §3.3 L155`). Entities draw from the shared equiangular `R^24` world codebook (`E_A + E_B + E_C in [32, 40] > 25`); attributes draw uniformly from shared `A_w` (`|A_w|=4`, `ADR-011 D2a`). Value cardinality `V=16` is implied only by `P01 §7.2 L227` (`1/16`), and value geometry/norm is **UNSPECIFIED**.
- **Transformation assumptions:** `p00 §1.2 L30` (`"world-remapped"`); `Q_w`, value norms, value Gram symmetry, and $\pi_w$ **UNSPECIFIED**.
- **Available observations:** Phase 1 entrenchment ($K_{\text{rep}} \in \{3, 5\}$), Phase 2 interleaved contradictions/confirmations/novelty (`is_query=0`, actively scored for `AUROC_contra`, `U`, `varsigma`, `ECE`), Phase 3 probes (`value_proj=0`).
- **Available relational structure:** Repeated `(e, a)` bindings distinguishing confirmation (`v == v^(1)`) from contradiction (`v != v^(1)`), plus novel unseen entities `g_k`.
- **Supervision availability:** `E00_3 L12` bans Phase-3 ground truth during Phase 2; external labels otherwise unspecified (`S2` open); `BL-04` cited in `parity §4 L103`.
- **Decoder requirements:** Phase 2 requires surprise/uncertainty (`U`, `varsigma`) without global index `k`; Phase 3 requires predicting `v^(2)`, `w_j`, or `u_k` (`0..15`).
- **Identity identifiable without labels?** **Phase 2 contradiction vs. confirmation:** **Yes** (strictly $O(24)$-invariant equality check!). **Phase 3 global value index $k$:** **No** under **A-1 to A-7** (`SPECIFICATION INSUFFICIENT` on values); note entity pools (`32..40 > 25`) are not $S_E$-symmetric under M1 without $\pi_w$.
- **Does `E1` apply?** **Yes** (Phase 3 target decoding; Phase 2 does **not** require global index `k` to compare `v^(2)` against `v^(1)`!).
- **Current spec sufficient to decide?** **No (`SPECIFICATION INSUFFICIENT`).**

### 8.4 `E00.4`: Compressed non-autoregressive latent inference (`H_hops in {2, 3}`, `kappa < 0.25`)
- **Relevant value representation:** `src_entity_proj (20d)` and `dst_entity_proj (20d)` (`p00 §3.4 L173`). Entity count $E$ and basis geometry/norm are **UNSPECIFIED** (`RPT-021 §2 L56` states `0..23`).
- **Transformation assumptions:** `p00 §1.2 L30`; `Q_w`, norm, symmetry, and $\pi_w$ **UNSPECIFIED**.
- **Available observations:** Atomic edges across separate sessions (`is_query=0`) + multi-hop queries with `dst_entity_proj=0` (`ADR-011 D3-4`) and optional `50%` coordinate masking (`partial_flag=1`).
- **Available relational structure:** Multi-branch non-shortcut compositional graph (`H_hops in {2, 3}`); graph exchangeability **UNSPECIFIED**.
- **Supervision availability:** Unspecified (`S2` open); `E00_4 L8` cites `BL-04 Oracle` while `parity §4 L104` omits byte-capped `BL-04`.
- **Decoder requirements:** Iterative latent refinement $K_{\text{iter}} \in \{1, 2, 4, 8\}$ mapping compressed $(z_t, M_t)$ to target entity index/vector while linking intermediate nodes $e_2, e_3$ across sessions.
- **Identity identifiable without labels?** **Global entity index $k$:** `SPECIFICATION INSUFFICIENT` (depends on `E`, `G_0`, `pi_w`, and hop-role exchangeability). **Relative multi-hop chaining:** **Yes** (strictly $O(20)$-invariant).
- **Does `E1` apply?** **Yes** (same `src`-`dst` shared-space symmetry issue as `E00.2`; plus `50%` masked margin check unverified).
- **Current spec sufficient to decide?** **No (`SPECIFICATION INSUFFICIENT`).**

---

## 9. Three-option comparison (no option selected)

| Dimension | Option 1: World-shared encoding (`value` / `dst` basis) | Option 2: World-remapped + labels (`S2` Scope B) | Option 3: Verifier-side nearest-prototype decoding |
| :--- | :--- | :--- | :--- |
| **Compatibility with `p00 §1.2`** | **Conflicts** with literal `"world-remapped"` (`L30`) and `E00_1 L9` `"zero shared ... mappings"`. | **Compatible** with world-remapped bases; adds supervision outside `E00_1`-`E00_4`. | **Compatible** with world-remapped bases; shifts `P00`/`P01` readout contract from class logits to vectors. |
| **`E00.2` / `E00.4` src-dst symmetry** | **Breaks symmetry** if only `dst_*` is shared; sharing both `src` and `dst` violates `"world-remapped"` node identity. | Preserves vector symmetry inside `obs_vec_f32` (both `src` and `dst` use $Q_w$). | **Preserves exact symmetry** (`src`, `dst`, and output $\hat{\mathbf{v}}$ live in the same $Q_w$-rotated space). |
| **Dependency on `S2` Scope B** | No (observation-only compatible). | **Yes** (mandatory; unratified `S2`). | No (observation-only compatible). |
| **Formal supervision channel** | Not required for `E00.1`-`E00.4`. | **Required** (currently unratified; `S1` direction only, no concrete schema). | Not required for `E00.1`-`E00.4`. |
| **Shortcut / leakage risk** | Fixed decoder memorizes `value_proj -> k` (acceptable only if entity/rel keys stay remapped and `E_dist` leaks zero flag). | **`value_proj -> y` direct-copy shortcut** on `is_query=0` packets (`RPT-021 §6`); risk of leaking `E00.3` Phase 2 signal before `U`/`varsigma`. | Zero `value_proj -> y` shortcut; requires preventing norm collapse and locking verifier similarity temperature $\tau$ pre-confirmatory (`ADR-007`). |
| **Preserves intended world-generalization test?** | Partially (generalizes over remapped keys, not output vocabulary; compromised in `E00.2`/`E00.4` if nodes shared). | Shifts task toward supervised few-shot value-label binding alongside continual memory. | Preserves full $O(d)$-equivariant world generalization over both keys and values. |
| **Changes evaluation target / metric?** | No (keeps fixed-class `CE` and `ECE`). | No metric type change, though `is_query=0` supervision alters `H1`/`H2`/`H4` task semantics. | **Yes:** changes output target from class logits to continuous vector prediction; fixed-class `CE` and logit-based `ECE` require explicit verifier-side cosine-logit definition with pre-registered temperature (not directly equivalent to learned softmax logits). |
| **Evaluation asymmetry risk** | None if applied identically across baselines. | None if `LearningFeedback` delivered identically across baselines (`HYPOTHESES.md §2 #4`). | None if every model emits $\hat{\mathbf{v}}$ scored by the identical verifier codebook and temperature formula (zero codebook leakage to agents). |

*(Exploratory note only, not an implicit recommendation: per-protocol splitting, e.g. different readout rules on `E00.1`/`E00.3` vs. `E00.2`/`E00.4`, or providing world-local candidate prototype sets as explicit inputs inside a future packet redesign, are distinct possibilities requiring separate owner review if ever considered.)*

---

## 10. Evidence and literature ledger

| Source | Category | Exact Claims / Relevance |
| :--- | :--- | :--- |
| [`RPT-023 §4`](RPT-023_scientific_resolution_analysis.md#L90-L175) | Audited local report | Target of this audit (`Identifiability theorem`, `"and/or"`, `Option 1`/`2`/`3`, `E_dist`). |
| [`RPT-022`](RPT-022_scientific_decision_dossier.md) | Audited local dossier | Owner directional approval of `E1`; `S2` `CONDITIONAL — NOT RATIFIED`. |
| [`RPT-021 §1, §2, §6, §8 #7`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-021_Day010_ADR013_Audit_and_Supervision_Protocol_Dossier.md#L108-L141) | Local audit | First raised value-basis gap, `BL-04` `value_proj -> y` copy shortcut, and `E_dist` gap. |
| [`p00_synthetic_task_schemas.md`](../specifications/p00_synthetic_task_schemas.md) | Frozen/ratified local spec | `§1.1 L25` (`symbol pool permutation`), `§1.2 L30` (`world-remapped`), `§3.1 L128-133` (`E_dist`, `0.35`, `nearest-prototype` for masked entities), `§3.2 L141-143` (`orthonormal R^24`), `§3.3 L151-158` (`A_w`), `§3.4 L171-174`. |
| [`p01_software_architecture_and_interface_spec.md`](../specifications/p01_software_architecture_and_interface_spec.md) | Active local spec (`v1.2.1`) | `§2.1 L66, L77-84, L89` (`world_seed`, `presentation_order`, shared `init_seed`); `§3 L125`; `§7.2 L227` (`1/16` `E_B` chance). |
| [`p00_baseline_operational_parity_spec.md`](../specifications/p00_baseline_operational_parity_spec.md) | Local parity spec | `§1 L17` (`d_out=24`); `§3 L76` (`y_f32(24)`, `Head CE`); `§4 L101-104`. |
| [`E00_1`](../../Research%20Questions/RQ-01%20-%20Persistent%20Latent%20State/E00_1_persistence_protocol.md), [`E00_2`](../../Research%20Questions/RQ-02%20-%20Experience%20Incorporation%20and%20State%20Modification/E00_2_sequential_incorporation_protocol.md), [`E00_3`](../../Research%20Questions/RQ-06%20-%20Uncertainty%20Contradiction%20and%20Staleness%20Detection/E00_3_contradiction_retention_protocol.md), [`E00_4`](../../Research%20Questions/RQ-04%20-%20Direct%20Latent-Space%20Inference/E00_4_compressed_inference_protocol.md) | Frozen local protocols | `E00_1 L9`, `E00_2 L7`, `E00_3 L11-12`, `E00_4 L7-8`. |
| [`RPT-003 §1, §3`](../../RE:Memorise%20-%20Research%20Reports%20and%20Documents/RPT-003_Mathematical_Foundations_of_Latent_State_Systems.md#L14-L66), [`formal_definitions.md`](../../research/mathematical_models/formal_definitions.md) | Local math sheets | Leave $\mathcal{Y}$ (integer index vs. vector) unspecified; `RPT-003 §3` defines vector discrepancy $D(s_t, \hat{s}_t)$. |
| [`predictive_learning.md`](../foundations/predictive_learning.md), [`associative_memory.md`](../foundations/associative_memory.md) | Existing local summaries | `JEPA` latent-space prediction ($F(x,y)=\|s_y - \hat{s}_y\|_2^2$) and Hopfield cosine/softmax retrieval (`Ramsauer et al., 2020`). Note: **local summaries**, not direct re-reads of the original PDFs in this turn. |
| Theorems 1-3 & Welch bounds ($\sqrt{8/744} \approx 0.1037$, $\sqrt{16/936} \approx 0.1307$, rank bound $N \le d+1$) | Mathematical deductions in this audit | Standard compact-group Haar invariance, data-processing inequality, Gram-matrix spectral rank, and linear isometry extension on $\mathbb{R}^d$. |
| External research | None executed | No external lookup was required to complete these proofs. |

---

## 11. Unresolved scientific questions

1. Distribution of `Q_w` and explicit equal-norm guarantee for `E00.1`, `E00.3`, and `E00.4` value/entity vectors (`A-1`, `A-3`).
2. Exact meaning of `"symbol pool permutation"` (`p00 §1.1 L25`): whether $\pi_w$ permutes `target_class` indices independently of geometry (Model M2 vs. Model M1).
3. Canonical Gram-matrix symmetry $\operatorname{Aut}(G_0)$ for `E00.1` (`V=16` values vs. `E=32` entities), `E00.3` (`V=16` values vs. `32..40` entities), and `E00.4` (entity count $E$ unspecified).
4. Class/value marginal uniformity (`p(k) = 1/V`) in `E00.1`-`E00.4` streams (`A-6`).
5. Vertex exchangeability of DAG/graph generation in `E00.2` and `E00.4` (`A-7`).
6. Exact `E00.1` `E_dist` `value_proj` semantics (`p00 §3.1 L131`).
7. Exact `E00.4` `50%` masked nearest-prototype margin identifiability (`RPT-021 §1 L33`).
8. Meaning of $\mathcal{Y}$ in `RPT-003` (`class index` vs. `world-local vector`), and `E00.3` Phase 3 `V` cardinality explicitly written in `P00`.

---

## 12. Owner-decision implications

Before `E1` can be promoted into `ADR-013` or `ADR-014` (`P01 v1.2.2`), the owner must make explicit decisions on:
1. **World-generation symmetry contract (`M1` vs. `M2`, norms, priors, exchangeability):** Lock `Q_w`, equal norms, whether `pi_w` permutes `target_class` indices, uniform `p(k)`, and vertex-exchangeable `E00.2`/`E00.4` graphs (otherwise claims of global-index impossibility fail mathematically).
2. **Readout / basis choice (`Option 1`, `Option 2`, `Option 3`, or explicit per-protocol split):** Accept the specific P00/P01 trade-off documented in §9 (amending `p00 §1.2` / handling `E00.2`-`E00.4` symmetry for Option 1; coupling to `S2` Scope B and anti-copy masking for Option 2; or defining verifier-side cosine-logit scoring and pre-registered temperature for Option 3).
3. **`E00.1` `E_dist` `value_proj` rule:** Specify a non-leaky distractor value representation (`!= 0`, same subspace/norm or explicit non-shortcut alternative).
4. **`E00.4` entity count `E` and `50%` masked margin check.**
5. **`E00.3` explicit value cardinality `V` and Phase 2 vector vs. index scoring clarity.**
6. **`BL-04` parity coupling (`S2`):** Align `E00.1`-`E00.4` readout decision with `S2` Scope A vs. Scope B.
7. **Target space $\mathcal{Y}$ clarification in `RPT-003` (addendum only; keep frozen text intact until ratified).**

---

## 13. Governance and protected-state verification

- **Pre-audit state verified:** Branch `main`, `HEAD = f91ca1642798df58d8d78a8d35b59f7b171e6000`; `git status --short` = ` M docs/HYPOTHESES.md` and `?? docs/reports/`; `git diff --cached` empty; `docs/HYPOTHESES.md` exact `+3/-0` unstaged diff; `src/`/`tests/`/`experiments/` contain `0` `.py` files.
- **Pre-audit checksums:**
  - `RPT-022`: `2886c7003d8305873feaa628ee44d8c5c2930cba49a338e3f72cd5a77fc623ac`
  - `RPT-023`: `72ab9ea76ecf9e8d09d2126180037154e688c4cc4b011b8b130017d0ba61567b`
- **Scope respected:** Created **only** `docs/reports/RPT-024_e1_identifiability_audit.md`. Zero modifications to `P00`, `P01 v1.2.1`, `ADR-012`, `docs/DECISIONS.md`, existing proposals, `RPT-022`, `RPT-023`, `docs/HYPOTHESES.md`, logs, or Obsidian Vault. Zero `.py` files, installs, tests, simulations, or confirmatory-world (`125-149`) reads.
- **Stop condition:** Audit complete; stopped prior to ADR ratification, `P01 v1.2.2` reconciliation, or implementation.
