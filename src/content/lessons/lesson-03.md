---
lesson: 3
title: "Incident Response Regulations"
description: "A survey of key regulations governing incident response and breach notification, including HIPAA/HITECH, GLBA, PCI-DSS, GDPR, NERC-CIP, DFARS, and state laws."
---

## Incident Response Regulations Overview

Regulations exist to enforce common practices, establish accountability, and set minimum cybersecurity baselines. For <Term id="IR">incident response</Term> professionals, understanding regulations is critical because they dictate breach notification timelines, mandatory reporting requirements, and minimum security controls.

**Important disclaimer**: The laws covered here are representative, not comprehensive. When working to understand compliance requirements, always partner with your organization's legal affairs office to determine which laws apply and how they should be interpreted.

### Why Have Regulations?

In general, regulations allow for enforcement of common practices and accountability. Cybersecurity regulations specifically provide for:

- Establishing minimum cybersecurity controls baselines
- Enforcement of incident response timelines
- Mandatory data breach reporting
- Establishing trust in data and services

---

## HIPAA / HITECH

<Term id="HIPAA">HIPAA</Term> (Health Insurance Portability and Accountability Act) was signed on August 21, 1996. <Term id="HITECH">HITECH</Term> (Health Information Technology for Economic and Clinical Health Act) extended HIPAA's requirements.

**Scope**: "Covered Entities" — defined as health plans, health care clearinghouses, and health care providers who electronically transmit health information. HITECH expanded this to include Business Associates (third parties handling health data on behalf of covered entities).

**Cybersecurity program requirements**: Yes.

### Breach Notification Requirements

The HIPAA Breach Notification Rule (45 CFR §§ 164.400-414) requires notification following a breach of unsecured <Term id="PHI">protected health information (PHI)</Term>:

- **Individual notice**: Written form by first-class mail or email (if the individual has agreed to electronic notice). Must be provided within **60 days** following discovery of the breach.
- **Media notice**: If the breach affects more than 500 people, the organization must report to local media outlets.
- **HHS notice**: Report to the Secretary of <Term id="HHS">HHS</Term> via their web portal — within 60 days for breaches affecting 500+ people, or no later than 60 days past the end of the calendar year for smaller breaches.

### Risk Assessment Factors

Before declaring a breach, HIPAA requires assessment of:
- The nature and extent of the PHI involved, including types of identifiers and likelihood of re-identification
- The unauthorized person who used or received the PHI
- Whether the PHI was actually acquired or viewed
- The extent to which risk has been mitigated

### Breach Exceptions

Not every unauthorized disclosure is a reportable breach. Exceptions include:
- Good faith access within the scope of authority by an authorized person
- Inadvertent disclosure between authorized persons at the same entity
- Good faith belief that the unauthorized recipient could not retain the information

---

## GLBA

The <Term id="GLBA">Gramm-Leach-Bliley Act</Term> was signed November 11, 1999.

**Scope**: All U.S. financial institutions.

**Cybersecurity program requirements**: Yes.

### Breach Response Requirements

At minimum, a financial institution's response program should include procedures for:
- Assessing the nature and scope of an incident
- Notifying its primary federal regulator as soon as possible
- Notifying appropriate law enforcement authorities
- Taking steps to contain and control the incident to prevent further unauthorized access
- Notifying customers when warranted

GLBA's requirements are notable for their emphasis on regulatory notification — financial institutions must notify their primary federal regulator (such as the OCC, FDIC, or Federal Reserve) as soon as possible, not just after investigation is complete.

---

## PCI-DSS

The <Term id="PCI_DSS">Payment Card Industry Data Security Standard</Term> was first published December 15, 2004.

**Scope**: All entities involved in payment card processing — merchants, processors, acquirers, issuers, and service providers.

**Cybersecurity program requirements**: Yes.

### Incident Response Standards

PCI-DSS requires organizations to maintain an incident response plan that includes:
- Roles, responsibilities, and communication strategies, including notification of payment brands (Visa, Mastercard, etc.)
- Specific incident response procedures
- Business recovery and continuity procedures
- Data backup processes
- Analysis of legal requirements for reporting compromises
- Coverage and responses for all critical system components
- Reference to or inclusion of incident response procedures from the payment brands

