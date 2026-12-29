# Cloud security assessment checklist

Status values: Effective / Partially Effective / Ineffective / Not Implemented / Not Tested / Not Applicable.

| Domain | Test question | Evidence example | Common failure |
|---|---|---|---|
| IAM | Are privileged roles assigned only to approved identities? | Role assignment export, access review | Standing broad admin access |
| IAM | Are workload identities preferred over embedded long-lived secrets? | App config, secret inventory | Secrets embedded in code/pipelines |
| IAM | Are privileged actions protected by MFA/JIT? | Policy and sign-in evidence | Exclusions or report-only policies |
| Network | Is management-plane ingress restricted? | Effective firewall/NSG/security-group rules | 0.0.0.0/0 management ports |
| Storage | Is public access blocked unless approved? | Bucket/container policy and public-access setting | Anonymous or broad principal access |
| Storage | Is sensitive data encrypted and access-logged? | Encryption config, access logs | Unencrypted or unmonitored data |
| Logging | Are control-plane logs enabled across all accounts/subscriptions? | Coverage inventory and sample events | Partial account coverage |
| Logging | Are log stores protected from tampering? | IAM policy, retention lock, alert rules | Admin can silently delete logs |
| Secrets | Are secrets centrally stored and rotated? | Vault settings, rotation history | Static credentials with no owner |
| Workloads | Are images and workloads scanned? | Scan results, agent coverage | Unscanned images or unmanaged hosts |
| Governance | Do exceptions have owners and expiry dates? | Exception register | Permanent undocumented exceptions |
