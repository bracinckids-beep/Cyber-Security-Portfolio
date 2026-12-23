# 05 | Scheduled authentication threshold alert

**Date:** December 18, 2026 · **Tool:** Splunk Cloud · **Data:** Simulated  
**Status:** Detection query executed and alert configuration documented. Scheduled execution of the new named alert has not yet been verified.

## Objective

Generate timestamped authentication events, filter by a 30-minute window and create a scheduled alert for any source with at least 20 failed logins.

## Reproduce

- [15-minute time window](queries/time-window-15m.spl) — 15 synthetic failures from 192.168.1.10.
- [Detection query](queries/alert-detection.spl) — one qualifying IP row, with 30 failures, High severity.
- [Alert configuration](alert-configuration.md) — schedule and trigger settings.

## Alert logic

Each source IP is grouped by `stats count as failed_attempts by src_ip`; `where failed_attempts>=20` leaves only qualifying source groups. Set the scheduled alert to trigger if **number of result rows > 0**. One row is enough: that IP already met the threshold. With trigger mode Once, multiple matching rows yield one alert for that scheduled run.

## Observed result

| Source IP | Failed attempts | Severity | Result rows |
|---|---:|---|---:|
| 192.168.1.10 | 30 | High | 1 |

An older lab alert named **High Severity Failed Login Detection - Lab** was visible in Triggered Alerts with 24 alerts listed. The newly configured **Potential Brute Force Attack Detection** was not visible in the screenshot; avoid claiming that this new scheduled alert has triggered until it is verified.

## Validation checklist (pending)

- Confirm the new scheduled alert is saved and enabled.
- Check Triggered Alerts after the next five-minute interval; record the timestamp and results for the matching alert name.
- Disable the simulated alerts after testing. Generated data is recreated for every run and could cause repetitive alerts. Expiry settings apply to retained triggered alerts, not necessarily to disabling the scheduled search.
- For a production rule, use authorized real authentication logs, baseline thresholds, account-level correlation, and appropriate throttling and escalation workflows.

See [draft triage note](triage-note.md) and [test cases](results/expected-alert-tests.csv). Test cases are predictions, not executed tests.
## Scheduled Alert Screenshot

![Splunk Triggered Alerts](../../evidence/scheduled-alert-evidence.webp)

This screenshot demonstrates scheduled high-severity failed login alerts in Splunk Cloud, with 24 triggered alert records in a simulated training environment.
