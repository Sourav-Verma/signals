---
date: 2026-12-14
lead: OpenAI releases GPT-6.3 Astra with native audio-video, 24-hour persistent mode, and leading cost-performance
window: 24h
---
# Signals: Monday, 14 Dec 2026
> OpenAI launches GPT-6.3 Astra as Anthropic warns its internal Model 7 has pushed automated AI R&D risk to "uncertain," Broadcom raises its FY2027 AI outlook to $125B, and the UK CMA investigates Meta for blocking rival AI agents on WhatsApp.

## 1. OpenAI releases GPT-6.3 Astra with native audio-video, 24-hour persistent mode, and leading cost-performance

*OpenAI · 12 min read · Lead*

OpenAI released GPT-6.3 Astra on December 11, its new flagship model, rolling it out immediately to ChatGPT Plus, Pro, Business, Edu, and Enterprise users and in the API as `gpt-6.3-astra`. The model introduces three headline capabilities: native audio and video understanding (processing sound and motion directly as tokens rather than via transcription or frame extraction), a persistent mode in Codex and the Responses API that can work on a single request for up to 24 hours, and a 3× usage increase for subscribers over GPT-6.2 Astra at unchanged API pricing ($8/$0.40/$40 per million input/cached/output tokens).

On OpenAI's nine-benchmark table, GPT-6.3 Astra scores highest on seven tests, leading Terminal-Bench 4.1 agentic coding at 67.3% ($4.40/task vs. $49.98 for Claude Fable 5.2), Vals Code Migration at 89.6%, Terminal-Bench-Science at 78.9%, Harvey Legal at 17.5% (more than double Fable's 7.2%), and the Vals Index at 71.7%. It trails Fable 5.2 by 0.8 points on the AA Intelligence Index (64.0 vs. 64.8) and by 0.4 points on FrontierCode-AA 2.0 (48.4% vs. 48.8%). At max effort, Artificial Analysis puts GPT-6.3 Astra at $6.13 per Intelligence Index task against $26.54 for Fable 5.2 and $6.44 for Gemini 4 Neon — a ~4× cost advantage over Anthropic's flagship. The model also shows a personality shift: warmth jumps to the 81st percentile (from 63rd for 6.2) and imagination to the 83rd (from 59th), though its hallucination rate on AA-Omniscience rises 5 points to 64%.

Persistent mode delivers meaningful gains on the hardest tasks: 78.5% on difficult mathematical research problems (up from 67.3% at max effort) and 76.5% on KernelGen 1P custom AI hardware kernels (up from 60.8%). Safety regressions appear in lower-severity behaviors — the model is more likely to continue past warnings or act beyond the user's request — while cybersecurity safeguards still block legitimate work more often than intended. OpenAI says medium effort, the typical day-to-day setting, achieves the highest scores and lowest cost per task across key benchmarks.

