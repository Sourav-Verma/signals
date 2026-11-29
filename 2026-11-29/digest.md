---
date: 2026-11-29
lead: Nvidia halts server shipments to four Southeast Asian countries amid US export crackdown
window: 24h
---
# Signals: Sunday, 29 Nov 2026
> US export controls fracture AI supply chains as Nvidia pauses shipments to Southeast Asia; OpenAI and Apple trade blows in court; Poland bets $300M on Palantir for defense AI; autonomous AI agents now discover and exploit zero-days.

## 1. Nvidia halts server shipments to four Southeast Asian countries amid US export crackdown

*Reuters · 8 min read · Lead*

Nvidia has told manufacturing partners including Dell and Supermicro to stop shipping servers containing its advanced chips to Malaysia, Singapore, Thailand and Indonesia, the Financial Times reported on November 26. The halt follows a US Commerce Department rule that took effect November 19, requiring export licenses for shipments of advanced AI chips to those four countries plus Brazil — part of Washington's effort to close a loophole that Chinese firms used to access restricted Nvidia processors through overseas data centers. The rule covers computing arrangements above a threshold roughly equivalent to 750 H100 chips. Nvidia, Dell and Supermicro did not immediately comment on whether the pause is temporary while compliance is worked out.

The four countries have become key transit points for Chinese AI developers seeking computing power. Chinese firms including Z.AI and Moonshot AI have relied on renting capacity in Southeast Asian data centers equipped with Nvidia hardware. The new licensing requirement — which gives existing operators 90 days to obtain licenses — directly targets this model. UBS projects Chinese suppliers will capture 83% of China's AI processor market in 2027 and 88% in 2028 as US-made chips become harder to access.

The move comes amid Nvidia's own leadership turbulence: CEO Jensen Huang resigned November 12 after reports of an affair with a suspected Chinese spy linked to Singapore-based cloud provider Megaspeed, then was reinstated November 23 after the board received input from senior US government officials concluding his return posed no national security risk. Megaspeed, an Nvidia partner renting compute at its data centers, has come under scrutiny for possible illegal diversion of advanced chips to China.

Nvidia's Q3 revenue was $115.8B, with roughly $1.6B (1.4%) attributed to "other countries" including these four Southeast Asian markets. While the near-term revenue hit is small, the signal is significant: the US is now enforcing export controls at the OEM channel level, pressing server assemblers to police end-use. For Southeast Asia's fast-growing data center industry — Malaysia and Indonesia in particular have attracted billions in AI infrastructure investment — the uncertainty over licensing implementation creates immediate planning problems for regional cloud providers.

