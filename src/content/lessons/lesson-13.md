---
lesson: 13
title: "Endpoint Forensics"
description: "Introduction to endpoint forensics — timeline analysis, Windows timestamp interpretation, Sysmon, Plaso/log2timeline, and disk carving tools."
---

## Endpoint Forensics Overview

A detailed review of endpoint forensics is beyond the scope of this course — dedicated training organizations provide multi-week courses in filesystem forensics and memory forensics. This lesson provides an introduction to forensics concepts and how they help establish what happened during an incident. This course will NOT make you a forensic analyst, but it will help you understand what forensic analysts do and how to work with them.

---

## Endpoint Forensics: The Challenge

### Why Not Just Do Traditional Filesystem Forensics?

The idealized view of filesystem forensics — browsing neatly organized folders and finding a file called `evil_malware.exe` — is far from reality. A modern filesystem contains hundreds of thousands of files, registry entries, log fragments, cached data, and metadata scattered across the disk. Looking at a raw filesystem image is like trying to read a shredded newspaper — the information is there, but it is not organized in any useful way.

---

## Timeline Analysis

### Enter the Timeline

The key insight that makes endpoint forensics tractable is **timeline analysis**:

- We need a way to organize data points so we can search them effectively.
- The attacker controls many things, but they have to operate roughly in order, and each event is likely close to other events in time.
- Given some starting point (e.g., a known malicious file creation), we examine what else happened around that time, then trace forward (what did this cause?) and backward (what caused this?), pivoting through time.

### What Can Go in a Timeline?

Almost any type of event can be placed on a timeline:
- Network events (connections, DNS queries)
- Process events (creation, termination)
- File changes (creation, modification, deletion)
- Security sensor alerts
- User login/logout events
- Audit and <Term id="SYSMON">Sysmon</Term> logs
- Browser history
- Registry changes (Windows)
- And many more...

---

## Interpreting Windows Timestamps

Understanding how Windows records file timestamps is critical for forensic analysis. Windows NTFS tracks four timestamps per file, commonly called **MACB**:

- **M (Modified)** — Time the content of the file was last modified
- **A (Accessed)** — Time the content of the file was last opened or accessed
- **C (Changed)** — Time the record in the <Term id="MFT">Master File Table (MFT)</Term> was changed. Note: this is NOT the same as "created" — it tracks metadata changes. Not present on FAT or exFAT filesystems.
- **B (Born)** — Time the file was created

Different operations produce different timestamp patterns. For example, copying a file vs. moving it vs. downloading it from the internet all produce different MACB combinations. Understanding these patterns helps forensic analysts distinguish between, say, a file that was created locally and one that was downloaded by an attacker.

---

## Sysmon

<Term id="SYSMON">Sysmon</Term> (System Monitor) is part of Microsoft's <Term id="SYSINTERNALS">Sysinternals</Term> suite. It is a Windows system service and device driver that:

- Remains resident across system reboots
- Monitors and logs system activity with much greater detail than standard Windows event logging
- Provides detailed information about process creations, network connections, and changes to file creation timestamps

By collecting Sysmon events, you can identify malicious or anomalous activity and understand how intruders and <Term id="MALWARE">malware</Term> operate on your network. Sysmon is essentially free enhanced endpoint telemetry — it should be deployed on every Windows system in an organization.

---

## Plaso / log2timeline

### What Is log2timeline?

Plaso (formerly log2timeline) is a forensic tool that solves the core timeline analysis challenge: it reads data from a disk image, parses dozens of artifact types, and outputs everything in chronological order. Built with support from Google, it can process virtually any artifact type found on a disk image.

### Workflow

**Part 1: Getting Input**
```
log2timeline.py [options] DUMPFILE SOURCE
```

Examples:
- Generate a dump file from partition 2 of a VMware export:
  `log2timeline.py --partition 2 /tmp/output.plaso /inputs/disk.vmdk`
- Add data from a DD image of a Windows drive, including all Volume Shadow backups:
  `log2timeline.py -t "HOST_B_C:" --vss_stores all /tmp/output.plaso /inputs/disk.dd`

**Part 2: Tagging (Optional)**
```
psort.py -o null --analysis tagging --tagging-file file.txt /tmp/output.plaso
```
Apply descriptive tags to events for later categorization and filtering.

**Part 3: Generating Output**
```
psort.py [-a] [-o FORMAT] [-w OUTPUTFILE] DUMPFILE FILTER
```

Examples:
- Get the hour surrounding a specific time and output as CSV:
  `psort.py -o l2tcsv --slice "2013-10-31 16:20:00" --slice_size 60 -w output.csv /tmp/output.plaso`
- Get all events tagged with a specific term and output as JSON:
  `psort.py -o json_line -w output.json /tmp/output.plaso "tag contains 'bob'"`

Output can be further analyzed in a spreadsheet or imported into a log analysis system like Splunk.

---

## Other Filesystem Forensics Tools

### Carving Tools

Carving extracts files or data patterns from raw disk images, even from deleted files:

- **bulk_extractor** — Searches for patterns on disk (images, Social Security numbers, credit card numbers, email addresses)
- **Foremost** / **Scalpel** — Find and extract individual files from disk images based on file headers and footers
- **The Sleuth Kit** — Comprehensive open-source toolkit for filesystem analysis
- **pe_carve** — Specifically finds deleted Portable Executables (binary programs) — useful for recovering deleted malware

### Comprehensive Toolkits

- **SANS SIFT** — A pre-built forensic workstation image containing dozens of tools, available as a free download
- **EnCase** — Commercial forensic suite widely used in law enforcement
- **FTK (Forensic Tool Kit)** — Another widely-used commercial forensic platform
