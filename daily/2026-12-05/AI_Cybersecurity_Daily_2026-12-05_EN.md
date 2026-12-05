---
date: 2026-12-05
language: en
issue_type: daily
editorial_status: research_draft_for_review
sources_status: primary_sources_verified_partial_coverage
---
# AI & Cybersecurity Intelligence — 5 December 2026

## Executive perspective
Agent security is becoming a distinct enterprise control layer. AWS is separating credential custody from developer and agent workflows, while F5's proposed Zenity acquisition signals convergence between application, API and agent security. Two consumer-data incidents illustrate why AI attribution must remain evidence-based.

## 1. Enterprise agent security: AWS
On December 4 AWS announced the open-source AWS Credential Daemon (credsd), with preview AWS CLI integration and hardware-backed local credential custody for developer workstations and coding agents. The architectural benefit is separating access to cloud resources from possession of durable secrets. It does not eliminate abuse of authorized agent actions. Buyers should assess session duration, least privilege, revocation and auditability.
Primary source, December 4: https://aws.amazon.com/blogs/security/introducing-aws-credential-daemon/

## 2. Market consolidation: F5 and Zenity
F5 announced its intention to acquire Zenity for approximately $700 million on December 3, with further coverage on December 4. Closing is expected in F5's second fiscal quarter of 2027, subject to conditions. The proposed platform combines application and API security with agent discovery, behavioral assessment and runtime governance. These are integration plans, not validated combined-product capabilities. Competitive evaluation should focus on enforcement points, supported SaaS agents and platform independence.
Primary sources, December 3:
https://www.f5.com/company/news/press-releases/f5-to-acquire-ai-agent-security-leader-zenity
https://www.sec.gov/Archives/edgar/data/1048695/000104869526000080/ffiv-20261203.htm

## 3. Observed AI-assisted intrusion: DoorDash
DoorDash discovered unauthorized access in November and attributes it to automated AI tools. Reporting on December 3–4 identifies a probing window of October 22–November 25; this is not evidence of continuous attacker access. The exploited vulnerability, tool identity, autonomy level and attacker attribution remain undisclosed.
Contact details and delivery locations were affected; a subset of delivery workers also had operational and referral-related information exposed. DoorDash excludes passwords, payment cards and full bank-account information. The affected population and financial losses remain unknown.
The company terminated access, patched affected systems, engaged external specialists and contacted law enforcement. It reports no evidence of subsequent harm, but warns about targeted phishing.
Defensive priorities: external exposure management, timely remediation, data-access monitoring and rehearsed containment.
Primary company FAQ, undated: https://help.doordash.com/en-us/consumers/article/november-2026-security-incident
Dated reporting, December 3: https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/

## 4. APAC retail resilience: Woolworths
On December 4 Woolworths confirmed unauthorized access to an Australian customer database. A subsequent CEO statement confirmed theft of some data. The database holds approximately 14 million records; this is not a confirmed affected-person count. Contact details, birth dates and loyalty identifiers were compromised. The company excludes passwords and banking data.
The database was isolated, loyalty-service access restricted and regulators notified. Initial access, attribution and monetary losses are unknown. AI involvement has not been established. The practical buyer concern is protecting customer-data repositories and mitigating follow-on impersonation and fraud.
Primary sources, December 4:
https://www.woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/woolworths-group-cyber-incident.html
https://www.woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/a-message-from-our-ceo.html

## 5. Regional and governance watch
North America: AWS, F5 and DoorDash. APAC: Woolworths. Russia: private deployment and agent identity governance are relevant buyer themes, but no fresh local primary-source development was established. India, Middle East, Europe, Africa, SOLA, NOLA and Central America remain gaps in the limited fresh-source collection.
No new model release, material EU AI Act, NIST AI RMF or ISO/IEC 42001 change, or new model-poisoning, MCP supply-chain or Shadow AI finding was independently verified for this edition. AWS's release is security infrastructure for AI rather than evidence of AI-powered SOC performance. DoorDash says it is expanding AI-assisted vulnerability discovery, without quantified results.

## 6. Kaspersky enterprise advisory
P1: use DoorDash as an observed AI-assisted incident without asserting full autonomy.
P1: track F5/Zenity as a competitive consolidation signal and validate actual enforcement coverage.
P1: incorporate independent credential custody and agent authorization into Security of AI architecture discussions.
P2: distinguish private AI deployment from verified identity and runtime security, including for sovereignty-sensitive buyers.
Relevant solution categories include vulnerability management, EDR/XDR, SIEM, MDR, incident response and identity security. Specific Kaspersky capabilities have not been verified for this edition; these are positioning hypotheses, not product claims.

Limitations: both December 4 archive files were absent; deduplication relied on the visible previous edition. Regional and regulatory discovery is incomplete. Public information only; editorial review required.
