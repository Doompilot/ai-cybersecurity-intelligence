---
date: 2026-11-29
language: en
issue_type: daily
editorial_status: research_draft_for_review
sources_status: mixed_primary_and_attributed_secondary_limited_coverage
---
# AI & Cybersecurity Intelligence — 29 November 2026

## Executive perspective
Two recent incidents illustrate the distinction between service resilience and data confidentiality: disruption at the UK's welfare department and an attack targeting pCloud Pass. Neither has established AI involvement. Hong Kong's financial-sector agent adoption research provides additional context for enterprise AI governance.

## 1. Public-sector resilience: UK DWP
Suspicious activity was detected on 26 November. DWP announced precautionary service shutdowns on 27 November and an investigation with national cybersecurity authorities. On 28 November Reuters reported the department's confirmation of attempted unauthorized access. Online services remained disrupted, while regular pension and benefit payments were expected to continue. Northern Ireland reported service dependencies affected by the outage; Highland Council suspended selected connections as a precaution. These are operational effects, not evidence of compromise at downstream organizations. Officials reported no evidence of personal data compromise at the time. Entry vector, attacker techniques, attribution, losses and AI involvement remain unknown.
Buyer implications: design independent service channels, isolate interagency connections, maintain recovery playbooks and correlate security telemetry across dependencies. Do not equate precautionary shutdown with successful intrusion.
Sources: [DWP, 27 November](https://www.gov.uk/government/news/temporary-disruption-to-some-dwp-online-services); [Reuters, 28 November](https://www.reuters.com/business/finance/uk-pensions-department-says-it-was-targeted-cyberattack-2026-11-28/); [Northern Ireland DfC, 27 November](https://www.communities-ni.gov.uk/news/dfc-statement-dwp-online-services); [Highland Council, 27 November](https://www.highland.gov.uk/news/article/17579/highland-council-monitoring-temporary-disruption-to-dwp-online-services).

## 2. Credential security: pCloud Pass
The Hacker News reported on 28 November that pCloud acknowledged exposure of a small, unspecified number of email addresses and attempted sign-ins. The provider says it contained the incident, stored vault contents were not compromised, and its separate cloud storage offering was unaffected. Customer reports of unfamiliar device notifications do not independently establish MFA bypass. The entry vector, success of login attempts, access to encrypted vaults, victim count, losses and attribution are unresolved. No AI involvement has been established. A standalone primary technical report was not located.
Enterprise response: review sessions through trusted interfaces, revoke unknown sessions, verify MFA and warn affected users about targeted phishing. Procurement should assess service-side identity infrastructure and incident response as well as encryption.
[The Hacker News, 28 November, quoting the provider](https://thehackernews.com/2026/11/pcloud-password-manager-hit-by-cyber.html).

## 3. Secondary fraud risk
A 28 November parish council publication relayed West Mercia Police advice about potential scams exploiting the DWP disruption. This is a preventive warning, not evidence of observed AI-enabled fraud. Awareness exercises should teach users to authenticate incident-related messages through independent channels.
[Dodderhill Parish Council, 28 November](https://dodderhill-pc.gov.uk/news-updates/this-is-not-the-dwp).

## 4. APAC financial services: governing agent adoption
Background, not a new release today. HKMA's 17 November announcement of HKIMR research reports that 13% of financial institutions had implemented agentic AI and 56% planned implementation. The research used surveys and interviews conducted January–July 2026; these are study findings, not global banking prevalence. HKMA launched Project SAGE on 2 November to support responsible agentic finance. It is an initiative, not a new binding obligation. A reported newer consultation could not be verified against an official document and is excluded as a confirmed development.
[HKMA research announcement, 17 November](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261117-3/); [Project SAGE, 2 November](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261102-4/).
Recommended controls: inventory agents, owners, identities, privileges and connected tools including MCP; retain action logs and emergency shutdown mechanisms. These are editorial recommendations, not attributed regulatory mandates.

## 5. Coverage and limitations
No sufficiently verified fresh model release, prompt injection or poisoning research, AI data leakage, Shadow AI finding, offensive AI campaign or defensive AI product launch emerged from this limited search. Swiss agentic attacks were covered in the previous edition. No material EU AI Act, NIST AI RMF or ISO/IEC 42001 change was established; this is not an exhaustive legal review. Europe contributes the main incident signals, APAC the governance context. Fresh material for Russia, India, META, SOLA/NOLA, Central America, the US and Africa was not sufficiently verified. Coverage gaps do not imply absence of threats.

## Kaspersky advisory
Prioritize continuity of public-facing services and recovery assurance alongside confidentiality. Expand AI security architecture to include agent identity, tool authorization, auditability and emergency controls. Use incident-related impersonation scenarios in awareness training. Identity and session telemetry, SIEM, EDR/XDR, MDR and incident response are relevant solution categories; specific Kaspersky capabilities were not validated in this edition. Research draft for editorial review.
