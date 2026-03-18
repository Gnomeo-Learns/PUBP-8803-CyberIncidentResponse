---
title: "Resources & References"
description: "Supplementary materials, key references, and the SANS Incident Handler's Handbook summary for PUBP 8803 Cyber Incident Response."
---

## Course Resources & References

This page collects supplementary materials referenced throughout the course, including key publications, tools, and frameworks.

---

## SANS Incident Handler's Handbook — Summary

The SANS Incident Handler's Handbook (by Patrick Kral, GIAC GCIH Gold Certification paper) provides a practical, checklist-oriented guide to the six phases of incident handling. It is one of the primary references alongside NIST 800-61.

### The Six Phases

**1. Preparation**

The most crucial phase — determines how effectively your team responds. Key elements:

- **Policy**: Written principles and rules that define acceptable use and establish the basis for determining whether an incident has occurred. Include login banners that warn users about monitoring.
- **Response Plan/Strategy**: Prioritize incident types by organizational impact (minor: single workstation down; moderate: server outage with failover; high: sensitive data theft).
- **Communication Plan**: Define who to contact, when, and why. Include law enforcement engagement criteria.
- **Documentation**: Stress that everything the CIRT team does must be documented — every command typed, every system affected. Documentation must answer Who, What, When, Where, Why, and How.
- **Team**: The CIRT should include diverse disciplines — attorneys, HR, public relations, IT specialists with various specializations. Keep an open mind about who belongs on the team.
- **Access Control**: Ensure CIRT members can receive elevated permissions during incidents (and have them removed afterward).
- **Tools ("Jump Bag")**: Pre-packed kit including incident handler's journal, contact list, USB drives, bootable media with forensic tools, laptop with forensic software, computer/network toolkits, hard drive duplicators with write-blockers.
- **Training**: Regular drills to maintain team readiness.

**2. Identification**

Detect and determine whether a deviation from normal operations is an incident:

- Gather events from log files, error messages, IDS alerts, firewall logs, and other sources.
- Notify CIRT members and coordinate communication.
- At least two incident handlers should be assigned — one primary (assess the incident) and one supporting (gather evidence).
- Begin documenting immediately.

**3. Containment**

Three sub-steps:

- **Short-term containment**: Immediate actions to limit damage — isolate network segments, disconnect compromised systems, reroute traffic to failover systems. Not a permanent fix.
- **System backup**: Create forensic images of affected systems before any remediation. Use proper forensic tools (FTK, EnCase) and store images securely.
- **Long-term containment**: If systems must remain in production, apply temporary fixes — remove backdoors, install patches — while planning for full remediation.

**4. Eradication**

Remove threats and restore systems:

- Reimage affected systems' hard drives to ensure malicious content is completely removed.
- Improve defenses based on what caused the incident (patch vulnerabilities, update configurations).
- Scan with anti-malware tools and verify systems are clean.

**5. Recovery**

Carefully return systems to production:

- System operators/owners make the final decision on timing, with CIRT advisement.
- Test and verify systems are clean and functional.
- Establish monitoring duration for abnormal behavior.
- Select appropriate tools to test, monitor, and validate.

**6. Lessons Learned**

The most critical post-incident phase:

- Complete all outstanding documentation.
- Produce a play-by-play report answering Who, What, When, Where, Why, and How.
- Hold a lessons learned meeting (recommended: within 2 weeks of incident resolution).
- Summarize: when was the problem detected, scope, containment/eradication actions, recovery work, effective areas, and areas needing improvement.
- Share ideas for improving team effectiveness.

---

## Key Standards and Publications

### NIST Publications

| Publication | Title | Description |
|---|---|---|
| NIST SP 800-61 Rev 2 | Computer Security Incident Handling Guide | Primary IR reference for this course. Defines the four-phase IR lifecycle. |
| NIST SP 800-53 | Security and Privacy Controls for Information Systems | Comprehensive security control catalog for FISMA compliance. |
| NIST SP 800-86 | Guide to Integrating Forensic Techniques into Incident Response | Guidance on digital forensics within the IR process. |
| NIST SP 800-88 | Guidelines for Media Sanitization | How to properly destroy data on storage media. |
| NIST SP 800-171 | Protecting CUI in Nonfederal Systems | Required by DFARS for defense contractors. |
| NIST Cybersecurity Framework | Framework for Improving Critical Infrastructure Cybersecurity | Five Core Functions: Identify, Protect, Detect, Respond, Recover. |

### Other Key References

- **MITRE: Ten Strategies of a World-Class Cybersecurity Operations Center** — by Carson Zimmerman. Comprehensive research into SOC best practices.
- **OWASP Top 10** — [https://owasp.org/www-project-top-ten/](https://owasp.org/www-project-top-ten/) — Top 10 web application security risks.
- **MITRE ATT&CK** — [https://attack.mitre.org](https://attack.mitre.org) — Taxonomy of adversary techniques and tactics.
- **Security Metrics: Replacing Fear, Uncertainty, and Doubt** — by Andrew Jaquith. The authoritative text on security metrics.

---

## Tools Referenced in This Course

### Network Analysis & Monitoring
- **Wireshark / tshark** — Packet capture and protocol analysis
- **tcpdump** — Command-line packet capture
- **Suricata** — IDS/IPS with metadata extraction
- **Snort** — Signature-based IDS/IPS
- **Arkime (formerly Moloch)** — Scalable indexed packet capture

### SIEM & Log Management
- **Splunk** — Commercial SIEM
- **Elastic / ELK Stack** — Open-source (Elasticsearch, Logstash, Kibana)
- **Exabeam** — UEBA-focused SIEM
- **SumoLogic** — Cloud-native SIEM
- **Graylog** — Open-source log management

### Endpoint Forensics
- **Plaso / log2timeline** — Timeline generation from disk images
- **Sysmon (Sysinternals)** — Enhanced Windows system monitoring
- **Autoruns (Sysinternals)** — Auto-start program identification
- **SANS SIFT** — Pre-built forensic workstation image
- **EnCase** — Commercial forensic suite
- **FTK (Forensic Tool Kit)** — Commercial forensic platform
- **bulk_extractor** — Pattern-based disk searching
- **Foremost / Scalpel** — File carving tools
- **The Sleuth Kit** — Open-source filesystem forensics

### Endpoint Security
- **AppArmor** — Linux Mandatory Access Control (simpler)
- **SELinux** — Linux Mandatory Access Control (more expressive)
- **auditd** — Linux audit framework
- **BitLocker** — Windows full-disk encryption
- **Windows Defender Firewall** — Built-in Windows host firewall

---

## Regulatory References

| Regulation | Scope | Notification Timeline |
|---|---|---|
| HIPAA/HITECH | Healthcare covered entities & business associates | 60 days |
| GLBA | U.S. financial institutions | "As soon as possible" |
| PCI-DSS | Payment card processing entities | Per card brand requirements |
| GDPR | Any entity processing EU residents' data | 72 hours |
| NERC-CIP | Electric utilities | 1 hour |
| DFARS 252.204-7012 | Defense contractors handling CUI | 72 hours |
| U.S. State Laws (50 states) | Varies by state | Varies ("without unreasonable delay" to specific day counts) |
