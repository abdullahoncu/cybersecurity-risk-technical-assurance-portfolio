# Portfolio architecture and evidence flow

```mermaid
flowchart LR
  A[Assets and business services] --> B[Threat and vulnerability scenarios]
  B --> C[Risk register]
  D[Policies and technical configurations] --> E[Control assessment]
  F[SIEM / EDR / Cloud telemetry] --> E
  E --> G[Control gaps and evidence]
  C --> H[Risk treatment plan]
  G --> H
  H --> I[Owners, due dates, acceptance criteria]
  I --> J[Retest and residual risk review]
```

The three projects share the same governance loop:
**scope → evidence → risk → control assessment → treatment → retest → residual risk acceptance**.
