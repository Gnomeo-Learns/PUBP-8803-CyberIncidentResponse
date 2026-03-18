---
lesson: 2
title: "Standards & Frameworks"
description: "Understanding the hierarchy from best practices to management systems, and a survey of major cybersecurity frameworks including ISO 27000, NIST, CIS, and COBIT."
---

## Standards & Frameworks Overview

This lesson explores the building blocks that organizations use to structure their cybersecurity programs. Before diving into specific frameworks, it is essential to understand the hierarchy of terms: best practices, controls, standards, frameworks, and management systems. Each builds upon the previous level, providing increasingly comprehensive guidance.

---

## Best Practices, Controls, and Standards

### Why Use External Resources?

No organization needs to reinvent cybersecurity from scratch. Industry-developed resources represent collective wisdom from thousands of organizations and security professionals. Using established best practices, controls, and standards provides several advantages: proven effectiveness, peer benchmarking, regulatory alignment, and a common language for communicating security posture to stakeholders.

### Best Practice

A **best practice** is a description of how things are done at leading examples in the industry. Best practices are developed across the industry but may be collected by a central publisher.

Think of it like home construction: a real estate study might show that maximum return on investment for a new bathroom is three outlets on a single 20-amp circuit. That is a best practice — an observed pattern of what works well, not a mandatory rule.

### Control

A **control** is an auditable measure designed to provide reasonable assurance of effectiveness or efficiency in some area of business. Controls are more specific and testable than best practices.

Continuing the analogy: "All bathrooms should have at least one 20-amp circuit. Each bathroom circuit should not be below 20 amps, supply more than three outlets, or be shared with other rooms." That is a control — it is specific, measurable, and auditable.

### Standard

A **standard** is a collection of controls developed by an authority that, when taken together, can grant reasonable assurance of effectiveness or efficiency across a practice area.

Example: The National Electrical Code is a standard — a comprehensive collection of controls governing electrical installations.

---

## Frameworks and Management Systems

### Framework

A **framework** is a collection of multiple standards or best practices designed to fit together to provide a holistic solution to a problem. Frameworks provide structure and organization for implementing security across an entire enterprise.

Example: Building codes serve as a framework — they combine electrical standards, plumbing standards, fire safety standards, and structural standards into a unified system.

### Information Security Management System (ISMS)

An <Term id="ISMS">ISMS</Term> is a system of controls, best practices, policies, and procedures adopted by an organization to manage information risk. An ISMS may be based on a framework but is tailored to the specific organization. Realistically, only the most mature organizations achieve a fully functioning ISMS.

### How Does This Relate to Incident Response?

There are three key reasons this hierarchy matters for <Term id="IR">incident response</Term>:

1. **Some standards directly address incident response** — for example, <Term id="NIST_800_61">NIST 800-61</Term> (Computer Security Incident Handling Guide) and ISO 27035:2011.
2. **Your response options are shaped by existing controls** — the controls your organization has already implemented (or failed to implement) due to your ISMS directly affect what you can do during an incident.
3. **Post-incident improvements leverage standards and frameworks** — one of the goals of incident response is preventing future incidents, which frequently means recommending new controls drawn from established standards.

---

## Common Frameworks

### ISO 27000

<Term id="ISO_27000">ISO 27000</Term> is a closed (paid) framework published by the International Standards Organization:

- **ISO 27001** provides a standard for certification of an organization's overall <Term id="ISMS">Information Security Management System</Term>.
- The family contains over a dozen interrelated standards.
- It includes technical control standards but focuses on formalizing risk management and governance.
- ISO 27001 certification is widely recognized internationally, making it especially popular among cloud providers and multinational companies that need to demonstrate security to global customers.

### NIST Cybersecurity Framework

The <Term id="NIST_CSF">NIST Cybersecurity Framework</Term> is an open framework developed by the United States <Term id="NIST">National Institute of Standards and Technology</Term>:

- Originated from President Obama's "Executive Order on Improving Critical Infrastructure Cybersecurity" (EO 13636).
- Controls are based around <Term id="NIST_800_53">NIST 800-53</Term> (the control set for the Federal Information Security Management Act, <Term id="FISMA">FISMA</Term>), but the framework also references CIS, COBIT, ISO, and ISA standards.
- Organized around five **Core Functions**: **Identify, Protect, Detect, Respond, Recover** — which map naturally to the incident response lifecycle.
- Primarily designed for U.S. Government and critical infrastructure systems, but widely adopted across all sectors.

### COBIT

<Term id="COBIT">COBIT</Term> (Control Objectives for Information and Related Technology) is a closed framework by <Term id="ISACA">ISACA</Term>:

- Designed by an audit organization to evaluate effectiveness and efficiency across IT (not just security).
- Applied across industries but originally designed for financial organizations and frequently used to establish compliance with the <Term id="SOX">Sarbanes-Oxley Act (SOX)</Term>.
- Not as comprehensive as NIST or ISO for security controls, but well known by major financial auditors — making it the practical choice for organizations undergoing financial audits.

### CIS Critical Security Controls

The <Term id="CIS_CSC">CIS Critical Security Controls</Term> (formerly the SANS Top 20) are an open set of 20 controls developed by The SANS Institute and the Center for Internet Security:

- Called "controls" but they read more like best practices — for example, CIS CSC 12 "Boundary Defense" states: "Detect, prevent, and correct the flow of information transferring networks of different trust levels with a focus on security-damaging data."
- Items are ordered by importance and organizational maturity required to implement them.

**Top 6 "Basic" Controls:**
1. Inventory and Control of Hardware Assets
2. Inventory and Control of Software Assets
3. Continuous Vulnerability Management
4. Controlled Use of Administrative Privileges
5. Secure Configuration for Hardware and Software
6. Maintenance, Monitoring, and Analysis of Audit Logs

The ordering is intentional — you cannot effectively manage vulnerabilities (Control 3) if you don't know what hardware and software exists in your environment (Controls 1 and 2).

---

## How to Choose a Framework

Unless you have external requirements forcing multiple frameworks, you are better off choosing one framework and developing an ISMS around it. Trying to simultaneously comply with multiple overlapping frameworks creates complexity and confusion.

Several factors favor a particular framework:

| Scenario | Recommended Framework |
|---|---|
| U.S. Government contractor | NIST Cybersecurity Framework |
| Cloud provider | ISO 27000 |
| Bank or financial institution | COBIT |
| Startup with limited resources | CIS Critical Security Controls |

The CIS Controls are particularly good for organizations just starting their security journey because they are prioritized — start with Control 1, then 2, and work your way up as maturity increases.

---

## Other Important Standards and Best Practices

### NIST 800 Series

In addition to the NIST Cybersecurity Framework, NIST publishes multiple independent but interrelated standards under the NIST 800 series:

- **<Term id="NIST_800_53">NIST 800-53</Term>** — Security controls for Federal Information Systems
- **<Term id="NIST_800_171">NIST 800-171</Term>** — Security controls for <Term id="CUI">Controlled Unclassified Information</Term> in nonfederal systems
- **<Term id="NIST_800_61">NIST 800-61</Term>** — Computer Security Incident Handling Guide (the primary reference for this course)
- **<Term id="NIST_800_88">NIST 800-88</Term>** — Guidelines for Media Sanitization

### MITRE SOC Report

Formally titled *Ten Strategies of a World-Class Cybersecurity Operations Center*, written by Carson Zimmerman and published by <Term id="MITRE">The MITRE Corporation</Term>. This report represents large-scale research into best practices in security operations and is an invaluable resource for anyone building or improving a <Term id="SOC">Security Operations Center</Term>.
