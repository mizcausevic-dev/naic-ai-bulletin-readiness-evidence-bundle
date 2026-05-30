# naic-ai-bulletin-readiness-evidence-bundle

> **NAIC AI Model Bulletin Readiness Evidence Bundle v0.1 draft.** Profile of the [Evidence Bundle spec](https://github.com/mizcausevic-dev/evidence-bundle-spec) scoped to evidence an insurer's program toward the **NAIC AI Model Bulletin (Nov 2023)** governance expectations + state-DOI adoptions thereof. Names the 6 obligation families (Governance · Risk Management · Third-Party AI Oversight · Testing & Validation · Consumer Protection · State DOI Examination Readiness), required evidence kinds per family, freshness windows, and the decision-document conventions a state DOI market-conduct examiner expects.

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com).

> Status: v0.1 draft. Profile at [`profile.json`](./profile.json), canonical example bundle at [`examples/coastguard-naic-2026q4/`](./examples/coastguard-naic-2026q4/).

## Why this exists

The **NAIC AI Model Bulletin (Nov 2023)** sets governance expectations for insurers' use of AI systems. 20+ state DOIs have adopted it (Connecticut first, Washington, Vermont, Rhode Island, Illinois, New Hampshire, Maryland, Nevada, Oklahoma, Pennsylvania, and others), each with their own scope tweaks. **NY DFS Circular Letter No. 7 (Jul 2024)** and **Colorado 3 CCR 702-10 Reg 10-1-1 (Life)** layer additional consumer-protection + external-third-party-audit obligations on top. An insurer assembling a market-conduct examination response for any of these states needs a uniform, citation-ready evidence package.

This profile defines what that package looks like.

## Obligation families

| Code | Bulletin section | Required evidence kinds |
| --- | --- | --- |
| **governance** | §2 | written-ai-program-document · board-approval-minute-entry · roles-and-responsibilities-matrix · ai-system-inventory |
| **risk-management** | §3 | per-system-risk-assessment · model-card · data-quality-evaluation · fitness-for-purpose-evaluation · performance-metrics-report · bias-evaluation-report · transparency-documentation · security-control-attestation · incident-response-playbook |
| **third-party-ai** | §4 | vendor-due-diligence-package · vendor-contract-with-audit-rights · vendor-representations-and-warranties · vendor-soc2-or-equivalent · ongoing-vendor-monitoring-report |
| **testing-validation** | §3 + §4 | pre-deployment-validation-report · periodic-revalidation-report · drift-monitoring-report · unfair-discrimination-test-report · change-management-record |
| **consumer-protection** | NY DFS CL 7 + CO 3 CCR 702-10 overlays | consumer-notice-template · adverse-action-notice-template-with-reason-codes · human-review-pathway-documentation · complaint-handling-procedure |
| **state-doi-examination-readiness** | Cross-cutting | state-doi-examination-log · audit-stream-extract · model-version-snapshot · regulatory-correspondence-log |

## Freshness windows

| Family | Window | Rationale |
| --- | --- | --- |
| governance_documents | P365D | Board-approval cycle |
| risk_management_artifacts | P180D | Twice-yearly model-risk review |
| third_party_ai_attestations | P365D | Vendor SOC 2 + due-diligence refresh |
| testing_validation | P90D | Quarterly validation cycle |
| consumer_protection_templates | P365D | Compliance-counsel review cycle |
| state_doi_examination_records | P730D | NAIC examination cycle ~3 years; 2-year retention floor |

## Canonical example

[`examples/coastguard-naic-2026q4/`](./examples/coastguard-naic-2026q4/) — Coastguard Insurance's 2026 Q4 NAIC readiness bundle covering two in-scope AI systems (VendorI ClaimsTriage v3.x + Coastguard internal RatingEngine v7.4), 13 evidence items across the six families. Cross-references the [`insurance-decision-record-audit-stream`](https://github.com/mizcausevic-dev/insurance-decision-record-audit-stream) extract under `state-doi-examination-readiness`.

## Composes with

| Repo | Role |
| --- | --- |
| [`evidence-bundle-spec`](https://github.com/mizcausevic-dev/evidence-bundle-spec) | Base spec |
| [`insurance-decision-record-audit-stream`](https://github.com/mizcausevic-dev/insurance-decision-record-audit-stream) | Audit-stream extracts feed `state-doi-examination-readiness` family |
| [`state-insurance-ai-disclosure-tracker`](https://github.com/mizcausevic-dev/state-insurance-ai-disclosure-tracker) | Identifies which state's obligations apply on which date |
| [`hipaa-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/hipaa-readiness-evidence-bundle) | Sibling HealthTech compliance bundle |
| [`ferpa-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/ferpa-readiness-evidence-bundle) | Sibling EdTech compliance bundle |
| [`respa-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/respa-readiness-evidence-bundle) | Sibling PropTech compliance bundle |

## Compliance posture

InsurTech-readiness scaffolding for the NAIC AI Model Bulletin (Nov 2023) and state-DOI adoptions thereof — including NY DFS Circular Letter No. 7 (Jul 2024) and Colorado 3 CCR 702-10 Reg 10-1-1. Supports an insurer's program toward governance + risk-management + third-party-AI + testing + consumer-protection + state-DOI examination readiness. Does not by itself establish compliance with the NAIC bulletin or any state DOI regulation. Per the standing public-language guardrail: *readiness · evidence · posture · controls · scaffolding* — never "NAIC-compliant" or "state-DOI-attested" without an external attestation.

## License

MIT — see [`LICENSE`](./LICENSE).
