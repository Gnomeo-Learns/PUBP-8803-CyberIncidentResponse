---
lesson: 1
title: "Course Introduction & Cybersecurity Basics"
description: "Foundational cybersecurity concepts including the CIA triad, common adversaries, attack vectors, and modern defense mechanisms."
---

## Course Overview

PUBP 8803 — Security Operations & Incident Response — prepares students to build, manage, and execute an effective incident response program. The course was developed by cybersecurity professionals at the Georgia Institute of Technology, drawing on real-world experience defending a major research university's network infrastructure.

### Course Objectives

Upon completing this course, students should be able to:

- Understand the foundational tools necessary for a successful <Term id="IR">incident response</Term> program.
- Understand modern incident response methods and apply them to create an incident response process.
- Observe suspicious IT behavior and discern malicious activity.
- Apply methods of containing, eradicating, and responding to an emerging cybersecurity threat.
- Evaluate performance of a prior incident in order to improve future processes.

---

## Cybersecurity Basics

Before diving into incident response, it is essential to establish a shared understanding of cybersecurity fundamentals. This section covers core definitions, the foundational security model, the adversaries organizations face, and the modern tools used for defense.

---

## Definitions and the CIA Triad

### What Is Cybersecurity?

Per <Term id="NIST">NIST</Term> (the National Institute of Standards and Technology):

**Cybersecurity** is the ability to protect or defend the use of cyberspace from cyber attacks.

**Cyberspace** is a global domain within the information environment consisting of the interdependent network of information systems infrastructures including the Internet, telecommunications networks, computer systems, and embedded processors and controllers.

### What Is Information Security?

Information security is the practice of protecting information and information systems from unauthorized access, use, disclosure, disruption, modification, or destruction. NIST frames information security around three core properties, collectively known as the <Term id="CIA_TRIAD">CIA Triad</Term>:

- **Confidentiality**: Preserving authorized restrictions on access and disclosure, including means for protecting personal privacy and proprietary information. Think of it as ensuring that only the right people can see the right data — like sealing a letter in an envelope so only the intended recipient reads it.

- **Integrity**: Guarding against improper information modification or destruction, and includes ensuring information non-repudiation and authenticity. This is about trust — when you read a document, you need confidence that nobody altered it in transit. A tamper-evident seal on a medicine bottle is a physical-world analogy.

- **Availability**: Ensuring timely and reliable access to and use of information. A perfectly secure system that nobody can use is a failure. Availability means the lights stay on and the data is accessible when legitimate users need it.

### Real-World Examples

Consider how the CIA Triad applies to a university like Georgia Tech:

- **Confidentiality concern**: Student records (grades, financial aid, SSNs) must only be accessible to authorized personnel.
- **Integrity concern**: Research data must not be altered — a corrupted dataset could invalidate years of work.
- **Availability concern**: The campus network and learning management system must remain operational during finals week.

---

## Adversaries and Common Attack Vectors

### Who Are the Adversaries?

Understanding *who* might attack your organization is critical to building appropriate defenses. Common threat actor categories include:

- **Nation states**: Government-sponsored groups with significant resources, often pursuing espionage, intellectual property theft, or strategic disruption. Examples include groups attributed to China (APT1), Russia (Fancy Bear/APT28), and North Korea (Lazarus Group).

- **Criminal organizations**: Financially motivated groups conducting ransomware campaigns, banking fraud, identity theft, and data theft for sale on dark web marketplaces.

- **Individual threat actors**: Solo hackers motivated by curiosity, financial gain, or notoriety. While less resourced than nation-states, they can still cause significant damage.

- **Hacktivists**: Ideologically motivated attackers who target organizations to make political or social statements. Anonymous is perhaps the most well-known example.

- **Insiders**: Employees or contractors with legitimate access who either intentionally (malicious insiders) or accidentally (incompetent insiders) cause security incidents. Insider threats are particularly dangerous because they already have access past many security controls.

