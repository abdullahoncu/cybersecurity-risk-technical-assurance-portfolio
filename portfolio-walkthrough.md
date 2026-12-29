# Interview walkthrough — 8 to 10 minutes

## Opening
"I built this portfolio to demonstrate the connection between hands-on security investigation and risk governance. The scenarios and evidence are synthetic, but the methods, test logic and deliverable structure are designed to be reproducible."

## Project 1
Explain one risk scenario end-to-end: asset, threat event, weakness, business consequence, inherent score, controls, evidence, residual score, treatment and accountable owner. Be ready to defend why the likelihood and impact scores are reasonable.

## Project 2
Show a detection use case. Explain data source prerequisites, query logic, ATT&CK mapping, expected alert, false-positive tuning, triage steps and containment decision. Explain why a query alone does not prove detection coverage.

## Project 3
Show a cloud misconfiguration scenario. Explain the affected resource, exposure, identity permissions, logging evidence, business impact, remediation and retest criteria. Distinguish configuration compliance from continuous control effectiveness.

## Questions to prepare for
- How do you distinguish a vulnerability, a threat, a risk and a control gap?
- How do you calculate inherent and residual risk?
- What makes evidence sufficient for operating-effectiveness testing?
- What would you do when a control owner disputes a finding?
- How do you prioritize a critical technical issue with high remediation cost?
- How do you validate that a SIEM detection is actually firing?
- What are the limitations of a point-in-time cloud configuration review?
- When would you accept risk, and who should approve it?

## Do not overclaim
Never describe synthetic test data as production telemetry, a lab query as a deployed detection, or an illustrative control mapping as a completed audit.
