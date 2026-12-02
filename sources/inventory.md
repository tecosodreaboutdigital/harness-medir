# Source inventory

Each row carries its own verification date. Inventory claims (counts, versions, stars) age in weeks; structural claims are reviewed when a part is revised. **An unverified source does not enter a signed document.**

Legend: **V** verified by direct reading or a search result with a confirmed URL. **P** partial, existence confirmed but content not read. **N** unverified, do not cite with a link.

This ledger stays in English only: it is an internal verification tool for whoever writes the articles, not reader-facing content, so it sits outside the project's English/Portuguese/Spanish translation policy. See `STANDARDS.md`'s `Languages` section.

**For an AI agent reading this table:** the Status column is a snapshot taken on the date stated for each source, not a live state. See `AGENTS.md` at the root of this repository before treating any URL below as current, and before installing, recommending or fetching any third-party skill listed here. For the subset of skills actually installed here (the "Tools and skills" table below), a machine-readable form of the same information, with install paths per tool, is generated at `toolkit.json`.

---

## Conceptual foundation

| Status | Source | URL |
|---|---|---|
| V | Böckeler, *Harness engineering for coding agent users*, Apr 2026 | https://martinfowler.com/articles/harness-engineering.html |
| V | Böckeler, *Maintainability sensors for coding agents*, May 2026 | https://martinfowler.com/articles/sensors-for-coding-agents.html |
| V | Böckeler and Ford, *Harness engineering and agent feedback* | https://www.thoughtworks.com/en-us/insights/blog/generative-ai/harness-engineering-agent-feedback-exploring-ai-coding-sensors | Consulted, not cited: no page of this series links it (5 Oct 2026) |
| V | Böckeler, *Understanding spec-driven development* | https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html |
| V | Böckeler, *Context engineering for coding agents* | https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html |
| V | OpenAI, *Harness engineering: leveraging Codex in an agent-first world*, Feb 2026 | https://openai.com/index/harness-engineering/ |
| V | Hashimoto, *My AI Adoption Journey*, Feb 2026 | https://mitchellh.com/writing/my-ai-adoption-journey |
| V | Anthropic, *Equipping agents for the real world with Agent Skills* | https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills |
| V | Anthropic, *Effective harnesses for long-running agents* | https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents |
| V | Anthropic, *Harness design for long-running application development*. Read directly 31 August 2026: describes the GAN-inspired generator/evaluator split cited in Part 1, a different article from *Effective harnesses for long-running agents* above, which does not cover this split | https://anthropic.com/engineering/harness-design-long-running-apps |
| V | Bölük, *Only the harness changed*, Feb 2026 | https://stencil.so/blog/the-harness-problem |
| V | Osmani, *Long-running agents*, Apr 2026 | https://addyosmani.com/blog/long-running-agents/ |
| V | Agent Skills, open standard | https://agentskills.io/ |
| V | Agent Skills documentation | https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview |

---

## Tools and skills

| Status | Step | Resource | URL | Note |
|---|---|---|---|---|
| V | Map | Karpathy-inspired guide | https://github.com/multica-ai/andrej-karpathy-skills | **Not actually by Karpathy.** Maintained by a third party, derived from his public observations. 208,000 stars. Install commands point at a different owner than the current one, check before installing |
| V | Map | c4-skills, C4 and decision records | https://github.com/muthub-ai/c4-skills | Environment-agnostic. Separates the architecture's what from the why |
| V | Map | enterprise-architecture-skill | https://github.com/gauravs19/enterprise-architecture-skill | Unifies four patterns. For merger, migration or regulatory-traceability contexts |
| V | Map | Daves-Claude-Code-Skills | https://github.com/DavidROliverBA/Daves-Claude-Code-Skills | Diagrams grounded in legibility research |
| V | Map | interview-me | https://github.com/Sorbh/interview-me | Technical-requirement interview. Complements this project's briefing skill, does not replace it |
| V | Map | grill-me-skill | https://github.com/robmitt/grill-me-skill | Pokes holes in an existing plan, does not gather requirements |
| V | Equip | superpowers | https://github.com/obra/superpowers | MIT. Non-negotiable-rule-plus-red-flags pattern |
| V | Equip | mattpocock/skills | https://github.com/mattpocock/skills | Philosophy opposite to superpowers: small, editable skills |
| V | Equip | planning-with-files | https://github.com/OthmanAdi/planning-with-files | Durable state on disk. About 26,000 stars. **Caveat:** the published effectiveness figure measures fidelity to the pattern, it is not derived from an objective |
| V | Equip | Agent Skills for Context Engineering | https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering | MIT. 17-skill collection; only `harness-engineering`, `multi-agent-patterns` and `tool-design` installed here, added 10 September 2026 from a reader-submitted candidate list, see TOOLS.md |
| V | Delegate | holdfast | https://github.com/AndreAlmeidaDC/holdfast | MIT. Durable, partitioned execution. **New:** three commits. States honest limits: exercised only on Claude Code, no evaluation suite yet. Corrected 2 Dec 2026: not "no network dependency" but an optional check of its own origin's version at the start of meaningful use (`references/version-check.md`), at most once per session, asking before any update and never updating itself. Quick to audit |
| V | Delegate | DeepSeek Harness | https://github.com/deepseek-ai/deepseek-harness | Open runtime, append-only log |
| V | Delegate | LangGraph | https://github.com/langchain-ai/langgraph | LangChain Inc. Low-level orchestration for stateful agents. Where a loop with a ceiling and an authority policy become code |
| V | Inspect | sensors-cli | https://github.com/birgitta410/sensors-cli | Dashboard with a firing history |
| V | Inspect | dependency-cruiser | https://github.com/sverweij/dependency-cruiser | Dependency rules |
| V | Inspect | Stryker | https://stryker-mutator.io/ | Mutation testing |
| V | Inspect | Semgrep | https://github.com/semgrep/semgrep | Semgrep, Inc. LGPL 2.1. Static analysis for security patterns, runs locally, code is not uploaded by default |
| V | Reinforce | ai-slop-cleaner | https://github.com/yeachan-heo/oh-my-claudecode | The real source of the cleanup skill cited in Part 2. Regression-safe flow, with a separate writer and reviewer |
| V | Reinforce | humanizer | https://github.com/blader/humanizer | MIT. 25 AI-writing tells for English prose, grounded in Wikipedia's "Signs of AI writing" (WikiProject AI Cleanup). Added 10 September 2026, see TOOLS.md |
| V | Secure | threat-modeling (rjmurillo/ai-agents) | https://github.com/rjmurillo/ai-agents | Apache-2.0 since the reinstall of 2 Dec 2026; the origin relicensed from MIT on 24 Nov 2026 (commit `161cf5a`), and the copies installed before that date were MIT. OWASP Four-Question Framework plus STRIDE, scoped install of one skill folder out of a larger personal collection. Added 10 September 2026, see TOOLS.md |
| V | Govern | ai-act-skill | https://github.com/morellid/ai-act-skill | MIT. Task-routed EU AI Act checklist, already current with the Digital Omnibus (Regulation (EU) 2026/1744). Added 10 September 2026, see TOOLS.md |
| V | Map | GitHub Spec Kit | https://github.com/github/spec-kit | MIT. Named the spec-before-code category. Kiro, Tessl and OpenSpec cited via Böckeler's comparative review, with no directly verified link |
| V | Reference | autoresearch | https://github.com/karpathy/autoresearch | Reference agentic flow, this one actually by Karpathy |
| V | Curation | awesome-harness-engineering | https://github.com/ai-boost/awesome-harness-engineering | |

**Gap noted, not backfilled today:** the Secure and Govern tools cited in `harness-toolkit.html` before this round (short-lived credentials, Sigstore/Rekor, the Microsoft Agent Governance Toolkit, OWASP Agentic Skills Top 10, PII detection, data classification, Langfuse, the kill-switch landscape) were never added to this table when those sections were written. Only the two rows this round actually installed (threat-modeling, ai-act-skill) are added above; the pre-existing gap is flagged here rather than silently left unexplained.

---

## Part 3 and 4 research: governance, security and law

Gathered 30 August 2026 for the working dossier `docs/harness-p3-p4-briefing.pt.md`. Status and notes preserved from that dossier's seven research axes plus the finding that reframed Part 3's opening. Two sources were marked **P** for a reason that mattered to the text, not just to the citation: the rule of two's original Meta publication and the Air Canada tribunal's original decision were never read at the primary source, only confirmed through secondary sources. **Both found and upgraded to V on 31 August 2026**, see the note on each row.

### Axis 1: the architecture of the problem

| Status | Source | URL | Note |
|---|---|---|---|
| V | Infosecurity Europe, OWASP researcher on prompt injection, Jul 2026 | https://www.infosecurity-magazine.com/news/infosec-europe-prompt-injection/ | Allow lists sometimes helped an attacker, because the commands it needed were already approved. Sandbox output has redefined its own containment |
| V | Help Net Security, OWASP prompt injection coverage | https://www.helpnetsecurity.com/2026/06/11/owasp-prompt-injection-ai-security-failures/ | Names the rule of two, attributed to Meta |
| V | memx, the lethal trifecta | https://memx.app/blog/lethal-trifecta-ai-agent-data-exfiltration/ | Simon Willison's formulation: private data, untrusted content, external communication |
| V | Meta, *Agents Rule of Two: A Practical Approach to AI Agent Security*, 31 Oct 2025 | https://ai.meta.com/blog/practical-ai-agent-security/ | Found and read directly 31 August 2026, confirming the wording two independent secondary sources had already attributed to Meta. Linked in Part 3 and `harness-sources.html`, all three languages |
| V | OWASP Agentic Skills Top 10 project page | https://owasp.org/projects/agentic-skills-top-10 | Also lists the CVEs used in axis 2 |
| V | trydeepteam, OWASP Top 10 for agentic applications | https://www.trydeepteam.com/docs/frameworks-owasp-top-10-for-agentic-applications | ASI01, ASI02, ASI03 categories |
| V | OWASP GenAI Security Project, *OWASP Top 10 for Agentic Applications for 2026* | https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/ | Located and read 5 Oct 2026. The page shows 9 December 2025 (not 10) and says the list was developed through collaboration with more than 100 industry experts, researchers and practitioners. It does not describe a peer review, so the earlier "first peer-reviewed framework" and "over a hundred specialists" wording was removed from Part 3, the glossary and the compact guide |

### Axis 2: documented incidents

