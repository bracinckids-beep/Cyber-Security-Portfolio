# Draft simulated SOC triage note

**Status:** Training scenario, investigation pending — not a real incident.  
**Classification:** Potential brute-force activity; High lab severity.

**Summary:** The synthetic query identifies source IP 192.168.1.10 with 30 failed authentication attempts in a 30-minute window. It exceeds the simulated threshold of 20. The grouped query returns one result row. This does not demonstrate successful authentication or confirmed compromise.

**Next steps:** Confirm affected account(s), authentication timestamps, baseline failure rate, source context and MFA outcomes. Look for successful logins and post-authentication activity involving the same account; preserve relevant logs, document findings, and escalate under the organization's incident response procedure if appropriate.

**Evidence:** [Detection query](queries/alert-detection.spl), [alert configuration](alert-configuration.md). Scheduled trigger verification remains pending.
