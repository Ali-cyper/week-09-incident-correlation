# Mistake Log — Week 09

| # | Mistake | Where it happened | Fix |
|---|---|---|---|
| 1 | Jumping to **TP** from suspicious behavior | Task 1 first draft | Suspicious is not Confirmed Malicious. Use Undetermined until evidence decides. |
| 2 | **Over-rating** evidence | Task 1 (outbound connection), Task 2 (logon time), Task 3 (certificate), Task 5 (DNS, TLS) | Ask "strong for what claim?" before assigning a rating. |
| 3 | Leaning to **Monitor / FP** when evidence is missing | Task 2 and Task 3 first drafts | Missing evidence means Undetermined + Escalate, not Monitor. |
| 4 | **Ignoring evidence** from earlier tasks | Task 3 ("only this evidence, I'd say FP") | The case is cumulative. Earlier findings do not disappear. |
| 5 | Leaving **Time Spent / AI Assistance** empty or vague | Tasks 1, 2, 5 | Fill them as I go, with real numbers and honest wording. |
| 6 | Not numbering evidence | Tasks 3 and 4 | Number first (E1, E2, ...), then write. |
| 7 | Listing the internal host IP as an IOC | Task 1 | An IOC is an external indicator, not my own asset. |
| 8 | Treating time pressure as a reason to delegate writing | Task 5 | Reduce the amount of work instead of delegating the thinking. |

## What improved this week

- Verdict moved from TP (first draft) to a defensible Undetermined + Escalate.
- Separated timing correlation from causation in every task.
- Refused to treat an unverified community report as independent confirmation.
- Wrote honest limitations instead of overclaiming.
