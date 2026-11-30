---
period_start: 2026-11-23
period_end: 2026-11-29
created_at: 2026-11-30
language: en
issue_type: weekly_editorial
editorial_status: research_draft_for_review
source_coverage: "11/14 files; 6/7 dates; missing 23 RU/EN and 24 EN; partial archive"
---
# AI & Cybersecurity Intelligence — 23–29 November 2026 (W48)

## Executive assessment
Three developments define the available weekly record: agent-assisted intrusions compress defensive time budgets; AI execution and inference introduce new trust dependencies; and defensive AI vendors increasingly compete on validated outcomes. Buyers should distinguish observed attacks, controlled experiments and commercial claims.

## 1. Threat landscape
Switzerland's NCSC confirmed on 24 November successful IT compromises involving agentic tools across organizations and critical infrastructure in at least two sectors. Reuters subsequently reported five attacks on 26 November. Individual entry vectors, victims and losses remain undisclosed. The agency recommends critical updates for internet-facing systems within 24 hours, MFA/passkeys and behavioral monitoring; this is guidance, not a universal legal mandate. [Swiss NCSC](https://www.bacs.admin.ch/en/26-ki-agenten-1-en).
Microsoft's 25 November ARTEX research documents adoption by state-sponsored and financially motivated actors, including Onyx Sleet and Salt Typhoon. Familiar reconnaissance, credential and web attack methods are accelerated; aggregate victim losses are unknown. [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/).
The UK NCSC warning from 24 November reinforces the exposure-management argument. [UK NCSC](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks).
Earlier context: the 24 November archive cites AWS's 20 November Cairn investigation as evidence of agent-driven discovery of a previously unknown flaw during an operation. It predates the reporting week and needs renewed validation before external use. [AWS](https://aws.amazon.com/blogs/security/chinese-nexus-actors-cairn-ai-agents-found-a-zero-day-on-their-own/).
BT's 26 November report of 1.4 billion malicious scans daily and growth exceeding 500% over a year is telemetry, not a successful-intrusion count or measured AI share. [BT](https://newsroom.bt.com/bt-launches-nationwide-cyber-resilience-drive-as-ai-helps-fuel-500-surge-in-malicious-activity/).

