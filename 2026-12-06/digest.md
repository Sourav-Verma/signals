---
date: 2026-12-06
lead: TSMC adds $100B to Arizona fab, taking total US investment to $365B
window: 48h
---
# Signals: Sunday, 06 Dec 2026
> TSMC triples down on Arizona as Trump breaks ground; OpenAI and Anthropic sound the alarm on encryption; Jensen Huang's 11-hour testimony transcript lands; autonomous AI agents find a zero-day in eleven minutes.

## 1. TSMC adds $100B to Arizona fab, taking total US investment to $365B

*Reuters · 8 min read · Lead*

Taiwan Semiconductor Manufacturing Company announced an additional $100 billion investment in its Arizona campus at a groundbreaking ceremony on Friday attended by President Trump, raising its total committed US capital to $365 billion. The campus will eventually comprise 12 fabrication and advanced-packaging facilities plus an R&D center. TSMC chief C.C. Wei said the expansion will create 18,000 direct jobs and 20,000 indirect jobs, with 40,000 construction jobs over the build-out. Trump used the event to tout tariff policy: "when you make your product in America, your tariff rate is zero." Notable attendees included AMD's Lisa Su, Apple's Tim Cook, Broadcom's Hock Tan, and Qualcomm's Cristiano Amon. Nvidia CEO Jensen Huang — TSMC's largest customer — was absent; Nvidia said he was "focused today on conducting the work of this company in Santa Clara." Huang had spent the previous day in closed-door testimony before two House committees on chip diversion to China.

The $100 billion add-on follows a similar-sized expansion announced in July. TSMC's first Arizona fab is already in mass production; the second is slated for Q3 2027. The company secured up to $6.6 billion in CHIPS Act grants and $5 billion in federal loans under the Biden administration. Trump has pressed Taiwan to reduce its chipmaking concentration and accused it of "stealing" US semiconductor business — claims Taipei rejects. TSMC is also evaluating a $22.6 billion fab in Texas, contingent on property-tax abatements, and is in discussions to sublease part of Elon Musk's planned Terafab complex in Texas.

