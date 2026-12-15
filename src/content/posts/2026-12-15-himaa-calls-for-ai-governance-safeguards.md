---
title: "HIMAA calls for AI governance safeguards"
excerpt: "## What happened
On 15 December 2026 the Health Information Management Association of Australia (HIMAA) publicly urged the Australian Commission on Safety and Quality in Health Care (ACSQHC) to embed health‑informatio..."
date: 2026-12-15
category: ai-healthcare
severity: High
tags: [automated, healthcare-security, australia]
author: SunTechLand Staff
source: "https://www.pulseit.news/australian-digital-health/himaa-calls-for-ai-governance-safeguards/"
---

## What happened
On 15 December 2026 the Health Information Management Association of Australia (HIMAA) publicly urged the Australian Commission on Safety and Quality in Health Care (ACSQHC) to embed health‑information governance within any national AI governance framework for health services.  The call‑out, published by Pulse+IT, stresses that AI systems used in clinical and administrative settings must recognise the specialist roles that manage health data, clarify the lawful basis for using that data, and set clear expectations around records‑management, data accuracy, evidentiary access and compliance with existing legislation.  HIMAA’s position paper does not reference a specific incident or breach; rather it is a proactive policy recommendation aimed at preventing future risks as AI adoption accelerates across Australian hospitals, pathology labs and telehealth platforms.

## Technical and operational significance
While the article does not detail a particular technology stack, the issues it raises map directly onto known technical challenges of AI in health:

* **Data provenance and lawful basis** – AI models often require large, longitudinal datasets drawn from My Health Record, hospital information systems (HIS) and private‑sector electronic medical records.  Under the Privacy Act 1988 and the Health Records Act 2001 (NSW), organisations must demonstrate a lawful purpose for each data element.  Without explicit governance, the risk is that training data could be used beyond the consented purpose, exposing providers to privacy‑law breaches.
* **Records‑management and evidentiary access** – Clinical decisions supported by AI may need to be audited in legal or clinical‑governance inquiries.  If AI outputs are not captured as part of the official health record, they could be deemed inadmissible, undermining both patient safety and medico‑legal defensibility.
* **Accuracy and bias control** – HIMAA highlights the need for “clear expectations for… accuracy”.  In practice this means implementing model‑validation pipelines, continuous performance monitoring, and bias‑mitigation strategies that align with the ACSQHC’s Clinical Safety Standards.
* **Legislative compliance** – Beyond privacy law, AI tools intersect with the Therapeutic Goods Administration (TGA) regulations for software as a medical device (SaMD).  Governance frameworks must therefore coordinate between health‑information custodians and the SaMD approval process.

Operationally, the call signals that health‑IT teams will soon need to embed governance checkpoints into the AI lifecycle – from data ingestion, through model training, to deployment and post‑implementation monitoring.  Failure to do so could lead to fragmented accountability, where clinicians rely on AI recommendations without a clear audit trail, and data stewards cannot demonstrate compliance with statutory obligations.

## What it means for Australian healthcare
For CISOs, privacy officers and clinical‑technology teams, HIMAA’s request translates into a practical mandate: AI initiatives cannot be treated as isolated technical projects.  They must be governed as extensions of existing health‑information management processes.  This has several concrete implications:

1. **Policy alignment** – Organisations will need to update AI‑related policies to reference the Health Records Act, the Privacy Act and the ACSQHC’s safety standards.  Governance documents should explicitly assign responsibility for data‑quality checks, consent verification and record‑keeping to designated health‑information managers.
2. **Risk‑based assessment** – The Essential Eight recommends patching, application whitelisting and privileged‑access management.  In an AI context, this expands to controlling who can access training datasets, who can modify model parameters, and how model outputs are stored.
3. **Audit readiness** – Health‑information auditors will likely request evidence that AI‑derived decisions are traceable to source records.  Systems must therefore capture metadata (e.g., model version, input data snapshot, inference timestamp) alongside the clinical note.
4. **Inter‑agency coordination** – The ACSQHC, the Australian Digital Health Agency (ADHA) and the TGA will need clear communication channels to avoid duplicated oversight.  A unified governance framework can reduce regulatory friction and speed safe AI adoption.
5. **Cultural shift** – Clinicians and data scientists must understand that data stewardship is a shared responsibility.  Training programmes should cover both AI ethics and health‑information compliance.

The article does not provide details on any existing AI governance framework, nor does it cite specific AI deployments that have already breached information‑governance rules.  Consequently, while the recommendation is clear, the exact scope of required changes will vary between organisations depending on their current maturity of AI use and health‑information management.

## What to watch next
HIMAA’s appeal is likely to trigger a formal response from the ACSQHC.  Stakeholders should monitor:

* **ACSQHC policy updates** – Any draft or final guidance that integrates health‑information governance into AI standards will set the baseline for compliance.
* **Legislative amendments** – The federal government may consider amendments to the Privacy Act or the Health Records Act to explicitly address AI‑driven data processing.
* **TGA SaMD guidance** – New guidance on AI‑based decision support tools could incorporate record‑keeping requirements that echo HIMAA’s concerns.
* **Industry pilots** – Early‑adopter health services that publish case studies on AI governance will provide practical templates for the broader sector.
* **Professional training initiatives** – HIMAA and the Australian Health Informatics Society may roll out workshops or certification programmes focused on AI‑health‑information governance.

Given the rapid pace of AI integration, the uncertainty lies in how quickly these governance mechanisms will be codified and enforced.  Until formal standards emerge, health organisations should treat HIMAA’s recommendations as a de‑facto best‑practice baseline to mitigate privacy, safety and legal risks associated with AI.


## Recommended actions for Australian healthcare organisations

- Update AI project policies to reference the Health Records Act, Privacy Act and ACSQHC safety standards, assigning data‑quality and consent verification duties to health‑information managers
- Implement metadata capture for every AI inference (model version, input data snapshot, timestamp) and store it alongside the clinical record to ensure evidentiary access
- Apply the Essential Eight controls to AI pipelines: restrict privileged access to training data, whitelist approved AI software, and ensure regular patching of underlying ML libraries
- Establish a cross‑functional AI governance board that includes CISOs, privacy officers, clinical leads and health‑information managers to review risk assessments and compliance before model deployment
- Create a continuous monitoring programme that validates AI output accuracy, flags bias indicators and triggers re‑training or rollback when performance deviates from clinically approved thresholds

## Read More

[Read the full article at the original source →](https://www.pulseit.news/australian-digital-health/himaa-calls-for-ai-governance-safeguards/)