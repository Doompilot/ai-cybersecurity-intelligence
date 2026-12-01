---
date: 2026-12-01
language: en
issue_type: daily
editorial_status: research_draft_for_review
sources_status: mixed_primary_and_secondary_limited_coverage
---

# AI & Cybersecurity Intelligence — 1 December 2026

Today's enterprise priority is protecting AI identities as operational assets: stolen credentials can finance further attacks, while agent isolation alone cannot guarantee safe authorization.

## Observed campaign: React2Keys
CloudSEK's November 30 investigation describes a November 9–19 operation affecting more than 19,000 hosts associated with over 400 organizations and collecting over 50,000 credentials. The initial exposure was the known React Server Components flaw CVE-2025-55182. Subsequent activity involved credential theft, persistence and abuse of cloud and AI accounts, including victim-funded computing. These are investigator estimates, not an independently audited victim census. Total losses, attribution and degree of autonomy remain unknown. Gulf Business reports Brazil (22.9%), India (18.4%), Germany (13.6%), Russia (10.7%) and France (7.1%) in the reported geographic distribution; this is not national prevalence. Recovery should include application updates, secret and session revocation, persistence checks, cloud audit and inference billing review, and narrowly scoped workload identities.
[CloudSEK, Nov 30](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft); [Gulf Business, Dec 1](https://gulfbusiness.com/en/2026/cybersecurity/ai-assisted-cyberattack-steals-over-50000-digital-credentials-from-19000-servers-in-10-days/).

## Government incident: Canada
On November 30 Canada's CIO disclosed unauthorized network activity over several weeks, apparently involving AI-enabled tools. Global Affairs Canada identified a breach of NEXCOL on November 25 and restored the service on November 28 after protective work. Initial access, full intrusion sequence, attribution and quantified loss are undisclosed. Autonomous execution is not established. Enterprise lessons concern exposure management, incident containment, recovery validation and affected-user notification.
[Canada CIO, Nov 30](https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html); [Global Affairs Canada, Nov 30](https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html).

## Agent execution security: Docker Sandboxes
Endor Labs disclosed CVE-2026-136998 on November 30. A flaw in authorization of third-party agent kits can expose credentials held outside the sandbox. The researcher demonstrated the issue with a dummy secret; no real-world exploitation is established. Version 0.55.0 fixes the issue. Upgrade, review prior approvals, constrain outbound access and rotate potentially exposed credentials. Bind permissions to the reviewed artifact and intended destination rather than relying on blanket consent.
[Endor Labs, Nov 30](https://www.endorlabs.com/learn/cve-2026-136998-docker-sandboxes).

## Research and financial-sector governance: cryptographic agility
Reuters reports a theoretical Anthropic result that raises long-term questions about two post-quantum standards, without demonstrating a practical break. On December 1 the UK's PRA urged financial institutions to prepare for emerging cryptographic risks. Maintain PQC migration and develop inventories and algorithm replacement plans. The original mathematical report was not obtained; do not present this as broken encryption.
[Reuters, Nov 30](https://www.reuters.com/technology/anthropic-plans-announcement-around-security-post-quantum-encryption-sources-say-2026-11-30/); [Reuters, Dec 1](https://www.reuters.com/world/uk-watchdog-urges-banks-prepare-ai-driven-cryptography-risks-2026-12-01/).

## Africa: Kenya
TechTrendsKE reports a multi-agency proposal for an AI-cyber resilience framework, including authentication of official communications and deepfake risk management. This is a proposal, not an enacted requirement; primary documentation remains outstanding.
[TechTrendsKE, Dec 1](https://techtrendske.co.ke/2026/12/01/kenya-eyes-ai-cyber-resilience-framework-as-deepfake-threats-grow/).

## Coverage and limitations
North America: Canada; Europe, Russia, India and Brazil: React2Keys exposure data; META: Gulf Business coverage, not a separate local incident; Africa: Kenya. NOLA, Central America and remaining APAC markets lack sufficiently validated fresh findings in this limited sweep. No material new model releases, defensive AI products, prompt injection, model poisoning, MCP or Shadow AI findings were verified. No material EU AI Act, NIST AI RMF or ISO 42001 change was established; this is not exhaustive regulatory verification.

## Enterprise positioning — Kaspersky advisory
Prioritize AI credential protection and post-compromise recovery across workload security, EDR/XDR, SIEM, MDR/IR and cloud audit solution classes. Extend AI architecture discussions to artifact-bound authorization and independent egress controls. Financial-sector messaging should include cryptographic agility and authenticating sensitive communications. Product-specific Kaspersky capabilities were not separately validated. Public information only; editorial research draft.