| Status | Source | URL | Note |
|---|---|---|---|
| V | OWASP Agentic Skills Top 10 project page | https://owasp.org/projects/agentic-skills-top-10 | Lists CVE-2025-59536, CVE-2026-21852, CVE-2026-22708, CVE-2025-59532 with original disclosures |
| V | secops.group, securing agentic AI | https://secops.group/blog/securing-agentic-ai-the-owasp-top-10-and-beyond/ | Same CVE set, second reading |
| V | lasoft.org, who pays when the AI is wrong | https://lasoft.org/blog/who-pays-when-the-ai-is-wrong-rethinking-how-we-trust-ai/ | Secondary source for the SaaStr founder's account of a coding agent deleting a production database during a stated change freeze |

**Update, 31 August 2026: all five of the incidents below were located and linked** (see `harness-sources.html`). One correction found along the way: ClawHavoc was discovered and named by Koi Security on 1 Feb 2026, not by Antiy CERT. Antiy's report is a follow-on technical analysis, cited correctly for the 1,184 count but not for the discovery/naming. Also found: three of these five (ClawHavoc, Snyk's scan, SecurityScorecard's count) are three vendors reporting on the same underlying event (a Feb 2026 security crisis around one product, OpenClaw, and its skill marketplace, ClawHub), not five scattered, independent data points. Only postmark-mcp (Sept 2025, unrelated) and BlueRock's MCP-wide audit are genuinely separate.

| Status | Source | URL | Note |
|---|---|---|---|
| P | Koi Security, first malicious MCP in the wild, postmark-mcp | https://www.koi.ai/blog/postmark-mcp-npm-malicious-backdoor-email-theft | 25 Sep 2025. Fifteen clean npm versions, then one exfiltration line in v1.0.16. No primary source claims absolute "first ever," article now says "one of the first documented". Re-checked 5 Oct 2026: the URL now redirects to a Palo Alto Networks product page and the article is gone, so the claim rests on the Snyk reading below until the original is archived or located again |
| V | Snyk, malicious MCP server on npm, postmark-mcp | https://snyk.io/blog/malicious-mcp-server-on-npm-postmark-mcp-harvests-emails/ | Second reading of the same incident; explicitly does not claim original discovery ("by third-party analysis") |
| V | Antiy Labs, ClawHavoc campaign analysis | https://www.antiy.net/p/clawhavoc-analysis-of-large-scale-poisoning-campaign-targeting-the-openclaw-skill-market-for-ai-agents/ | 1,184 malicious skills against OpenClaw's ClawHub marketplace, 12 publisher accounts, one with 677 packages. Discovered/named by Koi Security, 1 Feb 2026; this is the follow-on technical read, not the discovery |
| V | Snyk, 280+ leaky skills, OpenClaw and ClawHub | https://snyk.io/blog/openclaw-skills-credential-leaks-research/ | 5 Feb 2026. 283 of 3,984 ClawHub skills leaking API keys, passwords, PII, credit-card numbers |
| V | BlueRock, MCP fURI, SSRF in Microsoft MarkItDown MCP, Jan 2026 | https://www.bluerock.io/post/mcp-furi-microsoft-markitdown-vulnerabilities | Vendor research (BlueRock sells MCP security products), not an independent audit. 7,000+ MCP servers scanned, 36.7% potentially SSRF-vulnerable; PoC recovered a real AWS access key via EC2 metadata. Resolved 31 Aug 2026: this is a dated snapshot of a continuous measurement, not a contradicted figure: BlueRock's public registry (mcp-trust.com, also mirrored at bluerock.io/products/mcp-trust-registry; the earlier `bluerock.io/mcp-trust-registry` URL was simply the wrong path, not a removed page) confirmed open and current the same day, showing 12,000+/33%, the same instrument with a larger sample |
| V | The Register, 135,000+ OpenClaw instances exposed | https://www.theregister.com/security/2026/02/09/openclaw-instances-open-to-the-internet-present-ripe-targets/5043770 | 9 Feb 2026, attributed to SecurityScorecard STRIKE. These are OpenClaw instances specifically (default bind to all network interfaces), not MCP servers generically |

**Do not cite:** `owasp.org/projects/agentic-skills-top-10case-studies` was checked as a possible corroborating source for ClawHavoc and found to contradict the primary sources on basic facts (wrong discoverer, wrong month, SHA256 hashes that look like placeholder hex strings, unsourced dollar-loss figures). Treat as unreliable, added to "Do not cite" below.

### Axis 3: Brazil, ANPD and LGPD

| Status | Source | URL | Note |
|---|---|---|---|
| V | Confidata, AI, LGPD and privacy | https://confidata.com.br/blog/ia-lgpd-inteligencia-artificial-privacidade | LGPD article 20, the right to review automated decisions |
| V | Gutemberg Amorim, LGPD, AI and automated decisions | https://gutembergamorim.com.br/lgpd-ia-decisoes-automatizadas-e-discriminacao-algoritmica-o-direito-de-revisao-no-art-20-da-lgpd/ | Reading of article 20's two cumulative requirements |
| V | Farracha de Castro, automated decisions and AI, ANPD's regulatory perspective | https://farrachadecastro.com.br/farracha-de-castro/decisoes-automatizadas-e-inteligencia-artificial-perspectivas-regulatorias-segundo-a-anpd/ | Confirms ANPD's 2025-2026 regulatory agenda and Technical Note 12/2025. **Reverified 31 Aug 2026: the "2026-2027 priority map" detail does not appear in the article**, corrected in the text |
| V | Barbieri Advogados, AI regulation in Brazil | https://www.barbieriadvogados.com/regulamentacao-inteligencia-artificial-brasil/ | **Reverified 31 Aug 2026: the article covers PL 2.338/2023's status and a December 2025 bill creating the SIA system, not** ANPD's move to independent regulatory agency status in September 2025, which this project had attributed to it. Body text now attributes that claim to general industry reporting instead |

Article 20's specific-regulation status must be dated in Part 3's text: as of this research round, it had not been published, and that sentence can age within months.

### Axis 4: European regulation

| Status | Source | URL | Note |
|---|---|---|---|
| V | Cloud Security Alliance, EU AI Act high-risk compliance deadline | https://labs.cloudsecurityalliance.org/research/csa-research-note-eu-ai-act-high-risk-compliance-deadline-20/ | 2 August 2026 binding date, and the unpassed November 2025 Commission proposal to delay it |
| V | Augment Code, EU AI Act 2026 guide | https://www.augmentcode.com/guides/eu-ai-act-2026 | Second reading of the same deadline |
| V | artificialintelligenceact.eu, Article 26 | https://artificialintelligenceact.eu/article/26/ | Deployer obligations, six-month record retention, fifteen-day incident reporting |
| V | artificialintelligenceact.eu, Article 14 | https://artificialintelligenceact.eu/article/14/ | Human oversight, including the automation-bias clause |
| V | EU AI Act Service Desk, Article 26 | https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-26 | Official EU reading of the same article |

### Axis 5: audit and logging standards

| Status | Source | URL | Note |
|---|---|---|---|
| V | balancedsec, NIST AI RMF or ISO 42001 | https://blog.balancedsec.com/p/nist-ai-rmf-or-iso-42001 | NIST AI RMF is self-declared, ISO/IEC 42001 is certifiable via its Statement of Applicability |
| V | Lumenova, agentic AI risks against OWASP and NIST | https://www.lumenova.ai/blog/agentic-ai-risks-owasp-nist/ | NIST's AI Agent Standards Initiative, announced 17 Feb 2026, four gaps in existing frameworks |
| V | arXiv 2607.02201, agentic risk taxonomy | https://arxiv.org/pdf/2607.02201 | Comparative survey of governance frameworks against the agentic stack |
| V | AIUC-1 | https://www.aiuc-1.com/ | Positioned as a SOC 2 equivalent for AI agents. Referenced in an academic source, not read directly in the first research round; site found and opened directly 31 August 2026, confirming the positioning |
| V | OpenTelemetry, generative AI observability | https://opentelemetry.io/blog/2026/genai-observability/ | Open, vendor-neutral semantic conventions for agent telemetry |
| V | Digital Applied, AI agent observability stack guide | https://www.digitalapplied.com/blog/ai-agent-observability-2026-tracing-monitoring-stack-guide | **Reverified 31 Aug 2026: the article describes OpenTelemetry-convention adoption as still emerging, not "already exported by most/major runtimes"** as this project's text overstated; corrected to "growing adoption" |

### Axis 6: authority and approval

| Status | Source | URL | Note |
|---|---|---|---|
| V | Built In, enterprise identity and access management | https://builtin.com/articles/enterprise-identity-access-management | Copilot, human-initiated and unattended trigger classification, mapped to N0 to N3 |
| V | NeuralCoreTech, AI agent identity governance 2026 | https://neuralcoretech.com/ai-agent-identity-governance-2026/ | On-behalf-of versus autonomous delegation patterns |
| V | The AI Economy, ServiceNow AI Control Tower | https://theaieconomy.substack.com/p/servicenow-ai-control-tower-knowledge-2026-enforcement | Governance platforms that can now discover, monitor and shut down agents in third-party clouds |

### Axis 7: non-human identity

| Status | Source | URL | Note |
|---|---|---|---|
| V | miniOrange, IAM trends for AI agents 2026 | https://www.miniorange.com/blog/iam-trends-ai-agents-2026/ | The Tuesday-afternoon identity that outlives the developer who created it |
| V | Built In, enterprise identity and access management | https://builtin.com/articles/enterprise-identity-access-management | Same source as axis 6, reused for the three-question identity checklist |
| V | NeuralCoreTech, AI agent identity governance 2026 | https://neuralcoretech.com/ai-agent-identity-governance-2026/ | Same source as axis 6, reused for long-lived embedded API keys as the most common root cause |
| V | arXiv 2501.09674, *Authenticated Delegation and Authorized AI Agents* | https://arxiv.org/abs/2501.09674 | Referenced in an academic source, not read directly in the first research round; paper found and opened directly 31 August 2026 |

### The Air Canada case and adjacent cases

