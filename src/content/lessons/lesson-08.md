---
lesson: 8
title: "How the Internet Works"
description: "A foundational overview of internet communication using the OSI model — from HTTP at Layer 7 through DNS, TCP, IP, and Ethernet at the lower layers."
---

## How the Internet Works Overview

Understanding how networks and the internet work is foundational to understanding network-level attacks. This lesson walks through what happens on the network when you navigate to a website, using the <Term id="OSI">OSI model</Term> as an organizing framework. The examples are intentionally simplified to build intuition.

---

## The OSI Model in Action

The question driving this lesson: **What happens when you type `www.gatech.edu` into a web browser?**

The <Term id="OSI">OSI (Open Systems Interconnection) model</Term> divides network communication into seven layers. Each layer handles a specific aspect of getting data from your computer to the web server and back. Think of it like sending a letter: you write the message (Layer 7), put it in an envelope (Layer 6-5), address it (Layer 3-4), and hand it to the postal service (Layer 2-1).

### Layer 7 — Application (HTTP)

At the top of the stack, your browser speaks <Term id="HTTP">HTTP (Hypertext Transfer Protocol)</Term> to the web server:

```
GET / HTTP/1.1
Host: www.gatech.edu
```

The server responds:

```
HTTP/1.1 200 OK
Content-type: text/html
<html> … </html>
```

This is the conversation your browser and the web server have — requesting and receiving web pages.

### Layer 6 — Presentation

This layer handles data encoding and formatting:
- Text encoding: <Term id="ASCII">ASCII</Term>, Unicode
- Image formats: JPEG, PNG
- Compression: Gzip

It ensures that the data sent by one system can be understood by the receiving system.

### Layer 5 — Session

The session layer manages connections between applications. In modern web communication, this layer's functions are largely handled by Layer 4 (TCP), so we skip detailed coverage here.

---

## DNS (Layer 7)

Before your browser can send an HTTP request to `www.gatech.edu`, it needs to know the server's IP address. This is where <Term id="DNS">DNS (Domain Name System)</Term> comes in — it translates human-readable domain names into numerical IP addresses.

### DNS Resolution Process

1. **Check local caches** — your computer's DNS cache and browser cache.
2. **Query your local DNS server** (assigned via <Term id="DHCP">DHCP</Term> or set statically).
3. **Local DNS checks its cache**. If not cached, it recurses through the DNS hierarchy.
4. **Recursive resolution** — your DNS server asks progressively more specific servers:
   - **Root DNS server**: "Where is `.edu`?"
   - **.edu DNS server**: "Where is `gatech.edu`?"
   - **gatech.edu DNS server**: "`www.gatech.edu` is at `130.207.1.1`"

You can observe this process using the command: `dig @8.8.8.8 +trace www.gatech.edu`

### DNS Record Types

- **A** — Maps a hostname to an IPv4 address
- **AAAA** — Maps a hostname to an IPv6 address
- **NS** — Identifies the DNS servers for a domain
- **PTR** — Reverse lookup: maps an IP address to a hostname
- **MX** — Identifies the mail servers for a domain
- **CNAME** — Alias: maps one hostname to another

---

## Other Layers

### Layer 4 — Transport

<Term id="HTTP">HTTP</Term> uses <Term id="TCP">TCP (Transmission Control Protocol)</Term>, which provides reliable, ordered delivery:

- **Three-way handshake**: SYN → SYN-ACK → ACK (establishing the connection)
- **Sequence and acknowledgment numbers** track data sent and received
- Guarantees delivery and ordering

<Term id="DNS">DNS</Term> typically uses <Term id="UDP">UDP (User Datagram Protocol)</Term>:

- **Fire and forget** — no connection establishment
- **No state**, no delivery guarantees
- **Lightweight** — faster than TCP for small queries
- DNS falls back to TCP for responses that exceed UDP's size limits

<Term id="QUIC">QUIC</Term> is a newer transport protocol (used by HTTP/3) that combines the reliability of TCP with reduced latency.

### Layer 3 — Network (IP)

<Term id="IP">Internet Protocol (IP)</Term> handles addressing and routing across networks. Every device on the internet has an IP address, and routers use routing protocols (<Term id="BGP">BGP</Term>, <Term id="OSPF">OSPF</Term>, RIP) to determine the best path for packets.

The IPv4 header contains: version, length, type of service, total length, identification, flags, fragment offset, <Term id="TTL">time to live (TTL)</Term>, protocol, header checksum, source address, and destination address.

### Layer 2 — Data Link

<Term id="ARP">ARP (Address Resolution Protocol)</Term> translates between IP addresses (Layer 3) and <Term id="MAC">MAC addresses</Term> (Layer 2). When a computer needs to send a packet on the local network, it uses ARP to find the MAC address corresponding to the destination IP.

Switches maintain a **CAM table** mapping MAC addresses to physical ports. Common Layer 2 technologies include Ethernet (802.3) and Wi-Fi (802.11).

An Ethernet frame consists of: destination MAC address (6 bytes), source MAC address (6 bytes), EtherType (2 bytes), payload (46-1500 bytes containing the IP packet), and CRC checksum (4 bytes).

### Layer 1 — Physical

The physical transmission medium:
- **Wireless**: Radio frequency (5 GHz, 2.4 GHz)
- **Wired**: Electrical signals on Ethernet cable, light via fiber optics, coaxial cable

---

## Putting It All Together

To visit `www.gatech.edu`:

1. Your laptop performs a **DNS query** to find the IP address of the web server.
2. It encapsulates this request in one or more **UDP packets** over an **IP packet** over a **Layer 2/Layer 1 medium**.
3. Your recursive DNS resolver looks up the answer and responds with the IP address.
4. Your laptop sends an **HTTP request** over one or more **TCP packets** over one or more **IP packets** over a **Layer 2/Layer 1 medium**.
5. The web server responds with the page content, following the same layer stack in reverse.

Understanding this process is essential because attacks can target any layer — DNS cache poisoning (Layer 7), SYN floods (Layer 4), ARP spoofing (Layer 2), and more (covered in Lesson 17).