**Verdict:** Read in full — the single largest semiconductor investment commitment in history, with direct geopolitical and supply-chain consequences. [Read the original](https://www.reuters.com/legal/government/trump-break-ground-tsmc-arizona-expansion-heart-us-chipmaking-push-2026-12-04/)

## Also today

### 2. OpenAI and Anthropic accelerate post-quantum migration after discovering cryptographic weaknesses

*Reuters · 6 min read · Core*

OpenAI and Anthropic said Saturday they are "aggressively bringing forward the migration of our own systems from several years out to the first half of 2027" after discovering weaknesses in the elliptic-curve cryptography that underpins much of internet security. The companies issued a joint statement supporting a rapid shift to post-quantum cryptography (PQC) and said they are restricting access to their cryptographic research, tightening security around their most advanced models, and withholding details of the attack methods. A coalition including Apple, Google, Oracle, and Cloudflare echoed the call. The US NSA warned Wednesday that recent AI-driven discoveries pose a "significant threat" to cryptographic systems. Google and Mozilla announced Friday they will deprecate the widely used P-256 curve: Chrome will show full-page warnings for sites using P-256 certificates after March 15, 2027; Firefox is working on a similar timeline. Over half of all certificates issued last month used P-256 keys, per CTLogs.dev. Cryptographers including Alfred Menezes and Filippo Valsorda noted the NSA dropped P-256 from its recommendations in 2015. Nadim Kobeissi of Symbolic Software said the browser moves are prudent but "none of this indicates that they believe there's a practical break of P-256 today." Binance separately launched a $10 million Post-Quantum Support Program to fund open-source migration tools and research across Bitcoin, Ethereum, and other chains.

**Verdict:** Read in full — the first coordinated industry response to an AI-driven cryptographic threat, with concrete browser deadlines and a compressed migration timeline. [Read the original](https://www.investing.com/news/stock-market-news/google-mozilla-move-to-ditch-widely-used-cryptographic-standard-after-nsa-warning-5068358)

### 3. Jensen Huang's 11-hour House testimony transcript released: "I do not recall" 138 times

*House Foreign Affairs & Select Committee on the CCP · 7 min read · Core*

The House Foreign Affairs Committee and Select Committee on the CCP released a 253-page transcript of Nvidia CEO Jensen Huang's December 1 closed-door testimony. Huang said "I do not recall" 138 times and "I don't know" 122 times over nearly 11 hours. Key revelations: Huang refused to repeat previous denials that AI chips are being smuggled to China, acknowledging "there are reports of it" and "I'm not denying it." He claimed not to know whether Megaspeed — a key Southeast Asian partner whose former CEO, Alice Huang, had a personal relationship with him — had a network of subsidiaries across the region. Huang said he did not recall whether he holds a US security clearance (the Energy Department later confirmed his Q clearance was terminated when he resigned in November). He disclosed that Alice Huang could have had access to his devices while in China. Huang maintained Nvidia complies with export laws but admitted the distribution channel is "incomplete" and "a complicated problem that the government and Nvidia has to find a way to work together." The committees flagged "willful blindness" and said Congress must act on export-control legislation before year-end. Nvidia shares closed down 7.8% Friday after the company also disclosed it would miss its 10-Q filing deadline due to an internal investigation into Huang's relationships with staffers.

**Verdict:** Read in full — unprecedented detail on a CEO's knowledge gaps regarding his company's largest customer and a potential Chinese intelligence asset. [Read the original](https://foreignaffairs.house.gov/news/press-releases/chairmen-mast-and-moolenaar-release-complete-transcript-of-jensen-huang-transcribed-interview)

### 4. Meta rethinks 2030 net-zero goal after emissions jump 45% in 2025

*Axios · 5 min read · Core*

Meta's 2026 sustainability report shows net emissions reached 11.8 million tonnes of CO₂ equivalent in 2025, a 45% increase from 2024 — far outpacing peers (Google +18%, Amazon +16%, Microsoft +25%). The surge is driven primarily by purchased goods and capital equipment (Scope 3), which rose from 5.5 to 8.7 million tonnes as Meta builds out AI infrastructure. The company says it is "re-evaluating" the 2030 net-zero deadline set in 2020, before the generative AI boom, but has not announced a replacement target. Meta has contracted over 30 GW of clean energy (nuclear, solar, geothermal) but less than half is online. To bridge power gaps, Meta is turning to natural gas: Entergy Louisiana proposes seven gas units totaling 5,278 MW at $12.9 billion for Meta data centers (service dates 2030-31); Ohio approved a 200 MW gas plant; Cleanview identifies a 521 MW project in Utah. Meta says it pays full grid-infrastructure costs so ratepayers aren't burdened. Water consumption in highly stressed regions rose 24%; electricity-generation-associated water use rose 37%. Meta is the only hyperscaler disclosing Scope 2 water footprint, earning transparency praise.

**Verdict:** Read in full — the first major tech company to formally reconsider a net-zero deadline, exposing the collision between AI infrastructure demand and climate commitments. [Read the original](https://www.axios.com/2026/11/19/meta-ai-emissions-rise)

### 5. Autonomous AI agents discover and exploit a zero-day in 11 minutes

*AWS Security Blog · 6 min read · Core*

Amazon Threat Intelligence disclosed that a Chinese-nexus threat actor used the open-source Cairn autonomous penetration-testing framework to target East Asian universities in September. Given the single high-level goal "obtain shell access," the agents mapped a medical-imaging application (MONAI Label), found a path-traversal flaw in an upload endpoint, achieved arbitrary file write, and planted a reverse shell in `sitecustomize.py` — all in roughly 11 minutes without human intervention. AWS assesses with high confidence this was a genuine zero-day (no CVE, no advisory, unpatched at time of discovery). The human operator later supplied a proxy tunnel into a second university network running the same vulnerable software. Cairn, built as a defensive research tool, is now documented in both espionage (this campaign) and financially motivated operations (Gambit Security reported its use against online retailers). AWS CISO CJ Moses noted the operational tempo compresses defensive windows: "an agent that discovers and exploits a zero-day in minutes completes its activity faster than many SOCs can manually triage an alert." The MONAI Label maintainers have since patched the flaw (GHSA-qc22-rmgc-vg94).

**Verdict:** Read in full — the first documented case of fully autonomous AI agents discovering and weaponizing a zero-day in the wild, marking a step-change in offensive cyber tempo. [Read the original](https://aws.amazon.com/blogs/security/chinese-nexus-actors-cairn-ai-agents-found-a-zero-day-on-their-own/)

### 6. Nvidia and SpaceX co-design Kyber Galaxy for orbital data centers

*NVIDIA Newsroom · 5 min read · Core*

Nvidia announced the Kyber Galaxy platform at GTC Washington DC: a space-qualified version of its Vera Rubin NVL72 rack (72 Rubin GPUs + 36 Vera CPUs) compressed to one-third the size, with radiation tolerance, single-event upset recovery, and liquid-cooling loops with deployable radiators. The system will launch on SpaceX Starmind satellites as early as 2027. SpaceX received FCC approval for up to 1 million Starmind satellites; Musk targets 30 Starship launches per day by 2030. The pitch: unlimited solar power, radiative cooling in vacuum, and inference capacity closer to satellite sensors for geospatial AI (wildfire suppression, climate monitoring). Nvidia GeoNeMo toolkit and cuGeo/cuRF libraries extend CUDA to orbit. Skeptics abound: Gartner's Bill Ray calls orbital data centers "simply not a practical idea" — heat dissipation in vacuum is hard, collision-avoidance maneuvers add complexity, and a 1M-satellite constellation with 5-year lifespans implies ~23 reentries per hour, potentially 44 tons of atmospheric dust daily. HPE's Mark Fernandez counters that "sustained investment and industry collaboration can solve" the engineering challenges. Nvidia expects first Kyber Galaxy units in H2 2027.

**Verdict:** Read in full — a credible reference architecture for space-based compute backed by the two most consequential players in AI infrastructure, even if the economics remain unproven. [Read the original](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)

### 7. EU AI Act nudifier ban takes effect — but 18 of 27 member states lack enforcers

*European Commission · 4 min read · Need to know*

From December 2, the AI Act prohibits AI systems that generate non-consensual intimate images (including "nudification" apps) and child sexual abuse material. Providers may not place such systems on the EU market without "reasonable and adequate" safeguards (data cleaning, refusal training, prompt guardrails, output filters, abuse detection). Deployers using systems for this purpose are also liable. Fines reach €35 million or 7% of global turnover. The Commission sent DSA information requests to Google Play, Apple App Store, Google Search, and Meta on day one. Draft guidelines are open for comment until January 8, 2027. Enforcement reality: as of September, only 9 of 27 member states had designated market-surveillance authorities; Austria, Belgium, and Croatia still have none. Heise found 9 of the 10 most popular nudifier sites in the EU still accessible on launch day with no effective safeguards. Germany only named the Federal Network Agency as its coordinator in late November; capacity is "being built up gradually." The Commission's AI Office handles large-platform enforcement; national authorities cover smaller operators — many based outside the EU, using Cloudflare, Google logins, and mainstream payment rails.

**Verdict:** Read in full — regulation with teeth but a hollow enforcement apparatus on day one, creating an immediate compliance gap for platforms and developers. [Read the original](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply)

### 8. OpenAI preprint claims matrix multiplication exponent ω = 9/4, settling a 57-year problem

*OpenAI Math Repository · 5 min read · Discovery*

An unnamed internal OpenAI model authored a 111-page preprint dated November 24 proving that the matrix multiplication exponent ω equals exactly 9/4 (2.25) over every field. The paper supplies a matching lower bound for formal arithmetic circuits — at least ⌈n^(9/4)/2⌉ nonscalar multiplications/divisions for n×n matrices — pairing with an October OpenAI upper bound and subsequent extensions to all fields. A Lean formalization covers division-free circuits. If the proof holds, the long-standing conjecture that ω = 2 (i.e., O(n²⁺ε) operations) is false. The previous best published upper bound was ~2.371177 (August 2026); Strassen's 1969 breakthrough gave log₂7 ≈ 2.807. Progress typically advances by thousandths; this is a 5% leap in a single step. The result is credited to an AI system, not human researchers. Verification is ongoing; the Lean scope is narrower than the main theorem. Clément Canonne on Bluesky: "Common sense is dead, ω=2.25."

**Verdict:** Read in full — potentially the largest single improvement in algebraic complexity since 1979, authored by an AI, with formal verification underway. [Read the original](https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026)

### 9. Samsung's humanoid robot uses Galaxy Fold hinge tech for factory-ready hands

*Seoul Economic Daily · 4 min read · Discovery*

Samsung demonstrated its first in-house humanoid prototype to its board on November 26 and confirmed a CES 2027 unveiling. The Robotics eXperience (RX) unit, created in July reporting directly to co-CEO Roh Tae-moon, focused the demo on whole-body control and precision manipulation — not dancing or backflips. The differentiator: robotic hands built using the ultra-precision machining and assembly expertise from Galaxy foldable phone hinges. Actuators connect directly to each finger joint, enabling in-hand rotation and re-grasping. A flexible display (from the foldable line) shows status and enables human interaction. Samsung is developing two models: a compact version for complex tasks and a human-sized model for higher-force manufacturing work. The company aims to deploy humanoids across its own factories by 2030. Independent director Cho Hye-kyung, a 30-year robotics veteran, scrutinized the differentiation at each demo stage. LG will also show an upgraded CLOiD home robot at CES 2027.

**Verdict:** Read in full — a manufacturing-first humanoid strategy that repurposes consumer-electronics IP for the hardest problem in robotics: dexterous, reliable hand manipulation. [Read the original](https://en.sedaily.com/business/2026/11/29/samsung-uses-galaxy-fold-hinge-tech-to-build-robot-hands)

### 10. Binance commits $10M to post-quantum crypto migration across the industry

*Binance Blog · 3 min read · Worth knowing*

Binance announced a Post-Quantum Support Program with an initial $10 million commitment (more to come) funding three tracks: open-source developers and cryptography researchers on Bitcoin Core, Ethereum, and other major chains; migration tools including engineering guides, compatibility testing, and audit methodologies; and migration pilots on live projects, with results released open-source. Grants are awarded by an independent external review committee with conflict-of-interest recusal; amounts and recipients will be public; annual third-party audits. Binance also began precautionary cold-wallet migration to addresses whose public keys have never appeared on-chain. The exchange states there is "no public evidence that a quantum computer can break the signature algorithms used by Bitcoin, Ethereum or other major networks" and that AI advances are accelerating cryptanalytic research. The program collaborates with the Ethereum Foundation and other post-quantum efforts.

**Verdict:** Skim — the largest exchange putting serious capital behind an ecosystem-wide migration that every chain will eventually need, but timelines remain uncertain. [Read the original](https://www.binance.com/en/support/announcement/detail/b22b2ee7892c40daa7033f7c9298955a)

### 11. India AI startup funding surges to $219M across 18 deals in week ending Dec 4

*CEO VINE / AI Post India · 3 min read · Worth knowing*

Indian startups raised ~$219 million in the week of Nov 30–Dec 4, led by Astrobase Space Technologies ($75M Series A, Peak XV Partners) and FarMart ($35M Series C, Impact Fund Denmark). AI and deeptech attracted multiple rounds: Soket AI closed a $27M seed round led by the government's IndiaAI Mission (₹177 crore largely in compute credits for 1,000+ H100 GPUs, targeting a 120B-parameter model); Ripik.ai raised $14M Series B (Gaja Capital) for Vision AI in steel, cement, and mining; Ixana secured $16M seed (10x Founders Fund) for semiconductor tech; NeuralGarage ($3M Series A) and Isomorph AI ($3.5M seed, RTP Global) also closed. Nuva, an AI CPU startup, raised $200M Series A (Coatue, Arm) the prior week. IndiaAI Mission has selected 12 organizations to build foundation models domestically.

**Verdict:** Skim — government-backed compute subsidies (IndiaAI Mission) are becoming a de facto lead investor in Indian foundation-model startups, shifting the capital structure from pure venture to hybrid public-private. [Read the original](https://www.ceovine.com/india-startup-funding-weekly-update-30-nov-4-dec-2026)

### 12. US BIS interim final rule makes customer ownership an export-control trigger for AI data centers in SE Asia

*Watson Farley & Williams / Rajah & Tann Asia · 3 min read · Worth knowing*

Effective November 19, a new BIS "Remote Access Rule" requires licenses for supplying advanced AI chips to data centers in Indonesia, Malaysia, Singapore, Brazil, and Thailand when the end-user or its ultimate parent is not US-headquartered. The rule treats customer ownership as an export-control question: if a data center's customers include entities on the Entity List or in arms-embargoed countries, the chip supply itself becomes licensable. The rule is an interim final rule subject to comment until January 19, 2027. Legal analyses warn that changing where a model is deployed, trained, or accessed by a customer may materially alter the regulatory analysis and economics of transactions. China simultaneously proposed adding 23 AI technologies to its restricted export catalogue.

**Verdict:** Skim — a significant expansion of US export-control reach that turns data-center tenancy into a compliance variable for chip buyers and cloud operators across Southeast Asia. [Read the original](https://www.wfw.com/articles/ai-data-centres-in-asia-when-your-customers-trigger-a-us-export-licence/)

## Quick hits

- A. **Amazon Trainium3SR** SRAM inference chip hits 2,200 tok/s on Ergo model; AWS custom silicon run rate exceeds $25B; Trainium4 targets 10× compute in H2 2027. [link](https://ashutoshai.com/ai-compass/2026/12/01/amazon-trainium3sr-sram-inference-chip-trainium4)
- B. **Amazon signs 120-launch contract with Blue Origin** for 5,000+ Gen-2 Kuiper satellites starting 2029; $2B Washington-state satellite production and R&D facilities. [link](https://www.aboutamazon.com/news/company-news/amazon-news-today-top-stories-company)
- C. **Character.ai bankruptcy**: 42 state AGs block sale of 21M users' chat histories (2.1M minors); Disney and Smirks & Pangs bids at $32M and $20M. [link](https://www.theverge.com/ai-artificial-intelligence/1049050/character-ai-moves-ahead-with-selling-its-assets-despite-pushback-from-state-ags)
- D. **Samsung and LG both unveiling humanoid robots at CES 2027** (Jan 6–9): Samsung factory-focused with Fold-hinge hands; LG home-focused CLOiD upgrade. [link](https://www.koreatimes.co.kr/business/companies/20261204/samsung-lg-to-showcase-humanoid-robots-at-ces-2027-with-different-focus)
- E. **US F-16 pilot downed near Strait of Hormuz**; pilot in good condition. [link](https://www.business-standard.com/author/reuters)
- F. **Bitcoin down ~13–20%** month-to-date on encryption fears after NSA/OpenAI/Anthropic warnings; briefly near two-year low. [link](https://www.dawn.com/authors/422/reuters)
- G. **Roche activates security protocols** after possible cyber attack. [link](https://www.reuters.com/business/healthcare-pharmaceuticals/roche-activates-security-protocols-after-potential-cyber-attack-2026-12-04/)
- H. **OpenAI trails internal Q4 revenue targets**, per WSJ. [link](https://www.reuters.com/business/openai-trails-internal-fourth-quarter-revenue-targets-wsj-reports-2026-12-04/)
- I. **Portugal could attract $28B data center investment by 2032**, industry group says. [link](https://www.reuters.com/technology/portugal-could-attract-28-billion-data-centre-investment-by-2032-industry-says-2026-12-04/)
- J. **Tidal bans AI-generated music** from Dec 9 (27–29M tracks), first streaming platform to exclude fully AI tracks from subscription payouts. [link](https://variety.com/2026/music/news/tidal-bans-ai-generated-music-tracks-1236956924/)

## Long read

**Nvidia signs on to Elon Musk's space datacenter pipe dream**, *The Register* — A skeptical, deeply reported take on Kyber Galaxy/Starmind from the only outlet that consistently treats orbital data centers as an engineering-economics problem rather than a press-release opportunity. Gartner's Bill Ray: "It is much cheaper to build them on Earth, literally anywhere." The thermal, orbital-debris, and atmospheric-pollution numbers are unsparing. [Read the original](https://www.theregister.com/off-prem/2026/12/01/nvidia-signs-on-to-elon-musks-space-datacenter-pipe-dream/5313789)