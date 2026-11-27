---
date: 2026-11-27
language: en
issue_type: daily
editorial_status: research_draft_for_review
sources_status: primary_and_attributed_secondary
---
# AI & Cybersecurity Intelligence — 27 November 2026

## Executive perspective
Exposure reduction must be paired with retrospective compromise assessment. Agentic tools and downloadable models also make software provenance, licensing and enforceable execution boundaries essential enterprise procurement considerations.

## Threat intelligence: Mitel MiCollab
SecurityWeek reported Accenture Apex Labs findings on 26 November: exploitation preceded the vendor's 16 November fixes. In one investigated intrusion, compromise of a communications server led to privileged access, penetration of identity infrastructure and theft of business information. Secondary reporting places domain controller access within roughly half an hour. Five flaws (CVE-2026-133275, CVE-2026-133303, CVE-2026-133311, CVE-2026-133323, CVE-2026-133324) were reportedly added to CISA KEV on 25 November. Communications between attacker infrastructure and commercial AI APIs are circumstantial evidence, not proof of autonomous exploitation. Attribution and monetary losses remain unknown. Patch exposed systems, hunt for pre-patch compromise, review identity and backup access, rotate affected credentials and enforce segmentation. The original Accenture report was not recovered; detailed findings remain attributed to secondary reporting.
[SecurityWeek, 26 November](https://www.securityweek.com/mitel-micollab-zero-days-exploited-in-suspected-ai-assisted-attacks/); [SecurTek, 26 November](https://securteksecurity.com/news/mitel-micollab-zero-day-data-theft-campaign-accenture).

## APAC: offensive tooling distribution changes
ThreatBook announced on 26 November that it had withdrawn the public CyberStrikeAI edition, citing malicious misuse. A restricted enterprise edition remains available to verified customers. Existing copies cannot be recalled by deleting the original repository. This is a vendor announcement, not evidence that attack volumes have fallen. Defensive agent deployments should enforce target authorization and auditable actions.
[ThreatBook, 26 November](https://threatbook.io/press-releases/threatbook-discontinues-cyberstrikeai-open-source-version).

## AI supply chain: Microsoft Agent Framework
Microsoft's 25 November update disclosed unauthorized releases of Python agent-framework versions 1.26.1 and 1.26.2 on 17 November containing credential-stealing code. The packages were removed; Microsoft says versions through 1.26.0 were unaffected. This is recent background rather than a new incident today. Actual victim losses are not disclosed. Review installed dependency histories and exposed secrets; constrain build and agent identities.
[Microsoft, 25 November](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-repository-update/).

## Model ecosystem: Russia's GigaChat 4
Sber released two downloadable MoE models on 26 November. The flagship has 708B total and 41B active parameters, while the smaller variant has 37B and 4B respectively. Both offer a 1,048,576-token context, tool use and two generation modes. Crucially, the flagship is MIT-licensed while the smaller model has a noncommercial license for individuals. Vendor benchmarks are not independent evidence. Local deployment changes data processing dependencies but does not eliminate tool-mediated disclosure, compromised artifacts or excessive permissions.
Primary model cards: [708B](https://huggingface.co/ai-sage/GigaChat4-708B-A41B), [37B](https://huggingface.co/ai-sage/GigaChat4-37B-A4B).

## UK: SMB cyber resilience
BT reported on 26 November that malicious scanning had increased by more than 500% over a year, with 1.4 billion scans daily across the UK. AI and automation are cited as contributors, but the AI-specific fraction is not disclosed. Scans are not successful intrusions. Its Cyber Prepared UK initiative targets 100,000 training hours by the end of 2028. This provides a channel opportunity for practical incident readiness and foundational security.
[BT, 26 November](https://newsroom.bt.com/bt-launches-nationwide-cyber-resilience-drive-as-ai-helps-fuel-500-surge-in-malicious-activity/).

## US incident watch: Cloud One
Reuters reported on 27 November that the US Air Force cloud platform had been breached, with discovery during the preceding month. Some updates and migrations were suspended and administrative privileges restricted. A source suggested a control-plane vulnerability, but the complete intrusion chain is not officially confirmed. Data theft, attribution, losses and AI involvement remain unestablished. Prioritize control-plane security, privileged access review and service isolation readiness.
[Reuters, 27 November](https://www.reuters.com/world/hackers-breach-us-air-force-flagship-cloud-one-computing-platform-2026-11-27/).

## Governance: Japan's Defense AI Vision
Japan's Ministry of Defense published its vision on 27 November, emphasizing human command and accountability, faster information-to-action cycles and the ability to select and improve technology independently. This is a sector-specific policy signal, not a general enterprise regulatory obligation.
[Ministry of Defense, 27 November](https://www.mod.go.jp/j/press/news/2026/11/27a.html); [briefing](https://www.mod.go.jp/j/press/kisha/2026/1127a.html).

## Enterprise positioning — Kaspersky advisory
Combine vulnerability management with detection, hunting and incident response; use the MiCollab case with explicit AI-attribution caveats. Expand AI security messaging to dependency integrity, secrets and agent permissions. Include license checks in sovereign and local AI procurement discussions. For SMB channels, emphasize practical exercises and incident readiness rather than equating scan volume with successful attacks. For AI-powered SOC, focus on validated findings and authorized actions; no new independently validated SOC product performance was established today. Kaspersky-specific capabilities require product QA.

## Coverage and limitations
Europe, North America, Russia, Japan and Singapore/Hong Kong are represented. Fresh sufficiently verified items for India, META, SOLA/NOLA, Central America and Africa were not established in this limited search. No material new EU AI Act, NIST AI RMF or ISO 42001 changes were established. Reports about malicious coding-agent skills were excluded pending primary-source validation. Research draft for editorial review.
