# Evidence guide

The public portfolio uses structured summaries and reproduced SPL, rather than uploading unreviewed photos of the entire monitor. Raw photos can reveal browser tabs, account identifiers, service URLs, and image metadata; course screenshots can contain copyrighted material or assessment prompts.

The separate **Cybersecurity_Screenshots_Private.zip** archive contains original available screenshots grouped by training phase, organized chronologically with an inventory. Keep that archive outside GitHub. For publication, take fresh screenshots in Splunk using Windows Snipping Tool (Windows + Shift + S) and select only the query/results or dashboard content, excluding the browser URL, tabs, accounts and desktop. Verify that no sensitive information is visible before adding a screenshot.

Suggested high-value captures to add here:
- `dashboard-final.png`: five panels with 100, 75, 1 and 75%, plus the high-severity source bar chart.
- `severity-triage.png`: source count, severity and action columns.
- `detection-rule-tuning.png`: four IPs with failed, successful and priority columns.
- `alert-query.png`: one qualifying IP, 30 failed attempts, High severity.
- `alert-configuration.png`: threshold, cron expression and alert action without identifiers.
- `alert-triggered.png`: add only after the newly named alert is verified.

Add one or two clean screenshots per project and link them from its README. Do not publish the private archive, raw account details, course quiz prompts, or actual sensitive logs.
