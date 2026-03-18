---
lesson: 10
title: "Network Security Tools"
description: "Intrusion detection and prevention systems, network segmentation, firewalls (packet filter, stateful, next-gen), and web application firewalls."
---

## Network Security Tools Overview

This lesson covers the major categories of network security tools and infrastructure that form the foundation of an organization's <Term id="DEFENSE_IN_DEPTH">defense in depth</Term> strategy. Understanding these tools is essential for both building defenses and conducting incident response — you need to know what data your tools can provide and what their limitations are.

---

## Intrusion Detection and Prevention Systems

<Term id="IDS">Intrusion Detection Systems (IDS)</Term> aim to detect malicious traffic. <Term id="IPS">Intrusion Prevention Systems (IPS)</Term> go further by actively blocking it. Some next-generation <Term id="FIREWALL">firewalls</Term> include IDS/IPS functionality built in — the benefit is fewer appliances to manage, but the IPS capability may be an afterthought rather than a core strength.

IDS/IPS systems operate on the network and offer capabilities that endpoint tools cannot:
- **Can detect rootkit-level malware** hidden from the OS and antivirus
- **Can correlate across multiple sources/destinations** to identify patterns
- **Placement matters** — where you deploy the sensor determines what traffic it can inspect

### Types of IDS/IPS

**Anomaly-based** detection looks for deviations from established baselines:
- Uses machine learning or statistical models of "normal" behavior
- Examples: "User A normally transfers 500MB/day — today they transferred 10GB" or "User C normally works 9-5, suddenly active at 2 AM"
- **Pro**: Can detect unknown (zero-day) attacks that have no existing signature
- **Con**: High false positive rate; requires extensive tuning and baselining
- Example product: Cisco StealthWatch (originally created by a Georgia Tech professor)

**Signature-based** detection matches traffic against known patterns:
- Runs traffic through a signature engine comparing against databases of known threats
- Can subscribe to commercial rulesets (ET Pro, Snort VRT) or write custom signatures
- **Pro**: Low false positive rate for well-written signatures; precise identification of known threats
- **Con**: Cannot detect attacks that don't have a signature (zero-days); still requires tuning
- Example products: <Term id="SNORT">Snort</Term>, <Term id="SURICATA">Suricata</Term>

### The Base Rate Fallacy in IDS

The <Term id="BASE_RATE_FALLACY">base rate fallacy</Term> is a fundamental challenge for IDS. Even with low false positive rates, when the base rate of actual attacks is tiny compared to total traffic, most alerts will be false positives. With a 2% attack rate and 5% false positive rate, only about 29% of alerts are true positives.

**What do you do?** Focus on finding very-high-confidence true positive alerts and correlate different alert types to reduce the false positive rate.

### IDS/IPS Evasion

Attackers actively try to evade detection:
- **Obfuscation**: Encoding data, using encryption, or employing polymorphic techniques to change the appearance of malicious traffic
- **Fragmentation**: Splitting attacks across multiple packets or using overlapping fragments
- **Protocol ambiguities**: Exploiting differences in how IDS sensors and target systems interpret the same protocol

---

## Network Segmentation

Network segmentation divides a network into separate zones as part of a <Term id="DEFENSE_IN_DEPTH">defense in depth</Term> strategy:

- **Separate devices from each other** to reduce the attack surface
- **Reduce the impact of security incidents** — a compromised printer shouldn't give attackers access to financial servers
- **Reduce broadcast domains** for improved performance and reliability

### Categories of Segmentation

What should be separated from what?
- Departments from each other
- Clients from servers
- Printers and <Term id="IOT">IoT</Term> devices (notoriously insecure) from everything else
- Internal servers from <Term id="DMZ">DMZ</Term> servers
- Different types of servers from each other
- Guest networks from production networks
- IT staff, students, and faculty/staff networks

### Methods

Segmentation is typically achieved through <Term id="VLAN">VLANs</Term> and firewalls:
- **VLANs (802.1Q)**: Add a VLAN tag to Ethernet frames, enabling Layer 2 segmentation on the same physical hardware. Think of it as creating virtual "rooms" on a single physical network.
- **Firewalls**: Control traffic flow between segments with rules.

---

## Firewalls

Firewalls block unwanted connections — both inbound and outbound — and are a core component of defense in depth. They come in three main types, each more sophisticated than the last.

### Packet Filters

The simplest type — examines each packet individually and decides whether to allow or deny based on static rules (source/destination IP, port, protocol). Every rule must be explicitly defined. No awareness of connection state.

Example limitation: FTP requires allowing port 21/tcp inbound AND all ports above 1024/tcp inbound (for data channels) — creating a massive opening.

### Stateful Firewalls

Remembers the state of connections. Can allow "established" connections — if an outbound connection was initiated legitimately, the return traffic is automatically allowed.

FTP improvement: Allow port 21/tcp, and the firewall automatically allows related data channel packets without opening all high ports.

### "Next Generation" (Application) Firewalls

Inspects application-layer data, providing the most granular control:
- **Allow/deny by application**: Allow HTTP GETs but block SSH even if it runs on port 80
- **User-aware**: Supplement packet information with usernames from directory services — "Allow HTTP for user kyle" or "Allow HTTP for Cyber Security department"
- **Proxy functionality**: Act as an intermediary for connections
- **SSL/TLS decryption**: Inspect encrypted traffic (with appropriate legal and privacy considerations)
- **Dynamic block lists**: Automatically block connections to known-malicious IPs and domains

### Host Firewalls

Don't forget endpoint-level firewalls:
- **Linux**: Most distributions use iptables; programs like ufw and firewalld provide friendlier frontends
- **Windows**: Windows Defender Firewall is built into the OS

---

## Web Application Firewalls (WAF)

A <Term id="WAF">Web Application Firewall</Term> operates at Layer 7, specifically protecting web applications:

- **Inspects HTTP/HTTPS traffic** for web-specific attacks
- Can **virtually patch** web vulnerabilities (e.g., an old version of WordPress) — but **should not be used as an excuse to not actually patch**
- **Blocks common attacks** like <Term id="SQL_INJECTION">SQL injection</Term>, cross-site scripting (XSS), and other <Term id="OWASP">OWASP Top 10</Term> vulnerabilities

### WAF Configuration Approaches

**Learn mode**: The WAF observes normal application behavior to build a baseline, then flags or blocks deviations. Good for complex or black-box web applications where you don't have detailed knowledge of expected behavior.

**Training mode**: You explicitly tell the WAF what input/output to expect for specific pages. Excellent for APIs and in-house applications where you control the specification.
