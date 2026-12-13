---
date: 2026-12-13
language: en
issue_type: daily
editorial_status: research_draft_for_review
sources_status: primary_disclosures_reviewed_limited_regional_coverage
---
# AI & Cybersecurity Intelligence — December 13, 2026

## Executive perspective
Today's priority is verified recovery rather than patch installation alone. New ransomware observations, public-sector disruptions and an AI credential theft disclosure highlight the need for independent containment, recovery assurance and protection of observability data.

## Vulnerability exploitation progresses to ransomware
Huntress reported on December 12 that ransomware had followed exploitation of NemesIIS (CVE-2026-142748) in a limited number of cases. Its monitored population included 3,395 affected servers across approximately 3,066 organizations as of 13:33 UTC on December 12, counting activity since December 8. These are vendor-specific exposure figures, not a global ransomware victim count. Some previously isolated Windows Server 2012 R2 hosts were returned to service before subsequent ransomware activity. AI involvement, attribution and financial losses remain unestablished. Buyers should prioritize exposure assessment, patch verification, investigation before reconnecting compromised hosts, trusted recovery and replacement of unsupported operating systems.
Source: [Huntress, December 12 update](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet).

## France: Treasury directorate incident
A French Finance Ministry statement dated December 11 and published December 12 confirms unauthorized access to the Treasury directorate's information system overnight on December 9–10 through a recently disclosed critical vulnerability in a Microsoft application. Services were taken offline as a precaution. The exact CVE, data theft, losses, attribution and AI involvement were not disclosed; a link to NemesIIS should not be assumed. Public-sector buyers should assess internet-facing assets and service-level containment plans.
Source: [French Finance Ministry, December 12](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/).

## Security of AI: observability becomes a credential exposure surface
PostHog disclosed on December 11 that an attacker exploited multiple vulnerabilities between December 6 and 8, accessing internal systems and taking 329 third-party AI provider keys. Names and email addresses of 321 customers were viewed. Plain-text secrets had entered observability and other stored data. The company reports fixing known access routes, notifying affected parties and coordinating key revocation. It has no evidence that customer analytics data was downloaded; financial losses are unknown. Malicious AI use is not established. PostHog also credits an AI-assisted log investigation tool with alerting it to the incident. This is a first-party defensive AI case, not an independent effectiveness benchmark. Enterprises should redact secrets before telemetry ingestion, rotate exposed credentials, limit service permissions and monitor inference expenditure.
Source: [PostHog, December 11](https://posthog.com/blog/posthog-attack-dec-2026).

## United States: Maryland emergency response
On December 11, Maryland's governor declared an emergency in response to incidents described by the state as AI-driven. The BEACON unemployment insurance system was temporarily taken offline. The statement does not establish the technical role of AI, initial access, attribution or losses. Treat this as a victim-side characterization rather than independently validated attack telemetry. Essential-service continuity and coordinated response are key buyer concerns.
Source: [Maryland governor, December 11](https://governor.maryland.gov/news/press-releases/governor-moore-declares-state-emergency-protect-marylanders-against-recent-ai-driven-cyber-inc).

## Regional and thematic coverage
Primary disclosures cover Europe and North America. Unsupported server exposure and AI credential governance are also relevant to Russian and sovereignty-sensitive deployments, but no new Russian national event was verified. Fresh local evidence for META, APAC including India, SOLA/NOLA, Central America and Africa was insufficient. No new model release, prompt-injection, model-poisoning, MCP or Shadow AI incident, or material change to EU AI Act, NIST AI RMF or ISO/IEC 42001 was established in this bounded search. These are coverage gaps, not evidence of absence. December 11 disclosures are included as dated catch-up material; the previous edition was not independently reread.

## Kaspersky enterprise advisory
P1: distinguish patch compliance from verified compromise eradication in EDR/MDR/IR messaging. P1: extend AI threat models to observability pipelines and secret exposure. P2: assess AI-assisted log investigation as a defensive use case without implying independently measured performance. Relevant categories include EDR/XDR, SIEM, MDR, incident response, vulnerability management and secrets management. Specific Kaspersky product capabilities were not verified for these scenarios. Editorial self-check completed; independent review remains outstanding.
