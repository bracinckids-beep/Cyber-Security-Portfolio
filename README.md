# Cybersecurity Portfolio | SOC & SIEM SPECIALIST

Hands-on cybersecurity training projects focused on defensive monitoring, authentication analysis, detection engineering and incident triage.

**Education:** Bachelor's degree in Liberal Arts (Psychology focus); Google Cybersecurity Professional Certificate (completed December 2026, self-reported).  
**Target roles:** Junior Cybersecurity Analyst · SOC Analyst I · SIEM Analyst.

## Featured work

| Project | Demonstrated skills | Key outcome | Status |
|---|---|---|---|
| [01 · Brute-force authentication analysis](projects/01-brute-force-authentication/README.md) | SPL, log aggregation, timestamps | 34 failed attempts and one successful login in a 35-event simulation | Lab run; grouped-query verification pending |
| [02 · Severity triage](projects/02-severity-triage/README.md) | `stats`, `case`, `where`, boundary conditions | Tested and classified 15 simulated failures as Medium | Completed lab; additional boundary checks proposed |
| [03 · SOC monitoring dashboard](projects/03-soc-monitoring-dashboard/README.md) | KPI aggregation, visualization, conditional filtering | 100 failures, 75 high severity, one source requiring escalation | Completed; dashboard shown in saved evidence |
| [04 · Authentication correlation & tuning](projects/04-authentication-correlation/README.md) | Conditional counts, `AND`/`OR`, threat prioritization | Recorded 70 failures and 30 successes; narrowed permissive detection logic | Completed guided exercises |
| [05 · Scheduled threshold alert](projects/05-scheduled-alert/README.md) | Time windows, cron, alert conditions | 30 failures in the simulated 30-minute window; one qualifying row | Query and alert configuration completed; new alert trigger verification pending |
| [06 · Python security automation practice](projects/06-python-security-automation/README.md) | File I/O, regular expressions, lists, debugging | Practice with parsing security logs and updating allow lists | Course lab evidence; original notebooks/files not yet supplied |

## Technical skills

- **Python:** file handling, loops, conditional logic, regular expressions and debugging
- **Splunk Cloud / SPL:** searching, aggregation, time filtering, detection rules, severity classification, dashboards and scheduled alert configuration
- **Linux and SQL:** foundational knowledge developed during Google Cybersecurity training
- **Security operations:** authentication log analysis, alert triage, evidence-based prioritization, false-positive / false-negative reasoning, incident escalation
- **Frameworks:** foundational incident response and NIST concepts from certificate coursework

## Explore the evidence

Each project contains a concise write-up, reproducible SPL where available, results or expected outcomes, and limitations. The [evidence guide](evidence/README.md) explains how private raw screenshots can be reviewed and safely added later. [Interview notes](INTERVIEW-NOTES.md) summarize key takeaways.

## Scope and integrity

All Splunk examples use synthetic authentication events generated in a training environment. The IP addresses are simulated; none identifies a real attacker. Thresholds and priority labels are training choices, not universal production standards. No real system was attacked or compromised. This portfolio documents guided hands-on learning, not paid cybersecurity employment or an official Splunk certification. Queries were organized/reconstructed from prior training and original notes; they have not been independently executed in a live Splunk instance during this packaging process.

I am continuing practical SIEM training while preparing for cybersecurity analyst roles.