### Common Attack Vectors

Attack vectors are the methods adversaries use to gain unauthorized access:

- **Social engineering attacks**: Manipulating humans rather than technology — <Term id="PHISHING">phishing</Term> emails, pretexting, baiting, and tailgating. Social engineering exploits trust, urgency, or fear.

- **Brute force attacks**: Systematically trying every possible combination of credentials until the correct one is found. Weak passwords make this trivially easy.

- **Software vulnerability exploits**: Taking advantage of bugs or flaws in software to execute unauthorized code or gain access. This is why patch management is critical.

- **Device theft**: Physically stealing laptops, phones, or USB drives that contain sensitive data. Full-disk encryption mitigates this risk.

- **Privileged access misuse**: Abusing legitimate elevated permissions — an administrator reading emails they shouldn't, or a database admin exporting customer records.

- **<Term id="DOS">Denial of Service</Term>**: Overwhelming systems with traffic or requests to make them unavailable to legitimate users.

---

## Modern Defense Mechanisms

Organizations deploy multiple layers of defense — a strategy known as <Term id="DEFENSE_IN_DEPTH">defense in depth</Term>. No single security control is perfect, so overlapping defenses ensure that if one layer fails, others still protect the environment.

### Network Defenses

- **<Term id="IDS">Intrusion Detection</Term>/<Term id="IPS">Prevention Systems</Term>**: Monitor network traffic for known malicious patterns (signatures) or abnormal behavior (anomalies). IDS alerts on threats; IPS actively blocks them.

- **Network malware prevention**: Appliances or services that scan network traffic for known malware signatures before they reach endpoints.

- **Proxies**: Intermediary servers that sit between users and the internet, providing content filtering, caching, and an additional inspection point.

- **<Term id="FIREWALL">Firewalls</Term>**: Filter network traffic based on rules — allowing or blocking connections based on IP addresses, ports, protocols, or application-layer data.

- **<Term id="WAF">Web Application Firewalls</Term>**: Specialized firewalls that inspect HTTP/HTTPS traffic to protect web applications from attacks like <Term id="SQL_INJECTION">SQL injection</Term> and cross-site scripting.

### Endpoint Defenses

- **Endpoint protection (antivirus/antimalware)**: Software on individual devices that detects and removes malicious software.

- **Application whitelisting**: Only allowing approved applications to run. Everything not explicitly permitted is blocked.

- **Sandboxing**: Running suspicious files or code in an isolated environment to observe behavior without risking the production system.

- **Data backup**: Regular backups ensure that data can be restored after a ransomware attack or hardware failure.

- **Patch management**: The process of applying software updates to fix known vulnerabilities.

- **Vulnerability management**: Continuously scanning for, prioritizing, and remediating security weaknesses.

### SIEM/Log Management

A <Term id="SIEM">Security Information and Event Management (SIEM)</Term> system aggregates logs from across the environment — firewalls, servers, endpoints, applications — and correlates events to detect threats that no single data source would reveal. SIEMs are the "nervous system" of a security operations center.

---

## What Is an Incident?

Per NIST, a computer security incident is **a violation or imminent threat of violation of computer security policies, acceptable use policies, or standard security practices**.

Examples of incidents include:

- An attacker commands a <Term id="BOTNET">botnet</Term> to send high volumes of connection requests to a web server, causing it to crash (a <Term id="DDOS">Distributed Denial of Service</Term> attack).
- Users are tricked into opening a "quarterly report" sent via email that is actually <Term id="MALWARE">malware</Term>; running the file infects their computers and establishes connections with an external command-and-control host.
- An attacker obtains sensitive data and threatens to release it publicly unless the organization pays a ransom (a data extortion attack).
- A user provides or exposes sensitive information to others through peer-to-peer file sharing services (an unintentional data leak).

Understanding what constitutes an incident — and distinguishing incidents from routine events — is the first step toward effective incident response, which the rest of this course explores in depth.
