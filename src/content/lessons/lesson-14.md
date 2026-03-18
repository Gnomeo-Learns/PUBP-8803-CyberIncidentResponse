---
lesson: 14
title: "Breach Notification & Executive Incident Response"
description: "Breach notification processes, legal requirements, and the role of executive incident response teams in managing large-scale security incidents."
---

## Breach Notification & Executive Incident Response Overview

When an incident involves regulated data or could significantly impact the organization, the response expands beyond the technical team. This lesson covers the processes for notifying affected parties and the role of executive-level incident response teams.

---

## Breach Notification Processes

### What Is Breach Notification?

Breach notification is the process by which an organization notifies those impacted by a security incident. It may involve notifying individuals, regulators, media, and business partners.

### Why Report a Breach?

Two fundamental reasons:
1. **It is legally required** — as covered in Lesson 3, numerous federal, state, and international regulations mandate breach notification under specific circumstances.
2. **It is the ethically correct thing to do** — affected individuals deserve to know when their data has been compromised so they can take protective action (monitoring credit, changing passwords, etc.).

### Breach Notification Laws — Summary

- **Federal laws** governing certain industries and data types require breach notification: <Term id="HIPAA">HIPAA</Term>/HITECH, <Term id="GLBA">GLBA</Term>
- **No overarching federal breach notification law** currently exists in the United States
- **International laws** such as <Term id="GDPR">GDPR</Term> require breach notification
- **Industry-specific regulations**: <Term id="PCI_DSS">PCI-DSS</Term>, <Term id="NERC_CIP">NERC-CIP</Term>, <Term id="DFARS">DFARS</Term> 252.204-7012
- **All 50 U.S. states** have enacted breach notification laws
- **Each law has unique requirements** — timelines, definitions of "breach," required content, and notification methods all vary

### Common Breach Notification Requirements

Most breach notification laws require some combination of:
- Notification to **regulatory bodies** (specific agencies depend on the regulation)
- **Public notice** in a conspicuous place (website, newspaper)
- Notification to **major news outlets** (typically when large numbers of individuals are affected)
- **Individual notification** to affected persons (by mail, email, or phone)
- Notifications will require **specific information elements** such as: description of the breach, types of data involved, steps the organization is taking, and recommended protective actions for individuals

### Key Points

**Partner with lawyers who specialize in breach notification.** This is not an area for generalists. Specialized attorneys can:
- Quickly understand the regulations applicable to your organization
- Craft notification letters and notices that meet requirements while limiting legal risk
- Navigate the complex patchwork of overlapping state and federal requirements

**Work with your cyber insurance provider** ahead of time to identify appropriate outside legal counsel — don't wait until a breach occurs to find a lawyer.

**Be prepared for the aftermath**: Notification will trigger inquiries from individuals, regulatory bodies, and media. Have a communications plan ready.

---

## Executive Incident Response Teams

### When Is an Executive Team Needed?

Any large incident involving regulated data or that could significantly impact the organization should trigger the involvement of an Executive Incident Response Committee. The threshold should be defined in your incident response plan — examples include:
- Incidents involving <Term id="PHI">protected health information</Term>, financial data, or other regulated data types
- Incidents that may require public notification
- Incidents affecting critical business operations
- Incidents involving potential legal liability

### Purpose of the Executive Team

The Executive Incident Response Team exists to **make decisions on behalf of the entire organization** when managing a large incident. Technical incident responders handle the investigation and remediation; the executive team handles:
- **Resource allocation** — authorizing budget, personnel reassignment, and vendor engagement
- **Legal decisions** — engaging outside counsel, determining notification obligations, managing litigation risk
- **Communications** — approving public statements, media responses, and customer notifications
- **Business continuity** — deciding whether to take systems offline, approving workarounds, managing stakeholder expectations
- **Strategic risk assessment** — evaluating the incident's impact on the organization's mission and reputation

### Recommended Team Members

The committee should include representation from:
- **Office of the President or CEO** — ultimate decision-making authority
- **Legal Affairs** — regulatory compliance, litigation risk, notification obligations
- **Office of the Chief Information Officer** — technology operations and recovery
- **Office of the Chief Privacy Officer** — data protection and privacy implications
- **Office of Communications** — media relations, public statements, internal messaging
- **Representatives from affected business units** — operational context and impact assessment
- **Data Stewards** — understanding of what data was involved and its sensitivity

This team should be identified and their roles documented **before** an incident occurs. During a crisis is the worst time to figure out who should be in the room.
