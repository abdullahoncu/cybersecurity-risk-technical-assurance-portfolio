# Cloud remediation plan

| Priority | Finding | Action | Acceptance criteria | Evidence for closure |
|---|---|---|---|---|
| Critical | Public storage exposure | Disable anonymous/public access; review object access; rotate exposed secrets if applicable | No unapproved public access; data owner signs off; exposure review completed | Before/after policy export, access review, retest |
| High | Excessive IAM permissions | Remove unused/broad grants; introduce scoped roles and JIT elevation | No unexplained broad grants; privileged access reviewed and approved | IAM diff, approval, access review |
| High | Audit logging gaps | Enable organization-wide control-plane logging and protected central retention | All in-scope accounts/subscriptions send expected test events; disablement alert tested | Coverage report, sample event trace, alert test |
| High | Unrestricted management ingress | Restrict sources; use private access or managed bastion | No unapproved public management ports; exception approval exists | Effective rule export and external validation |
| Medium | Secret rotation gaps | Inventory secrets, assign owners and rotation schedule | All critical secrets have owner, storage location and rotation SLA | Vault inventory and rotation logs |

All target dates and owners must be set by the actual organization. Do not close a finding based solely on a ticket comment.