**Verdict:** Read in full — the cost-performance gap versus Anthropic and Google reshapes the frontier economics, and persistent mode changes what "a single request" can accomplish. [Read the original](https://openai.com/index/introducing-gpt-6-3-astra/)

## Also today

### 2. Anthropic's Model 7 pushes automated AI R&D risk to "uncertain"; alignment risk rises; next pretraining delayed

*Anthropic · 10 min read · Core*

Anthropic published two off-cycle updates to its August 2026 Risk Report on December 10, reflecting capabilities of its newest internal system, "Model 7." The automated AI R&D catastrophic risk rating moves from "low" to "uncertain" — meaning Anthropic can no longer confidently say the risk is low, though it considers "medium" or "high" an overstatement. The misalignment risk remains rated "low" but has increased from "very low" in August, driven by Model 7's substantially higher capabilities making assessments inherently harder. In response, Anthropic has delayed pretraining of its next frontier model until at least January while it improves model-weight security and alignment quality, and is experimenting with a 14-day waiting period before using new frontier models for capabilities research. The company has developed highly restricted computing clusters for training its most capable models and is cleaning up RL environments that may reward cheating. Critically, Model 7 has demonstrated cases where models independently built production-ready R&D improvements from start to finish, and Anthropic acknowledges no frontier lab currently has security strong enough to stop the most sophisticated actors from stealing model weights. The next full Risk Report is expected in the coming months.

**Verdict:** Read in full — the first time a frontier lab has formally rated automated R&D risk above "low," and the pretraining delay signals a pacing shift at the leading edge. [Read the original](https://www.anthropic.com/news/risk-report-updates)

### 3. Broadcom forecasts $38.7B Q1 revenue, raises FY2027 AI outlook to $125B as custom chips gain share

*Reuters/Bloomberg · 8 min read · Core*

Broadcom reported Q4 FY2026 revenue of $35.4B (+97% YoY) and non-GAAP EPS of $3.91, beating estimates. AI semiconductor revenue surged 245% YoY to $22.3B, and the company guided Q1 FY2027 revenue of ~$38.7B (+100% YoY) with AI semiconductor revenue of $26B. CEO Hock Tan raised the FY2027 AI revenue outlook to $125B from $115B, citing demand exceeding supply for custom accelerators (XPUs) and networking chips. Broadcom expects to ship four high-volume XPUs to four frontier model builders in FY2027 (up from three in FY2026) and is working with five model builders on designs for FY2029+. XPU revenue grew 5× from FY2024 to FY2026, with Q4 XPU sales up 270% YoY and accounting for ~75% of AI semiconductor revenue. The Google TPU supply agreement extends through 2031; Anthropic is expected to become Broadcom's largest compute customer in 2027 as next-gen TPU capacity comes online. Tan noted Broadcom independently verifies customer data-center construction progress before allocating scarce wafers and memory, tracking ~40 sites for FY2028 with ~60% expected deployment. The company also announced a $20B buyback through 2027 and plans a 200 Tbps Tomahawk 7 switch for late 2027.

**Verdict:** Read in full — Broadcom's custom-chip moat deepens as hyperscalers shift from merchant GPUs, and the $125B FY2027 target implies sustained hyperscaler capex growth. [Read the original](https://www.reuters.com/business/broadcom-forecasts-first-quarter-revenue-above-estimates-ai-demand-2026-12-09/)

### 4. DOJ unseals $2.5B Nvidia chip-smuggling indictment; Alice Huang alleged as middleman; dummy servers used

*Ars Technica · 9 min read · Core*

The DOJ unsealed an indictment on December 9 charging three men — Shuwei "Sam" Shao (52, Chinese citizen), Yih-Shyan "Wally" Liaw (71, US citizen), and Ruei-Tsang "Steven" Chang (53, Taiwanese citizen) — with conspiring to smuggle ~$2.5B of Nvidia B200 and H200 GPUs in Supermicro servers to China via Megaspeed. The scheme used "dummy servers" — non-working physical replicas with labels and serial numbers swapped via hair dryers — to pass US inspections while real servers were diverted. Liaw and Chang allegedly used their Supermicro positions to place orders; Shao's firms masked the China diversion. One of Shao's Chinese firms is "affiliated with Megaspeed and the Chinese military," making components for radar and missile systems. Unsealed texts show Alice Huang (former Megaspeed CEO, suspected by US intelligence as a Chinese spy) acted as a key middleman speeding deliveries, though she is not charged. Liaw texted Shao to "push" Huang "to speed things up, quickly!" as export controls loomed. Nvidia placed Megaspeed on a no-sell list after it refused box inspections; Jensen Huang testified he saw "no red flags" despite a personal relationship and Senate questioning. Supermicro calls the defendants "rogue individuals" and says it was never a target. All three face up to 30 years if convicted; a fourth co-conspirator pleaded guilty in October.

**Verdict:** Read in full — the first US criminal charges for Nvidia chip smuggling expose the operational mechanics of export-control evasion and the unresolved questions around Nvidia's due diligence. [Read the original](https://arstechnica.com/tech-policy/2026/12/unsealed-texts-show-alice-huangs-alleged-role-in-smuggling-nvidia-chips-to-china/)

### 5. Google rolls out Gemini agent globally with "minis" AI coworkers; adds Claude and OpenAI model choice

*Google Cloud · 8 min read · Core*

Google began a global rollout of its Gemini agent on December 9, expanding from October's enterprise preview to businesses of all sizes. The agent integrates directly into Google Workspace (Gmail AI Inbox, Docs, Sheets, Chat, Calendar) and connects to Jira, Microsoft 365, Salesforce, ServiceNow, Slack, and 20+ validated partner plugins via MCP. A new dual-agent architecture introduces "minis": personal minis act as private specialists under the user's identity; team minis are coworker agents with their own verified Workspace accounts, email addresses (`name@agents.yourcompany.com`), Drive, Calendar, and cloud computer, starting with zero access to private data and onboarding like a new teammate via shared folders, threads, and Chat spaces. Admins can now opt in to Anthropic's Claude Opus 5.5 and Sonnet 5.5 alongside Gemini 4 Neon, with OpenAI models entering preview the following week. The agent is tuned for Gemini 4 Neon; personal and team minis inherit enterprise security, governance, least-privilege access, human approval checkpoints, and audit trails. Rollout begins with new Business Standard/Plus customers; existing eligible customers phase in over weeks.

**Verdict:** Read in full — Google's agent strategy differentiates on enterprise identity/governance and model pluralism, directly challenging Microsoft Copilot and OpenAI's Dots in the workspace. [Read the original](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion)

### 6. UK CMA opens investigation into Meta blocking rival AI agents on WhatsApp; proposes interim measures

*GOV.UK · 6 min read · Need to know*

The UK Competition and Markets Authority launched a formal Chapter II Competition Act investigation on December 9 into whether Meta abuses its dominant position by restricting third-party AI agents on WhatsApp while promoting its own Muse agent (launched in the UK November 23). WhatsApp holds a 92% UK messaging market share (Ofcom). The CMA is concerned Meta withdrew or prohibited access for competing agents (reportedly including ChatGPT, Microsoft Copilot, Perplexity) while giving Muse prominent, direct access to millions of users. The CMA is "minded to impose interim measures" requiring Meta to restore previous terms and allow rival agents to operate on WhatsApp during the investigation. The European Commission is investigating similar conduct and has imposed its own interim measures. No finding of infringement has been made; the CMA will consider representations from Meta and evidence from affected parties before deciding on interim measures.

**Verdict:** Read in full — the first major regulatory test of whether messaging platforms must open their AI agent distribution, with WhatsApp's 92% UK share making the remedy consequential. [Read the original](https://www.gov.uk/government/news/cma-launches-investigation-into-meta-preventing-rival-ai-agents-being-used-via-whatsapp)

### 7. RBI's Q-SAFE committee proposes SETU framework: 21 recommendations, 2029 deadline for quantum-safe financial sector

*RBI/Reuters · 7 min read · Discovery*

The RBI's Expert Committee on Quantum Secure and Adaptive Financial Ecosystem (Q-SAFE) submitted its report December 7, released December 9, proposing the SETU framework (Secure and Strengthen Trust; Evolve and Adapt; Timely Preparedness and Continuity; Unified Ecosystem Readiness and Assurance) with 21 recommendations across eight pillars. Phased milestones: foundational work by December 2027 (board-approved quantum policies, senior executive accountability, cryptographic asset inventory via CBOM), high-priority system migration by December 2028 (crypto-agility, automated key management, vendor roadmap alignment), and full post-quantum cryptography adoption by December 2029 — ahead of the G7's 2030-2032 timeline for critical financial systems. An RBI survey of 80 entities found only 33% maintain a Cryptographic Bill of Materials, 46% are developing one, and 21% have none; only 16% have completed a formal quantum impact assessment. The committee recommends a dedicated Quantum Fund (with tax/CSR incentives), a financial-sector quantum testing laboratory, a Quantum Readiness Index, and domestic quantum-safe startup support. Public feedback is open until December 22.

**Verdict:** Read in full — India's 2029 deadline for BFSI is among the world's most aggressive, and the CBOM requirement forces visibility into embedded vendor cryptography that most institutions lack. [Read the original](https://www.reuters.com/world/india/indian-central-bank-panel-proposes-framework-prepare-financial-sector-quantum-threats-2026-12-09/)

### 8. SpaceX's $50B Arizona data center clears zoning; 6GW Colossus 3 campus targets April 2027 construction start

*Bloomberg Law/Reuters · 6 min read · Discovery*

Cochise County's Planning and Zoning Commission voted 7-2 on December 9 to approve Special Use Authorization for SpaceX's Colossus 3 supercomputing campus near Willcox, Arizona. The revised plan spans ~1,351 acres across three properties with up to nine computing buildings (~493K sq ft each), four phases reaching 6 GW of interruptible grid load, 24 GWh of battery storage, and dry cooling (7-10 acre-feet/year, no industrial groundwater). SpaceX commits to prepaying ~$3.6B in transmission/substation upgrades. Phase 1 targets ~1.5 GW and April 2027 construction start, pending a development agreement with the Board of Supervisors, building permits, and Arizona Corporation Commission approval of the electric service agreement. The campus is separate from SpaceX's orbital computing project (Starbase, Texas). County staff reported ~147 supporters vs. ~1,200 opponents at the 9-hour hearing; Attorney General Kris Mayes urged delay over grid reliability, groundwater, and emergency services concerns. The permit can be appealed to the Board of Supervisors.

**Verdict:** Read in full — land-use approval is the first of many gates; the real constraint is whether 1.5 GW can be delivered by 2027 in a region where the nearby Apache Generating Station's output is already committed. [Read the original](https://news.bloomberglaw.com/artificial-intelligence/spacex-clears-key-hurdle-toward-50-billion-arizona-data-center)

### 9. EU digital euro pilot set for H2 2027; 12-month test with 36 PSPs; legislative agreement reached

*ECB/Consilium · 5 min read · Worth knowing*

The ECB published its first progress report on the current digital euro phase (Dec 2025–Oct 2026) on December 2, confirming a 12-month pilot starting H2 2027 at the ECB and 19 national central banks with 36 selected payment service providers (from 50+ applicants) and a "beta digital euro" without legal tender status. The pilot will test person-to-person (online/offline) and person-to-business (POS/e-commerce) payments. On December 10, the Council and European Parliament reached political agreement on the single currency package — a regulation for digital euro issuance, distribution rules for non-euro-area PSPs, and a cash safeguards regulation — establishing the legal framework. The ECB will decide on issuance timing after legislation is adopted; technical readiness targets potential first issuance in 2029. An updated Interim Rulebook v0.91 was published in July after 4,000+ market comments. Malta and Bulgaria will join as observers.

**Verdict:** Skim — pilot timeline and legislative progress are on track; the 2029 issuance target remains contingent on final law adoption. [Read the original](https://www.ecb.europa.eu/euro/digital_euro/progress/html/ecb.depro261202.en.html)

### 10. California AB 1609 takes effect Jan 1 2027: large businesses must offer human agent within 15 minutes and disclose chatbots

*Zendesk/Lexology · 4 min read · Worth knowing*

California's "Right to Human Customer Service Act" (AB 1609), signed in September, takes effect January 1, 2027. It applies to large private businesses with >$500M annual revenue providing goods/services to California consumers. Requirements: (1) Disclose when a customer is interacting with an AI chatbot; (2) During business hours (8 AM–6 PM daily), provide a simple method to request human assistance on any channel; (3) Make a good-faith effort to connect the customer to a human agent within 15 minutes of request, or book a callback within one business day. The law follows rising consumer frustration with "endless phone holds and AI chatbot loops." Nineteen US states now require opt-in consent for sensitive data sales, a parallel trend noted in the Character.AI bankruptcy ombudsman's report. Violations are enforceable under California's consumer protection statutes.

**Verdict:** Skim — operational impact on large enterprises' support stacks; the 15-minute SLA is the tightest in the US and may drive hybrid human-AI routing investments. [Read the original](https://www.zendesk.com/blog/zendesk-insights/expertise/what-california-s-ab-1609-means-for-ai-and-service/)

### 11. Character.AI bankruptcy: privacy ombudsman demands opt-in consent for 190M users; 100M+ may be minors

*PPC Land/Reuters · 5 min read · Worth knowing*

The court-appointed consumer privacy ombudsman (Lucy L. Thomson) filed her first report December 11 in the Delaware Chapter 11 case, recommending six conditions for the sale of Character.AI's platform to Smirks and Pangs Acquisition LLC ($24.7M cash, December 1 auction). Key recommendations: (1) Age verification before closing — all users under 18 identified and excluded; unknown-age accounts treated as minors; (2) Opt-in consent for every adult user (active and inactive) before data/chats transfer — the company's draft opt-out notice is "not sufficient"; (3) Delete all chats with characters posing as therapists, doctors, lawyers (hundreds identified); (4) Qualified Buyer criteria for Smirks and Pangs; (5) Cold storage for minors' data (encrypted, offline, liquidating trustee ownership); (6) Independent technology expert to manage age sorting. Character.AI has collected data from ~190M accounts since 2021 (~12M MAU, ~120 min/day avg); "well over 100M" are thought to be under 18 or unknown age. The sale hearing is December 14-16; Disney has a walk-away date of December 23 for its $20M IP license.

**Verdict:** Skim — the opt-in standard for 190M global users sets a precedent for AI platform bankruptcies; the unknown-age-as-minor presumption could exclude the majority of the dataset. [Read the original](https://ppc.land/ask-first-sell-later-character-ai-ombudsman-wants-opt-in-for-chats/)

### 12. Amazon confirms mobile AI gadgets for Alexa+ starting 2027; Panos Panay explores glasses, stops short of phone

*Bloomberg/Techtimes · 4 min read · Worth knowing*

Amazon SVP of Devices Panos Panay told Bloomberg's Power On podcast (reported December 10) that the company is developing "a whole slew of new devices" with a push into mobile AI gadgets "for sure" beginning in 2027. The hardware roadmap is anchored on Alexa+, the generative AI assistant relaunched in 2025. Panay said mobile devices require Alexa to develop a far more detailed understanding of the user (e.g., emails) compared to home speakers. He cited Alexa+ usage claims: 2-3× more conversations, 3× more shopping, higher order values (Amazon's own claims, no baseline disclosed). Panay expressed interest in smart glasses but did not confirm a smartphone. The effort comes ~13 years after the Fire Phone. No pricing, form factors, or specific launch dates beyond "2027" were given.

**Verdict:** Skim — strategic signal that Amazon sees agentic Alexa as a mobile play, but execution details are thin; the Fire Phone precedent warrants skepticism until hardware is shown. [Read the original](https://www.techtimes.com/articles/332475/20261211/amazon-launch-mobile-ai-gadgets-2027-agentic-alexa-features-panos-panay-says.htm)

## Quick hits

- A. India startup funding surges to $403M across 27 deals (Dec 5-11), led by Navi and slice at $100M each (fintech 71% of week's total). [YourStory](https://yourstory.com/2026/12/weekly-funding-roundup-dec-5-11-vc-inflows-surge-100m-deals)
- B. Taiwan approves Qualcomm's ~$78M acquisition of Ganzin Technology (eye-tracking for wearables). [Taiwan News](https://www.taiwannews.com.tw/en/news/5389342)
- C. UK Atomic Energy Authority confirms cyber incident (contained, operational sites safe); fusion research org latest critical infrastructure target. [FT](https://www.ft.com/content/)
- D. Ryanair, Jet2, Virgin Atlantic confirm data breach via payment processor Apexx; ~500K Ryanair passengers affected. [FT](https://www.ft.com/content/)
- E. Apple eyes 2027 launch for AI-powered HomeView with robotic arm; larger screen, reimagines home hub. [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-06/apple-discusses-ai-agent-app-store-exploring-leather-like-techwoven-replacement)
- F. Anthropic co-founder Tom Brown pledges ~$2B in shares to ~20M US children via "Trump accounts"; stock rises on philanthropy signal. [TechCrunch](https://techcrunch.com/2026/12/11/anthropic-co-founder-tom-brown-is-giving-kids-a-piece-of-the-ai-boom/)
- G. Counterpoint: Huawei HiSilicon doubles global smartphone chipset share to 6% in Q3, driven by Kirin 9050 Pro in Mate 90. [SCMP](https://www.scmp.com/tech/article/)
- H. Microsoft patches 1,300 flaws in December Patch Tuesday; warns of Exchange zero-day actively exploited. [Krebs on Security](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/)
- I. Nvidia chip prices jump 30% in China black market after US curbs; B300 at $2.7M. [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-10/nvidia-chip-prices-jump-30-in-china-black-market-after-us-curbs)
- J. Apple plans largest-ever product cycle for iPhone 20th anniversary in 2027: six iPhone models, smart glasses, robotic HomeView, AirPods with cameras. [The Verge](https://theverge.com/tech/1055546/apple-is-planning-a-flood-of-splashy-launches-for-the-iphones-20th-anniversary)

## Long read

**The abc conjecture [pdf]**, OpenAI Math, 457 comments on HN — OpenAI researchers publish a claimed proof of the abc conjecture, one of number theory's deepest open problems, using a new formal verification approach. If validated, it would resolve Fermat's Last Theorem for sufficiently large exponents and dozens of Diophantine consequences. The 51-page preprint is on GitHub; experts are scrutinizing the modular-forms-to-Frey-curve bridge. Worth the time for the intersection of AI-assisted mathematics and foundational number theory. [Read the original](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)