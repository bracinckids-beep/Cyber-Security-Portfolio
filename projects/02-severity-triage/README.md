# 02 | Severity triage and detection thresholds

**Date:** December 12, 2026 · **Tool:** Splunk Cloud · **Data:** Simulated

## Objective

Use SPL to aggregate failed authentication events by source IP, classify severity, and filter events that satisfy an escalation threshold.

The [original lab write-up](original-lab-writeup.md) documents the observed exercises. Run [severity-test.spl](queries/severity-test.spl) in Search & Reporting to reproduce the three-level classification.

## Observations

| Test | Observed result |
|---|---|
| Grouped 5 simulated failures from one source | 1 results row, count 5 |
| 20 failures; filtered groups with count ≥ 25 | 0 qualifying rows |
| 15 failures; two-level rule | Low |
| 15 failures; three-level rule | Medium |

High is defined as at least 25 failures; Medium as 10–24; Low as fewer than 10. The order of `case()` is significant: evaluate the most restrictive High condition first.

## Analyst takeaway

The event count indicates the volume of activity, while the result-row count indicates the number of grouped records returned. Detection rules can quantify suspicious activity but cannot confirm a malicious cause. Check context and time window before escalation.

## Additional tests (not yet executed)

Boundary cases: 9 → Low; 10 → Medium; 24 → Medium; 25 → High. See [expected-boundary-tests.csv](results/expected-boundary-tests.csv).
## Severity Triage Screenshot

![Splunk Severity Triage](../../evidence/03-2026-12-14-IMG_004908BE-55D5-4B80-802A-223DCFD84405.webp)

This lab demonstrates high-severity threat filtering, incident prioritization, and escalation decisions using simulated authentication events in Splunk.