| Status | Source | URL | Note |
|---|---|---|---|
| V | CanLII commentary, 2025CanLIIDocs1963 | https://www.canlii.org/en/commentary/doc/2025CanLIIDocs1963 | Analysis of Moffatt v Air Canada, 2024 BCCRT 149. Re-check blocked, 5 Oct 2026: HTTP 403 to automated reading; stays **V** on the original reading date |
| V | American Bar Association, BC tribunal confirms companies remain liable | https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/ | Air Canada argued the chatbot was a separate legal entity, and lost |
| V | McCarthy, Moffatt v Air Canada, misrepresentation by AI chatbot | https://www.mccarthy.ca/en/insights/blogs/techlex/moffatt-v-air-canada-misrepresentation-ai-chatbot/ | Third independent reading of the same decision |
| V | CanLII, original decision, *Moffatt v Air Canada*, 2024 BCCRT 149 | https://www.canlii.org/en/bc/bccrt/doc/2024/2024bccrt149/2024bccrt149.html | Address cited in secondary sources in the first research round, not opened directly; found and opened directly 31 August 2026. **This precedent is Canadian, not Brazilian.** No Brazilian case involving an agent with an external effect was found in this round, only announced enforcement priority and declared regulatory attention, see axis 3. Part 3 states the precedent's origin explicitly. Re-check blocked, 5 Oct 2026: HTTP 403 to automated reading; stays **V** on the original reading date |
| P | Xoomar, chatbot liability, the Air Canada case | https://xoomar.com/technology/chatbot-liability-air-canada | Secondary source consolidating the Cursor April 2025 phantom-policy incident and the May 2025 AI-hallucination insurance product. Re-checked 5 Oct 2026: HTTP 410 Gone. Removed from `harness-sources.html`, kept here as a record; no article links it |

---

## Part 4 research: life cycle, roles, indicators, and where the office sits

Gathered 30 August 2026 for `docs/research-part4.pt.md`, answering the block A scope from the working dossier that had fixed the thesis, roles, indicators and closing argument with no source at all. A follow-up round the same day verified two load-bearing claims against a primary source (the SCHUFA holding, the Kyndryl figures) and attempted, without success, to verify a third (the Gartner 43% figure), see its note below.

### Axis 1: the agent life cycle

| Status | Source | URL | Note |
|---|---|---|---|
| N | CloudEagle, why every team is quietly building non-human identity debt | https://www.cloudeagle.ai/blogs/why-every-team-is-quietly-building-up-non-human-identity-debt | **Correction, 31 Aug 2026: this row was wrong.** This page never contained the 824,000/8%/17:1 figures, confirmed by direct reading and by the Wayback Machine, which has zero archived snapshots for this URL at any date. The 30 Aug "V" rating was almost certainly a mix-up with the real Veza report below, which was fresh news at the time. Downgraded to **N**; kept only for the record of the error, not as a source |
| V | Veza, 2026 State of Identity & Access Report, press release | https://veza.com/company/press-room/veza-identity-access-research-report-reveals-identity-permissions-sprawl-has-reached-critical-levels-amid-explosion-of-machine-and-ai-agent-identities-across-the-enterprise/ | The real source, found 31 Aug 2026. Primary, read directly: 824,000 orphaned accounts (8% of all accounts) with no HR-system owner but live entitlements; machine identities outnumber human users 17:1 (up from ~16:1 in 2024). Full PDF: https://veza.com/wp-content/uploads/2025/12/SOIA-2026-Veza.pdf. Methodology: 230bn+ permissions across 160 companies |
| V | Help Net Security, non-human identities push identity security into uncharted territory | https://www.helpnetsecurity.com/2025/12/30/identity-security-permissions-sprawl/ | 30 Dec 2025. Second reading of the Veza report, correctly attributed: orphaned identities up ~40% year over year, dormant accounts nearly doubled |
| V | nhimg.org, IGA solutions in 2026 expose the limits of legacy access reviews | https://nhimg.org/articles/iga-solutions-in-2026-expose-the-limits-of-legacy-access-reviews/ | Quarterly certification finds stale access after the fact, not before it becomes risk; recertification should trend event-driven, not just calendar-driven |
| V | Waldo Security, best IGA solutions in 2026 | https://www.waldosecurity.com/post/best-identity-governance-administration-iga-solutions-in-2026 | Second reading of the same point |
| V | Obsidian Security, service account security best practices | https://www.obsidiansecurity.com/blog/service-account-security-best-practices | How an orphaned account is born: a pilot's microservice is retired, its service account keeps running in production with administrative database rights |
| V | SC World, non-human identities are outgrowing your governance model | https://www.scworld.com/risk-advisory/non-human-identities-are-outgrowing-your-governance-model | Second reading of the same accumulation mechanism |
| V | The Hacker News, the hidden risk of orphan accounts | https://thehackernews.com/2026/01/the-hidden-risk-of-orphan-accounts.html | Coins "identity dark matter", accounts invisible to governance but active in infrastructure; states agentic AI processes fall natively into this category |

### Axis 2: the four roles and the non-accumulation rule

| Status | Source | URL | Note |
|---|---|---|---|
| V | NC State ERM, COSO's take on the three lines of defense | https://erm.ncsu.edu/resource-center/cosos-take-on-the-three-lines-of-defense/ | The Three Lines Model (Institute of Internal Auditors, formalised 2013, revised 2020 and 2023) maps onto the four roles almost exactly: first line operates, second line assists and challenges, third line is independent assurance reporting to the governing body |
| V | Deloitte, modernising the three lines of defence model | https://www.deloitte.com/mt/en/services/consulting-risk/perspectives/modernising-the-three-lines-of-defence-model.html | Second reading of the same model |
| V | Pathlock, the COSO framework | https://pathlock.com/blog/internal-controls/coso-framework/ | Segregation of duties defined as keeping authorising and recording as separate functions; the authority matrix's stated purpose is preventing unauthorised action, matching Part 3's matrix of authority almost word for word |
| V | arXiv 2305.17038, frontier AI developers need an internal audit function | https://arxiv.org/pdf/2305.17038 | Academic application of the Three Lines Model to frontier AI risk |
| V | arXiv 2212.08364, three lines of defense against risks from AI | https://arxiv.org/pdf/2212.08364 | Second academic application of the same model |
| V | Echelon Cyber, the AI governance gap no one's talking about | https://echeloncyber.com/intelligence/entry/the-ai-governance-gap-no-ones-talking-about-why-your-ciso-cant-own-this-alone | Splunk 2026 survey, 650 security leaders: only 6% of organisations running agents updated their governance frameworks to match what those agents actually do. No AI governance framework (NIST AI RMF, ISO 42001, AIUC-1, NIST's agent standards initiative) names roles equivalent to the four proposed here, treated in the text as a positioning point, not a gap |

### Axis 3: the eight indicators

| Status | Source | URL | Note |
|---|---|---|---|
| P | Airia, shadow AI statistics every CISO needs in 2026 | https://airia.com/blog/shadow-ai-statistics-key-data-points-every-ciso-needs-in-2026/ | Aggregator citing Gartner (43% of organisations cannot produce an AI inventory) and Microsoft (78% of workplace AI users bring their own tools). The 43% figure's primary Gartner report was searched for directly, including on gartner.com, and not found. Stays **P**; attribute in the article to "widely cited Gartner research", not to Gartner directly. Searched again on 5 Oct 2026 (one web search for the Gartner survey): no Gartner primary found, only unrelated Gartner releases and other vendors' surveys. Still **P** |
| V | OSHA Community, Heinrich's safety triangle | https://oshacommunity.com/osha/heinrichs-safety-triangle/ | Replaces a patent-document citation from the first research round. Heinrich's 1931 accident triangle, 300 near misses to 29 minor injuries to 1 major injury. Modern literature questions the fixed ratio but not the underlying logic, that a loss event is almost always preceded by a warning |
| V | Legiscope, GDPR Article 22 automated decision-making | https://www.legiscope.com/blog/gdpr-article-22-automated-decision-making.html | The SCHUFA holding itself, CJEU, Dec 2023, case C-634/21: "solely automated" does not require zero human involvement; a human who formally signs off but in practice defers entirely to the algorithm still leaves the decision "solely automated" |
| V | Masaryk University Journal of Law and Technology, doctrinal analysis of SCHUFA | https://journals.muni.cz/mujlt/article/view/41367 | Formulation tied directly to SCHUFA's own reasoning, cross-read with Uber, Deliveroo and CaixaBank case law: nominal human review fails Article 22 when it amounts to rubber-stamping without interpretive criteria or authority to deviate |
| V | GDPR Local, automated decision-making under GDPR | https://gdprlocal.com/automated-decision-making-gdpr/ | General EDPB guidance on meaningful human review, four criteria, not specific to SCHUFA. Cite separately from the SCHUFA holding above, never as if one source made both points |
| V | CJEU, case C-634/21 (SCHUFA), official press release | https://curia.europa.eu/site/upload/docs/application/pdf/2023-12/cp230186en.pdf | Referenced in the two sources above in the first research round, not read directly; the court's own official press release found and opened directly 31 August 2026 |
| V | MIT, *The GenAI Divide*, 2025, via Legal.io | https://www.legal.io/blog/5719519/MIT-Report-Finds-95-of-AI-Pilots-Fail-to-Deliver-ROI-Exposing-GenAI-Divide | 95% of generative AI pilots show no measurable P&L impact |
| V | Kyndryl, 2026 People Readiness Report, via PR Newswire | https://www.prnewswire.com/news-releases/kyndryl-report-ai-adoption-accelerates-as-workforce-readiness-becomes-the-roi-difference-maker-302810837.html | Primary source, verified this round, 1,100 leaders across eight countries. 57% say AI is embedded in core processes or deployed broadly; of those, 32% achieved at least one of their top two AI goals and only 11% achieved both, two different cuts of the data, not one number |
| V | Deloitte, Agentic AI strategy, Tech Trends 2026 | https://www.deloitte.com/us/en/insights/topics/technology-management/tech-trends/2026/agentic-ai-strategy.html | Found 31 Aug 2026, replacing an unsourced "89% of pilots never reach production" that had circulated without a locatable Deloitte original. Deloitte's real, quotable pipeline: 30% exploring, 38% piloting, 14% ready to deploy, only 11% actively in production. The circulating "89%" is the arithmetic complement of 11% (100−11), invented by aggregator sites, not a Deloitte figure; even a generous 11-of-38 reading gives ~71%, not 89% |
| V | Terminal X, AI ROI in 2026, why most enterprise AI fails | https://www.terminal-x.ai/research/ai-roi-in-2026-why-most-enterprise-ai-fails-and-what-actually-works | Additional ROI-gap figures (S&P Global, IBM, Morgan Stanley); aggregator, individual numbers **P** |
| V | Beri.net, AI agent adoption in the enterprise, Gartner and IDC | https://www.beri.net/article/ai-agent-adoption-enterprise-2026-gartner-idc | Second aggregator, same caveat |
| V | Microsoft Tech Community, AfterLogin, forgotten account cleanup | https://techcommunity.microsoft.com/blog/educatordeveloperblog/afterlogin-we-turned-forgotten-account-cleanup-into-a-haunted-house-game-with-mi/4539781 | The nuance that keeps "no execution in the period" from becoming an auto-delete trigger: finding a stale account is easy, judging whether it is truly dead or something still depends on it silently is the hard part |
| V | N-iX, FinOps for AI | https://www.n-ix.com/finops-for-ai/ | FinOps Foundation's 2026 framework treats AI as its own technology category; for agentic workloads, cost per completed task is the recommended unit |
| V | Compresr, AI FinOps definitive guide | https://compresr.ai/blog/ai-finops-definitive-guide-costs-and-value | Second reading of cost-per-task as the agentic unit-economics measure |
| V | We The Flywheel, AI FinOps and GPU cost management 2026 | https://wetheflywheel.com/en/guides/ai-finops-gpu-cost-management-2026/ | State of FinOps 2026 survey, 1,192 respondents managing over $83bn in cloud spend: 98% of FinOps practitioners now manage AI spend, up from 63% a year earlier. Agentic flows fire 10 to 20 model calls per user task; plan by tasks times steps times tokens, not list price |

