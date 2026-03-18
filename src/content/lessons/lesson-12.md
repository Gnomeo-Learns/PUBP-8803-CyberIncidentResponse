---
lesson: 12
title: "Endpoint Security"
description: "Host-based security fundamentals for incident response — server vs. client differences, host firewalls, patching, Windows and Linux security tools, and access controls."
---

## Basics of Endpoint Security

Endpoint security focuses on protecting individual devices — servers, workstations, laptops — from threats. While network security tools (covered in Lesson 10) protect traffic in transit, endpoint security protects where data lives and where users interact with systems. This lesson provides a basic overview of endpoint security concepts and useful commands for <Term id="IR">incident response</Term>.

---

## Servers and Clients Are Different

Servers and clients have fundamentally different security profiles and should be treated differently:

**Servers** are purpose-built machines running specific services. They typically have:
- Fewer authorized users
- More consistent, predictable behavior patterns
- Higher availability requirements
- Greater exposure to network attacks (especially public-facing servers)

**Clients** (workstations, laptops) are used interactively by humans. They typically have:
- Diverse software installed
- Unpredictable user behavior
- Direct exposure to <Term id="PHISHING">phishing</Term> and social engineering
- Physical mobility (laptops leave the office)

### The Principle of Single Purpose

An information system should serve one purpose, and everything running on that system should contribute to that purpose. Examples:

- Server operating systems should not be running Bluetooth by default
- A mail server or DNS server should not also be a web server
- An internal system should not be the same as a public server providing advertisements
- A desktop used for sensitive financial transactions should not be the same one used for general web browsing

This separation prevents a compromise of one service from impacting another and makes security far easier to implement by reducing complexity.

---

## Host-Based Firewalls

Every endpoint should run a host-based <Term id="FIREWALL">firewall</Term>, providing:

- **Prevention of lateral movement** — if an attacker compromises one machine, host firewalls on other machines limit what they can reach
- **Backup for network firewall failure** — defense in depth means not relying on a single control

**Types:**
- **Port/IP based** — traditional firewall rules based on network addresses and ports
- **Application-aware** — rules based on which application is making the connection, not just the port

---

## Patching

Patching is one of the most fundamental security controls. It encompasses all elements of the system — operating system, applications, middleware, and libraries.

### Patch Source Trust

Not all software sources are equally trustworthy:

- **High trust**: Microsoft or Red Hat packages — downloaded from the distributor, compiled and vetted by the vendor.
- **Medium trust**: Python Package Installer (pip) or GitHub — allow anyone to publish packages, but have some validation procedures. Supply chain attacks through malicious packages in these repositories are increasingly common.
- **Low trust**: Wiki-like repositories where anyone can make updates — you have no reliable knowledge of where your updates come from.

Always ensure patches come from valid, signed sources when possible.

---

## Windows Security

### Autoruns

Autoruns is a tool from Microsoft's <Term id="SYSINTERNALS">Sysinternals</Term> suite that shows programs configured to automatically run from multiple locations (startup folders, registry keys, scheduled tasks, services, browser extensions, etc.). During incident response, Autoruns is invaluable for identifying <Term id="MALWARE">malware</Term> persistence mechanisms — malware typically configures itself to survive reboots by adding auto-start entries.

### Firewall and Disk Encryption

Windows includes built-in security tools:
- **Windows Defender Firewall** — host-based firewall included with Windows
- **BitLocker** — full-disk encryption that protects data at rest

You can substitute third-party products, but the key principle is: **do not disable built-in protections**. They should always be enabled.

---

## Linux Security

### Services and Process Management

Understanding what is running on a Linux system is critical for both security hardening and incident investigation:

- **Boot services**: Init.d, chkconfig, upstart, systemd — different init systems manage which services start at boot
- **Currently running processes**: `ps –ef` — shows all running processes
- **Network connections**: `netstat –anlp` — shows what processes are listening on which network ports

**Kernel modules** can also be a vector for persistence:
- List loaded modules: `lsmod`
- Disable module loading: `echo 1 > /proc/sys/kernel/modules_disabled`

### File Permissions (DAC)

Linux uses <Term id="DAC">Discretionary Access Control (DAC)</Term> by default:

- Three categories: **User**, **Group**, **Other**
- Three permissions per category: **Read**, **Write**, **Execute**
- Displayed as: `rwxr-x--x` (owner: rwx, group: r-x, other: --x)

For more granular control, Linux supports **File Access Control Lists** (managed with `setfacl` and `getfacl`).

### Mandatory Access Control (MAC)

Beyond discretionary controls, Linux offers <Term id="MAC_ACCESS">Mandatory Access Control</Term> systems:

- **AppArmor** — simpler to configure; defines what each application is allowed to do (file access, network access, capabilities)
- **<Term id="SELINUX">SELinux</Term>** — more expressive but significantly more complex; defines valid process states and transitions. Originally developed by the NSA.

### Auditd

Linux includes a powerful built-in audit system called **auditd**. By default, it logs almost nothing useful — but it is capable of extensive monitoring when properly configured. Recommended configurations include those from:
- UK's Government Digital Service (GDS)
- U.S. Defense Information Systems Agency's Secure Technical Implementation Guide (<Term id="DISA_STIG">DISA STIG</Term>)

### SSH Security

<Term id="SSH">SSH (Secure Shell)</Term> is a generally secure application, but allows users to make poor configuration choices. Best practices:

- **Limit source addresses** that can access SSH
- **Disable password authentication** — use key-based authentication only
- **Disable direct root login** — require users to authenticate as themselves, then elevate privileges
- **Prevent brute force attempts** — use tools like fail2ban or rate limiting
- **Use a reasonable login banner** — warn users about monitoring and authorized use policies
