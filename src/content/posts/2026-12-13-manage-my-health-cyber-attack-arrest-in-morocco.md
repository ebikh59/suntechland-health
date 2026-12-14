---
title: "Manage My Health cyber attack arrest in Morocco"
excerpt: "## What happened
On 14 December 2026 Pulse+IT reported that Moroccan authorities have arrested an individual suspected of running the ransomware group behind the **December 2025 Manage My Health (MMH) cyber‑attack**"
date: 2026-12-13
category: attacks-breaches
severity: High
tags: [automated, healthcare-security, australia]
author: SunTechLand Staff
source: "https://www.pulseit.news/new-zealand-digital-health/manage-my-health-cyber-attack-arrest-in-morocco/"
---

## What happened
On 14 December 2026 Pulse+IT reported that Moroccan authorities have arrested an individual suspected of running the ransomware group behind the **December 2025 Manage My Health (MMH) cyber‑attack**. The attack, which targeted the patient‑portal service used by New Zealand’s public health system, is said to have impacted **almost 100,000 current and former patients**. The arrest followed an international investigation that involved New Zealand Police’s cybercrime unit and other law‑enforcement partners. The article does not disclose the suspect’s name, the exact ransomware variant, the ransom amount demanded, or any technical indicators such as IP addresses, file hashes or command‑and‑control (C2) infrastructure.

## Technical and operational significance
Because the source provides only high‑level information, several key technical facts remain unknown:
- **Malware family** – No ransomware strain (e.g., REvil, Conti) is identified, limiting threat‑intel correlation.
- **Attack vector** – It is unclear whether the breach originated from phishing, exploitation of a known vulnerability, or compromised credentials.
- **Persistence mechanisms** – No details on whether the attackers deployed scheduled tasks, registry modifications or lateral movement tools.
- **Data exfiltration** – The report mentions patient impact but does not confirm whether data was stolen, encrypted, or both.
- **Recovery timeline** – No information on how long the MMH service was offline or the steps taken to restore it.

Despite these gaps, the incident illustrates a classic ransomware scenario in the health sector: disruption of a patient‑facing portal that stores personal health information (PHI). Even without specifics, the scale (≈100 k records) signals a potentially significant breach of confidentiality and continuity of care, echoing previous attacks on health‑IT platforms in Australia and New Zealand.

## What it means for Australian healthcare
While the incident occurred in New Zealand, Australian health organisations share similar technology stacks (e.g., cloud‑hosted patient portals, integrated electronic medical record systems) and therefore face comparable risk vectors. The arrest demonstrates that international law‑enforcement cooperation can lead to rapid takedown of threat actors, but it also underscores that **pre‑emptive defence remains essential**.

Key take‑aways for Australian CISOs and privacy officers:
1. **Supply‑chain vigilance** – Many health portals are built on third‑party platforms. Verify that vendors follow the Australian Cyber Security Centre (ACSC) Essential Eight and can provide evidence of recent patching and hardening.
2. **Incident‑response readiness** – The lack of public details on the MMH recovery highlights the need for rehearsed playbooks that cover both encryption and data‑exfiltration scenarios.
3. **Cross‑border threat intelligence** – Engage with the Australian Cyber Security Centre’s Information Sharing and Analysis Centres (ISACs) to receive timely alerts about ransomware groups targeting health services in the region.
4. **Regulatory context** – Under the Privacy Act 1988 (including the Australian Privacy Principles), a breach of health data that is likely to cause serious harm must be reported to the Office of the Australian Information Commissioner (OAIC) within 30 days. The scale of the MMH incident suggests that similar breaches in Australia would trigger mandatory notification.
5. **Patient communication** – Transparent, timely communication with affected patients mitigates reputational damage and aligns with best practice guidance from the OAIC.

## What to watch next
- **Further details from New Zealand authorities** – Follow‑up releases may reveal the ransomware family, ransom demands and any disclosed vulnerabilities, which will help Australian organisations map the threat.
- **Legal outcomes** – Court proceedings in Morocco could set precedents for international extradition and cooperation in cyber‑crime cases.
- **Threat‑actor activity** – Even if the primary operator is arrested, affiliates or copy‑cat groups may attempt follow‑up attacks against similar health portals.
- **Policy developments** – Both New Zealand and Australian health ministries may tighten security mandates for patient portals; watch for updates to the Australian Digital Health Agency’s security frameworks.
- **Supply‑chain alerts** – Vendors that provide the underlying technology for Manage My Health may issue patches or advisories; ensure your procurement contracts include clauses for rapid security updates.

Given the limited public information, many aspects of the MMH attack remain uncertain. Health organisations should treat the incident as a reminder that ransomware continues to target the sector, and that robust, layered defence—aligned with the Essential Eight—is the most reliable way to reduce impact.

## Recommended actions for Australian healthcare organisations

- Implement the ACSC Essential Eight, prioritising application whitelisting, patching (OS and third‑party apps) and multi‑factor authentication for all privileged accounts.
- Conduct a tabletop ransomware response exercise that includes data‑exfiltration detection, patient notification procedures and coordination with law enforcement.
- Review and harden third‑party contracts to require evidence of recent security audits, incident‑response capabilities and timely patch deployment.
- Enable continuous monitoring and log aggregation for anomalous file encryption activity, and integrate alerts with the organisation’s Security Operations Centre.
- Update the privacy breach response plan to ensure OAIC notification timelines are met and that patient communication templates are ready for rapid deployment.

## Read More

[Read the full article at the original source →](https://www.pulseit.news/new-zealand-digital-health/manage-my-health-cyber-attack-arrest-in-morocco/)