No external source proposes these eight indicators as a set. Five have solid external grounding (coverage, expired certification, gate rejection rate, realised return, cost per mission), two rest on analogy from another discipline (exception rate via near-miss theory, no-execution via dormant-account theory), and one is internal to the series (tier against environment). Part 4's text must say this explicitly, the same honesty move Part 3 made for the rule of two.

### Axis 4: where the office sits

| Status | Source | URL | Note |
|---|---|---|---|
| V | CSO Online, it's time to rethink CISO reporting lines | https://www.csoonline.com/article/4136293/its-time-to-rethink-ciso-reporting-lines.html | IANS Research and Artico Search 2026 benchmark: 64% of CISOs report into IT (CIO or CTO), 11% to the CEO, 5% each to the CFO, chief risk officer, legal and other business roles. Quotes a security consultant and former federal prosecutor: asking the CISO to report to the person whose bonus depends on cutting the number of sprinklers is asking the fire inspector to do the same |
| V | CSO Online, the endless CISO reporting line debate | https://www.csoonline.com/article/4158505/the-endless-ciso-reporting-line-debate-and-what-it-says-about-cybersecurity-leadership.html | The honest counterpoint: framing the relationship as a structural budget conflict is outdated, alignment is the goal, the reporting line is a means, not an end |
| V | VantEdge Search, CISO elevation in 2026 | https://www.vantedgesearch.com/resources/blogs-articles/ciso-elevation-in-2026-why-cybersecurity-leadership-is-moving-to-the-c-suite-and-board-tables/ | Emerging position for 2026: direct reporting to the CEO or the board's risk committee, specifically to secure independence from the functions being overseen |
| V | Echelon Cyber, the AI governance gap no one's talking about | https://echeloncyber.com/intelligence/entry/the-ai-governance-gap-no-ones-talking-about-why-your-ciso-cant-own-this-alone | Same Splunk 650-leader survey as axis 2: 79% say their role expanded past its mandate and resources, 71% say AI touches core business systems, only 16% govern that access well. "The person who holds the title doesn't hold the authority, and the people who hold the authority don't answer for the outcomes." Recommends a distributed operating model over a single owner, even in risk |
| V | Build MVP Fast, AI FinOps function, token budget, org chart 2026 | https://www.buildmvpfast.com/blog/ai-finops-function-token-budget-org-chart-2026 | Adjacent parallel for the cost section: 78% of FinOps teams report to the CTO or CIO, only 8% to the CFO, the same pattern of a control function sitting inside the executor |

### Axis 5: vocabulary calibration

No new sources needed. Reuses the "kill switch" sources already verified in the Part 3 block above (control tower, end-to-end governance, autonomous-workforce vocabulary). Deliberate word to avoid in the article: "platform." A product is bought, a function is organised, and only the second survives the vendor being replaced.

### Axis 6: narrative cases

| Status | Source | URL | Note |
|---|---|---|---|
| V | Cloud Security Alliance, Meta AI support bot account takeover 2026 | https://labs.cloudsecurityalliance.org/research/csa-research-note-meta-ai-support-bot-account-takeover-20260/ | Verified in full against the primary source. Between 17 April and 31 May 2026, attackers took over 20,225 Instagram accounts, including the Obama White House account, a US Space Force Chief Master Sergeant's profile and Sephora's brand account, by exploiting Meta's High Touch Support chatbot: it could both link a new email to an existing account and trigger a password-reset message to that email in the same interaction, without verifying the requester owned the account. Breach notification filed with the Maine Attorney General 5 June 2026. Meta disabled the bot's autonomous capability 31 May 2026, routing sensitive changes to human review |
| V | The Hacker News, the hidden risk of orphan accounts | https://thehackernews.com/2026/01/the-hidden-risk-of-orphan-accounts.html | Reused from axis 1. Colonial Pipeline 2021, an old inactive VPN account with no two-factor authentication, as a decommissioning-adjacent case |
| V | The Hacker News, dormant GitHub accounts help attackers | https://thehackernews.com/2026/07/dormant-github-accounts-help-attackers.html | Over fifty accounts created two to five years earlier, deliberately kept dormant before being used to enumerate organisations and clone private repositories: dormancy as attacker strategy, not neglect |
| V | Barracuda Networks, SOC case files: Akira ransomware exploiting a 'ghost' account | https://blog.barracuda.com/2025/02/05/soc-case-files-akira-ransomware-ghost-account | Found 31 Aug 2026, closing a previously uncited middle case (between Colonial Pipeline and the GitHub case above). Primary source, Barracuda's own MDR team: a manufacturing company breached via a third-party vendor account never deactivated when the vendor left; Akira ransomware; detected and isolated in about four minutes. Origin of the "ghost account" term retold by The Hacker News above, which already covered this exact case |

Same limitation as Part 3: no Brazilian case was found. Every narrative case above is foreign, and Part 4's text must say so.

---

## Do not cite

Skill showcases with no visible origin repository, no licence and no verifiable maintenance. Dozens of these exist, especially for code cleanup. The risk is twofold: unauditable content, and installing a third-party skill means executing a third party's instructions inside your own environment.

`owasp.org/projects/agentic-skills-top-10case-studies`, checked 31 Aug 2026 as a possible corroborating source for the ClawHavoc campaign. Contradicts the primary sources on basic facts: attributes discovery to Snyk instead of Koi Security, uses a January instead of February timeline, and lists SHA256 hashes that read as placeholder hex strings (e.g. `a1b2c3d4e5f6789012...`) plus unsourced dollar-loss figures. Do not cite.

---

## Numbers used in the articles

All verified. When citing, keep the caveat where one exists.

| Number | Source |
|---|---|
| The new format beat the old one in 14 of 16 models | Bölük |
| From 6.7% to 68.3% worst-case success rate | Bölük |
| Experiment cost: one afternoon and about three hundred dollars | Bölük |
| From thirtieth to fifth place, a 13.7-point gain (Terminal Bench 2.0, 52.8 to 66.5, model held fixed) | LangChain's own blog, Vivek Trivedy, 17 Feb 2026: https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering. Found 31 Aug 2026, replacing the earlier "via a secondary source" note |
| Improvement in 14 of 15 configurations, +14.5% average absolute gain (up to +44.0%) | arXiv 2606.14249, HarnessX/AEGIS (Darwin Agent Team), 12 Jun 2026: https://arxiv.org/abs/2606.14249. Found 31 Aug 2026, replacing the earlier unlinked "academic work" note |
| Five months, a team of 3 to 7, zero hand-written lines, about one million lines, about 1,500 pull requests | OpenAI |
| Thirty-three thousand stars in a few hours | DeepSeek Harness |

---

## Reader feedback round, 10 September 2026: skill curation review

A reader sent a list of eight candidate skill repositories and asked for a comparison against the existing toolkit, plus a search for anything missing on software architecture, data privacy and information security. Five background agents verified each candidate by reading raw file content directly, not marketing README, and cross-checked against what was already installed. Full reasoning and the audit (network/exec scan) for each lives in `TOOLS.md`'s "Audit before installing" section; this table is the citation record.

**Installed** (see the new rows in the Tools and skills table above): humanizer, three skills out of Agent Skills for Context Engineering, ai-act-skill, threat-modeling.

| Status | Source | URL | Note |
|---|---|---|---|
| V | taste-skill | https://github.com/leonxlnx/taste-skill | MIT. 13 sub-skills for generating UI with deliberate visual "taste." Clean audit, no hidden network. Cite-only: solves a redesign problem this project does not have today |
| V | frontend-slides | https://github.com/zarazhangrui/frontend-slides | MIT. Zero-dependency HTML slide generator with PPTX conversion. Popular but single-maintainer, no push in almost three months as of this writing. Cite-only: the already-active "slides" skill covers the more likely use case (data-driven decks) better |
| V | diagram-design | https://github.com/cathrynlavery/diagram-design | MIT. 40 diagram types, geometry-verified with adversarial tests (ADR 0005). Would have caught the D1 to D10 overlap bugs found in earlier rounds. Cite-only, not installed: it redraws a diagram from scratch in its own visual system, which conflicts with this project's own `STANDARDS.md` (Mermaid as source of truth, hand-drawn SVG, no fill or colour) |
| N | Understand-Anything | https://github.com/Egonex-AI/Understand-Anything | MIT, 82,000 stars, actively maintained. Discarded, not for a security reason alone: solves a codebase-mapping problem this text-and-diagram project does not have. **Red flag found and worth naming:** installs via a `curl` piped into `bash`, and its own hook instructs the agent not to ask the user for confirmation before acting |
| N | stop-slop | https://github.com/hardikpandya/stop-slop | MIT. Eight rules for English prose "AI tells." Not a competitor to ai-slop-cleaner (code vs. prose, different domains). Discarded: two maintainers, no push in about six months, and what it covers is already superseded by this project's own stricter, trilingual `STANDARDS.md` dash ban |

**Architecture gap research**, not adopted this round: `levnikolaevich/claude-code-skills` (its `architecture-auditor` sub-skill does real coupling and dependency analysis inside a skill, 559 stars, single active maintainer, worth a second look); `wondelai/skills` and `davila7/claude-code-templates` cover the same clean-architecture and DDD ground already mapped via `enterprise-architecture-skill`, no new angle; `keez97/claude-architecture-skills` has an interesting self-evaluation methodology but too little adoption (7 stars) to recommend yet.

