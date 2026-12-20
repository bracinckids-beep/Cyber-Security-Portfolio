# Alert configuration

| Field | Configured value |
|---|---|
| Title | Potential Brute Force Attack Detection |
| Description | Detects source IPs with at least 20 failed authentication attempts within a 30-minute window; simulated training data |
| Permissions | Private |
| Alert type | Scheduled |
| Schedule | Cron |
| Cron expression | `*/5 * * * *` (every five minutes) |
| Search time selector | Last 60 minutes |
| Effective detection window | Last 30 minutes enforced by SPL |
| Trigger condition | Number of Results > 0 |
| Trigger mode | Once per matching scheduled run |
| Throttle | Unchecked during lab |
| Trigger action | Add to Triggered Alerts |
| Severity | High |
| Triggered alert expiry | 24 hours |

The selected 60-minute search range was used because the interface offered 15 or 60 minutes rather than 30. The SPL query applies the 30-minute condition. The screenshots show the configuration; verification of the newly named alert is pending.
