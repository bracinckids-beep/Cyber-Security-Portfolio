# 01 | Brute-force authentication analysis

**Date:** December 12, 2026 · **Tool:** Splunk Cloud · **Data:** Simulated

## Objective

Investigate repeated failed authentication followed by a successful login from the same training user and source IP. Distinguish a suspicious pattern from a confirmed compromise.

## Method

1. Generate 35 synthetic events with `makeresults`; assign sequential attempt numbers.
2. Model one user (admin) and documentation IP 192.0.2.15.
3. Assign 34 failures and one success; space the events 10 seconds apart.
4. Review timestamps and login actions.

**Reproduce:** Run [01-generate-events.spl](queries/01-generate-events.spl). The original query file is preserved in [original-lab-notes.txt](original-lab-notes.txt). [02-group-events.spl](queries/02-group-events.spl) was assigned; execution is not verified.

## Findings

The source notes record 35 generated events, 34 failed logins and one successful login. In the simulated sequence, the success follows the failures. This pattern may indicate password guessing or an attempted account compromise; it does not establish a real attack.

## Recommended investigation

Check the account, source reputation and authentication time window, MFA results and normal user behavior. Review activity after the successful authentication, document relevant evidence and escalate in accordance with the organization's incident response procedures.

## Limitations

This exercise uses generated events, not production data. The grouping query is an expected-output reproduction, not an independently verified result.
## Brute-Force Authentication Screenshot

![Splunk Brute-Force Authentication](../../evidence/brute-force-authentication.png.webp)

This lab demonstrates 35 simulated authentication events, with 34 failed login attempts followed by one successful login.
