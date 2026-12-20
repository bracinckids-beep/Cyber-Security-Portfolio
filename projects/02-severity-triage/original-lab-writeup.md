# Splunk Lab: Triage Simulated Failed Logins

## Objective

I used Splunk Search Processing Language (SPL) to count failed logins by source IP, test a detection threshold, and assign severity levels. This lab used synthetic events, not real login data.

## Reproduce the severity test

Paste this query into Splunk Search and open the **Statistics** tab:

```spl
| makeresults count=15
| eval status="Failed Login", src_ip="192.168.1.25"
| stats count by src_ip status
| eval severity=case(count>=25,"High",count>=10,"Medium",true(),"Low")
| table src_ip status count severity
```

`stats` groups the events by source IP and status. `case()` checks conditions in order, so the query checks for High before Medium. The cutoffs are for this lab only.

## Observed results

| Test | What I observed |
| --- | --- |
| Grouped 5 simulated failures from one source | One results row showed a count of 5. The number of rows and the number of events are different. |
| Generated 20 failures and filtered with `where count >= 25` | Zero rows matched because the group was below the cutoff. |
| Classified 15 failures with a two-level `if()` rule | Low, because the rule only assigned High at 25 or more. |
| Classified the same 15 failures with the three-level `case()` rule | Medium, because the count was at least 10 but below 25. |

## Boundary checks to run next

Change only the `makeresults count` value and compare the Statistics output with these predictions. These are expected results, not completed tests.

| Simulated failures | Expected severity |
| ---: | --- |
| 9 | Low |
| 10 | Medium |
| 24 | Medium |
| 25 | High |

## Analyst takeaway

I would investigate the source with the most repeated failures first in this lab. In a real alert, a high count on its own would not confirm a brute-force attack. I would check the time window, the accounts affected, and whether a successful login followed the failures before deciding whether to escalate.