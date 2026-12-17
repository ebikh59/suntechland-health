---
title: "NZ 2026 Year in Review: Rebuilding infrastructure and trust"
excerpt: "## What happened
In late December 2025 the New Zealand health system was jolted by a major cyber‑incident involving the private patient‑portal provider Manage My Health"
date: 2026-12-16
category: attacks-breaches
severity: High
tags: [automated, healthcare-security, australia]
author: SunTechLand Staff
source: "https://www.pulseit.news/new-zealand-digital-health/nz-2026-year-in-review-rebuilding-infrastructure-and-trust/"
---

## What happened
In late December 2025 the New Zealand health system was jolted by a major cyber‑incident involving the private patient‑portal provider Manage My Health.  Sensitive health information for **99,416 New Zealanders** was accessed and stolen, with **91 % of those patients located in Northland** where a local data‑sharing arrangement between Health NZ and Manage My Health was in place.  The breach dominated the opening weeks of 2026 and triggered parallel investigations by Health Minister Simeon Brown and Privacy Commissioner Michael Webster.

The Privacy Commissioner’s inquiry concluded in May that both organisations had breached **Rule 5 of the Health Information Privacy Code** by failing to implement adequate safeguards for patient data.  Health NZ subsequently cancelled its contract with Manage My Health and, in September, was issued a compliance notice to remediate its third‑party digital‑service management.

The breach was not an isolated event.  In February 2026 the medication‑management platform **MediMap** was taken offline after unauthorised activity led to incorrect modification of patient records, disrupting aged‑care, disability and community‑health services.  A phased restoration began in March.  Later, private diagnostic provider **IntraCare** also suffered a cyber‑incident that forced system shutdowns, and in September **Zenith Technology (ZenTech)**, a Dunedin‑based clinical‑research organisation, was hit by a cyber‑attack that resulted in the public release of company data.

National‑level data from the New Zealand **National Cyber Security Centre (NCSC)** showed that cyber incidents of potential national significance targeting the health and social‑assistance sector rose to **8 % of all sector incidents in 2025/26**, double the proportion in the previous year.

## Technical and operational significance
The Manage My Health breach exposed several systemic weaknesses:

* **Third‑party risk management** – Health NZ relied on a privately operated portal to share hospital information, yet the contractual and governance controls were insufficient to enforce security standards, as highlighted by the Rule 5 breach.
* **Incident preparedness** – The rapid public fallout and the need for a ministerial review indicate gaps in detection, containment and communication processes.
* **Technical debt** – Health NZ’s 2025/26 annual report flagged ageing infrastructure and high technical debt as contributors to both the breach and the January 2026 nationwide outages that lasted up to 12 hours in the North.
* **Data integrity** – The MediMap incident demonstrated that unauthorised activity can corrupt clinical data, not just exfiltrate it, directly jeopardising patient safety.
* **Supply‑chain exposure** – Multiple providers (Manage My Health, MediMap, IntraCare, ZenTech) were compromised, underscoring the sector’s reliance on a fragmented ecosystem of vendors.

These factors combine to raise the likelihood of both confidentiality breaches and service‑disruption events, with downstream effects on clinical decision‑making, patient trust and regulatory compliance.

## What it means for Australian healthcare
While the incidents occurred in New Zealand, the underlying challenges are highly relevant to Australian health organisations:

* **Third‑party governance** – Australian providers must ensure that contracts with portal or analytics vendors embed robust security clauses, regular audits and clear incident‑response obligations, aligning with the **Australian Privacy Principles (APP 11.1)** and the **ASD Essential Eight**.
* **Technical debt mitigation** – The Health NZ experience reinforces the Australian government’s push for modernising legacy hospital systems under the **National Digital Health Strategy**.  Delaying upgrades can amplify cyber‑risk and outage frequency.
* **Incident‑response maturity** – The dual investigations and compliance notices illustrate the value of having a pre‑approved, cross‑jurisdictional response plan that satisfies both health‑privacy regulators and cyber‑security agencies such as the **Australian Cyber Security Centre (ACSC)**.
* **Data‑integrity safeguards** – The MediMap data‑corruption episode highlights the need for integrity‑checking controls (e.g., checksums, immutable logs) on medication‑management and other clinical applications.
* **Supply‑chain visibility** – The spread of attacks across disparate vendors mirrors the Australian **Supply‑Chain Risk Management (SCRM)** guidance, urging organisations to map and continuously monitor all third‑party dependencies.

For Australian CISOs, the New Zealand case serves as a cautionary benchmark: without a coordinated approach to third‑party risk, legacy system refresh, and incident readiness, health entities risk similar breaches that erode public confidence and attract regulator scrutiny.

## What to watch next
* **Funding rollout for the 10‑year Health Digital Investment Plan (HDIP)** – The NZ government has earmarked **NZ$1.8 billion** for four flagship modernisation projects (radiology, clinical desktops, cloud hosting, corporate systems).  Monitoring how these funds translate into concrete security upgrades will indicate whether the sector can close the technical‑debt gap.
* **Legal outcomes** – Final findings from the Privacy Commissioner’s report (October 2026) and any subsequent enforcement actions will clarify the regulatory expectations for health‑data custodians.
* **Arrest of the suspect in Morocco** – The December 2026 arrest may reveal the threat actor’s motives and techniques, informing threat‑intel sharing across Australasia.
* **National cyber‑monitoring programme** – The NZ$153.6 million cybersecurity package announced in Budget 2026 aims to expand monitoring and maturity‑building.  Its implementation timeline and metrics will be a useful comparator for Australia’s own ACSC initiatives.
* **Progress on a single EMR** – Although no national EMR was launched in 2026, the ambition remains.  Any movement toward a unified record could reshape the supply‑chain risk profile and create new security‑by‑design opportunities.

Given the current uncertainty around funding, the pace of modernisation and the identity of the threat actors, Australian health leaders should treat the New Zealand experience as a live case study rather than a finished story.


## Recommended actions for Australian healthcare organisations

- Implement a formal third‑party risk management framework that includes security‑by‑contract clauses, annual security assessments and mandatory incident‑response plans for all health‑tech vendors, in line with the ASD Essential Eight and APP 11.1 requirements.
- Prioritise the migration of legacy clinical applications to supported platforms or cloud environments, applying the Essential Eight’s patch‑management and application‑whitelisting controls to reduce technical debt and exposure to known vulnerabilities.
- Establish a health‑sector‑specific cyber‑incident response playbook that integrates ACSC guidance, defines clear communication channels with privacy regulators, and conducts quarterly tabletop exercises covering data‑exfiltration and data‑integrity scenarios.
- Deploy integrity‑checking mechanisms (e.g., cryptographic hashes, immutable audit logs) on medication‑management and other high‑impact clinical systems to detect unauthorised data modification promptly.
- Create a continuous supply‑chain monitoring programme that inventories all third‑party services, maps data flows, and applies automated security‑posture assessments, feeding results into a risk‑based remediation schedule.

## Read More

[Read the full article at the original source →](https://www.pulseit.news/new-zealand-digital-health/nz-2026-year-in-review-rebuilding-infrastructure-and-trust/)