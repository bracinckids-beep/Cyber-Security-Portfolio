# 04 | Authentication correlation and detection rule tuning

**Environment:** Splunk Cloud · **Data:** Synthetic · **Status:** Guided training exercises completed, results confirmed in learner responses.

## Objective

Analyze failed and successful authentication, identify suspicious sources, test alternative Boolean conditions and tune a rule to reduce unnecessary high-priority flags while retaining attempted-compromise signals.

## Results

| Source IP | Failures | Successes | Tuned priority |
|---|---:|---:|---|
| 192.168.1.10 | 45 | 0 | Medium Priority |
| 192.168.1.20 | 25 | 5 | High Priority |
| 192.168.1.30 | 0 | 15 | Normal |
| 192.168.1.40 | 0 | 10 | Normal |

70 of 100 authentication events failed. Among failures, 192.168.1.10 contributed 64.29% and 192.168.1.20 contributed 35.71%.

## Reproduction steps

1. [Generate authentication logs](queries/generate-authentication.spl)
2. [Filter and summarize failures](queries/failure-percentages.spl)
3. [Group by source and status](queries/group-by-status.spl)
4. [Compare AND detection rule](queries/detect-and.spl) with [OR rule](queries/detect-or.spl).
5. [Run tuned multi-level detection](queries/tuned-detection.spl).

| Rule | Qualifying source IPs | Interpretation |
|---|---:|---|
| Failures ≥20 AND successes >0 | 1 | Flags the source with both failure and success evidence |
| Failures ≥20 OR successes >0 | 4 | Too permissive; flags normal successes in this lab |
| Tuned `case()` | 1 High, 1 Medium, 2 Normal | Separates potential compromise signals from excessive failures |

## Analyst observations

A high proportion of failed logins signals a need to investigate, not proof of a brute-force attack. I would still investigate 192.168.1.10 because an attempted attack does not require a successful login. The permissive OR rule can create false positives and alert fatigue. Grouping by source and login status alone does not prove sequence or that the same account was targeted.

## Next investigative step

Add a target user field, define an appropriate time window, verify chronology and look for related post-authentication activity. In production, validate thresholds with baseline activity and investigate other telemetry before escalation.

[Structured findings](results/authentication-summary.csv) are reconstructed from logged exercise values and are not raw Splunk exports.
![Authentication Correlation](../../evidence/Screenshot%202026-12-22%20211529.png)
**Evidence note:** This screenshot shows a reproduced lab using 100 simulated authentication events across three source IP addresses instead of the original four. The detection logic remains consistent.
