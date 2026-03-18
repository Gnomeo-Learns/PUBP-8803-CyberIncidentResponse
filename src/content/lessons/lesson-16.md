---
lesson: 16
title: "Digital Evidence Handling"
description: "Digital forensics fundamentals — considerations for evidence handling, types of evidence, the four-step analysis process, and insource vs. outsource decisions."
---

## Digital Evidence Handling Overview

<Term id="NIST">NIST</Term> 800-86 defines digital forensics as the application of science to the identification, collection, examination, and analysis of data while preserving the integrity of the information and maintaining a strict <Term id="CHAIN_OF_CUSTODY">chain of custody</Term> for the data.

**Disclaimer**: This lesson provides a general overview of evidence handling in digital investigations. It should not be used as the basis for a criminal investigation or treated as sufficient to provide evidence in a court of law. Always consult with qualified legal counsel and certified forensic professionals.

---

## Considerations

### Treat Every Case Like It's Going to Court

Whether the incident appears to be a criminal case, an inside job, a potential lawsuit, or a financial matter — follow the same rigorous process every time. You rarely know at the start of an investigation where it will end up. A minor security incident can escalate into a criminal case or lawsuit. If you only apply rigorous evidence handling when you think it matters, you will inevitably make mistakes on the cases where it turns out to matter most.

### What Courts Look For

A court evaluating your investigation will assess:

- **Maintaining chain of custody** — Can you account for every person who handled the evidence and every transfer of custody?
- **Preservation of integrity** — Can you prove the evidence was not altered during your investigation? (Typically demonstrated through cryptographic hashes.)
- **Reasonableness of procedures** — Did you follow established, defensible methodologies?
- **Protecting systems from evidence** — Did you ensure that malicious evidence (malware, exploit code) didn't infect your forensic systems?

### When Do We Need Evidence Handling?

- **Security incident response** — investigating cyber attacks, data breaches, malware infections
- **Investigations** — internal investigations of policy violations, fraud, or misconduct
- **Service incident response** — even non-security IT incidents (slow website, service failure) can turn into security matters

A subtle but important point: IT or service teams responding to operational problems are **not trained in evidence handling**. Their job is to get systems working again, which often means rebooting servers, clearing logs, or restoring from backups — all of which can destroy evidence. Security professionals should establish clear boundaries with IT teams about when to pause normal troubleshooting because evidence preservation takes priority.

---

## Types of Evidence

Evidence in a digital investigation can come from many sources:

**Host-based evidence:**
- Antivirus/endpoint protection logs
- Operating system and security logs
- Application and service logs
- Files (documents, executables, scripts)
- Memory (volatile system data — running processes, network connections, encryption keys)
- Disk system data — filesystem metadata, slack space, free space

**Network-based evidence:**
- <Term id="FIREWALL">Firewall</Term> logs
- <Term id="IDS">IDS</Term>/<Term id="IPS">IPS</Term> logs
- Antivirus gateway logs
- <Term id="NETFLOW">Netflow</Term> records
- Full packet captures
- <Term id="DNS">DNS</Term> logs
- Packet headers

Each type has different characteristics in terms of volatility (how quickly it disappears), value (how useful it is), and cost to acquire.

---

## Four Steps to Analyzing Digital Forensics

### 1. Collection

Develop a plan before collecting anything. Consider:

- **Value of each data element** — will this evidence actually help answer the questions you're investigating?
- **Volatility of each data element** — memory contents disappear when a system is powered off; disk data persists. Collect the most volatile evidence first (this is called the "order of volatility").
- **Integrity of the data** — how can you prove the evidence hasn't been altered?
- **Cost to acquire** — some evidence is easy and cheap to collect (copying log files); other evidence is expensive (engaging a forensics firm to image a production server during business hours).

**Ways to acquire a system** (from least to most disruptive):
- Use endpoint management software to add a new administrator account
- Change backup configuration to take a full backup
- Enter the office and physically duplicate memory and drive
- Enter the office and take the system entirely

**Important considerations:**
- **Shutdown vs. power off** — a clean shutdown may trigger cleanup scripts that destroy evidence. Pulling the power plug preserves the disk state but loses volatile memory data. The right choice depends on the situation.
- **Network access vs. physical access** — remote collection is less disruptive but may alert the subject; physical collection is more thorough but more visible.

### 2. Examine

- Examine **copies** of the data; originals should be maintained in an unmodified state.
- If it is not possible to make a copy, prevent the investigation system from modifying the evidence (e.g., use a write-blocker on hard drives).
- Establish and document procedures to minimize changes to the target data.
- **Protect your equipment** and other cases from the evidence — malware on an evidence drive could infect your forensic workstation if you're not careful.

### 3. Analyze

Analyze the examined data to answer investigative questions. This is where timeline analysis (Lesson 13), log correlation, and technical expertise come together to reconstruct what happened.

### 4. Report

Document findings in an incident report (Lesson 6) that clearly communicates what happened, how you know, and what should be done about it.

---

## Insource vs. Outsource

Is it worth building an in-house forensics team?

**Insourcing:**
- Fixed costs are extremely high (specialized hardware, software licenses, training, dedicated personnel)
- Investigations may be more thorough — but sometimes unnecessarily so
- Faster initial response time
- Institutional knowledge of your environment

**Outsourcing:**
- Per-incident cost is higher, but no fixed overhead when there are no incidents
- Specialists in their area with up-to-date knowledge in rapidly evolving fields
- May be perceived as more objective in internal investigations
- Scalable — can handle surges in incident volume

Most organizations use a hybrid approach: maintain basic forensic capabilities in-house for common incidents and engage outside specialists for complex or legally sensitive cases.

---

## Summary

- Make a plan for data collection **in the abstract** (general procedures) and a **specific plan for each incident**.
- Include a cost/benefit analysis for collection decisions.
- Always consider how you will **protect and document the integrity** of evidence from your analysis.
- Always consider how you will **protect your systems from the evidence**.
- Treat every case as if it will go to court — because you never know which ones will.
