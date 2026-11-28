# W9-C1 — Excel → Encoded PowerShell → External TLS

| Field | Value |
|---|---|
| Host / IP | WS-FIN-07 / 10.20.4.37 (fictional) |
| User | CORP\hsamir (fictional) |
| Incident date | 2026-11-10 |
| Trigger | Elastic alert: Suspicious PowerShell Execution (Encoded Command) |
| Sources | Elastic SIEM, Windows Security logs, PCAP summary, IOC / Threat Intel |
| Verdict | **Undetermined** |
| Confidence | **Medium** |
| Action | **Escalate** |
| Time spent | 230 min |

## Unified timeline (UTC)

| Time | Source | Event |
|---|---|---|
| 06:31:02 | Windows 4624 | Interactive logon (Type 2, Kerberos, non-elevated) |
| 06:40:55 | Windows 4688 | Excel opens `Q4_Budget_Review_v2.xlsm` from Downloads |
| 06:42:17 | Windows 4688 + SIEM | Excel spawns hidden PowerShell with `-EncodedCommand` |
| 06:42:19 | PCAP | DNS query for `cdn-update-sync.net` |
| 06:42:21 | PCAP | TLS connection to the resolved IP, self-signed cert (CN=localhost) |
| 06:42:22-25 | PCAP | 1.2 KB sent, 38.4 KB received |
| 06:42:26 | Windows 4689 / PCAP | PowerShell exits / client closes TCP |
| 06:55:12 | Windows 4689 | Excel exits |

Context dates: domain registered 2026-11-07, certificate valid from 2026-11-08, file first seen 2026-11-09.

## Why Undetermined

- **Proven:** Excel launched hidden encoded PowerShell, and the host then contacted a recently registered domain.
- **Suspected:** a macro downloader (Excel-to-PowerShell, new .xlsm in Downloads, new domain, self-signed certificate).
- **Not known:** the decoded command, the TLS payload, which process made the connection (no PID in the PCAP), and whether the EDR hash matches the workbook Excel opened.

## Benign explanation tested

A finance automation workflow is possible, but unlike the known FinSync-Nightly task (SYSTEM, svchost, 03:00, other hosts) this ran under a user, from Excel, at a new time, on a host with zero PowerShell history. No approved automation was documented.

## Full report

Place the final 12-section report here as `report.md`.
