# Enterprise risk scenarios (fictional)

## ER-01 — Privileged identity compromise
Because privileged identities authenticate to cloud and on-premises services, an attacker obtaining a privileged credential through phishing or token theft may gain administrative access, resulting in unauthorized configuration changes, data exposure and service disruption.
- Asset: identity control plane and critical workloads.
- Threat: credential theft / token replay.
- Weakness: inconsistent phishing-resistant MFA coverage and unreviewed exclusions.
- Inherent: Likelihood 4 × Impact 5 = 20 (Critical).
- Controls to validate: MFA enforcement, privileged access management, conditional access, sign-in monitoring, emergency access review.
- Evidence: identity inventory, policy export, sign-in sample, exception register, access review records.
- Illustrative residual: 3 × 5 = 15 (High), only if enforced coverage and monitoring are evidenced.
- Treatment: mitigate; close unapproved exclusions, enforce stronger MFA, alert on anomalous privileged sign-ins.

## ER-02 — Endpoint detection coverage gap
Because endpoint telemetry is incomplete on a subset of corporate devices, malicious execution or persistence may remain undetected, resulting in prolonged compromise and wider lateral movement.
- Inherent: 4 × 4 = 16 (High).
- Controls: EDR deployment, tamper protection, sensor health monitoring, asset-to-agent reconciliation, alert triage.
- Evidence: CMDB/asset inventory vs EDR device export, sensor health report, detection test results.
- Illustrative residual: 2 × 4 = 8 (Moderate), contingent on reconciliation and alerting.

## ER-03 — Vulnerability remediation delay
Because internet-facing systems may retain exploitable vulnerabilities beyond approved remediation windows, an attacker may compromise a public service, resulting in data loss or business interruption.
- Inherent: 4 × 5 = 20 (Critical).
- Controls: authenticated scanning, asset ownership, severity-based SLAs, exception governance, external attack-surface monitoring.
- Evidence: scan results, asset inventory, ticket history, exception approvals, retest results.
- Illustrative residual: 3 × 4 = 12 (High), dependent on verified remediation and exposure reduction.

## ER-04 — Insufficient security log coverage
Because critical identity and server events are not consistently collected or retained, malicious activity may not be detected or investigated, resulting in delayed containment and incomplete incident reconstruction.
- Inherent: 3 × 4 = 12 (High).
- Controls: logging standard, source onboarding, retention policy, pipeline health alerts, use-case coverage reviews.
- Evidence: source inventory, SIEM ingestion health, retention configuration, test event trace.
- Illustrative residual: 2 × 4 = 8 (Moderate).

## ER-05 — Sensitive data exfiltration
Because sensitive data repositories may lack consistent classification and DLP enforcement, an insider or compromised account may transfer confidential data to an unauthorized destination, resulting in contractual, regulatory and reputational impact.
- Inherent: 3 × 5 = 15 (High).
- Controls: data classification, DLP, access governance, egress monitoring, user training and incident workflow.
- Evidence: policy exports, DLP incident samples, access reviews, exception approvals.
- Illustrative residual: 3 × 4 = 12 (High).
