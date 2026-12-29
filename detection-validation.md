# Detection validation plan

## Validation stages
1. Confirm required data connector and table/index are populated.
2. Confirm timestamp normalization and host/user field mapping.
3. Run query against a known benign baseline.
4. Generate a controlled test event in an isolated lab or use supplied synthetic records.
5. Confirm the event is ingested, parsed and returned by the query.
6. Confirm alert severity, entity mapping, suppression and routing.
7. Measure detection latency and alert volume over a defined period.
8. Review false positives with system owners.
9. Record test evidence and query version.
10. Retest after parser, platform or query changes.

## Metrics
- Data-source coverage = onboarded in-scope sources / total in-scope sources.
- Detection test pass rate = successful test cases / executed test cases.
- Median detection latency = median(alert timestamp − event timestamp).
- False-positive rate = benign alerts / all reviewed alerts (define review population).
- Triage SLA attainment = alerts triaged within SLA / alerts requiring triage.

## Important limitations
A query that returns no rows may indicate no activity, missing data, parsing failure, wrong time range or incorrect field names. Validate telemetry health independently. ATT&CK mapping indicates behavioral relevance, not complete technique coverage.
