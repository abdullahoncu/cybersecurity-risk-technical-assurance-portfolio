# Risk assessment and control validation methodology

## 1. Scope

Define business services, systems, data classes, locations, trust boundaries, third parties, assessment period and exclusions. Record assumptions and obtain authorization before testing.

## 2. Risk statement format

Use: **Because of [threat / threat event] exploiting [vulnerability / condition], [asset or process] may experience [event], resulting in [business impact].**

Avoid vague entries such as "weak security". State the scenario and consequence.

## 3. Scoring

Likelihood (1–5):
1 Rare — exceptional conditions; no known exposure in scope.
2 Unlikely — plausible but requires multiple conditions.
3 Possible — credible scenario with some exposure or supporting evidence.
4 Likely — exposure and threat activity make occurrence probable.
5 Almost certain — active exploitation, repeated events, or near-inevitable conditions.

Impact (1–5):
1 Negligible — minimal localized disruption.
2 Minor — limited service or data impact, quickly recoverable.
3 Moderate — material team/service disruption or limited sensitive-data exposure.
4 Major — significant business interruption, regulatory/customer impact, or sensitive-data compromise.
5 Severe — critical service outage, broad compromise, major legal/regulatory or safety impact.

Risk = likelihood × impact. Bands: 1–4 Low, 5–9 Moderate, 10–16 High, 17–25 Critical.

Residual risk must be reassessed, not mechanically reduced. Record control evidence and rationale. If evidence is absent, do not assume a control is effective.

## 4. Control assessment

Assess separately:
- Design effectiveness: would the control, if implemented as designed, address the risk?
- Implementation: is the control present in the stated scope?
- Operating effectiveness: did it operate consistently during the sample period?
- Evidence quality: is the evidence sufficient, current, attributable and reproducible?

Use statuses: Effective, Partially Effective, Ineffective, Not Implemented, Not Tested, Not Applicable. Not Tested is not a pass.

## 5. Risk treatment

Choose Avoid, Mitigate, Transfer/Share, or Accept. Acceptance requires a named accountable risk owner, rationale, expiry/review date and approval consistent with delegated authority.

## 6. Remediation prioritization

Prioritize based on residual risk, exploitability, exposure, asset criticality, control dependency, remediation effort and compensating controls. Every action needs an owner role, target date, measurable acceptance criteria and retest evidence.

## 7. Assurance boundaries

A configuration snapshot is not proof of sustained operation. A policy document is not proof that the control operates. A query returning zero events is not proof of no threat. State sample sizes, time windows, data-source coverage and known blind spots.
