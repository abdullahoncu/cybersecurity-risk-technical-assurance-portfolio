# Cybersecurity Risk, Technical Assurance & GRC Portfolio

A practical, lab-based portfolio demonstrating how technical security evidence can be translated into risk decisions, control assessments, and remediation plans.

> **Portfolio integrity statement:** This repository is a self-directed demonstration using synthetic scenarios and illustrative evidence. It does not claim that assessments were performed for a real employer, customer, or production environment. Replace illustrative values with verified evidence before presenting any item as a completed assessment.

## Portfolio projects

| Project | Demonstrates | Main deliverables |
|---|---|---|
| 01 — Enterprise Cybersecurity Risk Assessment & Control Validation | Risk identification, inherent/residual risk, control design and operating effectiveness | Risk register, control matrix, ISO 27001 mapping, remediation plan |
| 02 — Threat-Informed Security Risk & Detection Engineering | Investigation, detection logic, MITRE ATT&CK mapping, detection gap analysis | Synthetic telemetry, KQL/SPL queries, test cases, detection coverage and response playbooks |
| 03 — Cloud Security Risk & Compliance Assessment | Azure/AWS configuration risk, IAM, logging, exposure, cloud control assurance | Cloud risk register, cloud control matrix, benchmark mapping, remediation backlog |

## Quick start

1. Read `docs/methodology/risk-methodology.md`.
2. Review the Excel workbooks in `workbooks/`.
3. Inspect the detection queries in `02-threat-informed-detection/queries/`.
4. Run the synthetic test cases in `02-threat-informed-detection/lab/` only in an authorized lab.
5. Review the evidence and remediation templates in `templates/`.
6. Adapt the assumptions and scoring to the organization being assessed.

## Repository map

```text
.
├── 01-enterprise-risk-assessment/
├── 02-threat-informed-detection/
├── 03-cloud-risk-compliance/
├── docs/
│   ├── methodology/
│   ├── architecture/
│   └── interview-guide/
├── templates/
├── workbooks/
└── LICENSE
```

## Method and standards

- ISO/IEC 27001:2022 — Information security management systems and Annex A controls.
- NIST Cybersecurity Framework 2.0 — Govern, Identify, Protect, Detect, Respond, Recover.
- NIST SP 800-30 — Risk assessment concepts.
- MITRE ATT&CK — Adversary tactics and techniques.
- CIS Benchmarks — Secure configuration guidance (validate benchmark version and platform applicability before use).

This repository provides **illustrative mappings**, not a certification-ready Statement of Applicability or a substitute for legal, regulatory, or formal audit interpretation. Control applicability and exact control wording must be verified against licensed/current standards.

## Risk scoring model

Likelihood and impact are scored 1–5. Inherent risk = likelihood × impact. Residual risk is scored after considering evidenced control effectiveness. Risk bands: 1–4 Low, 5–9 Moderate, 10–16 High, 17–25 Critical. The model is intentionally simple and should be calibrated to organizational risk appetite.

## Evidence quality

Each assessment should record:
- Evidence ID, source, timestamp, scope, owner and collection method.
- Whether evidence is direct, corroborative, sampled or management-provided.
- Test procedure, expected result, actual result and exceptions.
- Limitations, false-positive/false-negative considerations and retest date.

Do not upload customer data, real logs containing personal information, credentials, tokens, internal hostnames, IP addresses or proprietary material to a public repository. Use synthetic or sanitized data only.