PCI-DSS is unique among regulations because it is not a government law — it is an industry standard enforced through contractual relationships. Non-compliance can result in fines, increased transaction fees, or loss of the ability to process card payments.

---

## GDPR

The <Term id="GDPR">European Union General Data Protection Regulation</Term> was published May 25, 2018.

**Scope**: Any entity processing personal data of individuals located within the EU at the point of data collection, AND any data processor located within the EU. This means GDPR can apply to organizations anywhere in the world if they handle EU residents' data.

**Cybersecurity program requirements**: Yes.

### Breach Notification Requirements

- **Supervisory authority notification**: Without undue delay and, where feasible, **not later than 72 hours** after becoming aware of a personal data breach.
- **Data subject notification**: When the breach is likely to result in a high risk to the rights and freedoms of individuals, the controller must communicate the breach to affected individuals without undue delay.

### GDPR Challenges

- Each EU member state has its own supervisory authority, and interpretations can vary.
- The scope is extremely broad — broad statements can be interpreted very differently by different organizations.
- Extraterritorial reach: Does an organization like Georgia Tech — a U.S. state agency — need to comply? If it has in-scope data (EU residents' personal data) and campuses throughout Europe, the answer is almost certainly yes.

---

## NERC-CIP

<Term id="NERC_CIP">NERC-CIP</Term> (North American Electric Reliability Corporation — Critical Infrastructure Protection) was published January 16, 2006 (for the breach response standard).

**Scope**: Electric utilities.

**Cybersecurity program requirements**: Yes.

### Breach Notification Requirements

- One or more processes to determine if a Cyber Security Incident is a Reportable Cyber Security Incident.
- Notify the Electricity Sector Information Sharing and Analysis Center (<Term id="ES_ISAC">ES-ISAC</Term>), unless prohibited by law.
- Initial notification must not exceed **one hour** from the determination of a Reportable Cyber Security Incident.

NERC-CIP has the most aggressive notification timeline of any major regulation — one hour. This reflects the critical nature of electrical infrastructure and the potential cascading consequences of a cyber attack on the power grid.

---

## U.S. State Privacy/Notification Laws (Georgia Example)

**Georgia Code § 10-1-910 through 10-1-912**, published May 5, 2005.

**Scope**: Applies to anyone holding information on Georgia residents.

**Cybersecurity program requirements**: No (notification only).

### Breach Notification Language

Any information broker or data collector that maintains computerized data including personal information of individuals must give notice of any breach to any Georgia resident whose unencrypted personal information was, or is reasonably believed to have been, acquired by an unauthorized person. Notice must be made in the most expedient time possible and without unreasonable delay.

Notably, **all 50 U.S. states** have enacted their own breach notification laws, each with unique requirements. This patchwork of state laws creates significant complexity for organizations operating nationwide, as a single breach may trigger notification obligations under dozens of different state laws simultaneously.

---

## DFARS 252.204-7012

<Term id="DFARS">DFARS</Term> (Defense Federal Acquisition Regulation Supplement) 252.204-7012, effective December 31, 2017.

**Scope**: Any organization that handles <Term id="CUI">Controlled Unclassified Information (CUI)</Term>.

**Cybersecurity program requirements**: Yes — specifically requires compliance with <Term id="NIST_800_171">NIST 800-171</Term>.

### Breach Notification Requirements

When a contractor discovers a cyber incident affecting a covered contractor information system or covered defense information:
- Conduct a review for evidence of compromise, including identifying compromised computers, servers, specific data, and user accounts.
- **Rapidly report** cyber incidents to the Department of Defense within **72 hours**.

DFARS is particularly significant for the defense industrial base, as non-compliance can result in loss of contracts — a potentially existential risk for defense contractors.

---

## Summary

Regulations create minimum baselines and accountability for cybersecurity programs. Key takeaways:

- Different regulations apply to different industries and data types — know which ones affect your organization.
- Notification timelines vary dramatically: 1 hour (NERC-CIP) to 60 days (HIPAA) to "without unreasonable delay" (many state laws).
- Most regulations require both a cybersecurity program AND breach notification; some (like Georgia's state law) only require notification.
- Always partner with legal counsel when navigating compliance requirements.
