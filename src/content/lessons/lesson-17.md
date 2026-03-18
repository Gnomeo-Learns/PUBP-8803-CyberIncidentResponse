---
lesson: 17
title: "Ransomware & Other Attacks"
description: "Common attack types including DoS/DDoS, UDP amplification, SYN floods, ARP spoofing, DNS cache poisoning, the Kaminsky attack, social engineering, ransomware, and key threat frameworks."
---

## Types of Attacks Overview

This lesson surveys common network and application-level attacks that <Term id="IR">incident response</Term> teams encounter. Understanding how these attacks work is essential for detecting, analyzing, and mitigating them.

---

## Denial of Service and UDP Amplification

### Denial of Service (DoS) Attacks

The goal of a <Term id="DOS">Denial of Service</Term> attack is simple: make a service unavailable to legitimate users. DoS attacks fall into two broad categories:

**Volumetric attacks** — overwhelm the target with traffic volume:
- <Term id="DDOS">Distributed Denial of Service (DDoS)</Term> — uses a large number of source machines, typically a <Term id="BOTNET">botnet</Term>
- Cheap to launch (botnets can be rented for as little as a few dollars per hour)
- Can be expensive to mitigate (requiring upstream filtering, CDN protection, or scrubbing services)

**Application-level attacks** — target a flaw in the application rather than bandwidth:
- **Bash fork bomb**: `:(){ :|:& };:` — a tiny script that recursively spawns processes until the system runs out of resources
- **Zip bomb** — a compressed file that expands to an enormous size when extracted, consuming disk space or memory

### UDP Amplification

<Term id="UDP">UDP</Term> amplification is a particularly clever DDoS technique that leverages legitimate internet services as force multipliers:

1. The attacker's botnet sends small <Term id="DNS">DNS</Term> requests to public DNS servers.
2. Critically, the **source IP address is spoofed** to be the victim's IP address (possible because UDP has no handshake).
3. The DNS servers send their responses — which are much larger than the requests — to the **victim**.

The amplification factor can be 50x or more: a 60-byte request generates a 3,000+ byte response. A botnet sending relatively modest traffic can generate overwhelming volumes directed at the victim, all coming from legitimate DNS servers.

---

## SYN Flood, ARP Spoofing, and DNS Cache Poisoning

### SYN Flood

A <Term id="SYN_FLOOD">SYN flood</Term> exploits the <Term id="TCP">TCP</Term> three-way handshake:

1. The attacker sends massive numbers of SYN packets (connection requests) to the victim server.
2. The server allocates resources for each "half-open connection" and responds with SYN-ACK.
3. The attacker never completes the handshake (never sends ACK).
4. The server's connection table fills up, preventing legitimate users from connecting.

**Mitigation**: <Term id="SYN_COOKIES">SYN cookies</Term> — a technique where the server encodes connection state in the SYN-ACK sequence number, avoiding the need to allocate resources until the handshake completes.

### ARP Spoofing

<Term id="ARP">ARP (Address Resolution Protocol)</Term> is unauthenticated by design — any device on a local network can claim to be any IP address. ARP spoofing exploits this:

- The attacker sends **gratuitous ARP** messages: "Hey, IP address X.X.X.X is at MY MAC address"
- Other devices on the network update their ARP tables with the false information
- Traffic intended for the legitimate owner of that IP is now sent to the attacker

**Consequences:**
- **Denial of Service** — traffic goes to the wrong place
- **Data theft or session hijacking** — the attacker can read the misdirected traffic
- **Man-in-the-middle** — the attacker forwards traffic to the real destination after inspecting it, making the attack invisible to the victim

### DNS Cache Poisoning

<Term id="DNS_CACHE_POISONING">DNS cache poisoning</Term> attempts to insert false DNS records into a DNS server's cache:

The attacker's goal is to make a DNS server believe that `www.example.com` resolves to the attacker's IP address instead of the legitimate IP.

**Requirements** (which make it difficult):
- Must respond **faster** than the legitimate DNS server
- The target record cannot already be cached (must wait for first query or TTL expiration)
- Must guess the correct **query ID** (a 16-bit random value)

Traditional DNS cache poisoning is fairly hard to execute successfully because of the query ID requirement.

---

## Kaminsky Attack, Ransomware, and Others

### The Kaminsky Attack

The <Term id="KAMINSKY">Kaminsky attack</Term> (discovered by Dan Kaminsky in 2008) is a much more practical DNS attack that bypasses the caching problem:

1. Set up an authoritative DNS server for the target domain (e.g., `victim.com`)
2. Issue a query for a **random, nonexistent subdomain**: `bvhdjsncvb.victim.com`
3. Because this specific subdomain has never been queried, there's no cached record — the target DNS server must recurse to find the answer
4. Before the legitimate response arrives, the attacker spoofs an answer that includes **an extra field updating the NS record** for `victim.com` to point to the attacker's DNS server
5. The target DNS server now uses the attacker's DNS as the authoritative server for `victim.com`

The key insight: by querying random subdomains, the attacker gets unlimited attempts (each subdomain is a fresh query with no cache), dramatically increasing the probability of success.

This vulnerability prompted an industry-wide coordinated DNS patch in 2008.

### Social Engineering

Social engineering attacks manipulate humans rather than technology. They are very common and fairly easy to execute:

- **<Term id="PHISHING">Phishing</Term>** — fraudulent emails designed to trick users into revealing credentials, clicking malicious links, or opening malware attachments
- **Spear phishing** — targeted phishing aimed at specific individuals, using personalized information to increase believability
- **Pretexting** — creating a fabricated scenario to manipulate victims into providing information
- **Baiting** — offering something enticing (free USB drives, downloads) that delivers malware

### Ransomware

<Term id="RANSOMWARE">Ransomware</Term> encrypts a victim's files and demands payment (usually in cryptocurrency) for the decryption key. Notable examples:

- **WannaCry** (2017) — exploited a Windows SMB vulnerability (EternalBlue) to spread autonomously across networks. Affected hundreds of thousands of systems worldwide, including the UK's National Health Service.
- **Petya / NotPetya** (2017) — NotPetya disguised itself as ransomware but was actually designed for destruction (the encryption was irreversible). Caused an estimated $10 billion in global damage, primarily affecting organizations in Ukraine and companies with Ukrainian operations.

---

## Threat Frameworks and References

### OWASP Top 10

The <Term id="OWASP">OWASP (Open Worldwide Application Security Project) Top 10</Term> documents the ten most critical web application security risks. It is the de facto standard for web application security awareness and is updated periodically to reflect the evolving threat landscape.

### MITRE ATT&CK

<Term id="MITRE_ATTACK">MITRE ATT&CK</Term> is a comprehensive taxonomy of adversary tactics, techniques, and procedures (TTPs). It organizes attacker behavior into a matrix covering the full lifecycle of an attack — from initial access through execution, persistence, privilege escalation, defense evasion, credential access, discovery, lateral movement, collection, exfiltration, and impact.

ATT&CK is widely used by security teams to:
- Map detected behavior to known threat actor groups
- Identify gaps in detection coverage
- Communicate about threats using a shared vocabulary
- Prioritize defensive investments based on commonly observed techniques
