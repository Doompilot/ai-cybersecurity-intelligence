---
period_start: 2026-11-30
period_end: 2026-12-06
created_at: 2026-12-07
language: en
issue_type: weekly_editorial
editorial_status: research_draft_for_review
source_coverage:
  available: 10
  expected: 14
  available_dates: ["2026-11-30", "2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05"]
  missing:
    - {date: "2026-12-04", languages: [ru, en]}
    - {date: "2026-12-06", languages: [ru, en]}
---

# AI & Cybersecurity Intelligence: W49, 30 November–6 December

**Archive coverage: 10 of 14 files, five daily briefs per language.** Both editions are missing for 4 and 6 December; this report synthesizes the available archive, not the entire week's news. Editorial research draft.

## Executive perspective

This week's strongest evidence argues for measuring time to containment and for authorizing agent actions independently of the agent. It does not support a single growth rate for “AI attacks.” In a [30 November Reuters survey](https://www.reuters.com/world/overwhelmed-cyber-firms-turn-away-hack-victims-ai-powered-attacks-surge-2026-11-30/), several response providers reported sharp workload increases, while experiences differed. Treat it as a capacity warning: assess service surge capacity, escalation authority and fallback coverage in tabletop exercises.

## Observations should not be conflated with capability tests

- **North America, victim disclosure:** [DoorDash's November incident FAQ](https://help.doordash.com/en-us/consumers/article/november-2026-security-incident) attributes unauthorized access to automated AI tools. User information was affected and the company reports patching the systems. The precise entry vector, degree of autonomy and financial loss remain unknown. [Canada confirmed the NEXCOL compromise](https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html); do not infer an attack mechanism or autonomy from broader government threat statements.
- **Infrastructure, vendor-observed:** [Microsoft, 1 December](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/) links an intrusion affecting an ISP's Linux environment to an AI-assisted framework. Initial vulnerability, end-to-end autonomy and financial impact are not established. Validate workload telemetry, segmentation and post-compromise access review.
- **APAC, non-attributed:** [Woolworths' CEO update](https://www.woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/a-message-from-our-ceo.html) confirms theft of some data. The size of the database should not be treated as the count of affected people; AI involvement is not established.
- **UK, laboratory result:** [AISI, 1 December](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date) reports two models completing its Zero Energy range without a deliberately planted route. It was a simulation with deployment safeguards disabled, not an observed compromise of a live enterprise.

## Agent security: where the market is moving

[AWS Credential Daemon, 4 December](https://aws.amazon.com/blogs/security/introducing-aws-credential-daemon/) is an example of separating local credential custody from the agent process. It does not authorize each action on the agent's behalf. Separately, [F5's planned acquisition of Zenity, 3 December](https://www.f5.com/company/news/press-releases/f5-to-acquire-ai-agent-security-leader-zenity) signals convergence between application and agent security, but not a shipping joint control. For both managed SaaS and local runtimes, evaluate three separate questions: who holds the secret, who can approve the particular action, and whether the target app independently records the outcome. The archive does not establish fresh evidence of defensive SOC effectiveness.

## Governance and region-specific signals

[FINMA's Risk Monitor, 2 December](https://www.finma.ch/en/news/2026/12/20261202-mm-risikomonitor/) puts AI governance in the context of operational and supplier risk. It is not a new general-purpose regulation. [OpenAI and Anthropic's joint cryptography statement](https://www.anthropic.com/news/joint-statement-cryptography) says the findings do not affect NIST's post-quantum standards; the planning implication is an inventory and a migration plan, not a claim that modern encryption has been broken. No material changes to the EU AI Act, NIST AI RMF or ISO/IEC 42001 are established by this archive.

The Russian [Solar Space report](https://rt-solar.ru/events/news/7319/) gives a vendor-observed 93% third-quarter increase in SMB demand for DDoS protection, not an increase in attacks. India and Brazil appear in regional reporting on [CloudSEK's observed campaign](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft/); the sample is not a national exposure rate. Middle East items in the archive are mainly coverage of international issues, not local victim disclosures. NOLA, Central America and Africa lack enough primary material for strong conclusions.

## Enterprise advisory for Kaspersky

- Ask buyers to show how quickly a confirmed signal becomes containment, who can authorize it and what remains available during concurrent incidents.
- For agent-security evaluations, request evidence from the target service that a denied operation did not change state, separately from inventory or alerting.
- Use exposure management, workload security, EDR/XDR, SIEM, MDR/IR and identity security as evaluation categories; verify product-level claims and SLAs separately. Keep attributed victim reports, telemetry-based observations, lab results and vendor announcements visually distinct in customer materials.
