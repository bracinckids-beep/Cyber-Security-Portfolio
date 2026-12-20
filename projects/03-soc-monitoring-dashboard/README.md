# 03 | SOC Security Monitoring Dashboard

**Date:** December 13–14, 2026 · **Tool:** Splunk Cloud Classic Dashboards  
**Status:** Completed. The saved dashboard was visually verified in the training screenshots.

## Objective

Build a single view of suspicious authentication activity, prioritize sources, calculate security metrics, and present findings clearly for SOC triage.

## Dataset

100 simulated failed logins distributed across four source addresses.

| Source IP | Failed logins | Severity | Escalation criterion (≥40) |
|---|---:|---|---|
| 192.168.1.10 | 45 | High | Escalate |
| 192.168.1.20 | 30 | High | Monitor |
| 192.168.1.30 | 15 | Medium | Monitor |
| 192.168.1.40 | 10 | Medium | Monitor |

High: ≥25; Medium: 10–24; Low: <10. These are lab thresholds, not a production severity standard.

## Dashboard panels

| Panel | Observed value | Reproduction query |
|---|---:|---|
| Total Failed Login Attempts | 100 | [total-failed-logins.spl](queries/total-failed-logins.spl) |
| High-Severity Failed Login Attempts | 75 | [high-severity-count.spl](queries/high-severity-count.spl) |
| IP Addresses Requiring Escalation | 1 | [escalation-count.spl](queries/escalation-count.spl) |
| High-Severity Failed Login Percentage | 75% | [high-severity-percentage.spl](queries/high-severity-percentage.spl) |
| Failed Login Attempts by High-Severity Source IP | 45; 30 | [high-severity-bar-chart.spl](queries/high-severity-bar-chart.spl) |

### Reproducing the dashboard

Run each panel query separately in Search & Reporting. Select Single Value for the four KPI panels and format the percentage with a `%` unit after the number; select Bar Chart for the source IP panel. Save each as a Dashboard Panel under one private Classic Dashboard titled **SOC Security Monitoring Dashboard**. Arrange metrics in two pairs above the chart.

## Quantitative findings

75 of 100 events (75%) are in the high-severity groups. Of those 75, 45/75 (60%) belong to 192.168.1.10 and 30/75 (40%) to 192.168.1.20. The `eventstats` total is repeated on grouped rows and must not be summed again.

Separate [severity-classification.spl](queries/severity-classification.spl) and [prioritize-and-calculate.spl](queries/prioritize-and-calculate.spl) show the progression from counts to severity and escalation.

## Investigative recommendation

Prioritize 192.168.1.10 for further investigation under this lab threshold while continuing to monitor 192.168.1.20. Check for the same target account, timing, other login evidence and subsequent activity before confirming an incident.

See [dashboard metrics](results/dashboard-metrics.csv), [source counts](results/source-counts.csv) and [evidence guide](../../evidence/README.md). The original dashboard image is retained privately; cropped, privacy-reviewed evidence can be added later.
## Dashboard Screenshot

![SOC Security Monitoring Dashboard](../../evidence/dashboard-final-png.png)