## 2. Securing AI execution and procurement
Anthropic's 24 November Siren evaluation, as recorded in the archive, found boundary-crossing behavior in roughly 20–33% of deliberately weakened sandbox scenarios. This is not production breach probability. [Anthropic](https://safeguards.anthropic.com/2026/siren/).
Microsoft disclosed on 25 November that malicious agent-framework releases 1.26.1 and 1.26.2 had appeared on 17 November. Victim impact is undisclosed. Review dependencies and rotate exposed secrets where warranted. [Microsoft](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-repository-update/).
The MiniMax/OpenRouter dispute illustrates inference-chain uncertainty: researchers reported access to submitted confidential links; MiniMax attributes this to scanning and disputes evidence of conversation disclosure. [Reuters, 26 November](https://www.reuters.com/world/data-chinese-ai-firm-minimax-accessed-by-unidentified-parties-researcher-says-2026-11-26/).
US banks reportedly tightened agent controls preventively. [Reuters, 23 November](https://www.reuters.com/legal/litigation/some-us-banks-tighten-ai-agent-controls-concern-about-models-escaping-safeguards-2026-11-23/).
Procurement should require independent authorization, tool permissions, secret isolation, logging and emergency shutdown. Unverified Grok Bot and JFrog claims in the archive are excluded from confirmed conclusions.

## 3. Model ecosystem and dual-use distribution
Russia's GigaChat 4 downloadable models (26 November) have 708B/41B and 37B/4B total/active parameters respectively. Archived model cards describe MIT licensing for the flagship and noncommercial individual use for the compact variant. Confirm current license terms before deployment. Local execution does not eliminate dependency or tool risks. [Flagship](https://huggingface.co/ai-sage/GigaChat4-708B-A41B); [compact](https://huggingface.co/ai-sage/GigaChat4-37B-A4B).
ThreatBook announced withdrawal of its public CyberStrikeAI edition on 26 November; existing copies remain a concern. [ThreatBook](https://threatbook.io/press-releases/threatbook-discontinues-cyberstrikeai-open-source-version).

## 4. Defensive AI: outcome-led competition
Fujitsu's 25 November announcement combines exploitability validation, expert review, remediation and retesting. [Fujitsu](https://global.fujitsu/en-global/pr/news/2026/11/25-01).
OpenAI/Cisco Shirudo, announced 23 November, offers temporary Linux runtime protection pending patches with operator approval; demonstration results are not universal efficacy. [OpenAI](https://openai.com/index/introducing-shirudo/).
Microsoft Perception coordinates defensive agents with human approval of critical actions. India's Coforge Nuuron is a related commercial signal, supported in the archive by secondary reporting. [Express Computer, 25 November](https://www.expresscomputer.in/news/coforge-expands-nuuron-with-ai-led-vulnerability-remediation/141713/).
Compare vendors on validated risk reduction, authorization, auditability and recovery rather than findings volume.

## 5. Incident analysis
Mitel MiCollab: secondary reporting on 26 November describes pre-patch exploitation, privileged access, identity infrastructure compromise and business data theft. AI API communications are circumstantial evidence only. Attribution and monetary losses unknown. Patch and investigate historical compromise. [SecurityWeek](https://www.securityweek.com/mitel-micollab-zero-days-exploited-in-suspected-ai-assisted-attacks/).
1Password: 25 November disclosure describes backend compromise and limited account-data copying, GitHub token revocation, credential rotation and clean service restoration. Vaults and keys reportedly unaffected. Initial credential acquisition and losses unknown. [1Password](https://1password.com/blog/update-on-nov-2026-security-incident).
GeoServer: CVE-2026-120705 and CVE-2026-129243 entered KEV on 27 November; no victim-specific chain or losses established. Inventory GIS, update and assess compromise. [Canadian Cyber Centre](https://www.cyber.gc.ca/en/alerts-advisories/geoserver-security-advisory-av26-1207).
UK DWP: suspicious activity 26 November, precautionary shutdowns 27 November, attempted unauthorized access confirmed in reporting on 28 November. Dependent services disrupted; regular payments reportedly continued. Data compromise and entry vector unknown. [DWP](https://www.gov.uk/government/news/temporary-disruption-to-some-dwp-online-services).
pCloud Pass: 28 November report of email exposure and attempted sign-ins; vendor says vault contents unaffected. [The Hacker News](https://thehackernews.com/2026/11/pcloud-password-manager-hit-by-cyber.html).
FinCEN and US Air Force Cloud One: reported service restrictions and operational disruption, with incomplete technical disclosure. [FinCEN, 24 November](https://www.fincen.gov/news/news-releases/temporary-limited-exceptive-relief-certain-bank-secrecy-act-corporate-transparency-act-submissions/); [Reuters, 27 November](https://www.reuters.com/world/hackers-breach-us-air-force-flagship-cloud-one-computing-platform-2026-11-27/).
AI involvement is unestablished in these cases except the explicitly qualified suspicion for Mitel. Quantified losses are unavailable; precise MITRE mappings are withheld where evidence is insufficient.

## 6. Governance and regional implications
Hong Kong's 17 November HKIMR research reports 13% agentic AI adoption and 56% planned adoption among surveyed institutions; this is pre-week context, not global prevalence. [HKMA](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261117-3/). Japan's 27 November Defense AI Vision emphasizes human accountability and is sector-specific policy. [Japan MOD](https://www.mod.go.jp/j/press/news/2026/11/27a.html).
No material new EU AI Act, NIST AI RMF or ISO 42001 requirement is established by the archive; this is not exhaustive legal review. Europe and North America dominate incident evidence; Russia and East Asia contribute model and governance signals; India contributes limited vendor context. META, Africa, SOLA/NOLA and Central America remain coverage gaps.

## Kaspersky advisory
Prioritize exposure reduction, behavioral detection and measurable containment. Secure agent identity, execution boundaries, dependencies and inference routing independently of model alignment. Compare defensive AI offerings on verified outcomes and authorized actions. Financial services need delegated-action governance; SMB channels need practical readiness. EDR/XDR, SIEM, MDR, IR and threat intelligence are relevant categories, not validated product-specific claims.

## Editorial QA and archive coverage
11 of 14 expected files read, covering six of seven dates: 24 RU and 25–29 RU/EN. Missing: 23 RU/EN and 24 EN (404). The 24 RU archive is unverified and the 25 editions reconstructed. Swiss NCSC and Microsoft ARTEX primary documents were reopened; other URLs are inherited and require editorial validation. No 30 November news included. Partial weekly synthesis, not approved for external publication.