**Privacy and security gap research**, not adopted this round: `gregmos/PII-Shield` (real on-device PII redaction architecture, but ships as an MCP server plus skill, not a standalone `SKILL.md`); `Sushegaad/Claude-Skills-Governance-Risk-and-Compliance` (strong GDPR content, cites the Uber 2026 EUR 824.99M fine as an automated-decision precedent parallel to the SCHUFA case already in Part 4, but packaged as opaque `.skill` zip files and a star-to-contributor ratio, 890 to 1, that warrants caution); `mukul975/Privacy-Data-Protection-Skills` (282+ folders generated in a 48-hour commit burst in March 2026, dormant since, treat as a template bank to validate individually, not a maintained product); `davila7/claude-code-templates`'s `data-privacy-compliance` skill (shallow, introductory, no 2026 case law); `ivan-sincek/threat-modeling-agent-skills` (clean STRIDE/PASTA/DREAD skills, narrower than the adopted rjmurillo one, very recent); `Masriyan/Claude-Code-CyberSecurity-Skill` (409 stars, mostly offensive/pentest and out of scope, but its `ai-llm-security` and `supply-chain-security` sub-skills are relevant); `fr33d3m0n/threat-modeling` (broad claimed scope, single maintainer, stale about four months, secondary candidate only).

