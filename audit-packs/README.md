# Audit Packs

Reusable, organization-neutral evidence request and test-plan CSV templates across 11 assurance domains. These templates provide structured request prompts and test procedures for readiness and audit planning; they are not normative checklists, legal advice, or executed assessments.

## CSV Schema Overview

- **`evidence-requests.csv`**: `request_id`, `requested_artifact`, `content_prompt`, `entity`, `scope`, `period`, `source_system`, `owner`, `due_date`, `evidence_id`, `status`
- **`test-plan.csv`**: `test_id`, `test`, `procedure_prompt`, `organization_control_id`, `scope`, `population_id`, `sample_ids`, `evidence_ids`, `actual_result`, `conclusion`, `reviewer`

## Domain Index

| Pack | Domain Focus | Evidence Requests | Test Plan |
|---|---|---|---|
| `agentic-ai` | Agentic AI governance, delegation, MCP boundaries, memory integrity, and runtime containment (16 areas) | [agentic-ai/evidence-requests.csv](agentic-ai/evidence-requests.csv) | [agentic-ai/test-plan.csv](agentic-ai/test-plan.csv) |
| `c5` | BSI Cloud Computing Compliance Criteria Catalogue (C5) assurance preparation | [c5/evidence-requests.csv](c5/evidence-requests.csv) | [c5/test-plan.csv](c5/test-plan.csv) |
| `hipaa` | HIPAA privacy, security, and breach readiness | [hipaa/evidence-requests.csv](hipaa/evidence-requests.csv) | [hipaa/test-plan.csv](hipaa/test-plan.csv) |
| `iso27001` | ISO/IEC 27001 information security management system (ISMS) planning | [iso27001/evidence-requests.csv](iso27001/evidence-requests.csv) | [iso27001/test-plan.csv](iso27001/test-plan.csv) |
| `iso42001` | ISO/IEC 42001 AI management system (AIMS) planning | [iso42001/evidence-requests.csv](iso42001/evidence-requests.csv) | [iso42001/test-plan.csv](iso42001/test-plan.csv) |
| `nist` | NIST risk management, control selection, and assessment planning | [nist/evidence-requests.csv](nist/evidence-requests.csv) | [nist/test-plan.csv](nist/test-plan.csv) |
| `pci` | Payment Card Industry (PCI DSS) scoping and preparation | [pci/evidence-requests.csv](pci/evidence-requests.csv) | [pci/test-plan.csv](pci/test-plan.csv) |
| `privacy` | Privacy governance and cross-jurisdiction applicability | [privacy/evidence-requests.csv](privacy/evidence-requests.csv) | [privacy/test-plan.csv](privacy/test-plan.csv) |
| `soc2` | AICPA SOC 2 Trust Services Criteria readiness and examination planning | [soc2/evidence-requests.csv](soc2/evidence-requests.csv) | [soc2/test-plan.csv](soc2/test-plan.csv) |
| `software-supply-chain` | Secure software development and supply-chain assurance | [software-supply-chain/evidence-requests.csv](software-supply-chain/evidence-requests.csv) | [software-supply-chain/test-plan.csv](software-supply-chain/test-plan.csv) |
| `supplier-cloud` | Third-party supplier and cloud shared-responsibility review | [supplier-cloud/evidence-requests.csv](supplier-cloud/evidence-requests.csv) | [supplier-cloud/test-plan.csv](supplier-cloud/test-plan.csv) |
