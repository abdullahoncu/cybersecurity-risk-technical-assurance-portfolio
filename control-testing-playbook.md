# Control testing playbook

For each control:
1. Define objective and risk addressed.
2. Define population, sample period and sampling method.
3. Identify authoritative evidence source.
4. Execute a reproducible test.
5. Record expected vs actual result.
6. Explain exceptions and impact.
7. Rate design, implementation and operating effectiveness separately.
8. Obtain control-owner response.
9. Create remediation item or document justified acceptance.
10. Retest and close only when acceptance criteria are met.

## Example: MFA for privileged identities
- Objective: prevent password-only compromise of privileged accounts.
- Population: all enabled privileged human and service identities in scope.
- Evidence: identity-provider export, Conditional Access policy export, sign-in logs, break-glass account procedure.
- Test: reconcile privileged identity population against MFA registration and enforced authentication policy; inspect exclusions and emergency accounts.
- Pass criteria: all in-scope privileged human identities are covered by enforced phishing-resistant or approved MFA, with documented and monitored emergency exceptions.
- Failure examples: policy in report-only mode; unowned exclusions; legacy authentication bypass; service accounts treated as human identities without compensating control.
- Limitations: a policy screenshot alone does not prove policy enforcement for every sign-in path.
