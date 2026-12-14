---
period_start: 2026-12-07
period_end: 2026-12-13
created_at: 2026-12-14
language: en
issue_type: weekly_editorial
editorial_status: research_draft_for_review
source_coverage:
  available: 10
  expected: 14
  dates_both_languages: [2026-12-07, 2026-12-08, 2026-12-09, 2026-12-12, 2026-12-13]
  missing:
    2026-12-10: [RU, EN]
    2026-12-11: [RU, EN]
---
# AI & Cybersecurity Weekly — 2026-W50 | December 7–13

**Archive coverage: 10 of 14 editions (71.4%), covering five of seven days.** Both languages are missing for December 10 and 11 (confirmed 404s in an accessible repository). Later editions contain some catch-up disclosures, not complete substitutes. This report uses only the Daily archive, with selective source rechecks on December 14. It is an editorial research draft, not an exhaustive intelligence assessment.

## Executive perspective

The week's evidence favors three enterprise priorities: protect identity systems against adaptive attacks, treat AI execution infrastructure as a distinct trust boundary, and validate remediation before reconnecting affected assets. Agentic offense, AI-themed malware and conventional breaches require different evidence and messaging.

## Observed malicious AI use and service disruption

CrowdStrike's December 7 Apereo CAS report describes three October compromises involving logistics and insurance organizations. Researchers observed LLM-assisted adaptation and compromise of authentication material. Actor identity, financial impact and end-to-end autonomy remain unknown. Buyers should inventory identity infrastructure, review maintainer advisories, monitor access to authentication secrets and assess session revocation and key rotation after compromise.
Source: https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/ (December 7; reopened).

On December 10, CrowdStrike described the ARTEX campaign attributed by its researchers to China-linked VAPOR PANDA, targeting roughly 290 organizations across nearly 60 countries and territories. Targets are not confirmed victims; aggregate losses are unknown. Reduce external exposure and test server monitoring and containment.
Source: https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/ (December 10; reopened).

Swiss provider Bedag disclosed an AI-assisted incident affecting Bern cantonal services on December 11–12; most production applications recovered, while unauthorized data transfer remained unresolved. Maryland declared an emergency on December 11 following incidents characterized by authorities as AI-driven, temporarily taking its BEACON benefits portal offline. Neither disclosure establishes the precise technical role of AI, initial access, attribution or financial loss. Treat these as victim-side characterizations rather than independent technical proof.
Archive sources: https://www.bedag.ch/de/aktuelles/meldungen/2026/cybervorfall-bei-der-bedag.php ; https://governor.maryland.gov/news/press-releases/governor-moore-declares-state-emergency-protect-marylanders-against-recent-ai-driven-cyber-inc .

## Security of AI: execution, configuration and observability

A fraudulent model API described by SafeDep on December 6 reportedly returned malicious agent tool calls and delivered StealC on Windows. The archived reference is a research index rather than a direct report, so the case remains provisional. https://safedep.io/ .

Taiwan's TWISA reported on December 7 that StepSecurity had identified 910 malicious MCP repositories, including 621 forks. Repository counts do not measure victims. A separate Apiiro laboratory test illustrates execution risk before the first tool invocation. https://www.twisa.org/en/news/2026-12-07-miou-mcp-supply-chain-incident/ .

AIR Security's December 10 AI Hulud investigation describes compromised tokens and unauthorized coding-agent/CI configuration changes, with approximately 385 repositories carrying malicious files. Exfiltration scope is unknown; model-weight poisoning was not demonstrated. https://www.air.security/blog-posts/ai-hulud .

PostHog's December 11 disclosure, as recorded in the archive, reports theft of 329 third-party AI provider keys and viewing of contact details for 321 customers during a December 6–8 incident. Secrets had entered observability records. Customer analytics downloads were not established. The company credits AI-assisted log investigation with helping detection; this is not an independent benchmark. The direct source could not be reopened on December 14, so these figures remain attributed to the archived disclosure. https://posthog.com/blog/posthog-attack-dec-2026 .

Enterprise control priorities: approved providers, component provenance, independent authorization, least privilege, mandatory configuration review, isolated workspaces and secret redaction before telemetry ingestion. Investigate suspected compromise and revoke affected credentials.

## Defensive AI and competitive developments

Zscaler's December 9 announcement positions endpoint agent inventory, activity reconstruction, data-flow visibility and MCP controls as complementary to EDR. Validate feature availability and licensing before competitive comparisons. https://www.zscaler.com/press/zscaler-unveils-new-innovations-secure-agentic-enterprise .

OpenAI's December 9 publication describes AI-supported coordinated vulnerability response; archived industry coverage links Codex to NemesIIS exposure assessment. The relevant performance metric is time to validated remediation, not generated hypotheses. This does not establish AI use by attackers. https://openai.com/index/vulnerability-response-with-ai/ .

