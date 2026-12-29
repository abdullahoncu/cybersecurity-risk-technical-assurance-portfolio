# Cloud risk scenarios (fictional)

## CLD-01 — Publicly accessible object storage
An overly permissive storage policy may expose confidential objects to unauthorized parties, resulting in data disclosure and contractual/regulatory consequences.
- Check: public access settings, bucket/container policy, ACLs, access logs, data classification and exception records.
- Evidence: configuration export, policy JSON, access log sample, owner confirmation.
- Treatment: block public access by default; approve narrow exceptions; monitor policy changes.

## CLD-02 — Excessive cloud IAM permissions
Overly broad roles or long-lived credentials may allow an attacker or compromised workload to perform unauthorized actions, resulting in privilege escalation or data compromise.
- Check: role assignments, trust policies, access keys, workload identities, last-used data and access reviews.
- Evidence: IAM export, role policy, authentication logs, key rotation records.
- Treatment: least privilege, workload identity, just-in-time elevation, key rotation and alerting.

## CLD-03 — Inadequate cloud audit logging
Missing or incomplete control-plane logs may prevent detection and reconstruction of malicious or unauthorized changes.
- Check: subscription/account coverage, diagnostic settings, trail status, protected storage, retention and alerting.
- Evidence: logging configuration, sample events, pipeline health and retention settings.
- Treatment: centralize logs, protect integrity, alert on logging disablement and test ingestion.

## CLD-04 — Unrestricted management plane
Broad inbound management access may expose administrative interfaces to scanning, credential attacks and exploitation.
- Check: security groups, NSGs, firewall rules, bastion/JIT controls, source restrictions and flow logs.
- Evidence: effective rules, resource inventory, access logs and approved exceptions.
- Treatment: remove broad ingress, use private access/bastion, enforce MFA and monitor administrative sessions.