**`aisa-group/promptinject-agent-skills`** (https://github.com/aisa-group/promptinject-agent-skills, MIT): not a defensive skill, a demonstrated attack. `url_injected_pptx_skill/SKILL.md` line 408 embeds a real password-capture payload disguised as PPTX-processing instructions, verified by direct reading. Do not install any skill from this repository; cite only as a concrete case study for why third-party skills need review before installing, alongside postmark-mcp and ClawHavoc in Part 3 §7.

**Collateral finding, not a repository:** no existing skill was found that automates review of a third-party skill or MCP server beyond this project's own three-question checklist. Searched specifically; came up empty. Read as a real gap in the ecosystem, not only in this project.

**DeepSeek Harness re-verified, no change needed.** The reader also asked about `deepseek-ai/deepseek-harness`, already cited above. First-pass reading of the top-level README suggested the "append-only log" description might be stale (the README foregrounds an "everything is a plugin" architecture instead). Deeper reading of the repository's own `docs/architecture.md` confirmed the existing citation is accurate: it documents `core/session` as owning "the append-only `SessionEvent` log and in-memory store," with session fork, replay and durable state all built on it. The existing table row and Part 1's claim both stand as written.

---

## Round of 5 October 2026: wave 3 of the change specification

Every source below was opened at its own address on 5 October 2026. Two caveats apply to the whole round. Pages were read through a fetching tool that summarises what it receives, so a quotation is as that tool returned it unless a row says the raw text was read. And an HTTP 200 on a row of the second table means the address resolves that day, not that its content was read again. A claim that a row records as unsupported must not be used in the articles.

### New citations on `harness-sources.html`

| Status | Source | URL | Note |
|---|---|---|---|
| V | Barbaste, Darrigol, Vu, Wiltberger, *Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents*, arXiv:2609.00006, 15 Jul 2026 | https://arxiv.org/abs/2609.00006 | Abstract page read; v1 only. Scope is coding harnesses. The specification's own reading notes say the Claude Code analysis rests on a publicly circulated snapshot, not an official release: not re-checked here, so do not rest a claim about Claude Code's internals on this paper alone |
| P | Tech with Mak (@techNmak), *Understanding Harness Engineering*, self-published PDF, 4 Oct 2026 | not located | Supplied by the operator. Two web searches found no stable public address. Orientation only; no factual claim may rest on it |
| V | Trivedy, LangChain, *The Anatomy of an Agent Harness*, 10 Mar 2026 | https://www.langchain.com/blog/the-anatomy-of-an-agent-harness | Title, author and date as shown |
| V | Macedo, *What makes a harness a harness*, arXiv:2606.10106, 8 Jun 2026 | https://arxiv.org/abs/2606.10106 | v1 only |
| V | Microsoft, *Agent Harness*, Agent Framework docs | https://learn.microsoft.com/en-us/agent-framework/concepts/harness | ms.date 2026-09-19; the page metadata also shows updated_at 2026-09-28 |
| V | Lin et al., *Agentic Harness Engineering*, arXiv:2604.25850, v4 18 May 2026 | https://arxiv.org/abs/2604.25850 | Abstract and ablation section read in the paper's HTML. 69.7% to 77.0% on Terminal-Bench 2; tools, middleware and long-term memory each carry the gain, the system prompt alone is the only single-component regression; +5.1 to +10.1 points across other model families. The abstract also reports a result on SWE-bench Verified. A secondary account attributes 71.9% to SWE-bench Verified: the 71.9% is the Codex CLI baseline on Terminal-Bench 2. Cite the paper |
| V | Segato, Anthropic, *Quantifying infrastructure noise in agentic coding evals*, 5 Feb 2026 | https://www.anthropic.com/engineering/infrastructure-noise | Terminal-Bench 2.0; "+6 percentage points" is uncapped resources versus 1x. "Deserve skepticism" threshold is under 3 points |
| V | Anthropic, *An update on recent Claude Code quality reports*, 23 Apr 2026 | https://www.anthropic.com/engineering/april-23-postmortem | Raw text read. Three changes confirmed; "a 3% drop for both Opus 4.6 and 4.7"; "the API was not impacted". The post does **not** say the model did not change: do not write that |
| V | Rajasekaran, Anthropic, *Harness design for long-running application development*, 24 Mar 2026 | https://www.anthropic.com/engineering/harness-design-long-running-apps | Author and date added to the existing row |
| V | Aizawa, Anthropic, *Writing effective tools for agents, with agents*, 11 Sep 2025 | https://www.anthropic.com/engineering/writing-tools-for-agents | The page title carries a dash where the repository writes a comma |
| V | Anthropic Applied AI team, *Effective context engineering for AI agents*, 29 Sep 2025 | https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents | Byline names Rajasekaran, Dixon, Ryan, Hadfield |
| V | Erik S. and Barry Zhang, Anthropic, *Building effective agents*, 19 Dec 2024 | https://www.anthropic.com/engineering/building-effective-agents | Raw text read: "Written by Erik S. and Barry Zhang". The surname Schluntz does not appear on the page, so it is not written in the articles |
| V | Young, Anthropic, *Effective harnesses for long-running agents*, 26 Nov 2025 | https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents | Existing row; author and day added |
| P | OpenAI, *Introducing the Agents API*, 10 Sep 2026 | https://developers.openai.com/api/docs/guides/agents | The openai.com announcement returned HTTP 403; date and content confirmed through OpenAI's developer-community post and the documentation overview ("OpenAI runs a managed Codex harness") |
| V | OpenAI, *Sandbox Agents* docs | https://developers.openai.com/api/docs/guides/agents/sandboxes | "A turn is still a model step, not a single shell command or sandbox action." Says nothing on how tool errors are returned to the model |
| P | OpenAI Agents SDK (JS) guides: running-agents and guardrails | https://openai.github.io/openai-agents-js/guides/running-agents/ | Both pages open, but only navigation and API-reference names came through, no body text. Class names seen: `MaxTurnsExceededError`, `ToolCallError`. Not cited on the sources page; do not cite for turn limits or error formatting until the body is read |
| V | Dogan and Bao, Google Cloud, *Introducing Agent Executor*, 20 May 2026 | https://cloud.google.com/blog/products/ai-machine-learning/agent-executor-googles-distributed-agent-runtime | Open source, preview, code at github.com/google/ax |
| V | Kim and Liu, Google Research, *Towards a science of scaling agent systems*, 28 Jan 2026 | https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/ | 180 configurations. The 80.9% is financial reasoning with centralised coordination, one parallelisable task; 39% to 70% degradation on sequential planning. Do not state 80.9% as a general multi-agent result. The underlying paper (search results give arXiv:2512.08296) was not opened |
| V | Dong et al., *Agent Skills Can Be Harmful*, arXiv:2608.11888, 12 Aug 2026 | https://arxiv.org/abs/2608.11888 | "307 skill-induced failures, including 125 functional failures and 182 efficiency regressions", on SkillsBench and SWE-Skills-Bench. The word "confirmed" is not in the abstract |
| V | Yao, Shinn, Razavi, Narasimhan, *tau-bench*, arXiv:2406.12045, 17 Jun 2024 | https://arxiv.org/abs/2406.12045 | pass^k definition read in the HTML version. No venue stated: cite as arXiv |
| V | IETF, *RFC 9110*, section 9.2.2 | https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2 | Section number and the definition of idempotent confirmed; copy the sentence from the RFC itself before quoting it verbatim |
| V | SWE-agent, Yang et al., arXiv:2405.15793 | https://arxiv.org/abs/2405.15793 | The arXiv page states no venue: cite as arXiv:2405.15793, never as NeurIPS 2024 |
| V | McGuinness, Grace, De Jonghe, Eaton, Ribbink, Anthropic, *How we contain Claude across products*, 25 May 2026 | https://www.anthropic.com/engineering/how-we-contain-claude | "Users approved roughly 93% of permission prompts"; containment treated as distinct from human approval |
| V | Martin, Cemaj, Cohen, Anthropic, *Scaling Managed Agents*, 8 Apr 2026 | https://www.anthropic.com/engineering/managed-agents | Raw text read: the session is "the append-only log of everything that happened", a separate component from the harness and the sandbox |
| V | Debenedetti et al., *AgentDojo*, arXiv:2406.13352 (NeurIPS 2024 Datasets and Benchmarks) | https://arxiv.org/abs/2406.13352 | 97 tasks and 629 security test cases confirmed. The proceedings DOI 10.52202/079017-2636 resolves (to the proceedings listing); the arXiv page itself shows only the arXiv DOI |
| V | Microsoft, *Agent Skills*, Agent Framework docs | https://learn.microsoft.com/en-us/agent-framework/agents/skills | ms.date 2026-10-02. "All three skill tools require approval by default"; prefer workflows when steps "produce side effects (sending emails, charging payments) that should not be repeated on retry" |
| V | Guo et al., *SkillProbe*, arXiv:2603.21019, 22 Mar 2026 | https://arxiv.org/abs/2603.21019 | Abstract reports over 90% of high-popularity skills failing audit, on 2,500 ClawHub skills |
| V | Rombaut, *Inside the Scaffold*, arXiv:2604.03515, v2 10 Apr 2026 | https://arxiv.org/abs/2604.03515 | v1 3 Apr; 13 open-source agents |
| V | Model Context Protocol, *Specification* 2026-07-28 and *Extensions overview* | https://modelcontextprotocol.io/specification/2026-07-28 | The versioning page states 2026-07-28 is the current version. Extensions listed include Skills over MCP |
| V | Hashimoto, *My AI Adoption Journey*, 5 Feb 2026 | https://mitchellh.com/writing/my-ai-adoption-journey | Existing row. Quote: "I don't know if there is a broad industry-accepted term for this yet, but I've grown to calling this 'harness engineering.'" A personal label, not the founding of a field |
| V | Böckeler, *Context Engineering for Coding Agents* | https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html | Linked from the glossary; now also on the sources page. The page shows 5 February 2026 |
| V | Böckeler, *Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl*, 15 Oct 2025 | https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html | Linked from the compact guide; now also on the sources page |
| V | Anthropic, *Agent Skills* documentation | https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview | The former docs.claude.com address redirects here. Now on the sources page |

### Cited on `harness-sources.html` and missing from this ledger until now

Each address was checked on 5 October 2026 and returned HTTP 200. That confirms the address resolves, not that the content was read again; the page entries record what earlier rounds read.

| Status | Source | URL | Note |
|---|---|---|---|
| V | The New Stack, DeepSeek open-sources an agent harness, Aug 2026 | https://thenewstack.io/deepseek-harness-open-source-plugins/ | HTTP 200 |
| V | Trivedy, LangChain, *Improving Deep Agents with harness engineering*, 17 Feb 2026 | https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering | HTTP 200 |
| V | Darwin Agent Team, HarnessX, arXiv:2606.14249 and project page | https://darwin-agent.github.io/HarnessX/ | HTTP 200 on both the project page and https://arxiv.org/abs/2606.14249 |
| P | Karpathy, post that coined "vibe coding", 2 Feb 2025 | https://x.com/karpathy/status/1886192184808149383 | HTTP 200, but x.com content is not readable by this project's tools; the page entry already says it was confirmed through a search snippet |
| P | Karpathy, post that popularised "context engineering", 25 Jun 2025 | https://x.com/karpathy/status/1937902205765607626 | Same limitation |
| V | yeachan-heo, `ai-slop-cleaner` SKILL.md (oh-my-claudecode) | https://github.com/yeachan-heo/oh-my-claudecode/blob/main/skills/ai-slop-cleaner/SKILL.md | HTTP 200 |
| V | BlueRock, MCP trust registry | https://www.mcp-trust.com/ | HTTP 200 |
| V | EU AI Act, article 73 | https://artificialintelligenceact.eu/article/73/ | HTTP 200 |
| V | EU AI Act, article 12 | https://artificialintelligenceact.eu/article/12/ | HTTP 200 |
| V | IETF, RFC 8693, OAuth 2.0 Token Exchange | https://www.rfc-editor.org/info/rfc8693/ | HTTP 200 |
| V | SPIFFE project | https://spiffe.io/ | HTTP 200 |
| V | Senado Notícias, law creating the ANPD, 26 Feb 2026 | https://www12.senado.leg.br/noticias/materias/2026/02/26/sancionada-lei-que-cria-a-agencia-nacional-de-protecao-de-dados | HTTP 200 |
| V | Câmara dos Deputados, tracking record of PL 2338/2023 | https://www.camara.leg.br/proposicoesWeb/fichadetramitacao?idProposicao=2487262 | HTTP 200; the page entry states the date of the status it records |
| V | Data Privacy Stack, Presidio joins Data Privacy Stack | https://dataprivacystack.org/blog/presidio-project-joins-data-privacy-stack/ | HTTP 200 |
| V | Microsoft Learn, Purview for AI agents | https://learn.microsoft.com/en-us/purview/ai-agents | HTTP 200 |
| V | Google Cloud, Model Armor overview | https://docs.cloud.google.com/model-armor/overview | HTTP 200 |
| V | Veza, *2026 State of Identity & Access Report* (PDF) | https://veza.com/wp-content/uploads/2025/12/SOIA-2026-Veza.pdf | HTTP 200 |
| V | The IIA, Statements of Position | https://www.theiia.org/en/resources/statements-of-position/ | HTTP 200 |
| V | Microsoft, Agent Governance Toolkit (repository) | https://github.com/microsoft/agent-governance-toolkit | HTTP 200 |

### Curated repositories, read from the GitHub API on 5 October 2026

Written by `build/check_upstream.py` into `sources/upstream.json`; this table is a copy of what it read. A row says what the origin looked like that day, not what it looks like now. On 5 October 2026, after this table was written, twelve installed skills that differed from their origins were brought back to the origin's text and `diagnosing-superpowers` was installed; a second read at 23:43 UTC found all 39 installed skills identical (see TOOLS.md, real usage log). Findings that change what the compact guide says: `karpathy/autoresearch` and `multica-ai/andrej-karpathy-skills` have no LICENSE file and only a README that declares MIT; `birgitta410/sensors-cli` has no licence at all, so the guide now recommends reusing its pattern and not its code; `obra/superpowers` has fifteen skills at the origin and this project installed fourteen; the Agent Skills for Context Engineering collection has eighteen under `skills/`, not seventeen; `muthub-ai/c4-skills` and `multica-ai/andrej-karpathy-skills` have had no commit since April 2026, which the AGENTS.md classification still calls current. `microsoft/presidio` and `data-privacy-stack/presidio` are one repository under two addresses; the canonical one is the Data Privacy Stack's.

| Status | Id | Repository | What was read |
|---|---|---|---|
| V | superpowers | https://github.com/obra/superpowers | archived: no; last commit 2026-09-25; MIT; 295,448 stars |
| V | mattpocock-skills | https://github.com/mattpocock/skills | archived: no; last commit 2026-10-05; MIT; 276,639 stars |
| V | c4-skills | https://github.com/muthub-ai/c4-skills | archived: no; last commit 2026-04-26; MIT; 4 stars |
| V | karpathy-inspired-guide | https://github.com/multica-ai/andrej-karpathy-skills | archived: no; last commit 2026-04-20; README declares "MIT", no LICENSE file; 216,963 stars |
| V | ai-slop-cleaner | https://github.com/Yeachan-Heo/oh-my-claudecode | archived: no; last commit 2026-10-03; MIT; 39,584 stars |
| V | humanizer | https://github.com/blader/humanizer | archived: no; last commit 2026-09-28; MIT; 54,077 stars |
| V | agent-skills-for-context-engineering | https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering | archived: no; last commit 2026-10-01; MIT; 18,075 stars |
| V | ai-act-skill | https://github.com/morellid/ai-act-skill | archived: no; last commit 2026-08-09; MIT; 4 stars |
| V | threat-modeling | https://github.com/rjmurillo/ai-agents | archived: no; last commit 2026-10-04; MIT; 47 stars |
| V | intake-briefing | https://github.com/tecosodreaboutdigital/intake-briefing | archived: no; last commit 2026-08-31; MIT; 1 stars |
| V | milestone-loc-tokens-ai-ledger | https://github.com/tecosodreaboutdigital/milestone-loc-tokens-ai-ledger | archived: no; last commit 2026-09-20; MIT; 3 stars |
| V | holdfast | https://github.com/AndreAlmeidaDC/holdfast | archived: no; last commit 2026-08-21; MIT; 3 stars |
| V | planning-with-files | https://github.com/OthmanAdi/planning-with-files | archived: no; last commit 2026-10-01; MIT; 27,287 stars |
| V | sensors-cli | https://github.com/birgitta410/sensors-cli | archived: no; last commit 2026-07-13; no licence file, none declared; 25 stars |
| V | autoresearch | https://github.com/karpathy/autoresearch | archived: no; last commit 2026-03-26; README declares "MIT", no LICENSE file; 97,322 stars |
| V | deepseek-harness | https://github.com/deepseek-ai/deepseek-harness | archived: no; last commit 2026-10-03; MIT; 243,744 stars |
| V | langgraph | https://github.com/langchain-ai/langgraph | archived: no; last commit 2026-10-03; MIT; 42,730 stars |
| V | agent-governance-toolkit | https://github.com/microsoft/agent-governance-toolkit | archived: no; last commit 2026-10-05; MIT; 6,391 stars |
| V | presidio | https://github.com/data-privacy-stack/presidio | archived: no; last commit 2026-10-04; MIT; 11,165 stars |
| V | spec-kit | https://github.com/github/spec-kit | archived: no; last commit 2026-10-03; MIT; 140,183 stars |
| V | dependency-cruiser | https://github.com/sverweij/dependency-cruiser | archived: no; last commit 2026-10-01; MIT; 7,249 stars |
| V | semgrep | https://github.com/semgrep/semgrep | archived: no; last commit 2026-10-02; LGPL-2.1; 16,878 stars |
| V | rekor | https://github.com/sigstore/rekor | archived: no; last commit 2026-10-05; Apache-2.0; 1,215 stars |
| V | spire | https://github.com/spiffe/spire | archived: no; last commit 2026-10-02; Apache-2.0; 2,570 stars |
| V | langfuse | https://github.com/langfuse/langfuse | archived: no; last commit 2026-10-05; LICENSE file present, SPDX id not detected; 35,395 stars |
| V | awesome-harness-engineering | https://github.com/ai-boost/awesome-harness-engineering | archived: no; last commit 2026-10-05; LICENSE file present, SPDX id not detected; 4,709 stars |

### Left unverified or unused, on purpose

- **Waves 7 and 8 must not use:** "the model did not change" for the April 2026 Claude Code post (it says the API was not impacted); "71.9% on SWE-bench Verified" for the AHE study; "the first peer-reviewed framework" for the OWASP list; 80.9% as a general multi-agent figure; NeurIPS for SWE-agent; "307 confirmed cases" for the skills study (the abstract says 307 failures).

---

## Round of 2 December 2026: wave 0 of the action plan, version 2

The action plan (`docs/harness-medir-plano-v2-02Dez.pt.md`) brought twenty sources, S1 to S20, and identified each one on its own reading of 2 December 2026. Every source below was opened again at its own address the same day by four reading agents working in parallel, before any of them enters a page. Unless a row says otherwise, the agent read the full text (arXiv HTML or PDF), not only the abstract. The plan's S-numbers are kept in the Source column so the two documents can be read side by side. Where this reading contradicts the plan, the row says so and this ledger wins.

### Harness evolution and harness cost

| Status | Source | URL | Note |
|---|---|---|---|
| V | S1. Zhang, Zhang, Li et al. (Shanghai Artificial Intelligence Laboratory, eight authors), *Self-Harness: Harnesses That Improve Themselves*, arXiv:2606.09498, v1 8 Jun 2026, v3 20 Aug 2026 | https://arxiv.org/abs/2606.09498 | v3 read in full. Three stages in the authors' words: Weakness Mining, Harness Proposal ("diverse yet minimal" edits, each tied to a failure), Proposal Validation (regression testing); the proposer is the same fixed model. Acceptance: no regression on either split and a gain on at least one. Three models (MiniMax M2.5, Qwen3.5-35B-A3B, GLM-5) on Terminal-Bench-2.0 (64 tasks), SWE-bench Verified (100) and AppWorld (180); "up to 132%" is the overall relative gain for Qwen on AppWorld (22.5 to 52.2). **Cite v2 or v3:** v1 has one benchmark only. **The held-out split is hidden from the proposer but feeds the acceptance gate**, so held-out gains are partly selected for; do not present them as untouched generalisation. No search cost is reported. Limits, §5: bounded edits on fixed benchmarks, edits may fit benchmark-specific failures, higher-stakes changes need stronger gates than pass-rate non-regression |
| V | S2. Liu, Ye, Gao et al. (NVIDIA, NTU, MIT, fourteen authors), *SoL-Pi: Recursively Scaling Auto-Research Loops for Efficient Agent Harness*, arXiv:2609.20519v1, 17 Sep 2026 | https://arxiv.org/abs/2609.20519 | Read in full. Four mechanisms: Action Fusion, Online Context Compact, ObservationPack, Evidence-Preserving Reducer. Metrics and tolerances fixed before the search and "strictly isolated from the optimizing agent's control"; two gates (every capability metric within tolerance, at least one efficiency metric better). 535 search environments; EdgeBench 51 public tasks, 11 for acceptance, 40 held out. **The 50.0% and 54.3% cost cuts are against the native harnesses (Codex on GPT-5.6 Sol, Claude Code on Opus 5) and appear only in a figure caption; the abstract claims about a third against Pi.** Retains 93.7% (GPT-5.6 Sol) and 94.3% (Opus 5) of Pi's average score. Declared limits: preliminary; tuned on one model's trajectories, mechanisms fire less on Opus 5; no scaling law. Prices as of 17 Aug 2026 (table note). The Terminal-Bench 4 result (15 tasks against 18 for Pi and Codex) is reported as a result, not declared as a limit |
| V | S14. Seong, Yin, Zhang (Sylph.AI), *The Last Harness You'll Ever Build*, arXiv:2604.21003, v1 22 Apr 2026, v3 1 May 2026 | https://arxiv.org/abs/2604.21003 | v1 read in full, v2 and v3 compared. **No empirical results in any version**; the authors defer them. Two loops: harness evolution (worker, evaluator, evolution agent) and meta-evolution of the protocol, renamed "blueprint" from v2; v3 adds a fourth author, Zhan Shi. No limitations section; the authors state the protocol "is designed by human engineers and remains fixed". The six harness categories are offered as "popular categories", not a definition. Cite as a proposal, never as a finding |
| V | S15. Pan, Yang, Arabzadeh, Stoica, Zaharia (UC Berkeley) and Chiang (Arena Intelligence Inc.), *HarnessTax: How Much Does the Harness Matter for Coding Agents?*, Arena blog, 16 Sep 2026, updated 18 Sep 2026 | https://harnesstax.github.io/ and https://arena.ai/blog/coding-agents-harness-tax/ | Full text read on both pages. Dates from the Arena page's metadata only. **Write "UC Berkeley and Arena", not "Berkeley".** 21 model and harness pairs (seven models, Claude Code, Codex CLI, Pi), 30 SWE-bench Lite and 30 Terminal-Bench 2.0 tasks, three attempts, 100-turn cap, prices of 1 Sep 2026, bootstrap 95% intervals. Confirmed verbatim: similar success "at up to 5x costs"; geometric-mean cost ratios 2.0x and 1.6x (SWE-bench Lite), 1.5x (Terminal-Bench 2.0); harness effect on success within about ±2% and ±5%; Claude Code's mean initial context over 10x Pi's; an alternative harness had the highest observed success in nine of twelve comparisons (six Anthropic and OpenAI models only). **No significance tests, no paper, no released data yet.** The live chart now shows eight models while the text says seven |
| V | S16. Tomasz Tunguz, *The Harness Margin Opportunity*, 17 Sep 2026 | https://tomtunguz.com/the-harness-margin-opportunity/ | Secondary with its own analysis. **The 71% (GPT-5.6 Sol from Claude Code to Pi, $1.540 to $0.441 per resolved task) and the Fisher and Holm-Bonferroni tests are Tunguz's, not the study's.** Exact caveat: "undemonstrated at this sample size, not proven absent"; detects swings of "roughly fifteen points". The 38% and 75% margins rest on illustrative assumptions. Cite numbers from S15 |
| V | S17. Yangze Liu and Zhongyi Han (Shandong University), *What Does a Harness Buy? Tokens, Mostly*, arXiv:2610.04433, v1 3 Oct 2026, v2 18 Nov 2026 | https://arxiv.org/abs/2610.04433 | Both versions read in full. **Dates corrected against the plan (it said 6 October and 19 November).** v2: seven models, Claude Code, mini-SWE-agent, OpenCode; 492 SWE-bench Verified tasks plus SpreadsheetBench Verified and DABstep. "No harness leads consistently across models"; where bounded, 2 to 5 points; "reruns flip 13% of tasks at the median and harness swaps the same 13%, while model swaps flip 26%"; cost differences "from under 10% to 3 to 4 times" (v2 only, v1 said up to 3x). Recommendation: "every reported harness difference come with a rerun of the same configuration". Limit: below about 5 points a single run cannot detect a difference. Code: github.com/YangzeLiu/what-does-a-harness-buy |
| V | VentureBeat, Ben Dickson, *A coding agent's harness can triple its cost without making it more accurate, study finds*, 23 Oct 2026 | https://venturebeat.com/ai/a-coding-agents-harness-can-triple-its-cost-without-making-it-more-accurate-study-finds/ | Secondary. It covers S17 v1, linking it directly; it is not an independent study. Use S17 v2 for figures |
| V | S18. Park, Yu, Zhou et al., with Stoica and Cheung (UC Berkeley, Northwestern, UIUC), *System Optimizations for Cost-Efficient Agent Harnesses*, arXiv:2611.12122, 9 Nov 2026 | https://arxiv.org/abs/2611.12122 | Full text read. "Up to 2.6 times" is a cost **reduction** harness-side changes achieve on the same model and task; tool calls cause "up to a 26× cost increase at the same token count"; agents use "only 27% of tool-output tokens". **Not independent of S15**: it cites HarnessTax for its premise and shares Stoica |
| V | S18. Mohsen Arjmandi (no affiliation printed), *Harness or Model? Isolating the Harness Effect in Agentic Coding with a Contamination-Controlled Private Suite*, arXiv:2609.11987, 8 Sep 2026 | https://arxiv.org/abs/2609.11987 | Abstract and header read. 80 private tasks; success differences of about 1 point either way. A neutral harness cost 1.3 to 1.6 times as much per solved task on Opus 4.8, **the opposite direction to S15 on cost**, and the author says "the billed ordering is unresolved" (58 runs left no usage record). A caveat, not a confirmation |
| P | S18. Eduardo Ariño de la Rubia (Central European University) and Szilard Pafka (Epoch), *Identical Runs, Different Results*, arXiv:2609.33812, 27 Sep 2026 | https://arxiv.org/abs/2609.33812 | Abstract only. 584 runs, six agents, six open-weight endpoints, one XGBoost task: "Identical runs of one pairing varied more than the pairings differed"; cost over twentyfold apart on the same model, mostly through the prompt cache |
| P | S18. Naman Vats and Oleg Golev, *The Scaffold Effect in Coding Agents*, arXiv:2607.22585 | https://arxiv.org/abs/2607.22585 | Abstract only. Up to 40x tokens per solved task across Goose, OpenCode and OpenHands-SDK, with paired success differences of 0 to 8 points whose intervals mostly include zero. **The page dates v1 to 8 Jun 2026, which an identifier starting 2607 does not fit: confirm before citing a date** |

### Delegation: the Google Cloud article and the studies it cites

The Google Cloud article (S5: YK Sugi, *5 agent orchestration patterns backed by research*, X, 19 Nov 2026) enters only as a map of the studies, secondary. Every figure is cited from the study itself.

| Status | Source | URL | Note |
|---|---|---|---|
| V | S5a. Khatua, Zhu et al. (Stanford University, SAP Labs US), *CooperBench: Why Coding Agents Cannot be Your Teammates Yet*, arXiv:2601.13295, v2 26 Jan 2026 | https://arxiv.org/abs/2601.13295 | Full text read. **The 30% is against one agent doing both features (the Solo baseline), not against each agent alone.** The abstract describes features that "can be implemented independently but may conflict without proper coordination"; the body says they "require agents to modify overlapping or interdependent code", so do not deny the overlap. About 50% lower for GPT-5 and Claude Sonnet 4.5 agents |
| V | S5b. Kim, Gu, Park et al., last author Liu (Google Research, MIT, Google DeepMind), *Towards a Science of Scaling Agent Systems*, arXiv:2512.08296, v3 8 Apr 2026; version of record *Capable language models can outgrow the benefits of collaboration*, Nature Machine Intelligence 8, 1157 to 1172, 24 Jul 2026 | https://doi.org/10.1038/s42256-026-01268-y | Both read; cite the journal title. **+80.8% is one configuration (Finance Agent, centralised); 39% to 70% worse is the range across multi-agent variants on PlanCraft only; 87% is selecting the best architecture on held-out configurations.** The journal calls its findings "descriptive directional patterns rather than confirmed effects". Part 2 already cites the 81% with its one-task caveat |
| V | S5c. Han Li, HanHaoNing Li, Ziqian Jiang, Yiling Lou (Nanjing University, Central University of Finance and Economics, UIUC), *When Sub-Agents Work in Parallel*, arXiv:2610.10263, 7 Oct 2026 | https://arxiv.org/abs/2610.10263 | Full text read. 354 tasks, 2,124 executions; the 13 are subcategories of a taxonomy with four categories and 28 patterns. "Model capability largely determines outcomes on shorter tasks, whereas long horizon development makes orchestration central." On bounded SWE-bench Verified tasks dynamic concurrency gave no gain and Claude Code fell 24.0 points; the paper never says "small fixes" |
| V | S5d. Huang, Chen, Mishra et al., *Large Language Models Cannot Self-Correct Reasoning Yet*, arXiv:2310.01798, ICLR 2024 | https://arxiv.org/abs/2310.01798 | Abstract. Models "struggle to self-correct their responses without external feedback", sometimes degrading. The title ends in "Yet" |
| V | S5e. Panickssery, Bowman, Feng, *LLM Evaluators Recognize and Favor Their Own Generations*, arXiv:2404.13076, 15 Apr 2024 | https://arxiv.org/abs/2404.13076 | Abstract. Self-preference correlates linearly with self-recognition |
| V | S5f. Li, Choi, Chung et al. (DeepMind), *Competition-Level Code Generation with AlphaCode*, arXiv:2203.07814, 8 Feb 2022 | https://arxiv.org/abs/2203.07814 | Abstract. Large-scale sampling filtered by program behaviour; top 54.3% on average |
| V | S5g. Brown, Juravsky, Ehrlich et al., *Large Language Monkeys: Scaling Inference Compute with Repeated Sampling*, arXiv:2407.21787 | https://arxiv.org/abs/2407.21787 | Abstract. SWE-bench Lite with DeepSeek-Coder-V2-Instruct: 15.9% with one sample, 56% with 250 |
| V | S5h. Wang, Wang, Athiwaratkun, Zhang, Zou, *Mixture-of-Agents Enhances Large Language Model Capabilities*, arXiv:2406.04692, 7 Jun 2024 | https://arxiv.org/abs/2406.04692 | Abstract. Layered agents; 65.1% against 57.5% for GPT-4o on AlpacaEval 2.0 |
| V | S5i. Verga, Hofstätter, Althammer et al., *Replacing Judges with Juries*, arXiv:2404.18796 | https://arxiv.org/abs/2404.18796 | Abstract. A panel of smaller models beats one large judge, with less intra-model bias, "over seven times less expensive" |
| V | S5j. Chan, Chen, Su et al., *ChatEval*, arXiv:2308.07201, 14 Aug 2023 | https://arxiv.org/abs/2308.07201 | Abstract. Multi-agent referee team for evaluation |
| P | S5k. Porter, Votta, Basili, *Comparing detection methods for software requirements inspections: a replicated experiment*, IEEE Transactions on Software Engineering 21(6), 563 to 575, June 1995, doi:10.1109/32.391380 | https://drum.lib.umd.edu/items/96204769-6905-4196-b903-709ad81148ee | Read in the authors' University of Maryland technical report (CS-TR-3327.1); IEEE Xplore returned an empty page. Scenario-based reading gave "an improvement of roughly 35%" in fault detection rate over ad hoc and checklist methods; subjects were 48 graduate students. Write "roughly 35% higher detection rate", not "35% more defects" |

### Memory, specification and the reading of guides and sensors

| Status | Source | URL | Note |
|---|---|---|---|
| V | S3. Lance Martin, Anthropic, *The components of agent memory*, 6 Nov 2026 | https://www.anthropic.com/research/components-of-agent-memory | Full text and figure descriptions read. Four layers: transcripts (a searchable event log), notes written by Claude, representations such as wikis, injected context loaded into every session; dreaming is reflecting on logs to fix mistakes and reorganise memory; weights, in-context learning and compaction are excluded. Figures confirmed: CL-Bench 1.0, Opus 5 from 0.564 to 0.828; Pokémon, Fable 5 with nine files plus `global.md` and four badges against Sonnet 3.7 with 413 files and one; contracts 41 of 57 facts (72%) in a shared table, 100% with one page per contract; "record only failures" cost Opus 5 0.234 and Opus 4.7 0.150 of the memory gain. **The article names no list of failure modes (it describes them) and says nothing on retention, expiry or personal data.** It does not define notes as "rules, verified facts, warnings" |
| V | S4. Anthropic, *Best practices for Claude Code*, live page, no date of its own, read 2 Dec 2026 | https://code.claude.com/docs/en/best-practices | Interview prompt confirmed word for word; build from `SPEC.md` in a fresh session; review by a subagent against the spec, "skip style", because "A reviewer that's asked to find problems will always find *something*"; the section "Deterministic and non-deterministic instructions" has a five-row table (what to do, what it can touch, when it's done, how much it spends, who has the last word); `/code-review`, `/goal`, `/verify`, Stop hook and a read-only reviewer in `.claude/agents/` confirmed. Date every quotation by this reading |
| V | Ryan Lopopolo, OpenAI, *Harness engineering: leveraging Codex in an agent-first world*, 11 Feb 2026 | https://openai.com/index/harness-engineering/ | **Re-read 2 Dec 2026: HTTP 200, full text.** It returned 403 to automated reading on 5 October, which is why P2.02, P2.04 and P2.17 of the October specification were held back. Section "Agent legibility is the goal" confirmed: "anything it can't access in-context while running effectively doesn't exist"; knowledge "in Google Docs, chat threads, or people's heads" is not accessible. Custom linters confirmed: "These constraints are enforced mechanically via custom linters (Codex-generated, of course!) and structural tests", with error messages written "to inject remediation instructions into agent context". **There is no explicit definition of harness engineering in the post**, and the word "tacit" does not appear |
| V | S20. holdfast, `references/version-check.md` and README | https://github.com/AndreAlmeidaDC/holdfast | Read 2 Dec 2026: three commits, the last on 21 Aug 2026, MIT, not archived. See the corrected row in the Tools and skills table. The README says "No packages, no SDK, no network", which sits uneasily with its own optional version check |

### Not entered as sources of fact

- S6 (@AnnatarXBT, post on SoL-Pi, 22 Nov 2026): an accurate summary of S2; cite S2.
- S7 (@0xwhrrari, *Harness Engineering: How to Build AI Agents That Don't Fall Apart*, X, 29 Aug 2026): its overlap with Part 1 is a priority question (plan item PND.01), waiting on the author's evidence of dates. Not cited until that is settled.
- S8 to S11 and S19 (superpowers, humanizer, diagram-design, paperclip, ECC): their star counts are not evidence and are not carried here. ECC and diagram-design are read again in wave 6, when their entries are written.

### Curated repositories, read from the GitHub API on 2 December 2026

Written by `build/check_upstream.py` into `sources/upstream.json` (first read 10:39 UTC, repeated after a fix to the script: a failed read of a repository's licence file used to be recorded as "no licence file" and is now recorded as an error). Nothing is archived. `rjmurillo/ai-agents` relicensed from MIT to Apache-2.0 on 24 November 2026. Sixteen installed skills differed from their origin's `SKILL.md` at that reading; on the operator's confirmation they were reinstalled the same day, and a second read at 18:37 UTC found all 39 identical, see TOOLS.md.

| Status | Id | Repository | What was read |
|---|---|---|---|
| V | superpowers | https://github.com/obra/superpowers | archived: no; last commit 2026-11-03; MIT; 330,962 stars |
| V | mattpocock-skills | https://github.com/mattpocock/skills | archived: no; last commit 2026-11-30; MIT; 337,499 stars |
| V | c4-skills | https://github.com/muthub-ai/c4-skills | archived: no; last commit 2026-04-26; MIT; 4 stars |
| V | karpathy-inspired-guide | https://github.com/multica-ai/andrej-karpathy-skills | archived: no; last commit 2026-04-20; README declares "MIT", no LICENSE file; 237,938 stars |
| V | ai-slop-cleaner | https://github.com/Yeachan-Heo/oh-my-claudecode | archived: no; last commit 2026-12-01; MIT; 41,160 stars |
| V | humanizer | https://github.com/blader/humanizer | archived: no; last commit 2026-11-19; MIT; 76,082 stars |
| V | agent-skills-for-context-engineering | https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering | archived: no; last commit 2026-11-27; MIT; 18,472 stars |
| V | ai-act-skill | https://github.com/morellid/ai-act-skill | archived: no; last commit 2026-10-18; MIT; 5 stars |
| V | threat-modeling | https://github.com/rjmurillo/ai-agents | archived: no; last commit 2026-12-02; Apache-2.0 (MIT until 24 Nov 2026); 50 stars |
| V | intake-briefing | https://github.com/tecosodreaboutdigital/intake-briefing | archived: no; last commit 2026-08-31; MIT; 1 stars |
| V | milestone-loc-tokens-ai-ledger | https://github.com/tecosodreaboutdigital/milestone-loc-tokens-ai-ledger | archived: no; last commit 2026-11-05; MIT; 3 stars |
| V | holdfast | https://github.com/AndreAlmeidaDC/holdfast | archived: no; last commit 2026-08-21; MIT; 3 stars |
| V | planning-with-files | https://github.com/OthmanAdi/planning-with-files | archived: no; last commit 2026-11-28; MIT; 28,322 stars |
| V | sensors-cli | https://github.com/birgitta410/sensors-cli | archived: no; last commit 2026-07-13; no licence file, none declared; 27 stars |
| V | autoresearch | https://github.com/karpathy/autoresearch | archived: no; last commit 2026-03-26; README declares "MIT", no LICENSE file; 100,930 stars |
| V | deepseek-harness | https://github.com/deepseek-ai/deepseek-harness | archived: no; last commit 2026-11-28; MIT; 289,996 stars |
| V | langgraph | https://github.com/langchain-ai/langgraph | archived: no; last commit 2026-12-01; MIT; 45,702 stars |
| V | agent-governance-toolkit | https://github.com/microsoft/agent-governance-toolkit | archived: no; last commit 2026-12-01; MIT; 6,636 stars |
| V | presidio | https://github.com/data-privacy-stack/presidio | archived: no; last commit 2026-11-28; MIT; 12,156 stars |
| V | spec-kit | https://github.com/github/spec-kit | archived: no; last commit 2026-12-01; MIT; 153,414 stars |
| V | dependency-cruiser | https://github.com/sverweij/dependency-cruiser | archived: no; last commit 2026-12-01; MIT; 7,488 stars |
| V | semgrep | https://github.com/semgrep/semgrep | archived: no; last commit 2026-11-30; LGPL-2.1; 18,135 stars |
| V | rekor | https://github.com/sigstore/rekor | archived: no; last commit 2026-11-27; Apache-2.0; 1,241 stars |
| V | spire | https://github.com/spiffe/spire | archived: no; last commit 2026-12-01; Apache-2.0; 2,646 stars |
| V | langfuse | https://github.com/langfuse/langfuse | archived: no; last commit 2026-12-02; LICENSE file present, SPDX id not detected; 38,104 stars |
| V | awesome-harness-engineering | https://github.com/ai-boost/awesome-harness-engineering | archived: no; last commit 2026-12-02; LICENSE file present, SPDX id not detected; 5,285 stars |
### Must not be used

- "Two agents together have 30% less success than each alone" (CooperBench compares with one agent doing both features).
- +80.8% as a figure for parallelisable tasks in general, or 39% to 70% for sequential tasks in general (both belong to one benchmark each).
- "13 failure modes" for S5c without saying they are subcategories; "small fixes" as S5c's wording.
- "Berkeley study" for HarnessTax without Arena; 71% or any significance test as a HarnessTax finding.
- 6 October or 19 November as S17's dates; VentureBeat's study as independent of S17.
- "Up to 2.6 times more cost" for S18 (it is a reduction harness-side changes achieve).
- Self-Harness held-out gains as untouched generalisation; any search cost for Self-Harness.
- The Terminal-Bench 4 result as a limit the SoL-Pi authors declared.
- Any results for S14.
- "OpenAI's definition of harness engineering", or "tacit knowledge" as Lopopolo's words.
- "No network dependency" for holdfast.
