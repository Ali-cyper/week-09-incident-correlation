# Week 09 — Incident Correlation Lab (SIEM · Windows · PCAP · IOC)

Part of a self-designed 12-week SOC investigation curriculum. Earlier weeks covered evidence analysis, Windows event logs, PCAP analysis, SIEM correlation and Linux investigation. Week 9 moves from analyzing single pieces of evidence to investigating **one complete incident across multiple sources**.

> The goal is not to find a "malware" label fast. The goal is to correlate events, rank evidence honestly, and produce a verdict I can defend.

[Arabic version / النسخة العربية](README.AR.md)

---

## Scope

| Task | Focus | Output |
|---|---|---|
| 1 | SIEM alert investigation | What the alert proves and does not prove |
| 2 | Windows events (4624 / 4688 / 4689), process tree, baseline | Baseline-based assessment |
| 3 | PCAP summary (DNS, TCP, TLS, transfer size) | Network timeline and attribution limits |
| 4 | IOC correlation (domain, IP, hash) | Local evidence vs reputation evidence |
| 5 | Incident reconstruction | Unified timeline and final 12-section report |

## Case

| Case | Scenario | Verdict | Confidence | Action |
|---|---|---|---|---|
| [W9-C1](cases/W9-C1/README.md) | Excel spawns hidden encoded PowerShell on a finance workstation, followed by an external TLS connection | Undetermined | Medium | Escalate |

Time spent on W9-C1: **230 min** (50 / 70 / 40 / 30 / 40).

> **Training scenario.** All data is simulated. Names, domains and IPs are fictional or masked.

## Method

1. Rank every evidence item (Strong / Medium / Weak) and ask: *strong for what claim?*
2. For each item write what it **supports** and what it does **NOT prove**.
3. Build one unified UTC timeline. Never invent missing timestamps.
4. Separate **Facts** from **Assumptions**.
5. Test a benign explanation against a baseline.
6. Choose TP / FP / Undetermined, with Confidence justified by evidence only.

Core rule: **correlation is not automatically causation.**

## Repository structure

```
├── cases/          Investigation reports
├── templates/      12-section case report template
├── mistake-log.md  Recurring mistakes and how I fix them
├── reference.md    Quick reference for Week 9 rules
├── README.md
└── README.AR.md
```

## AI assistance disclosure

AI provided the simulated case data and task instructions, reviewed my drafts and pointed out errors. Drafts for Tasks 1-4 were written by me and revised after feedback. The consolidated Task 5 report was drafted with extensive AI assistance because of university exam time pressure.

## Author

Ali ([@Ali-cyper](https://github.com/Ali-cyper)) — Computer Science student, working toward a SOC Analyst role.
