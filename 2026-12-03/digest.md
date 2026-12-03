---
date: 2026-12-03
lead: Jensen Huang's 12-hour congressional testimony admits chip diversion to China
window: 24h
---
# Signals: Thursday, 03 Dec 2026
> Nvidia's CEO承认 chips reached China; Amazon drops Ergo open-weight model; Google launches Gemini 4 Live; Jeff Dean raises $1.2B seed; Motional goes driverless in Vegas; Character.ai sells for $24.7M.

## 1. Jensen Huang's 12-hour congressional testimony admits chip diversion to China

*TechCrunch · 18 min read · Lead*

Nvidia CEO Jensen Huang testified for nearly 12 hours behind closed doors before the House Foreign Affairs Committee and the House Select Committee on China on Tuesday. Under oath, Huang acknowledged that Nvidia chips had been diverted to China—contradicting his 2025 sworn statement that there was "no evidence of any AI chip diversion." House Foreign Affairs Chair Brian Mast criticized Huang for "willful blindness," noting he repeatedly answered basic questions with "I do not recall" or "I don't know," including how many chips Nvidia sold to Singapore-based intermediary Megaspeed, whether Megaspeed had subsidiaries, what due diligence Nvidia performed, why it stopped selling to Megaspeed, and how much revenue those sales generated.

Reuters reported this week that Megaspeed recorded $13.3 billion in contracts for Nvidia hardware subject to U.S. export controls on China, with links to Alibaba unit Inspur. Huang also admitted to leaving his devices—a smartphone and PC—alone with Alice Huang (the alleged Chinese intelligence asset with whom he had an affair) at least once while in China. He testified to "sporadic" communication with her from late 2023 until a few months ago and said he doesn't know her alleged husband, Kang Wei. Rep. Ro Khanna confirmed Huang admitted Vice President JD Vance called Nvidia's board to advocate for his reinstatement after his brief ouster.

Nvidia General Counsel Tim Teter faced his own closed-door session Wednesday; Huang repeatedly deflected compliance questions to Teter. The committees' readouts signal Washington is entering a more restrictive phase of semiconductor and AI policy. Secretary of State Marco Rubio stated the U.S. needs to know "why that happened, how that happened, so that there's accountability, but more importantly, so that it never happens again." Nvidia shares fell 3.2% Tuesday; the Philadelphia Semiconductor Index dropped 2.6%.

