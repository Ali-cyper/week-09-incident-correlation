# Week 09 Quick Reference

## Evidence strength

| Rating | Meaning |
|---|---|
| Strong | Direct, solid evidence for the **specific claim** |
| Medium | Supports the claim but needs more evidence |
| Weak | Limited or insufficient hint |

Always ask: **strong for what?** Example: Event 4688 is Strong for "Excel started PowerShell", but not for "PowerShell was malicious".

## Verdict rules

- No verdict without evidence.
- Suspicious is not Confirmed Malicious.
- Use **Undetermined** when evidence does not decide.
- Do not raise Confidence without a clear reason.
- Do not exaggerate Impact.

## Correlation vs causation

- Same timing is not proof of cause. Example: DNS two seconds after PowerShell is a lead, not proof.
- Missing link here: a PID tied to the network connection (Sysmon Event 3 or EDR network telemetry).

## IOC handling

- IP or hash match alone does not prove compromise.
- Split **local evidence** (what we observed) from **reputation** (what feeds say).
- Reports that share a source are not independent confirmation.
- 9/68 detections means 9 engines flagged it, not a 13% chance of malware.
- No sandbox means no confirmed behavior.

## Timeline rules

- Normalize to UTC (Iraq is UTC+3).
- Never invent a missing timestamp.
- Keep dated context (domain registration, certificate start, file first seen) separate from timed events.

## Windows events used

| Event | Meaning |
|---|---|
| 4624 | Successful logon (Type 2 = interactive) |
| 4688 | Process creation (parent/child, command line) |
| 4689 | Process exit |

## Red flags seen in W9-C1

- Office app spawning PowerShell
- `-NoProfile -WindowStyle Hidden -EncodedCommand`
- Newly registered domain, self-signed certificate (CN=localhost)
- New .xlsm in Downloads with no history on the host

## Benign check

Compare against a known baseline (here: FinSync-Nightly, SYSTEM, svchost, 03:00) before calling something legitimate or malicious.
