---
lesson: 7
title: "Security Metrics, Base Rate & Made Up Numbers"
description: "How to evaluate security metrics critically, calculate Return on Security Investment (ROSI), identify good metrics, and avoid the base rate fallacy."
---

## Security Metrics Overview

Security metrics are simultaneously important and problematic. Some claim metrics are essential to running an effective security program; others claim they are mostly garbage. Both positions are mostly correct. The goal of this lesson is to understand how and why — and to develop the judgment for when metrics are useful and when they are misleading.

---

## Purpose of Metrics and ROSI Overview

### Purposes of Metrics

Well-designed metrics can help you:
- **Evaluate the effectiveness** of your security program (are we getting better?)
- **Evaluate the progress** of your program (are we on track?)
- **Evaluate a particular product or change in process** (did this investment help?)

### Return on Security Investment (ROSI)

<Term id="ROSI">ROSI</Term> provides a financial framework for evaluating security investments:

- **Total Loss Expectancy (<Term id="TLE">TLE</Term>)**: The total cost if a risk is realized (the full damage from "bad things happening")
- **Annual Loss Expectancy (<Term id="ALE">ALE</Term>)**: TLE × probability of occurrence per year
- **Loss Reduction**: ALE minus Residual Risk (the risk remaining after implementing the control)
- **ROSI** = Loss Reduction − Cost of the security control

### ROSI Example

Evaluating whether a new <Term id="WAF">web application firewall</Term> is worth the investment:

- **Cost**: $10,000
- **TLE** = Cost per record ($200) × number of records (100,000) = $20,000,000
- **ALE** = $20,000,000 × 1% chance = $200,000
- **Loss Reduction** = $200,000 × 90% effectiveness = $180,000
- **ROSI** = $180,000 − $10,000 = **$170,000**

The math looks clean, but ROSI calculations rely heavily on estimates — the 1% probability and 90% effectiveness are educated guesses. This is a recurring theme with security metrics: the math is precise, but the inputs may not be.

---

## What Makes a Good Metric

The authoritative reference on this topic is *Security Metrics: Replacing Fear, Uncertainty, and Doubt* by Andrew Jaquith. Good metrics share five characteristics:

### 1. Cheap to Collect
- **Automatic is better than manual** — if humans have to manually tabulate data, it won't be collected consistently.
- **Fast is better than slow** — if it takes weeks to generate a metric, it can't drive timely decisions.
- **Cheap is better than expensive** — if the metric costs more to collect than the insight it provides, it's not worth it.

### 2. Quantifiable
- Expressed as a number (count) or percentage — not an ordinal position like "high/medium/low."
- Should use a unit of measure: number of hosts, detected vulnerabilities per host, average time to patch.

### 3. Expressed in a Unit of Measure
- The unit provides context. "42" is meaningless. "42 unpatched critical vulnerabilities" is actionable.

### 4. Consistently Measured
- If two people followed the defined measurement process at the same time, they should get the same number.
- Note: consistently measured is not the same as "accurate" — a metric can be consistently wrong, but at least it enables trend tracking.

### 5. Contextually Specific (Useful)
- Designed to answer a particular question.
- Successfully answers that question.

---

## Metric Examples

**Problem**: How are we doing at identifying attacks?

**Solution 1**: Count of firewall denies — *poor metric*. A high number could mean you're blocking lots of attacks (good) or that you're under heavy attack (bad). The number alone doesn't answer the question.

**Solution 2**: Percentage of <Term id="IDS">IDS</Term> alerts handled — *better*. Measures responsiveness of the team.

**Solution 3**: Percentage of IPS+IDS alerts blocked in <Term id="IPS">IPS</Term> — *better still*. Measures how much of the detected threat is being automatically mitigated vs. requiring human intervention.

---

## Where to Use Metrics and the Base Rate Fallacy

### Where to Use Metrics

Use metrics whenever a measurement can drive business forward. A strong example is **vulnerability mitigation schedules** — using a composite risk score to prioritize patching:

- **Input 1**: <Term id="CVSS">CVSS</Term> 3.1 Score from MITRE (external risk evaluation)
- **Input 2**: Internal data categorization (1 = public, 4 = highly sensitive)
- **Input 3**: Access scope (1 = departmental, 2 = enterprise, 5 = public-facing)
- **Composite Metric**: Vulnerability Score × Data Score × Access Score

This produces differentiated urgency: a CVSS 10 vulnerability on an enterprise system with sensitive data scores 80 (patch in 7 days), while a CVSS 8 vulnerability on a public-facing system with sensitive data scores 120 (patch in 24 hours).

### The Base Rate Fallacy

The <Term id="BASE_RATE_FALLACY">base rate fallacy</Term> is a critical concept for security operations. Consider:

- **Total samples**: 1,000,000 network events
- **Actual attacks**: 1,000 (0.1% of traffic)
- **Detection rate**: 100% (we catch every attack)
- **False positive rate**: 5%

This seems good — 5% false positives sounds low. But do the math:
- **True positives**: 1,000
- **False positives**: 5% × 999,000 ≈ 50,000
- **Ratio**: Only about 2% of alerts (1,000 / 51,000) are actual attacks!

When the base rate of actual attacks is very low (which it usually is), even a small false positive rate overwhelms the true positives. This is why security analysts spend most of their time on false alarms, and why reducing false positive rates is critical.

---

## Key Takeaways

- The majority of security metrics are more like ROSI (dependent on estimates and assumptions) than simple counts like "average time to close a vulnerability."
- The only real assessment is to measure risk, and you cannot measure risk without quantifying security.
- Be very careful about whether your measurement will actually achieve what you want — a metric that doesn't drive better decisions is just overhead.
