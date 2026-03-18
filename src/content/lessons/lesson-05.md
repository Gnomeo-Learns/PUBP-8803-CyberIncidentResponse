---
lesson: 5
title: "Log Management & Metadata"
description: "Understanding log types, SIEM systems, and network metadata including HTTP, DNS, wireless, and Netflow — the essential data sources for incident investigation."
---

## Log Management and Metadata Overview

Logs and metadata are the raw materials of incident investigation. Without proper log collection and management, even a well-trained incident response team is working blind. This lesson covers the types of logs important to security teams, how to manage them at scale, and the critical role of network metadata in investigations.

---

## Log Management

### What Are Logs?

Systems generate logs for many purposes — debug logs, application logs, authentication logs, and more. These logs are useful for diagnosing issues, tracking usage and performance statistics, and — critically — for security.

Think of logs as security cameras for your digital infrastructure. Just as a store's security cameras record everything that happens, system logs record events as they occur. When an incident happens, logs are often the primary evidence you review.

### Security-Relevant Log Types

**Network logs:**
- Authentication logs (who logged in, when, from where)
- <Term id="FIREWALL">Firewall</Term> logs (what connections were allowed or blocked)
- <Term id="IDS">IDS</Term>/<Term id="IPS">IPS</Term> logs (what threats were detected or blocked)
- Metadata (information about network connections)

**Host logs (client and server):**
- Authentication logs
- Host firewall logs
- Anti-malware and <Term id="HIPS">HIPS</Term> logs
- Application logs

### Log Management Systems

Log management refers to a system that provides four core functionalities:

1. **Log Ingestion**: Collecting logs from diverse sources — servers, network devices, applications, cloud services.
2. **Log Storage**: Retaining logs for the duration required by policy, regulation, or investigation needs.
3. **Log Searching**: Enabling analysts to quickly find relevant events across massive volumes of data.
4. **Log Augmentation**: Enriching raw log data with additional context (e.g., adding geolocation to IP addresses, mapping usernames to device names).

---

## Security Information and Event Management (SIEM)

A <Term id="SIEM">SIEM</Term> is a specialized log management system designed for security operations. SIEMs specialize in three areas:

1. **Log Aggregation and Retention**: Centralizing logs from across the entire environment into a single searchable repository.
2. **Correlation and Analysis**: Connecting related events across different log sources to identify patterns that no single source would reveal. For example, correlating a failed VPN login from an unusual country with a successful login 5 minutes later from the same IP, followed by a large data download.
3. **Alerting and Dashboards**: Generating real-time alerts when suspicious patterns are detected and providing visual dashboards for security analysts.

### Examples of SIEM Products

- **Splunk** — One of the most widely deployed commercial SIEMs
- **Elastic (ELK Stack)** — Open-source stack (Elasticsearch, Logstash, Kibana)
- **Exabeam** — Known for user and entity behavior analytics (UEBA)
- **SumoLogic** — Cloud-native SIEM
- **Graylog** — Open-source log management with SIEM capabilities

---

## Network Metadata

### What Is Metadata?

Network metadata is information about connections that occurred on the network — the properties of a network transaction without the full content of the data. It allows analysis of transactions without the cost of storing entire packet captures.

Think of metadata like a phone bill: it tells you who called whom, when, for how long, but not what was said. This analogy extends directly to network metadata — you can see that Computer A talked to Server B on port 443 for 30 seconds and transferred 2MB, without necessarily knowing the content of the conversation.

Metadata is both **extremely useful for forensics** and **extremely sensitive** — it can reveal patterns of behavior, relationships, and activities even without content.

### Types of Network Metadata

- **HTTP** metadata — URLs visited, HTTP methods, status codes, user agents
- **<Term id="DNS">DNS</Term>** metadata — Domain name queries and responses
- **SMTP** metadata — Email routing information
- **TLS** metadata — Certificate information, cipher suites
- **<Term id="NETFLOW">Netflow</Term>** — Layer 3/4 connection summaries
- **SSH** metadata — Connection information for secure shell sessions
- **Wireless access point logs** — Device connections, signal strength, location data

---

## HTTP Metadata

HTTP metadata captures details about web requests and responses. A typical HTTP metadata record includes source/destination IP addresses, timestamps, the URL requested, HTTP method (GET vs POST), status code, user agent string, and response length.

### What Is It Used For?

- **Identifying phishing victims**: Who visited a known phishing page?
- **Determining data exposure**: Did the user submit credentials? A POST request to a phishing page is far more concerning than a GET request — POST means data was sent to the attacker's server.
- **Tracking lateral movement**: What internal web applications did a compromised account access?

---

## DNS Metadata

<Term id="DNS">DNS</Term> metadata records domain name queries and their responses — which machines asked to resolve which domains, and what IP addresses were returned.

### What Is It Used For?

- **Informing blocking decisions**: How many users have queried a domain? Is the domain legitimate or newly registered (which can indicate malware infrastructure)?
- **Detecting malware communication**: New or unusual domains can indicate malware calling home to a command-and-control server.
- **Passive DNS**: Recording DNS queries and answers passively over time creates a historical database of domain-to-IP mappings. This is invaluable because not all domains have reverse DNS records. Passive DNS lets you search both forward (domain → IP) and reverse (IP → domain) historically.

---

## Wireless Network Logs and Netflow

### Wireless Authentication Logs

Wireless network logs can be useful beyond security — they serve diagnosing connection issues, improving service coverage, locating stolen property (which access point did the stolen laptop last connect to?), and even assisting with missing persons investigations.

### Netflow

<Term id="NETFLOW">Netflow</Term> is like a phone bill for network traffic, operating at Layers 3 and 4. Each Netflow record captures:

- Source and destination IP addresses
- Source and destination ports
- Protocol (TCP, UDP, etc.)
- All TCP flags used during the connection
- Number of bytes and packets transferred
- Timestamps

### What Is Netflow Used For?

- **"Call log" for the network**: Verifying that connections occurred (or didn't).
- **Scope assessment**: Has a suspicious IP communicated with any campus systems?
- **Data exfiltration detection**: How much data was transferred between two IPs?

---

## Final Thoughts

### Data Privacy Considerations

Network metadata is powerful but sensitive. Organizations should:
- Retain metadata only for the minimum necessary time.
- Create and follow a data privacy policy governing metadata collection and use.
- Limit access to metadata to authorized personnel with a legitimate need.

### Example Exercise: University Financial Aid Fraud

Consider this scenario: Your university IR team receives reports that several students' accounts show unexpected refund requests they never made. Walking through how you would use logs and metadata to investigate:

1. **What log data would you collect?** — Financial aid system authentication logs, application logs, network metadata.
2. **How would you corroborate the students' stories?** — Compare login source IPs against students' known devices and locations using authentication and wireless logs.
3. **If logins came from an external IP, how would you assess full scope?** — Search all authentication logs for that source IP, check DNS and HTTP metadata for related indicators.
4. **If phishing was the vector, how would you identify all victims?** — Search HTTP/DNS metadata for the phishing domain, identify all users who visited it, and check for POST requests indicating credential submission.
