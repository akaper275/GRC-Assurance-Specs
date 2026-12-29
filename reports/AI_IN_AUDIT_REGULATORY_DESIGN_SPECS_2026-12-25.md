# Regulatory and professional guidance on AI in auditing: design-spec implications

**Date:** December 25, 2026 · **Scope:** Engineering, data-model, workflow, certification, archival, confidentiality and independence requirements derived from authoritative auditing/assurance standards and primary regulatory guidance on the use of AI in audits (PCAOB, UK FRC, IAASB, AICPA, IESBA and IIA).

This note filters out generic principles ("keep a human in the loop", "be ethical") and isolates **concrete requirements that alter software architecture, schemas, runtime guardrails, audit-trail immutability, certification pipelines and multi-tenant isolation**. Atlas remains an organization-neutral reference library; these are reusable design-spec inputs derived from cited sources, not legal advice or an approved firm methodology.

## Primary regulatory and professional corpus reviewed

| Authority | Key primary publications inspected | Effective / issued status | Verification basis |
|---|---|---|---|
| **UK FRC** | [Generative and Agentic AI Guidance](https://www.frc.org.uk/documents/9256/Generative_and_Agentic_AI_Guidance_crosPeBU.pdf) (60 pp.) & [Factsheet](https://www.frc.org.uk/documents/9258/Generative_and_Agentic_AI_Guidance_factsheet_quJLgito.pdf) (`SRC-FRC-GENAI-AGENTIC-GUIDANCE-2026`); [AI in Audit: Illustrative Example & Documentation Guidance](https://www.frc.org.uk/documents/8384/AI_in_Audit.pdf) (17 pp., `SRC-FRC-AI-IN-AUDIT-2025`); [Ethics & Technology](https://www.frc.org.uk/documents/9983/Ethics_and_Technology_Ethical_considerations_relating_to_the_provision_of_insights_obtained_through_the_use_of_technology_to_an_audited_entity_p9UHapho.pdf) (25 pp., `SRC-FRC-ETHICS-TECH-2026`) | Mar 30, 2026; Jun 26, 2025; Nov 16, 2026 | Direct PDF text extraction and inspection |
| **PCAOB** | [AS 1105](https://pcaobus.org/oversight/standards/auditing-standards/details/AS1105) (`.07`, `.10A`, `.25`–`.28`, Release No. 2024-007 + Release No. 2025-004 + Oct 1, 2025 Staff Guidance); [AS 2301](https://pcaobus.org/oversight/standards/auditing-standards/details/AS2301) (`.48`–`.50`); [AS 1215](https://pcaobus.org/oversight/standards/auditing-standards/details/AS1215) (`.14`–`.16`, 14-day archive window); [QC 1000](https://pcaobus.org/oversight/standards/qc-standards/details/QC-1000-firms-system-of-quality-control) (`.43`–`.51`) | TAA amendments effective FY beginning on/after Dec 15, 2025; `QC 1000` effective Dec 15, 2026; `AS 1215` 14-day window live | Direct HTML text extraction on `pcaobus.org` |
| **IAASB** | [Technology Quality Management Guide Series — Introduction & Guide 1: Common Conceptual Foundation](https://www.iaasb.org/publications/technology-quality-management-guide-series) (`SRC-IAASB-TQM-AI-GUIDE-1-2026`); [Audit Evidence & Risk Response — Proposed ISA 330/500/520 (Revised)](https://www.iaasb.org/consultations-projects/audit-evidence-and-risk-response-isa-330-isa-500-isa-520) (`SRC-IAASB-ISA500-AERR-2026`) | Guide 1 published Nov 11, 2026 (Guides 2–4 slated 2027); ISA 500 ED Aug 2026 | Direct landing-page inspection + search verification (PDF download login-gated) |
| **AICPA** | *AI Considerations for Financial Statement Auditors* (Oct 2026, 51 pp., `SRC-AICPA-AI-FINANCIAL-STATEMENT-AUDIT-2026`); `TQA 9561` (Sep 2026, `SRC-AICPA-TQA-9561-AI-SOC-2026`); `SQMS 1 / QM 10`; `AU-C 230` & `AT-C 205`; `ET § 1.700.001` & `§ 1.700.040`; Proposed 2027 TSC Exposure Draft | SQMS 1 effective Dec 15, 2025; TQA 9561 Sep 2026; Practice Aid Oct 2026; TSC ED open to Jan 15, 2027 | Catalog provenance + primary-search verification (full practice aid/TQAs account-gated) |
| **IESBA** | Technology-Related Revisions to the International Code of Ethics (`§ 114` confidentiality across full data lifecycle; `§ 606` IT systems self-review / management prohibitions) | Effective for periods beginning on/after Dec 15, 2024 | Search verification of published Code revisions |
| **IIA** | 2024 Global Internal Audit Standards (`Standard 10.3` Technological Resources, `14.1` Gathering Information, `14.6` Engagement Documentation) | Effective Jan 9, 2025 | Direct extraction from local holding (`SRC-IIA-STANDARDS-PDF`, pp. 76–77, 104–106, 111–112) |

---

## Eight design-spec domains impacted by regulatory guidance

### 1. Deterministic runtime protocols around probabilistic LLMs (anti-combination-risk architecture)

**Regulatory anchor:** UK FRC *Generative and Agentic AI Guidance* (Mar 2026, pp. 11–14, 24–29, 43).

The FRC explicitly targets central engineering teams and decomposes agentic failure modes into **system performance risks** — specifically **combination risks** across multi-step/multi-component pipelines:
- **Amplification risk:** minor errors or biases introduced by one component magnify when fed iteratively into itself or downstream components.
- **Information distortion risk:** sequential processing distorts facts even when every component operates within spec.
- **Interface risk:** data loss or semantic mismatch across component boundaries.

**Concrete design-spec requirements:**
1. **Mandatory rules-based protocols at every boundary (FRC Mar 2026, pp. 24, 29):**
   - **Input schemas:** enforce structural and content validation on every component input before LLM invocation.
   - **Output schemas:** enforce deterministic post-LLM validation (format, plausible numerical bounds, internal arithmetic consistency, and mandatory citation anchors). Reject or escalate non-conforming outputs automatically.
   - **Scope and authority boundary rules:** encode hard allowlists for callable tools, maximum iteration counts, token budgets, reasoning modes, and explicit control points where execution halts for authorization.
   - **Issue-response / fail-safe rules:** specify deterministic fallback paths, error escalation, and safe halts rather than allowing an orchestrator LLM to silently retry or fabricate completion.
2. **Externalized state record outside the context window (FRC Mar 2026, pp. 11, 29):**
   - Because finite context windows cause orchestrator LLMs to drop or warp goals during long-running iterations, the workflow engine MUST maintain a deterministic external state record of `{goal, current_state, key_intermediary_outputs}` passed cleanly to each step.
3. **Deterministic computational offload (FRC Mar 2026, p. 28):**
   - Never rely on an LLM to compute sums, reconciliations, counts, or date/period math. Route all quantitative calculations through deterministic code/calculator/SQL tools and store the tool inputs and exact outputs.
4. **Pre-chunking with stable source identifiers before synthesis (FRC Mar 2026, p. 43):**
   - Segment and index source documents with immutable chunk/page IDs *prior* to LLM processing, require every extracted claim or summary point to cite a valid ID, and reject uncited claims at schema validation.
5. **Cognitive-load decomposition & cross-checking ensembles (FRC Mar 2026, pp. 25, 43):**
   - Split multi-document/multi-objective tasks into single-purpose prompted steps (e.g., per-document extraction → cross-period theme pass → synthesis) and prune unnecessary hops that add distortion surface. Where high assurance is needed, use a distinct critic prompt or second model family to check outputs before human review.
6. **Standardized tool interfaces (FRC Mar 2026, p. 29):**
   - Use structured interface protocols (the FRC explicitly cites **Model Context Protocol (MCP)**) to standardize capability declarations and input/output contracts across external tool integrations.
7. **Prefer RAG + tools + locked prompts over fine-tuning (FRC Mar 2026, p. 27):**
   - Fine-tuning can silently degrade out-of-scope behavior and invalidate vendor evaluation baselines; require an explicit methodology and re-certification justification before fine-tuning any audit model.

---

### 2. Two-tier documentation architecture and central version enforcement

**Regulatory anchor:** UK FRC *AI in Audit* (Jun 2025, pp. 12–16), PCAOB `AS 1215`, AICPA `AU-C 230`, IAASB `ISA 230`, IIA `GIAS 14.6`.

The FRC establishes a formal **two-tier documentation split** so engagement files stay inspectable without duplicating engineering dossiers on every audit:

| Tier | Mandatory fields to capture in system schema |
|---|---|
| **Tier 1: Central Tool & Certification Registry** *(Firm level — ISQM 1 / QC 1000 / SQMS 1)* | Tool + use-case ID; conceptual objective (risk assessment vs. substantive evidence vs. ancillary); underlying model architecture & configuration (temperature, token budget, reasoning mode); **permitted-use eligibility criteria** (input data characteristics, eligible transaction types, client business-model constraints, disallowed query classes); training/test dataset provenance and legal/professional reuse basis; **version approval and retirement history**; certification test results (component + end-to-end); explainability design (post-hoc input-to-output attribution is explicitly accepted for neural models); third-party assurance opinions; and continuous-update monitoring controls when vendors update models without fixed version tags. |
| **Tier 2: Engagement Workpaper Record** *(Audit file — AS 1215 / AU-C 230 / ISA 230 / GIAS 14.6)* | Conceptual purpose on this engagement; **exact tool version + model identifier** cross-referenced to the central approved-versions table *(or, per FRC Jun 2025 p. 16, a verified central access control proving only the latest approved version was technically accessible)*; engagement-specific configuration/modifications; **exact system + user prompts, input dataset snapshots, and RAG corpus/chunk IDs**; documentation of how input completeness and accuracy were established; central approval-for-use link; multi-run retention record (every run vs. final run with documented rationale); and **explicit separation of AI output from independent auditor corroboration and conclusion**. |

**Design-spec takeaway:** The platform MUST bind every execution artifact to an immutable `certification_id` + `tool_version` + `model_snapshot_id` + `input_manifest_sha256` and refuse to mark an AI output as an audit conclusion without a distinct, attributable human evaluation record.

---

### 3. Hard regime-aware archival clocks, immutability, and append-only amendments

**Regulatory anchor:** PCAOB `AS 1215.14`–`.16` (live amended text under `AS 1000`), AICPA `AU-C 230`, `AT-C 205`, IAASB `ISA 230`, IIA `GIAS 14.6`, California `BPC § 5097`.

| Regime | Assembly / archive lock deadline | Minimum retention | Post-lock modification rule |
|---|---|---|---|
| **PCAOB (`AS 1215.14`–`.16`)** | **14 calendar days** after report release date *(or fieldwork completion / engagement cessation if no report issued)* | **7 years** | **Zero deletion or discarding.** Append-only additions only, each requiring `(date_added, preparer_name, reason_for_addition)`. |
| **AICPA Audit (`AU-C 230`) / Attest (`AT-C 205`) / IAASB (`ISA 230`)** | **60 calendar days** after report release date | **5 years** *(7 years under CA `BPC § 5097` where applicable)* | No deletion post-assembly; post-assembly changes require date, preparer, reviewer and specific reason. |
| **Internal Audit (`IIA GIAS 14.6`)** | Per engagement/org policy prior to final communication | Per law/regulation and internal audit policy | Must preserve complete workpapers so *"an informed, prudent internal auditor... could repeat the work and derive the same engagement results."* |

**Concrete design-spec requirements:**
1. **No ephemeral LLM execution:** Chat histories, agent traces, intermediate tool outputs, retrieved RAG chunks, and final evaluated outputs used in audit procedures MUST be snapshotted into the engagement archive **before the 14-day (PCAOB) / 60-day (AICPA/IAASB) lock** — never rely on re-running a probabilistic model or calling a vendor API months/years later.
2. **Per-engagement regime clock & WORM lock:** The archive subsystem MUST support engagement-scoped `(regime, trigger_date, lock_days, retention_years)` policies, enforce a hard write-once lock at `trigger_date + lock_days` (blocking deletes/edits), and expose an **append-only post-lock addendum API** that rejects writes missing `preparer_id`, `timestamp`, and `reason`.

---

### 4. Electronic/external evidence lineage, disaggregation, and multipurpose procedure contracts

**Regulatory anchor:** PCAOB `AS 1105.07`, `AS 1105.10A`, Release No. 2024-007, Release No. 2025-004, Staff Guidance (Oct 1, 2025); IAASB Proposed `ISA 500 (Revised)`.

1. **Company-provided external electronic information (`AS 1105.10A`):**
   - When an AI/analytics pipeline ingests electronic files supplied by the client that originated externally (e.g., bank feeds, EDI shipping notices, third-party confirmations, SaaS exports), the evidence schema MUST record:
     - `(a)` external source identity + the client's process for receiving, maintaining, processing and modifying the file prior to delivery; AND
     - `(b)` either direct tamper/modification testing results OR linked testing of relevant ITGCs and automated application controls over that pipeline (scaled by risk per Release No. 2025-004).
2. **Disaggregation / granularity enforcement (`AS 1105.07`):**
   - Evidence relevance explicitly depends on *"the level of disaggregation or detail of information necessary to achieve the objective."* Data ingestion specs MUST record source granularity (e.g., transaction-line vs. subledger summary vs. GL trial balance) and block running transaction-level substantive/anomaly tests on over-aggregated summaries.
3. **Multipurpose procedure contract (`Release No. 2024-007`):**
   - If a single AI/TAA run is tagged for multiple audit objectives (e.g., risk assessment *and* substantive test of details, or dual-purpose control + substantive test per `AS 2301.A2`), the workflow engine MUST evaluate and store completion criteria for **each objective independently** — passing a risk-assessment threshold must never auto-satisfy a substantive evidence requirement.

---

### 5. Hard boundary between 100% AI screening, specific-item testing, and statistical sampling

**Regulatory anchor:** PCAOB `AS 1105.25`–`.28`, `AS 2301.48`–`.50`; AICPA `AU-C 530`; IAASB `ISA 530`; UK FRC Mar 2026 (p. 19).

1. **Forbid statistical projection from AI-flagged outliers (`AS 1105.25`, `.27`):**
   - Items surfaced by an AI anomaly detector, risk scorer, or contract classifier are **specific items** (`AS 1105.25`), **not an audit sample** (`AS 1105.28`). The system MUST enforce a hard mathematical/UI prohibition against projecting error rates from AI-flagged items onto the unexamined population.
2. **Mandatory residual-population evaluation gate (`AS 2301.50`):**
   - Whenever a procedure tests AI-selected specific items, the workflow MUST capture an explicit residual-population determination: *"is there a reasonable possibility that remaining unselected items contain a material misstatement (individually or aggregated)?"* If yes, the system MUST require linked substantive procedures (e.g., unbiased statistical sampling) over the unselected stratum.
3. **Dual-disposition requirement for every flagged item (`AS 2301.49`):**
   - Every item flagged by criteria-based TAA/AI for further investigation MUST carry a disposition covering **both** `(i)` individual/aggregate misstatement evaluation (`AS 2810`) AND `(ii)` ICFR control deficiency evaluation — no silent suppression or bulk-dismissal without documented basis.
4. **Population-breadth vs. item-persuasiveness calibration (`FRC Mar 2026, p. 19`):**
   - An AI tool scanning 100% of a population can yield *broader coverage* yet *lower per-item persuasiveness* than traditional vouching. Procedure metadata MUST explicitly declare the evidentiary weight of AI screening so downstream rollups cannot treat weak 100% triage signals as equivalent to conclusive substantive corroboration.

---

### 6. Use-case-scoped certification, prompt locking, and recertification pipelines

**Regulatory anchor:** PCAOB `QC 1000.43`–`.51` (effective Dec 15, 2026), UK FRC Mar 2026 (pp. 22, 29–36), IAASB Guide 1 (Nov 11, 2026).

1. **Unit of certification = `(Tool, Use Case)` pair (FRC Mar 2026, p. 29):**
   - Never certify a base LLM globally. Certification records, RBAC entitlements, and version gates MUST be keyed on `(tool_id, use_case_id, version_id)`.
2. **Central prompt locking vs. free-form prompt risk tiering (FRC Mar 2026, pp. 22, 30, 35–36):**
   - Human-written runtime prompts **cannot be evaluated during central certification**. The platform should distinguish three governance tiers:
     - *Tier A (locked system prompts + fixed schema + central config)* — highest central certification leverage;
     - *Tier B (curated, centrally validated prompt library)* — validated templates with bounded parameters;
     - *Tier C (free-form auditor prompts)* — automatically flags elevated engagement-level review/corroboration requirements.
3. **Four-class certification evaluation harness (FRC Mar 2026, p. 32):**
   - Certification pipelines MUST evaluate both **individual components** (retriever, parser, classifier, calculator, orchestrator) and the **end-to-end tool** across: `(1)` default expected cases, `(2)` edge cases, `(3)` diverse/OOD cases, and `(4)` known-failure probes (overconfidence, bias, domain gaps), scored against structured rubrics to limit evaluator bias — even where third-party vendor assurance reports exist.
4. **Six statutory infrastructure & QC attributes (`PCAOB QC 1000.51`, `.43`–`.44`):**
   - Platform engineering and third-party vendor governance MUST establish measurable controls across **capacity, integrity, resiliency, availability, reliability, and security**, explicitly extending to third-party LLM/API providers and network tools.
5. **Automated recertification triggers (`FRC Mar 2026, p. 32`; `IAASB Guide 1` *adaptivity*):**
   - Track cryptographic hashes/versions of model endpoints, system prompts, RAG indexes, tool bindings, and workflow graphs. Material changes (or continuous vendor model drift) MUST invalidate active certification status and require regression re-testing before re-enabling live audit execution.

---

### 7. Confidentiality, zero-training egress controls, and tenant isolation

**Regulatory anchor:** IESBA Code `§ 114` (Technology Revisions, effective Dec 15, 2024), AICPA `ET § 1.700.001` & `§ 1.700.040`, UK FRC Jun 2025 (p. 13).

1. **Hard zero-training / TPSP egress gate (`AICPA ET 1.700.001`, `1.700.040`; `IESBA § 114`):**
   - Enforce an egress policy registry that blocks sending engagement data to any model endpoint unless the provider is verified under an active third-party service provider confidentiality contract prohibiting vendor model training/retention (or engagement-specific client consent is recorded).
2. **Full data-lifecycle & anti-reuse isolation (`IESBA § 114`):**
   - Confidentiality governs collection, transfer, storage, inference, caching, logging and destruction. **De-identifying or redacting client evidence does not automatically authorize copying it into shared firm benchmarks, RAG corpora, or fine-tuning datasets.** Enforce strict per-engagement/per-client storage, vector-index, and cache isolation with explicit legal-basis checks before any cross-engagement reuse.

---

### 8. Independence, correlated-error prevention, and client-insight export gates

**Regulatory anchor:** UK FRC *Ethics & Technology* (Nov 16, 2026, §§ 1–4 & Example 1), IESBA Code `§ 606`, FRC Ethical Standard `¶ 5.52`.

1. **Block correlated-error / shared-model self-review (`FRC Nov 2026 § 4.2.2`; `IESBA § 606`; `FRC ES ¶ 5.52`):**
   - If client management uses auditor-provided AI/risk-scoring software to generate financial figures or operate internal controls, and the auditor runs the **same model/tool** during the audit, the audit reproduces **correlated errors and biases** without independent challenge — creating an unsafeguardable self-review/management threat.
   - **Design-spec control:** Enforce strict product/tenant separation prohibiting direct client operational use of evaluative audit AI tools (distinguishing passive client-designed visualization dashboards from auditor-owned risk-scoring/evaluative algorithms), and check client engagement/non-audit service history before running audit tools over systems the firm helped build.
2. **Gate non-mandatory client insight exports (`FRC Nov 2026 §§ 1–3, Example 1`):**
   - Insights *required* by auditing standards (control deficiencies, RMMs) do not trigger ethical barriers. However, exporting **extra AI-generated business insights** to management — especially from an AI run *not relied upon for the audit opinion* (FRC Example 1), or via high-frequency automated feeds that management acts on without independent capability to evaluate (FRC pp. 11–12) — triggers **management threat, prohibited non-audit service, or favour** violations.
   - **Design-spec control:** Tag every generated output as either `STATUTORY_REQUIRED_COMMUNICATION` or `ANCILLARY_INSIGHT`, and hard-gate external client export of ancillary insights behind an independence/engagement-scope approval workflow.

---

## Summary architecture checklist (non-generic engineering gates)

| Gate | Trigger / invariant | Primary standard anchor |
|---|---|---|
| Schema & deterministic offload | Reject uncited LLM claims; block LLM arithmetic; validate I/O schemas at every hop | FRC Mar 2026 pp. 24–29, 43 |
| Externalized workflow state | Persist `{goal, state, intermediate_outputs}` outside LLM context window | FRC Mar 2026 pp. 11, 29 |
| Use-case certification lock | Require active `(tool_id, use_case_id, version_id)` cert; auto-revoke on model/prompt/RAG drift | FRC Mar 2026 pp. 29–32; QC 1000.51; IAASB Guide 1 |
| Two-tier audit trail | Bind execution to central cert dossier + freeze exact prompt, model ID, input SHA-256, RAG IDs | FRC Jun 2025 pp. 13–16; AS 1215; AU-C 230; GIAS 14.6 |
| Regime archival WORM lock | Auto-lock at **14d** (PCAOB) / **60d** (AICPA/IAASB); retain **7y/5y**; append-only addenda with `(date, preparer, reason)` | PCAOB AS 1215.14–.16; AU-C 230; AT-C 205 |
| Electronic evidence lineage | Require source + client modification lineage + tamper/ITGC test for external electronic inputs; enforce disaggregation level | PCAOB AS 1105.07, .10A; Release 2024-007 & 2025-004 |
| Anti-projection & residual gate | Block statistical projection from AI outliers; mandate residual-population RMM check + dual misstatement/ICFR disposition | PCAOB AS 1105.25–.28; AS 2301.48–.50 |
| Egress & independence guard | Enforce zero-training TPSP allowlist + per-client RAG isolation; block shared-model client access & unapproved ancillary insight export | IESBA §§ 114, 606; AICPA ET 1.700.001/.040; FRC Nov 2026 |
