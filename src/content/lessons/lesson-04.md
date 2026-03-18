---
lesson: 4
title: "Incident Response Process"
description: "The incident response lifecycle from preparation through post-incident activity, including the distinction between events and incidents, and key IR standards."
---

## Incident Response Process Overview

Developing an <Term id="IR">incident response</Term> capability is a critical step in the maturity of an organization's security program. A well-defined and practiced incident response program allows the security team and organizational leadership to handle incidents effectively and efficiently. Additionally, several regulations (covered in Lesson 3) require that organizations maintain an incident response program.

---

## Incident Definition and Standards

### Events vs. Incidents

Understanding the distinction between events and incidents is fundamental:

- **Event**: Any observable occurrence in a system or network. Events include a user connecting to a file share, a server receiving a web page request, a user sending email, and a <Term id="FIREWALL">firewall</Term> blocking a connection attempt. Events are normal — millions happen daily.

- **Adverse event**: An event with a negative consequence, such as system crashes, packet floods, unauthorized use of system privileges, unauthorized access to sensitive data, and execution of <Term id="MALWARE">malware</Term> that destroys data.

- **Computer security incident**: A violation or imminent threat of violation of computer security policies, acceptable use policies, or standard security practices.

Think of it as a funnel: millions of events occur, a small fraction are adverse events, and a smaller fraction of those are true security incidents requiring a formal response.

### Examples of Incidents

- An attacker commands a <Term id="BOTNET">botnet</Term> to send high volumes of connection requests to a web server, causing it to crash.
- Users are tricked into opening a "quarterly report" email attachment that is actually malware, infecting computers and establishing connections with an external command-and-control host.
- An attacker obtains sensitive data and threatens to release it publicly unless the organization pays a ransom.
- A user exposes sensitive information through peer-to-peer file sharing services.

### Incident Response Standards

Three widely referenced IR standards:

1. **<Term id="NIST_800_61">NIST 800-61</Term>** — Computer Security Incident Handling Guide (the primary reference for this course)
2. **SANS Incident Handler's Handbook** — A practical, checklist-oriented guide
3. **ISO/IEC 27035:2016** — International standard for incident management

---

## Incident Response Lifecycle

The <Term id="NIST">NIST</Term> incident response lifecycle consists of four phases. These phases are not strictly linear — organizations frequently cycle between Detection & Analysis and Containment/Eradication/Recovery as new information emerges during an incident.

### Phase 1: Preparation

Preparation is arguably the most important phase because it determines how effectively your team can respond when an incident occurs. Establishing an incident response capability should include:

- **Creating an incident response policy and plan**: Documenting authority, scope, and definitions.
- **Developing procedures**: Step-by-step playbooks for handling and reporting specific incident types.
- **Implementing detective and preventative security controls**: <Term id="IDS">IDS</Term>/<Term id="IPS">IPS</Term>, <Term id="SIEM">SIEM</Term>, endpoint protection, etc.
- **Selecting a team structure and staffing model**: Dedicated team, distributed team, or hybrid. Determining who is on-call and escalation procedures.
- **Establishing relationships and communication lines**: Between the IR team and internal groups (legal department, HR, executive leadership, IT operations) and external groups (law enforcement, <Term id="ISAC">ISACs</Term>, peer organizations, outside counsel).

The SANS Incident Handler's Handbook recommends maintaining a "jump bag" — a pre-packed kit with forensic tools, documentation templates, contact lists, USB drives, a laptop with forensic software, and hardware tools. The idea is that when an incident occurs at 2 AM, you can grab the bag and go.

### Phase 2: Detection & Analysis

This is where you determine whether something bad is actually happening:

- **Analyze events** to determine if they are true positives (actually malicious, not false alarms).
- **Determine if the event was malicious** — not all true positives are attacks; some are policy violations or misconfigurations.
- **Declare an incident** if the event is both a true positive and malicious or policy-violating.
- **Capture incident documentation** by archiving relevant digital evidence and noting all actions taken.
- **Perform initial analysis** to make a cursory determination of scope.
- **Determine potential impact** and prioritize response efforts.
- **Begin executing the communications plan** if appropriate.

Detection sources include <Term id="SIEM">SIEM</Term> alerts, <Term id="IDS">IDS</Term> alerts, antivirus detections, user reports, law enforcement tips, and threat intelligence feeds.

### Phase 3: Containment, Eradication, and Recovery

**Containment** — Limiting the attacker's ability to cause further damage:
- Containment strategies should be pre-determined for various threat types (compromised accounts, ransomware, exploited web servers).
- Consider: Do you want to allow the attacker to persist while you gather intelligence? What evidence needs to be collected before containment actions (which may alert the attacker)?

**Eradication** — Removing the attacker from your environment:
- Resetting compromised user accounts
- Removing malicious files and <Term id="MALWARE">malware</Term>
- Mitigating exploited vulnerabilities (patching, configuration changes)

**Recovery** — Restoring systems to their production state:
- Restored systems should be patched and secured to ensure re-compromise doesn't occur.
- Monitor recovered systems closely for signs of persistent access or reinfection.

### Phase 4: Post-Incident Activity

The phase most organizations skip — and the one that provides the most long-term value:

- **Lessons learned analysis**: What happened? What worked well? What could be improved?
- **Risk mitigation recommendations**: What changes to systems, processes, or controls would prevent similar future incidents?
- **Process improvement**: What improvements are needed for the incident response process itself?
- **Evidence retention**: Determine how long evidence should be preserved (legal hold requirements, regulatory obligations, potential prosecution timelines).

Post-incident activity is where individual incidents become organizational learning. Without this phase, you are doomed to repeat the same mistakes.
