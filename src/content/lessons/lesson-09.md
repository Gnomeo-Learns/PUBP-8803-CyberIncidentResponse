---
lesson: 9
title: "Network Analysis"
description: "Physical and logical packet collection techniques including network taps, SPAN ports, SDN, packet brokers, and tools like tcpdump, Wireshark, and Suricata."
---

## Network Analysis Overview

The network can be an invaluable source of information during an incident. Most compromises involve the network in some way — attackers communicate with command-and-control servers, exfiltrate data, or move laterally between systems. Proper visibility into network traffic is critical to understanding what happened during a compromise.

---

## Physical Packet Collection

Before you can analyze network traffic, you need to capture it. There are several methods for physically tapping into network data.

### Network Taps

Network taps are small hardware devices that copy all network traffic at the physical layer to another interface. Key advantages:

- **Fully passive** — taps do not actively participate in network communication, so the risk to the production network is minimal.
- **Exact copy** — they produce a complete, unfiltered replica of all network data being transmitted in both directions.
- Simple and reliable — no configuration beyond physical installation.

Think of a network tap like a wiretap on a phone line — it silently copies everything passing through without affecting the original conversation.

### SPAN (or Mirror) Ports

<Term id="SPAN">SPAN ports</Term> are a feature on network switches that send copies of network traffic to a designated monitoring port:

- **More flexible than taps** — you have some choice about which traffic to mirror (specific VLANs, specific ports, specific directions).
- **Disadvantage: Incomplete view** — SPAN ports can present you with an incomplete picture of network traffic, especially under heavy load when the switch may drop mirrored packets.
- **Disadvantage: Limited quantity** — some network gear has a limit on the number of SPAN ports that can be active simultaneously.

### Software Defined Networking (SDN)

<Term id="SDN">SDN</Term> offers greater flexibility in controlling what data is monitored. While less common for dedicated security monitoring, many network monitoring and aggregation platforms utilize SDN internally. SDN allows programmatic control over traffic flows, enabling dynamic monitoring configurations.

---

## Location and Packet Brokers

### Tap Placement Matters

Where you place your taps determines what you can see. If you only tap between your network and the internet (the perimeter), you will miss:

- **Internal lateral movement** — an attacker moving between internal systems
- **Compromises of network infrastructure** — attacks on firewalls, routers, or switches that sit at the perimeter
- Meanwhile, you may generate **alerts on blocked traffic** that never actually reached internal systems (wasted analyst time)

Best practice is to tap at multiple points — the perimeter, between network segments, and at critical internal chokepoints.

### Packet Brokers

Packet brokers are devices that aggregate traffic from multiple tap and SPAN sources and deliver it to monitoring tools:

- **Aggregation** — combine data from many sources into unified feeds for monitoring tools.
- **SDN-like capabilities** — filter, deduplicate, and manipulate traffic flows.
- **Bandwidth management** — reduce processing load on monitoring tools by stripping unnecessary packet headers or dropping irrelevant protocols.
- **Drag-and-drop UI** — many provide convenient interfaces for mapping source interfaces to monitoring tool destinations.

---

## Logical Packet Collection and Data Size

### Packet Capture Tools

**tcpdump**
- Super simple command-line tool that comes with most Unix/Linux systems.
- Can rotate capture files if you need to manage disk space.
- The go-to tool for quick, ad-hoc captures.

**Wireshark / tshark**
- Wireshark provides a rich graphical interface for deep packet inspection and protocol analysis.
- tshark is the command-line equivalent for scripting and automation.
- Excellent for interactive analysis of captured traffic.

**<Term id="SURICATA">Suricata</Term>**
- Built primarily as a signature-based <Term id="IDS">IDS</Term>, but can also perform full packet capture.
- Can parse and extract application-layer protocols (HTTP, DNS, TLS, etc.) into structured metadata.

**Moloch (now Arkime)**
- Highly scalable, indexed packet capture and search system.
- Designed for large-scale environments that need to retain and search through massive volumes of network data.

### Data Size Considerations

There is a wide spectrum of options for how much network data to store:

- **Full packet capture**: Complete content of every packet. Maximum detail but enormous storage costs. A 10 Gbps link generates roughly 100+ TB per day.
- **Packet headers only**: Reduced storage (just Layer 3/4 headers), but you lose application-layer content.
- **Metadata only**: Extracted protocol information (<Term id="NETFLOW">Netflow</Term>, HTTP logs, DNS logs). Very compact, useful for most investigations.
- **Alerts only**: Just the events flagged by IDS signatures. Minimal storage, but you lose the ability to go back and look at events that weren't flagged.

The more detail you store, the higher your storage and collection costs. But security operations teams can become too reliant on full packet data — in practice, most investigations can be conducted effectively with metadata and targeted full-packet captures of specific suspicious sessions.
