# `docs/` - Documentation Workflow & Authoritative File Index

This directory holds the **authoritative governance documents, scientific foundations, verified literature records, P00/P01 specifications, and pre-code gate checklists** for RE:Memorise.

## Authoritative Ownership

| File / Folder | Responsibility | Synchronized Counterpart |
| :--- | :--- | :--- |
| [`CHARTER.md`](CHARTER.md) | Frozen project identity, problem statement, CRQ, scope, success criteria | `RE:Memorise - Obsidian Vault/RE:Memorise/00 - Governance & Charter/Research Charter.md` |
| [`RESEARCH_QUESTIONS.md`](RESEARCH_QUESTIONS.md) | Master RQ index & dependency overview | `Research Questions/README.md` |
| [`HYPOTHESES.md`](HYPOTHESES.md) | H1–H6 falsifiable hypotheses & methodological rules | `research/hypotheses/H1_to_H6_registry.md` |
| [`RESEARCH_GAPS.md`](RESEARCH_GAPS.md) | GAP-01–GAP-05 candidate gaps & novelty caveats | `RE:Memorise - Obsidian Vault/RE:Memorise/02 - Hypotheses & Gaps/` |
| [`DECISIONS.md`](DECISIONS.md) | Append-only architectural & research decisions (ADR-000..ADR-013) | `RE:Memorise - Obsidian Vault/RE:Memorise/00 - Governance & Charter/` |
| [`RESEARCH_STATUS.md`](RESEARCH_STATUS.md) | Live phase/gate status, 12-item P00 Completion Gate & P01 v1.2.1 (`ADR-012` Renewed Approval; historical `v1.2` at `f7966fb`) tracking | `RE:Memorise - Research Reports and Documents/RPT-008_P00_Completion_Gate_Assessment.md`, `RPT-018_P00_Gate12_Owner_Decision_Packet.md` |
| [`checklists/`](checklists/) | Documentation-only pre-code acceptance checklists (`p01_gate_g1_pre_code_benchmark_acceptance_checklist.md`) | `RE:Memorise - Obsidian Vault/RE:Memorise/06 - Research Journal/` |
| [`foundations/`](foundations/) | 7 domain synthesis modules (`P00.1`–`P00.4`) | `RE:Memorise - Research Reports and Documents/RPT-001`..`RPT-004` |
| [`literature/`](literature/) | `LITERATURE_INDEX.md`, `VERIFIED_LITERATURE_LEDGER.md`, `COMPARATIVE_MATRIX.md`, `ARCHITECTURE_CLASSIFICATION.md`, `papers/` | `RE:Memorise - Obsidian Vault/RE:Memorise/04 - Literature/` |
| [`proposals/`](proposals/) | Non-accepted standalone governance/implementation proposals (`ADR-014_p01_environment_verification_interface_reconciliation.md`, `ADR-015_wave1_implementation_proposal.md`; both `PROPOSED — AWAITING OWNER APPROVAL`; `ADR-016` deferred) | `RE:Memorise - Obsidian Vault/RE:Memorise/06 - Research Journal/` |
| [`reports/`](reports/) | Standalone audit & scientific decision packets (`RPT-022`..`RPT-025`; placement divergence vs. `RE:Memorise - Research Reports and Documents/` `RPT-000`..`RPT-021` open per `ADR-013 §F`) | `RE:Memorise - Obsidian Vault/RE:Memorise/06 - Research Journal/` |
| [`specifications/`](specifications/) | P00 specs (`p00_baseline_and_evaluation_spec.md`, `p00_baseline_operational_parity_spec.md`, `p00_metric_operationalization.md`, ratified `p00_synthetic_task_schemas.md`, `e00_5_h6_probe_fixture_spec.md`, `p00_compute_feasibility.md`) + `P01` pre-code interface spec (`p01_software_architecture_and_interface_spec.md`) | `RE:Memorise - Research Reports and Documents/RPT-006`, `RPT-013`..`RPT-021` |

## Maintenance Rules

1. Do not add unverified claims or unreviewed citations to `docs/literature/`.
2. Update `RESEARCH_STATUS.md` whenever any P00.0–P00.6 deliverable or gate item changes state.
3. Never edit historical ADRs silently; supersede them with a new ADR entry in `DECISIONS.md`.