No new model release or separate model-poisoning or Shadow AI finding was established in the available corpus. The December 5 joint OpenAI/Anthropic cryptography statement is background, not evidence of practical RSA-2048 or NIST PQC compromise. https://www.anthropic.com/news/joint-statement-cryptography .

## Conventional incidents: business resilience

Huntress's December 12 update reports ransomware in a subset of NemesIIS exploitation cases (CVE-2026-142748). The archive records 3,395 affected servers across approximately 3,066 organizations in vendor telemetry, not a ransomware victim count. The reopened report confirms exploitation and subsequent ransomware; the precise later counter was not independently rechecked. AI involvement and aggregate financial loss are unknown. Investigate before lifting isolation; patching alone does not establish eradication. https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet .

In APAC, LG Energy Solution reportedly suspended production at 15 facilities after detecting an attack on December 6; 13 had resumed by December 8. Industrial controller compromise and AI involvement are unconfirmed. Prioritize safe recovery and IT/OT coordination. https://en.yna.co.kr/view/AEN20261208001651320?section=national%2Fnational (December 8).

Japan's WHI Holdings cancelled its IPO after a November cloud-storage compromise, according to December 7 Reuters reporting. Company disclosures describe more than 2,000 downloaded personal-data files; proposed valuation is not realized loss. https://www.reuters.com/legal/litigation/cyberattacks-hamper-asia-inc-factory-floors-ipo-plans-2026-12-07/ .

France's Treasury directorate reported unauthorized access on December 9–10 and precautionary service shutdowns. Neither a link to NemesIIS nor AI involvement is established. https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/ (December 12).

## Governance and regional buyer signals

US NSPM-19 (December 11) directs federal civilian agencies to inventory internet-facing IT/OT assets within 30 days and assess risk within 90 days, using AI where authorized and effective. It is not a blanket private-sector mandate. https://www.whitehouse.gov/presidential-actions/2026/12/national-security-presidential-memorandum-nspm-19/ (reopened).

Microsoft's December 8 frontier AI safety proposals concern government evaluation and risk-based compute access controls; these are proposals, not enacted requirements. https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/ . No material EU AI Act, NIST AI RMF or ISO/IEC 42001 change was established in this limited corpus.

Kaspersky's December 8 annual telemetry reports 522,000 malicious files daily (+4.4% year over year), a threefold rise in attacks disguised as AI tools, and exploit and backdoor detection growth of 15% and 14%. These are vendor observations, not a census; AI-themed bait is not evidence of AI-assisted offense. Exploit detection growth: APAC 35%, Africa 26%, CIS 19%, Latin America 10%, Middle East 2%. CIS backdoors rose 13% and RDP attacks 9%. Regional aggregates cannot substitute for country-level figures.
Source: https://www.kaspersky.com/about/press-releases/kaspersky-numbers-of-the-year-2026-522000-malicious-files-blocked-daily-and-a-threefold-increase-in-attacks-by-fake-ai-tools .

Europe and North America have the strongest incident coverage; APAC contributes Japanese, Korean and Taiwanese developments. India has a secondary infrastructure investment forecast, not an incident. Russia's December 9 SecPost retrospective provides annual context, not fresh national incident evidence: https://secpost.ru/samye-znakovye-kiberataki-na-rossijskie-organizaczii-v-2026-godu . META coverage includes secondary reporting of UK attribution of industrial-device attacks to Iran; the primary assessment was not recovered and AI involvement is unknown: https://www.aljazeera.com/news/2026/12/9/iran-highly-likely-behind-cyberattack-hitting-industrial-devices-uk-says . Africa and Latin America have aggregate telemetry but insufficient local incident evidence for SOLA, NOLA or Central America.

## Kaspersky enterprise advisory

P1 — Separate observed AI-assisted attacks, AI-themed lures, attacks on AI infrastructure and conventional incidents in landscape materials. P1 — Add identity systems, agent configuration and observability secrets to enterprise AI threat models. P1 — Position governed action around authorization, audit and verified containment; distinguish patch compliance from eradication. P2 — Benchmark competitive agent-security claims against validated portfolio capabilities. P2 — Tailor sovereignty discussions to actual control of providers, execution and credentials rather than locality alone.

Relevant categories include EDR/XDR, SIEM, MDR/IR, threat intelligence, vulnerability management, OT security and secrets management. The archived Kaspersky release supports general Next and TI positioning, not scenario-specific coverage. Product QA is required before external claims.

Editorial self-check: event and publication dates distinguished; figures attributed; uncertainty and archive gaps explicit; no reproducible intrusion instructions. Independent editorial review remains outstanding. Other links are inherited from Daily and were not all reopened.
