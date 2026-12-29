# 02 — Threat-Informed Security Risk & Detection Engineering

## Objective
Demonstrate the full path from attack scenario to telemetry, detection logic, triage, response and risk/control implications.

## Lab boundaries
All sample events are synthetic. Queries are examples and require schema validation, data-source onboarding and testing in the target SIEM before deployment. Do not execute response actions against systems without explicit authorization.

## Use cases
- Suspicious PowerShell execution.
- Password spray / repeated authentication failures.
- Privileged group membership change.
- Possible lateral movement via remote service creation.
- Linux SSH authentication anomaly.

## Deliverables
- `queries/` — KQL and SPL detection examples.
- `lab/synthetic-events.jsonl` — synthetic events.
- `use-cases.md` — analytic rationale, ATT&CK mapping and triage.
- `detection-validation.md` — validation plan and tuning.