**Verdict:** Read in full — the most consequential AI governance story of the year, with direct implications for export controls, corporate accountability, and U.S.-China tech competition. [Read the original](https://techcrunch.com/2026/12/02/nvidia-ceo-jensen-huangs-hearing-in-a-word-yikes)

## Also today

### 2. Amazon launches Ergo, its first open-weight model, plus Trainium3SR inference chip

*TechCrunch · 8 min read · Core*

Amazon released Ergo, a 1.1-trillion-parameter open-weight model for coding and agentic workflows, marking the first major release from its AI unit since the December 2025 reorganization under AI czar Peter DeSantis. The model ranks first among U.S. open-weight models on Amazon's internal coding benchmarks, with 55 billion active parameters per token via mixture-of-experts architecture. Weights are available on Hugging Face; pricing on Bedrock is $1 per million input tokens and $3 per million output tokens. Amazon claims 400+ output tokens per second on Bedrock.

Simultaneously, Amazon unveiled Trainium3SR, a new chip system pairing Trainium3 with a specialized SRAM-based decode chip that hits up to 2,200 output tokens per second on Ergo—nearly 5x the speed of Trainium3 alone. Trainium3 handles compute-heavy prefill while the SRAM chip takes over memory-bound decode. Trainium3SR is in limited preview; Trainium4 is tracking 10x Trainium3's compute and 5x memory bandwidth, targeting H2 2027. The dual strategy—open models + custom silicon—mirrors Amazon's cloud playbook: commoditize the model layer to drive demand for its differentiated infrastructure.

**Verdict:** Read in full — Amazon's most credible AI move yet, combining open weights with a genuine hardware moat. [Read the original](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust)

### 3. Google launches Gemini 4 Live with proactive video and 3x speed boost

*The Verge · 6 min read · Core*

Google released Gemini 4 Live, a voice model responding three times faster than its predecessor, alongside a "proactive video" capability that analyzes live camera feeds or screen shares and alerts users when something changes—without waiting to be asked. Aira, a service for blind and low-vision users, is already testing it to describe surroundings and identify objects as they enter the frame. The feature is available in AI Studio and the Gemini Live API. Gemini 4 Live Translate cuts translation latency from over three seconds to two seconds. Developers can adjust "thinking levels" to trade latency for reasoning depth. The launch precedes Google's smart glasses debut on December 10, which will use Gemini for visual identification, directions, and translation. All audio carries SynthID watermarks.

**Verdict:** Read in full — proactive video shifts AI from reactive to ambient; the glasses integration is the real product story. [Read the original](https://www.theverge.com/tech/1048977/google-gemini-4-live-launch)

### 4. Jeff Dean's Discovery Loop raises $1.2B seed round, largest ever

*TechCrunch · 7 min read · Core*

Google's former chief scientist Jeff Dean, along with co-founders Sanjay Ghemawat, Quoc Le, and Oriol Vinyals, raised a $1.2 billion seed round for Discovery Loop, a public benefit corporation aiming to "bring the benefits of science and technology to the world much faster" using AI to conduct research experiments. The round was led by Radical Ventures and Khosla Ventures, with participation from Lightspeed, Kleiner Perkins, Doerr Capital, Alphabet, and 200+ angels including Geoffrey Hinton, Yann LeCun, John Hennessy, Jennifer Doudna, Fei-Fei Li, and Vint Cerf. The $435M post-money valuation implies investors are betting on a tenfold productivity leap from AI-augmented top-tier researchers. Dean noted Discovery Loop uses agents to automatically improve its own models, infrastructure, and subproblems—echoing Satya Nadella's observation that programmers now build systems that let AI build products.

**Verdict:** Read in full — a signal that the "AI for science" thesis has moved from theory to capital allocation at unprecedented scale. [Read the original](https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed)

### 5. Motional launches fully driverless robotaxis in Las Vegas via Uber

*TechCrunch · 6 min read · Core*

Hyundai-majority-owned Motional began fully driverless robotaxi service in Las Vegas through the Uber app on Wednesday—no safety driver, no standalone app, no waitlist. Riders requesting UberX, Comfort, Electric, or Comfort Electric may be matched with a Hyundai Ioniq 5 robotaxi at no extra cost. Motional CEO Laura Major emphasized serving "everyday riders, not just early adopters." Amazon's Zoox also operates driverless in Vegas via its own app and Uber, making Vegas the first U.S. city with two driverless partners on Uber. The Nevada Transportation Authority approved permits for Tesla, Uber, and Waymo to deploy up to 7,000 robotaxis in Clark County over 12 months. Motional's launch follows a two-year "AI-first" technology overhaul after pausing its original 2022 commercialization plan.

**Verdict:** Read in full — the first mainstream, no-friction robotaxi experience in the U.S.; Uber's multi-partner model is the template. [Read the original](https://techcrunch.com/2026/12/02/uber-speeds-up-robotaxi-push-as-motional-goes-driverless-in-las-vegas)

### 6. Character.ai sells assets for $24.7M in bankruptcy; state AGs object

*The Verge · 5 min read · Core*

Character.ai's bankruptcy auction awarded its brand, website, apps, and assets to "Smirks and Pangs"—a newly formed firm with undisclosed ownership and financing—for $32 million. Disney separately won a $20 million bid for some IP licenses. The sale proceeds ($24.7M cash for the app and ongoing business, per Reuters) exclude data from users under 18. Forty-two state attorneys general opposed the sale, arguing it circumvents their investigation into whether the platform harmed minors. Character.ai claims the transaction doesn't involve selling minor data and Smirks and Pangs will continue operating the platform. The saga highlights the unresolved tension between AI companion platforms, user data (especially minors'), and bankruptcy law.

**Verdict:** Read in full — a precedent-setting case for AI consumer apps, data ownership, and regulatory enforcement. [Read the original](https://www.theverge.com/ai-artificial-intelligence/1049050/character-ai-moves-ahead-with-selling-its-assets-despite-pushback-from-state-ags)

### 7. Ora raises $75M to make the web navigable by AI agents

*TechCrunch · 6 min read · Core*

San Francisco startup Ora emerged from stealth with $75M (seed led by Sequoia and Index; Series A led by Bessemer) at a $435M valuation to solve the "agent tax": AI agents navigating human-designed websites consume 45x more tokens than on agent-optimized sites. Ora's tool scores websites on agent usability, identifies friction points, and helps businesses adapt without rebuilding. Angels include Andrew Ng, Marc Benioff, Dharmesh Shah, Aravind Srinivas, and Guillermo Rauch. CEO Assaf Elovic previously co-founded Tavily (acquired by Nebius). The bet: as agents become primary web users, the internet's architecture must invert.

**Verdict:** Read in full — a credible thesis on the next web infrastructure layer; the investor roster signals conviction. [Read the original](https://techcrunch.com/2026/12/02/sequoia-index-and-bessemer-back-oras-75m-bet-to-make-the-web-ready-for-ai-agents)

### 8. Amazon agrees to $20M California settlement over hazardous waste dumping

*Ars Technica · 4 min read · Need to Know*

Amazon will pay California $20 million to settle claims it illegally disposed of hazardous waste (aerosol cans, electronics, batteries, garden chemicals), medical waste, and confidential customer records at 25 facilities across six counties since 2017. Inspectors found thousands of violations; seven district attorneys joined AG Rob Bonta. Amazon admitted no guilt but has "significantly reduced violations" since 2020. The settlement requires a third-party waste audit program for five years, weekly visual inspections of centralized hazardous waste areas, annual full trash-compactor audits at 10% of facilities, and mandatory shredding of personal data before disposal. Sacramento DA Thien Ho stated Amazon's dumping "caused damage to our environment."

**Verdict:** Skim — important for Amazon operations and ESG tracking, but the practices predate 2020 reforms. [Read the original](https://arstechnica.com/tech-policy/2026/12/amazon-to-pay-20m-to-settle-california-fight-over-hazardous-waste-dumping)

### 9. Topological nanowires (niobium phosphide) conduct better as they get thinner — beating copper

*Ars Technica · 7 min read · Discovery*

Stanford researchers created nanowires from niobium phosphide, a topological semimetal whose resistivity *decreases* as width shrinks—opposite to copper. At 6nm width (9 nm² cross-section), resistivity measured 18 µΩ·cm, roughly 10x bulk copper but copper cannot be made this thin. The wires carry 400+ MA/cm² before electromigration failure vs. ~100 for copper. The top-down fabrication (sputtering + e-beam lithography at ≤400°C) is CMOS-compatible. Copper's electron mean free path (~40nm) causes surface scattering below 20nm; topological semimetals conduct via spin-polarized surface states immune to non-magnetic defects. Challenges remain: sapphire substrate must be replaced with silicon/oxide, and the niobium seed layer needs thinning or removal.

**Verdict:** Read in full — a materials breakthrough targeting the interconnect bottleneck that has limited chip scaling since the 180nm node. [Read the original](https://arstechnica.com/science/2026/12/building-nanowires-that-conduct-better-as-they-get-thinner)

### 10. Perplexity fends off autonomous AI hacker using Cairn framework

*TechCrunch · 5 min read · Discovery*

For the first week of November, Perplexity defended against an AI-powered attack using the open-source Cairn harness (similar to the Artex framework). The attacker spent days gathering credentials, then spammed privilege-escalation attempts to hijack Perplexity's Amazon Bedrock account. Perplexity located a publicly exposed command-and-control server, gaining a comprehensive view of the campaign. At least two other unnamed companies ("Company A" and "Company B") were similarly targeted, all aiming to compromise frontier model access. The incident illustrates how autonomous agents can execute persistent, multi-stage attacks with minimal human direction.

**Verdict:** Read in full — the first detailed postmortem of an AI-vs-AI cyberattack; Cairn/Artex frameworks lower the barrier for autonomous offense. [Read the original](https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens)

### 11. Nvidia to supply 200K+ chips to Israel; U.S. approves 300K chips for Qatar

*WSJ · 4 min read · Worth Knowing*

Nvidia will deploy over 200,000 Blackwell and Rubin GPUs across Israeli AI factories through 2030, days after the U.S. authorized up to 300,000 advanced chip exports to Qatar through 2028. The deals expand U.S. AI compute presence in the Middle East while the Huang testimony dominates headlines. Nvidia also announced expanded national security and export compliance programs post-hearing.

**Verdict:** Skim — geopolitically significant but overshadowed by the China diversion story. [Read the original](https://www.wsj.com/tech/israel-qatar-to-get-up-to-500-000-u-s-made-chips-combined-for-ai-build-out-d9eddc78)

### 12. Jio Platforms and Accenture form $480M joint venture for U.S. enterprise AI

*TechCrunch · 4 min read · Worth Knowing*

Reliance's Jio Platforms and Accenture each commit $240M to a JV developing AI products for enterprise automation in the U.S. and Europe, targeting mid-to-late 2027 launch. Products will be tested within Reliance's telecom, retail, and energy businesses first. Senthil Ramani (ex-Accenture chief offerings officer) will lead. The venture licenses tech from both parents and aims for "specific business outcomes up front." Jio previously partnered with Meta ($100M JV for Llama-based enterprise AI in India) and Google (Jamnagar cloud region). Accenture brings 9,000+ global clients.

**Verdict:** Skim — ambitious but distant (2027); execution risk high given Jio's mixed track record in global enterprise software. [Read the original](https://techcrunch.com/2026/12/02/ambanis-jio-takes-aim-at-the-u-s-enterprise-ai-market-in-480m-venture-with-accenture)

## Quick hits

- A. Bernie Sanders declares AI a "national emergency" on Senate floor, cites Bengio, Hinton, Amodei, Musk; calls for pause on advanced AI and ban on superintelligence. [link](https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity)
- B. Twitch CEO Dan Clancy steps down after four years; no successor named; Amazon's Steve Boom says "more news very soon." [link](https://www.theverge.com/tech/1048855/twitch-ceo-dan-clancy-stepping-down)
- C. Business Insider cutting ~25% staff as AI upends web traffic; digital publisher restructuring. [link](https://www.reuters.com/business/world-at-work/business-insider-cut-25-staff-ai-reshapes-web-traffic-2026-12-02)
- D. Mastodon 5.0 launches with pop-out composer, Inter font, Phosphor icons, theme colors, AI crawler blocking by default. [link](https://www.theverge.com/tech/1048839/mastodon-redesign-5-update)
- E. Instagram bans "unlabeled realistic AI content" from recommendations; expands labeling to photorealistic images. [link](https://www.theverge.com/tech/1048699/instagram-unlabeled-ai-content-recommendations-blocked)
- F. OpenAI and SpaceX reach deal to bring OpenAI models to Grok Build (formerly Cursor). [link](https://www.reuters.com/business/media-telecom/openai-spacex-reach-deal-bring-openai-models-grok-build-2026-12-03)
- G. C3.ai withdraws full-year forecast amid shift to new "C3 Code" business model. [link](https://www.reuters.com/technology/c3ai-withdraws-full-year-forecast-it-shifts-new-c3-code-business-model-2026-12-02)
- H. Samsung to debut first humanoid robot prototype at CES 2027, targeting factory deployment. [link](https://www.reuters.com/world/asia-pacific/samsung-electronics-gears-debut-first-humanoid-robot-2026-11-29)
- I. Arcee AI releases Trinity Mini, 26B MoE (3B active) reasoning model, Apache 2.0, trained on 10T tokens with Datology on 512 H200s. [link](https://tldr.tech/story/357d2e7b-62ad-4d32-a4f4-a59171dfea0d)
- J. SpaceX to deorbit ~1,000 Starlink satellites under new continuous-ground-contact rule; reentries over open ocean. [link](https://tldr.tech/hardware/2026-12-02)

## Long read

**The matrix multiplication exponent is 9/4**, OpenAI Math preprint, 25 min read. OpenAI researchers formalized a proof in Lean that the matrix multiplication exponent ω = 9/4 (2.25), improving on the previous best bound of 2.37286. The result combines laser method improvements with new combinatorial constructions. If verified, it brings the theoretical limit closer to the optimal ω = 2. [link](https://github.com/openai/math/tree/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026)