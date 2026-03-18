---
lesson: 15
title: "Investigation Log"
description: "Why investigation logs are essential, what makes a good log, how to record and store them, and what content should be included."
---

## Investigation Log Overview

An investigation log is the detailed record of everything that happens during an incident investigation. It may seem like bureaucratic overhead during the pressure of an active incident, but a well-maintained log can be the difference between a successful prosecution, a defensible legal position, and organizational learning — or none of those things.

---

## Why Do You Need a Log?

Three critical reasons:

1. **Remember what you did** — investigations can span days or weeks. Human memory is unreliable, especially under stress. The log ensures nothing is forgotten or misremembered.

2. **Documentation of process** — the log demonstrates that your investigation followed a sound, defensible methodology. This matters for internal reviews, regulatory inquiries, and legal proceedings.

3. **Someone else may have to testify to your work** — in legal proceedings, the person who performed the analysis may not be the person who testifies. The log must be detailed enough for another qualified professional to understand and explain the work.

---

## What Makes a Good Log?

### Characteristics of a Good Log

**Append/write only** — entries should only be added, never deleted or modified. If you make an error, add a correction entry rather than altering the original. This preserves the integrity of the record and prevents accusations of tampering.

**Clearly communicates how conclusions were reached** — it's not enough to record *what* you concluded. The log must show the logical chain: what evidence you examined, what you observed, and how those observations led to your conclusion.

**Details every step of the investigation** — no shortcuts. Every action taken, every tool run, every file examined should be recorded.

---

## How Should You Record It?

### Paper Logs

Paper investigation notebooks have been used in forensics for decades:
- **Page removal should be evident** — use bound notebooks where torn pages are obvious, not loose-leaf binders
- **Numbered pages** — ensures completeness is verifiable

### Electronic Logs

Electronic logs offer advantages for team-based investigations:
- **Prefer shared systems** between analysts — everyone sees each other's work in real time
- **Prefer systems where erasure is impossible or evident** — append-only databases, version-controlled documents, or dedicated case management platforms

In practice, many teams use a combination — a shared electronic system (like a wiki, case management tool, or shared document) as the primary log, with individual paper notebooks for field work.

---

## What Goes in a Log?

### Evidence Collection and Transfer

Every piece of evidence must be documented from acquisition to analysis. Example entries:

```
2020/01/07 13:30 – Network logs indicated traffic came from laptop logged in as jdoe1
2020/01/07 13:30 – Requested jdoe1 laptop drive from IT staff
2020/01/08 09:00 – Bob from IT provided jdoe1 laptop drive
    Source Drive 1, Samsung 500GB SSD, Model 1235, Serial ABCD
2020/01/08 12:00 – Duplicated Source Drive 1
    Working Copy 1A, Hash: 42f94e48fa6ef9f06b483955e60487f2d607a583
2020/01/08 12:00 – Transferred Source Drive 1 to working storage.
    Shelf 3B, bag no AX57
```

Note the level of detail: make, model, serial number, cryptographic hash of the forensic image, physical storage location. This is <Term id="CHAIN_OF_CUSTODY">chain of custody</Term> documentation.

### Analysis and Conclusions

Every analytical step should be recorded with reasoning:

```
2020/02/01 08:00 – Analysis of IDS logs indicated successful transfer of
    malware from 1.2.3.4
2020/02/01 09:00 – Analysis of Windows logs on Drive 1A indicated malware
    not saved to disk
2020/02/01 09:05 – Analysis of MFT on Drive 1A shows indications malware
    was executed
2020/02/01 09:05 – Given IDS log of transfer and disk logs, conclusion
    reached that malware was received on jdoe1 from 1.2.3.4 and executed,
    but not saved to disk
```

Also record:
- **Justification for why analysis was skipped** — if you chose not to analyze something, document why (time constraints, not relevant, etc.)
- **Dead ends** — analysis that didn't produce useful results is still important to record, both for completeness and to prevent duplicated effort

---

## How Should You Store Your Log?

- **Preserve the log as though it is evidence itself** — because in legal proceedings, it may be treated as such
- **Maintain the log as long as the investigation is viable** — this may be years, depending on statute of limitations and litigation timelines
- Store in a secure, access-controlled location with backup

---

## Summary

- The log should reflect **everything** that happened in the investigation, including things that didn't work out.
- You should be able to **defend that things not in the log didn't happen** — if an action isn't logged, a reasonable assumption is that it wasn't performed.
- When in doubt, write it down. Over-documentation is always preferable to under-documentation.
