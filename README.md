# GRC Assurance Specs

Organization-neutral regulatory design specifications, firm audit guidance references, catalog schemas, and reusable evidence/test-plan CSV templates for governance, risk, compliance (GRC), and AI assurance engineering.

## Repository Contents

- **Regulatory Design Specs:** [reports/AI_IN_AUDIT_REGULATORY_DESIGN_SPECS_2026-12-25.md](reports/AI_IN_AUDIT_REGULATORY_DESIGN_SPECS_2026-12-25.md) — Concrete engineering, data-model, workflow, certification, archival, confidentiality, and independence requirements synthesized from UK FRC, PCAOB, IAASB, AICPA, IESBA, and IIA guidance on AI in auditing.
- **Firm Audit Guidance:** [guides/FIRM_AUDIT_GUIDANCE.md](guides/FIRM_AUDIT_GUIDANCE.md) — Curated reading path of public practice guidance from BDO, Deloitte, EY, KPMG, and PwC covering IPE reliability, ICFR, third-party SOC report review, and AI audit readiness.
- **Audit Packs:** [audit-packs/README.md](audit-packs/README.md) — Index of 11 domain packs (`agentic-ai`, `c5`, `hipaa`, `iso27001`, `iso42001`, `nist`, `pci`, `privacy`, `soc2`, `software-supply-chain`, `supplier-cloud`), each providing structured `evidence-requests.csv` and `test-plan.csv` templates.
- **Catalog Schema:** [catalog/source.schema.json](catalog/source.schema.json) — JSON Schema (Draft 2020-12) defining provenance, licensing, acquisition, review state, and classification metadata for authoritative source records.

## Scope & Usage Notes

- All artifacts are organization-neutral reference specs and planning templates, not legal advice or completed audit engagements.
- Evidence request and test-plan CSVs are structured for direct import into audit workpaper tools, GRC platforms, or automated validation pipelines.

## License

Released under the [MIT License](LICENSE).
