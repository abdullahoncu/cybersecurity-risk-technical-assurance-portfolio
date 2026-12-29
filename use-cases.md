# Detection use cases

## DET-01 — Encoded or hidden PowerShell
- ATT&CK: T1059.001 (PowerShell).
- Data: Windows process creation / Sysmon Event ID 1 / DeviceProcessEvents.
- Signal: powershell.exe with encoded command, hidden window or suspicious download cradle.
- Triage: inspect parent process, user, host criticality, command line, script block logs, network connections and recent child processes.
- Risk link: endpoint execution control and script visibility.
- False positives: administration tools, software deployment, signed automation. Validate signer, parent, change ticket and destination.

## DET-02 — Password spray pattern
- ATT&CK: T1110.003 (Password Spraying).
- Data: Entra sign-in logs or Windows Event ID 4625.
- Signal: many accounts targeted from one source with low/moderate attempts per account.
- Triage: source reputation, targeted identities, success events, MFA outcomes, geo/ASN context and conditional access results.
- Risk link: authentication control effectiveness.
- False positives: NAT gateways, misconfigured applications, vulnerability scanners.

## DET-03 — Privileged group membership change
- ATT&CK: T1098 (Account Manipulation), context-dependent.
- Data: Windows Security Event ID 4728/4732/4756 or Entra audit logs.
- Signal: privileged group membership added outside approved change.
- Triage: actor, target, group, ticket, source host, subsequent logons and role activation.
- Risk link: privileged access governance and access review controls.

## DET-04 — Remote service creation
- ATT&CK: T1569.002 (Service Execution).
- Data: System Event ID 7045 / Sysmon Event ID 1 / EDR process telemetry.
- Signal: service installed with unusual binary path, account or remote administrative context.
- Triage: service image path, hash, signer, host timeline, admin activity, SMB/RPC context and change record.
- Risk link: lateral movement detection and endpoint hardening.

## DET-05 — Linux SSH authentication anomaly
- ATT&CK: T1110 (Brute Force), if evidence supports it.
- Data: auth.log / journald / SIEM Linux audit.
- Signal: repeated failures followed by success for same account/source or unusual privileged login.
- Triage: source IP, user validity, key vs password auth, sudo activity, session commands and host exposure.
- Risk link: remote access hardening and authentication monitoring.