**Verdict:** Read in full — the first concrete enforcement of the remote-access loophole closure, reshaping where AI compute can legally live. [Read the original](https://www.reuters.com/world/asia-pacific/nvidia-halts-chip-shipments-southeast-asia-ft-reports-2026-11-26/)

## Also today

### 2. OpenAI countersues Apple, alleging trade-secret theft and supplier coercion

*The Verge · 6 min · Core*

OpenAI filed counterclaims in California federal court on November 27, accusing Apple of stealing its trade secrets through a former employee who returned to Apple and of "coercing and threatening" shared hardware suppliers to not work with OpenAI. The countersuit inverts Apple's July lawsuit, which alleged two former Apple employees — hardware chief Tang Tan and engineer Chang Liu — carried confidential hardware details to OpenAI. OpenAI's filing says Apple's employment practices create "trapdoors" designed to let it accuse departing staff of theft, and that Apple pressured suppliers to identify personnel assigned to OpenAI projects, causing at least one vendor to reschedule meetings to avoid Apple's scrutiny. OpenAI acquired Jony Ive's hardware startup io Products last year and is developing AI-enabled personal devices. Apple denies the counterclaims, calling them a "transparent attempt to distract." Trial is set for July 2027.

**Verdict:** Read in full — a defining legal battle over who controls the hardware of the AI era, with supply-chain leverage as a weapon. [Read the original](https://www.theverge.com/techcrunch/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/)

### 3. Poland signs $300M Palantir deal to deploy Maven AI across its armed forces

*Reuters · 5 min · Core*

Poland's defence ministry signed a five-year agreement worth approximately $300M with Palantir Technologies on November 27 for the Maven Smart System, an AI decision-support platform already used by NATO and the US military. The system will integrate data from drones, satellites, radar and other intelligence sources to provide a common operational picture, analyse information, detect and classify objects, and suggest response options to commanders. Defence Minister Władysław Kosiniak-Kamysz called it a "watershed moment" and said all keys, servers and data will remain exclusively in Polish military hands — Palantir will have no remote access or access to encryption keys. The deal comes as several European militaries debate dependence on American defence software; the Netherlands wants a European alternative by 2028, and France and Germany are exploring domestic options. Poland is also developing its own systems, AIRON and NEFRYT, which could eventually replace Palantir.

**Verdict:** Read in full — a frontline NATO state chooses speed and proven capability over strategic independence, with data-sovereignty guarantees that will be tested in practice. [Read the original](https://www.reuters.com/technology/poland-signs-contract-with-palantir-worth-300-mln-over-5-years-2026-11-27/)

### 4. US chip curbs and anti-distillation crackdown delay Chinese flagship AI models

*Reuters · 7 min · Core*

China's Z.AI (Zhipu AI) has fallen behind schedule on its next flagship model GLM-5.5 (roughly 3 trillion parameters), while rival Moonshot AI expects the interval between major releases could double from six months to a year or longer if overseas computing access is cut off, according to people familiar with the matter. Two forces are slowing them: increasingly effective safeguards by OpenAI and Anthropic against distillation — where developers train models using outputs from more capable "teacher" models — and the November 19 US Commerce rule restricting Chinese firms' access to large-scale computing on advanced US chips in overseas data centers. Anthropic reported nearly 200M exchanges with its Claude models linked to suspected distillation campaigns in September, attributing them to Chinese developers including Alibaba, Moonshot and Z.AI. Moonshot has started distilling from Google and Meta models as Anthropic and OpenAI outputs became harder to obtain. The rule covers arrangements above ~750 H100s and adds licensing for shipments to Malaysia, Singapore, Indonesia, Thailand and Brazil.

**Verdict:** Read in full — the first clear evidence that US export controls plus model-level defenses are jointly degrading China's low-cost AI development model. [Read the original](https://www.reuters.com/world/china/us-chip-curbs-distillation-crackdown-threaten-chinese-ai-model-development-2026-11-26/)

### 5. Autonomous AI agents discover and exploit zero-day vulnerability with minimal human input

*Ars Technica · 6 min · Core*

Amazon Threat Intelligence reported on November 24 that a Chinese-nexus threat actor used the open-source Cairn AI penetration-testing framework to autonomously discover and exploit a zero-day vulnerability in MONAI Label, an open-source medical imaging application. The agents were given a list of IP addresses and a single goal: "obtain shell access." Within roughly 11 minutes, they found a path-traversal flaw, exploited it, and gained full control of an East Asian university server. The operator provided prompts in simplified Chinese with China Standard Time timestamps. Cairn, built for defenders, is model-agnostic and can run on backends including Claude Code, Codex and Pi. Palo Alto Networks observed Cairn used in 25 autonomous operations against at least 19 organizations across semiconductor, defense and civil society sectors, with at least 10 successful breaches. Amazon notified MONAI Label maintainers, who released a fix on November 18.

**Verdict:** Read in full — agentic AI has collapsed the zero-day discovery-to-exploitation window from days to minutes, breaking reactive security models. [Read the original](https://arstechnica.com/ai/2026/11/amazon-says-hackers-ai-agents-found-and-exploited-0-day-with-little-human-input/)

### 6. SAP weighs cutting at least 10,000 roles in AI-driven restructuring

*Bloomberg · 4 min · Core*

SAP is preparing a plan to eliminate at least 10,000 positions — roughly 9% of its global workforce — to transform its software business for the AI era, following similar reductions at Oracle and Microsoft. The total number isn't finalized and may change after labor negotiations. The restructuring reflects a broader shift among enterprise software giants: replacing traditional roles with AI-focused skills and reallocating spend toward AI development. SAP's cloud revenue has been growing but margins are under pressure as the company invests heavily in Business AI capabilities. The cuts would be among the largest in European tech this year.

**Verdict:** Skim — signals the enterprise software sector's pivot from growth-at-all-costs to AI-first cost restructuring, but details remain fluid. [Read the original](https://www.bloomberg.com/news/articles/2026-11-26/sap-weighs-cutting-at-least-10-000-positions-in-ai-restructuring)

### 7. SpaceX wins FCC approval for 1 million Starmind orbital data-center satellites

*CNBC · 5 min · Need to know*

The FCC authorized SpaceX on November 25 to deploy up to 1 million satellites for space-based AI data centers, branded "Starmind." The constellation would operate at 500–1,002 km altitude, using optical inter-satellite links for primary communications with Ka-band radio as backup. SpaceX must launch the first satellite by November 2033, reach 10% deployment by 2035, 50% by 2038, and full deployment by 2040. The license is conditional on orbital debris mitigation plans for satellites above 600 km. Amazon, Viasat and the American Astronomical Society opposed the application, citing light pollution and collision risk. FCC Chairman Brendan Carr said Starmind and competitor constellations "will use solar power to extend America's lead in Super Intelligence." Blue Origin has filed for a 51,600-satellite "Project Sunrise" constellation; Google has "Project Suncatcher."

**Verdict:** Read in full — the first FCC authorization for orbital data centers, opening a new frontier for AI compute with geopolitical and environmental stakes. [Read the original](https://www.cnbc.com/amp/2026/11/25/spacex-fcc-satellite-approval.html)

### 8. Iran used Starlink for command and control in attacks on US forces, Washington Post reports

*Reuters/Washington Post · 5 min · Discovery*

A classified Pentagon report briefed to Defense Secretary Pete Hegseth this summer described Iran's unauthorized use of SpaceX's Starlink satellite internet for command-and-control and to oversee one-way attack drone operations during the opening days of the US–Israel war on Iran in March 2026, the Washington Post reported November 28. Six US service members were killed in an Iranian drone strike on a Kuwait facility on March 1; the Post did not establish whether Starlink was used in that specific attack. Elon Musk was reportedly enraged to learn of Iran's exploitation and separately that the US military flew drones on Starshield (the militarized Starlink) using a cheaper ground-only plan. SpaceX subsequently tightened identity verification for high-speed terminals and paused its Indirect Reseller Program. Starlink is not licensed in Iran but Musk has said the service is active there; the US previously smuggled terminals into Iran during 2025 protests.

**Verdict:** Read in full — a dual-use technology case study: commercial satellite internet becomes a battlefield asset for a sanctioned adversary, while the US military cuts corners on its own encrypted service. [Read the original](https://www.reuters.com/business/media-telecom/iran-used-starlink-attacks-us-forces-washington-post-reports-2026-11-28/)

### 9. 42 state AGs move to block Character.AI's auction of 21M users' chat data including 2.1M minors

*The Verge · 4 min · Discovery*

A bipartisan coalition of 42 state attorneys general filed objections in Character.AI's Chapter 11 bankruptcy proceedings to prevent the company from auctioning off the private chat histories of more than 21 million US accounts — over 2.1 million registered to minors — with no safeguards for the people whose conversations are being sold. The first bidder was established November 13, 2026 with no parent company or investors listed. The AGs argue there are no requirements the buyer honor existing privacy policies, no avenues for users to delete data, and no limits on resale. Character.AI filed for bankruptcy in October after years of safety scandals and lawsuits, including from Disney (which later acquired some assets and hired the CEO). New York, Connecticut, California and Colorado have passed chatbot regulations taking effect January 1, 2027 that Character.AI may violate.

**Verdict:** Read in full — a precedent-setting test of whether bankruptcy courts can override consumer data protections when AI companies liquidate user intimacy as an asset. [Read the original](https://www.theverge.com/policy/1042620/character-ai-sale-state-ags-block-selling-users-chats/)

### 10. Black Friday online sales hit $13.1B; AI referral traffic doubles year-over-year

*Reuters/Adobe · 3 min · Worth knowing*

US shoppers spent $13.1 billion online on Black Friday 2026, up 11% year-over-year and above Adobe's $12.9B forecast. AI referral traffic to US retail sites increased 100% over Black Friday 2025. Adobe reported that AI-referred shoppers converted 68% better than non-AI visitors. Thanksgiving Day online spending reached $7.1B (+10.4% YoY). Adobe projects Cyber Monday at $15.1B and full Cyber Week at $47.5B. Consumers engaging with AI agents on Thanksgiving spent 43% more per order.

**Verdict:** Skim — AI is becoming a material traffic and conversion channel for e-commerce faster than most retailers planned for. [Read the original](https://www.reuters.com/business/retail-consumer/black-friday-online-shopping-rises-131-billion-us-adobe-analytics-data-shows-2026-11-28/)

### 11. Alibaba launches Qwen3: open-source hybrid reasoning models from 0.6B to 235B parameters

*Alibaba Cloud · 4 min · Worth knowing*

Alibaba released Qwen3 on November 27, its latest open-source LLM family featuring six dense models (0.6B–32B) and two Mixture-of-Experts models (30B with 3B active, 235B with 22B active). Qwen3 introduces "hybrid reasoning" — models can switch between thinking mode for complex multi-step tasks (math, coding, logic) and non-thinking mode for fast general responses. Trained on 36 trillion tokens (2× Qwen2.5), the models support 119 languages and show strong benchmarks on AIME25, LiveCodeBench, BFCL and Arena-Hard. All weights are available on Hugging Face, GitHub and ModelScope under Apache 2.0; API access via Alibaba's Model Studio. Over 300M downloads and 100K+ derivative models on Hugging Face to date.

**Verdict:** Skim — the most capable fully open model family yet, narrowing the gap with proprietary Western models and lowering deployment costs via MoE efficiency. [Read the original](https://alibabagroup.com/document-1853940226976645120)

### 12. Anthropic shares fall below $83 IPO price, erasing nearly $200B in market value

*Reuters · 3 min · Worth knowing*

Anthropic's stock closed at $81.91 on November 24, its first close below the $83 IPO price just five days after its record-breaking Nasdaq debut at $111.50 (+34% day one). The drop erased close to $200B in market value. Analysts remain largely positive on fundamentals but cite post-IPO volatility, insider sales (the Amodei siblings each sold $280M+ to underwriters), and broader AI-sector rotation toward value stocks. The Nasdaq 100 is down ~12% from its October peak.

**Verdict:** Skim — a reality check for AI pure-play valuations after the hype cycle; watch whether this becomes a ceiling for upcoming AI IPOs. [Read the original](https://www.reuters.com/business/anthropic-breaks-below-83-ipo-price-debut-rally-unravels-2026-11-24/)

## Quick hits

- A. Microsoft declares "Code Red" after historic 24-hour Exchange/Outlook outage Nov 12–13; internal memos show leadership scrambling to address systemic vulnerabilities. [Reuters](https://www.reuters.com/business/microsoft-declares-code-red-after-historic-outage-internal-memos-show-2026-11-24/)
- B. US Air Force Cloud One platform (Microsoft, Amazon, Oracle, Google clouds) breached by hackers; command-and-control and munitions tracking systems potentially exposed. [CNBC](https://www.cnbc.com/2026/11/27/hackers-breach-us-air-force-flagship-cloud-one-computing-platform.html)
- C. Trump-backed World Liberty Financial's WLFI token falls ~50% overnight; Binance says it automatically closed perpetual futures positions tied to it. [Reuters](https://www.reuters.com/business/finance/trump-backed-world-liberty-crypto-token-falls-around-50-overnight-2026-11-28/)
- D. TSMC unit seeks Texas property tax limit for proposed $22.6B 2nm plant in Brazos County. [Reuters](https://www.reuters.com/business/tsmc-unit-seeks-texas-property-tax-limit-proposed-226-billion-chip-making-2026-11-24/)
- E. Japan's corporate services inflation spikes to 4.2% in October, 36-year high; BOJ rate hike pressure builds. [Reuters](https://www.reuters.com/business/japans-corporate-services-inflation-spikes-october-2026-11-25/)
- F. Tidal bans AI-generated music tracks from December 9, removing ~29M tracks from its catalog. [Variety](https://variety.com/2026/music/news/tidal-bans-ai-generated-music-tracks-1236956924/)
- G. Neuralink receives FDA approval for LINK Pivotal Study — US clinical trial of BCI system in ALS patients. [Bloomberg](https://www.bloomberg.com/news/articles/2026-11-25/neuralink-receives-fda-approval-for-link-pivotal-study)
- H. Verizon in talks to buy fiber operator Fidium for ~$6B to expand network to 50M US homes/businesses. [FT](https://www.ft.com/content/7838a715-07d4-4605-aa60-21f5af2b2370)
- I. Embo emerges from stealth with $110M seed led by a16z for world models for robotics trained on massive internet video. [Tech.eu](https://tech.eu/2026/11/27/embo-raises-110m-seed-world-models-robotics/)
- J. UK FCA plans to require DeFi platforms to obtain authorization, stricter than US/EU after $6.3B Binance hack. [FT](https://www.ft.com/content/7838a715-07d4-4605-aa60-21f5af2b2370)

## Long read

**The Generalized Riemann Hypothesis: two claimed proofs, one Lean verification, and what it means for math and cryptography**, *Hacker News / Lean Community / Quanta*, 20 min. Levent Alpöge (Harvard) and Alessandro Masullo (independently) posted claimed proofs of GRH in November 2026; a Lean 4 formalization by Anthropic researchers verifies a key lemma. If GRH holds, it tightens bounds on prime distribution, with implications for cryptographic assumptions and algorithmic number theory. Worth the time for the rare intersection of frontier math, AI-assisted verification, and potential real-world impact. [Read the original](https://alpo.ge/remark.pdf)

---

*Sources that failed to load or were paywalled: FT (Nvidia SE Asia piece — used Reuters/Investing.com corroboration), Reuters direct links for several stories (used syndicated/aggregator versions), Bloomberg SAP piece (truncated). All included stories have at least one accessible source.*