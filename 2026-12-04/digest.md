---
date: 2026-12-04
lead: Nvidia CEO Jensen Huang grilled by Senate over China chip smuggling and spy affair
window: 24h
---
# Signals: Friday, 04 Dec 2026
> Nvidia's CEO admits advanced chips reached China; Big Tech and NSA sound alarm on AI-accelerated encryption threats; Cloudflare pulls post-quantum deadline to 2027; Amazon launches Ergo open-weight model; OpenAI rolls out Dots agents to Plus tier worldwide.

## 1. Nvidia CEO Jensen Huang grilled by Senate over China chip smuggling and spy affair

*NPR · 18 min read · Lead*

Nvidia CEO Jensen Huang publicly acknowledged for the first time that his company's most advanced AI chips have been smuggled into China, reversing years of denials, during a contentious three-hour hearing before the Senate Banking Committee on Thursday. Lawmakers from both parties attacked Huang's judgment, truthfulness, and fitness to lead the world's largest chipmaker. "Your judgment, your trustworthiness, your truthfulness, is coming into serious doubt today," said Democratic Sen. Catherine Cortez Masto. Republican Chairman Tim Scott told Huang: "If national security was jeopardized, wittingly or unwittingly, you can be part of the cleanup crew or the cover-up crew."

The hearing centered on two intertwined scandals: the diversion of Nvidia's restricted chips to China via Singapore-based Megaspeed, and Huang's affair with Alice Huang, a Megaspeed executive whom U.S. officials say had contact with China's Ministry of State Security. Huang testified the relationship began in late 2024 and ended in late 2025 or early 2026, and he continued it even after Nvidia placed Megaspeed on a "no-sell" list in June 2025 following a U.S. government investigation. When pressed on when he learned of the no-sell decision and whether he discussed it with Alice Huang, Huang repeatedly said he could not recall. "For one of the most powerful, smartest CEOs this country has ever produced, you seem to not have any recall of a lot of things that are going to be very inconvenient," said Sen. Ruben Gallego.

Democrats focused heavily on Huang's ties to the Trump administration. Nvidia donated $25 million to the White House ballroom project; Huang traveled to China with President Trump on Air Force One; and the board reinstated Huang in November after lobbying from the White House. Huang confirmed Trump called him twice during his 11-day ouster, and Vice President JD Vance offered assurances that Huang's return posed no national security risk. Trump posted on Truth Social during the hearing calling Huang "the 'Babe Ruth' of the very important Chip Industry." Huang also admitted for the first time to a separate affair with a Nvidia subordinate, which he said prompted his November 12 resignation.

Senators signaled this is the beginning of sustained oversight. They discussed subpoenaing Nvidia's board and Commerce Secretary Howard Lutnick, and plan hearings on tightening export controls. The Justice Department has issued subpoenas to Nvidia as part of an export-control investigation, though the company is not viewed as a target. Nvidia shares closed down 0.8% Thursday; they are down 40% from their peak two months ago and 10% since Huang's reinstatement.

**Verdict:** Read in full — defining moment for U.S. chip policy, AI geopolitics, and corporate accountability. [Read the original](https://www.npr.org/2026/12/03/nx-s1-6062183/takeaways-nvidia-jensen-huang-senate-testimony)

## Also today

### 2. Eight tech giants join NSA in urgent call for post-quantum encryption migration

*Al Jazeera · 12 min read · Core*

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued an extraordinary joint statement Wednesday night urging organizations to "accelerate the migration as soon as possible" to NIST's post-quantum cryptography standards. The call followed an NSA advisory stating that frontier AI companies had disclosed "recent discoveries that impact the security of some cryptographic systems currently in use," posing a "significant threat" to networks holding sensitive information. Cloudflare CEO Matthew Prince wrote on X: "Do not ignore this. Do not underestimate it. Yes, we were briefed on something. Yes, it's a big deal. No, we can't give you all the details yet. But it is urgent to move encrypted systems to post-quantum (maybe more appropriately called post-AI) standards."

A separate joint statement from NSA, CISA, and the Office of the National Cyber Director said the advances "do not present an immediate and widespread threat" but urged "expeditious upgrade" of cybersecurity standards. The coordinated warning came days after Anthropic published four theoretical papers describing a quantum algorithm that attacks the structured lattice mathematics behind ML-KEM and ML-DSA — the two NIST post-quantum standards finalized in 2024. Anthropic and the independent Cryptography Incident Review Group (CIRG) both stressed the attack requires "galactic" computational resources (far beyond 2^1000 quantum operations) and poses no practical threat to deployed parameter sets. Bitcoin fell 14% to a two-year low near $50,000, dragging total crypto market cap below $2 trillion, as investors reacted to fears that AI-accelerated cryptanalysis could shorten the timeline for encryption vulnerability.

**Verdict:** Read in full — rare coordinated Big Tech+government signal that AI-driven cryptanalysis risk has moved from theoretical to operational urgency. [Read the original](https://www.aljazeera.com/economy/2026/12/3/tech-giants-urge-shift-to-post-quantum-encryption-after-us-govt-warning)

### 3. Cloudflare accelerates full post-quantum migration to 2027, cites AI-accelerated research

*Cloudflare Blog · 10 min read · Core*

Cloudflare announced "Project Quantum Leap," moving its deadline for full post-quantum cryptography readiness from 2029 to the end of 2027. The company said AI-accelerated research, not quantum computers alone, is the "second reason" driving the compressed timeline. "When we started upgrading to post-quantum cryptography in 2016, the reason was quantum computers. AI-accelerated research has given us a second reason, and a reason to move faster," the company wrote. Cloudflare already protects 73% of browser-generated connections with post-quantum encryption via the hybrid X25519MLKEM768 key agreement, but those connections still use classical certificates for authentication — the harder half of the migration.

The new quarterly milestones: by end of 2026, all key internal components (including the internal certificate authority) support post-quantum cryptography; Q1 2027, readiness to issue post-quantum Merkle Tree Certificates (MTCs); Q2 2027, post-quantum JWT tokens, TLS, and SSH across internal and customer-facing interfaces; by end of 2027, all products and internal infrastructure fully post-quantum, with critical vendors mandated to meet the same standard. Cloudflare shares rose 10-12% on the announcement; smaller post-quantum specialists SEALSQ and Arqit climbed over 30% pre-market. The company emphasized it cannot finish alone — the 2027 date depends on standards bodies, third-party vendors, and open-source projects upgrading in lockstep.

**Verdict:** Read in full — infrastructure provider sets the pace for the entire web; two-year compression signals AI-cryptanalysis risk is now a planning assumption, not a distant threat. [Read the original](https://blog.cloudflare.com/project-quantum-leap)

### 4. Amazon launches Ergo: first open-weight frontier model for agents, 1.1T MoE at $1/$3 per M tokens

*AWS Blog · 11 min read · Core*

Amazon unveiled Ergo, its first internally developed open-weight foundation model, at AWS re:Invent. Ergo is a 1.1 trillion-parameter mixture-of-experts transformer with 55 billion active parameters per token, a 1 million-token context window, and 128K max output. It generates over 400 output tokens/second on Amazon Bedrock (2,200 in "Turbo" limited preview) and is priced at $1 per million input tokens, $3 per million output tokens — roughly 10% the cost of comparable proprietary models. Ergo ranks first among U.S. open-weight models on all seven coding benchmarks tested (DeepSWE, FrontierSWE v2, Terminal-Bench 4.0, ProgramBench, plus three internal FMR-Bench benchmarks) and outperforms GPT-5.5 and Opus 4.8 on held-out real-world tasks from Amazon's retail and chip-design workloads.

The model was trained in 11 months on AWS Trainium clusters with 96% pretraining goodput using fault-tolerant, bitwise-deterministic infrastructure. Weights are available under the Amazon Ergo Open-Weights License (free, commercial use permitted with acceptable-use policy) on Hugging Face in MXFP4, MXFP8, and BF16 formats (626 GB, 1.17 TB, 2.22 TB respectively). Day-zero serving support exists in SGLang and Miles on NVIDIA Vera Rubin, GB300, B300, B200, and AWS Trainium3. Amazon positions Ergo as an "agentic reasoning model built for real-world work" — long-horizon software engineering and autonomous agent tasks where speed and cost per task matter more than raw benchmark ceiling.

**Verdict:** Read in full — AWS enters the open-weight arena with a model optimized for the agent economy; pricing and throughput target the enterprise "exhaust" problem Microsoft first highlighted. [Read the original](https://www.aboutamazon.com/amazon-ergo)

### 5. OpenAI rolls out Dots agents to ChatGPT Plus worldwide, adds Wallet and Europe access

*OpenAI Blog · 10 min read · Core*

OpenAI expanded its Dots always-on agents from the $100/mo Pro tier to the $20/mo Plus tier globally, including the European Economic Area, UK, and Switzerland. Dots are proactive assistants with their own cloud computer and browser that can maintain ongoing responsibilities across conversations — monitoring bills for price increases, tracking sales pipelines, flagging scheduling conflicts, and executing multi-step tasks via 10,000+ plugins (Slack, Gmail, Figma, OpenTable, Instacart, Atlassian, etc.). The rollout includes a redesigned mobile app with a dedicated Dots tab, Activity view for monitoring background tasks, and ChatGPT Wallet (U.S. Plus/Pro only) for agent-initiated purchases with American Express, Chase, Mastercard, and Visa — every transaction requires user approval, and card details stay hidden from both the agent and merchant.

Dots are powered predominantly by GPT-6.2 Sol for Plus users, with temporarily extended usage limits that OpenAI says "may go down in the future." Enterprise workspaces get Dots enabled by default at no extra charge through January 13, 2027; billing starts January 14. OpenAI also reversed its earlier plan to cut off Cursor (now Grok Build, owned by SpaceX/xAI) from its models, announcing a new agreement with stronger usage protections. The system card for expanding Dots to Plus shows GPT-6.2 Sol had the fewest high-severity improper actions in consumer and workplace evaluations across all models tested, with 100% safe completions on emotional reliance, mental health, and self-harm categories.

**Verdict:** Read in full — agentic AI crosses the mass-market price threshold; Wallet and plugin ecosystem signal OpenAI's bid to own the consumer agent layer. [Read the original](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt)

### 6. Waymo in talks for $140B tender offer led by Blackstone and Sequoia

*Bloomberg · 6 min read · Core*

Alphabet's Waymo is discussing an employee tender offer valuing the self-driving company at approximately $140 billion, up from $126 billion in its February 2026 funding round (which raised $16 billion led by Dragoneer, DST Global, and Sequoia). Blackstone and Sequoia Capital are in talks to co-lead the roughly $500 million offer, though the amount could change. Waymo operates fully driverless robotaxi services in Phoenix, San Francisco, Los Angeles, and Austin, with a fleet that has completed over 4 million rider-only trips. The valuation increase reflects continued investor confidence in Waymo's commercial trajectory despite broader AV sector headwinds; the company's latest funding round valued it at nearly 3x its October 2024 mark (~$45B). Alphabet remains the majority shareholder; outside investors include Silver Lake, Andreessen Horowitz, Mubadala, and T. Rowe Price.

**Verdict:** Skim — valuation milestone for the AV leader, but tender mechanics and early-stage talks limit immediate signal. [Read the original](https://www.bloomberg.com/news/articles/2026-12-03/waymo-in-talks-for-about-140-billion-value-in-tender-offer)

### 7. Salesforce misses Q4 revenue outlook despite Q3 beat; SaaS AI monetization doubts deepen

*Reuters · 8 min read · Need to know*

Salesforce shares fell 10.5% Thursday after the company forecast Q4 revenue of $12.14–12.29 billion, below the $12.34 billion consensus, even as Q3 revenue rose 13% to $11.63 billion and adjusted EPS of $4.14 beat $3.45 estimates. The miss on current remaining performance obligations (cRPO) growth — guided at 9% vs. expectations of low-double-digits — signaled that the company's costly AI push (10+ acquisitions this year, including OpenAI partnership) has yet to translate into accelerated near-term growth. Snowflake, Workday, Autodesk, and Intuit all fell 5%+ in sympathy. Bernstein analysts warned: "With all the AI concerns across software, and especially SaaS, the slowing in the core business and the lack of expected acceleration, Salesforce's result is not just going to overhang Salesforce, it is going to have a negative impact on SaaS names." Operating cash flow fell 29% to $1.6B; free cash flow fell 33% to $1.5B. Salesforce maintains a $63B FY2030 revenue target and Rule of 50 goal, but organic growth remains in high single digits.

**Verdict:** Read in full — bellwether for enterprise SaaS: AI investment cycle outpacing revenue conversion, and the market is losing patience. [Read the original](https://www.reuters.com/business/salesforce-tumbles-snowflake-surges-investors-weigh-ai-payoffs-2026-12-03/)

### 8. OpenEuroLLM releases Prelude 9B: first Apache 2.0 model from EU sovereign AI consortium

*Hacker News / OpenEuroLLM · 8 min read · Discovery*

The OpenEuroLLM consortium — 20 partners coordinated by Charles University, co-led by AMD Silo AI, with €37.4M budget (€20M from EU Digital Europe Programme) and strategic EuroHPC access across LUMI, LEONARDO, JUPITER, and MareNostrum 5 — released Prelude 9B, its first dense base model under Apache 2.0. Trained from scratch on the Leonardo supercomputer (1,024 GPUs) using ~10 trillion tokens across 35 European languages, the 9.1B-parameter model offers a 256K context window. The consortium emphasizes this is a base model without safety alignment; chat/instruct variants and a 32B model are in training, with first flagship models due by December 31, 2026. Unlike Mistral (commercial, French-led) or EuroLLM (Unbabel-led, already shipping 22B), OpenEuroLLM is the EU's flagship public-good effort for sovereign, multilingual, fully open models across all 24 official languages.

**Verdict:** Skim — milestone for European AI sovereignty; base-model-only release limits immediate utility but signals sustained public compute commitment. [Read the original](https://openeurollm.eu/blog/prelude-announcement)

### 9. Anthropic's lattice cryptography papers: theoretical quantum attack on post-quantum standards, "galactic" scale, no practical break

*Fortune / CIRG · 12 min read · Discovery*

Anthropic published four Lean 4-formalized papers on November 30 describing a new quantum algorithm that solves the Module-LWE and Ring-LWE problems underpinning NIST's ML-KEM (FIPS 203) and ML-DSA (FIPS 204) standards in quasi-polynomial time for fixed rank as ring degree grows. The attack was discovered by an unreleased Claude model. The independent Cryptography Incident Review Group (CIRG) — 21 academic and industry cryptographers formed days earlier — assessed the findings in its inaugural statement: even 2^1000 quantum operations falls far short of the resources needed against the smallest parameter sets (ML-KEM-512, ML-DSA-44); the scale is "galactic." Anthropic tested whether the method could be extended to a practical attack on deployed schemes and concluded it could not. Three companion papers strengthen confidence in unstructured lattice cryptography. CIRG recommends: continue PQC migration (delaying prolongs reliance on RSA/ECC, which require far fewer quantum resources to break), use highest security levels, deploy hybrid schemes, build crypto-agile systems, and urge NIST to diversify its portfolio. The disclosure followed days of rumors that an AI lab had cracked RSA-2048; Anthropic's papers concern lattices, not RSA.

**Verdict:** Read in full — first major AI-driven cryptanalysis disclosure; responsible process (CIRG, pre-sharing with government) sets template for future AI-security intersections. [Read the original](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography)

### 10. CoreWeave closes $4.3B Meta-backed GPU loan at investment-grade yields despite junk-rated parent

*Bloomberg · 7 min read · Worth knowing*

CoreWeave priced a $4.35 billion six-year secured loan backed by Nvidia GPUs deployed under a Meta Platforms take-or-pay contract worth up to $14.2 billion through 2031. The loan, arranged by Morgan Stanley and MUFG, drew over $8 billion in orders, enabling pricing at 98.75 cents on the dollar (~7.6% yield) — less than half the 15.7% yield on CoreWeave's unsecured 2032 bonds. Moody's rated the facility Baa1 (investment grade) despite rating CoreWeave's corporate debt Ba3 (junk). The structure ring-fences chips and Meta's contractual cash flows in a bankruptcy-remote vehicle, keeping the debt off CoreWeave's parent balance sheet. CoreWeave Q3 showed $207M operating profit but $846M net interest expense, driving a $709M net loss. The company has $22.4B in OpenAI contracts as potential future collateral. Applied Digital, CoreWeave's landlord at the Polaris Forge campus, separately sold $1.59B of 7% secured notes for a third building.

**Verdict:** Skim — financial engineering milestone: junk-rated AI infra firms can access investment-grade capital by collateralizing hyperscaler contracts and chips. [Read the original](https://www.bloomberg.com/news/articles/2026-12-03/coreweave-cuts-4-3-billion-loan-cost-as-orders-top-10-billion)

### 11. Google launches Gemini 4 Live: real-time voice at 0.39s, live translation, eyewear Dec 10

*Google Blog · 9 min read · Worth knowing*

Google announced Gemini 4 Live, a real-time audio model responding in 0.39 seconds (over 3x faster than prior generation), rolling out in the Gemini app, Search Live, and Antigravity (coding tool). A companion model, Gemini 4 Live Translate, handles live speech translation across 70+ languages in Google Translate (Android/iOS) and Google Meet for eligible subscribers. Both models will power Google's new Android XR intelligent eyewear launching December 10 (pre-orders open). Proactive video lets the model analyze a live camera feed or screen and alert users when the scene changes. Developer preview access via Google AI Studio and Gemini Live API; enterprise API coming soon. Pricing: ~$0.005/min to listen, $0.018/min to talk. The launch coincides with Google's intelligent eyewear, positioning real-time multimodal AI as the interface for ambient computing.

**Verdict:** Skim — speed and translation breakthroughs for consumer voice AI; eyewear integration signals form-factor bet. [Read the original](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate)

### 12. Cognition raises $3B at $78B valuation; Devin agent revenue run-rate hits $1.4B

*Reuters · 5 min read · Worth knowing*

AI coding agent startup Cognition raised over $3 billion at a $78 billion valuation (up 60% from $48B in September), led by Founders Fund, General Catalyst, Lightspeed, Khosla Ventures, and Avenir. The company's autonomous software-engineering agent Devin can plan, write, test, and deploy code with limited human intervention. Revenue run-rate grew from ~$900M to over $1.4B since the last round. Customers include Nvidia, Goldman Sachs, and Mercedes-Benz. Cognition will focus on multi-agent teams that manage entire software areas and on securing code as AI models improve at vulnerability discovery. The valuation implies investors believe AI software engineering is approaching a scalable, revenue-generating inflection.

**Verdict:** Skim — rare hard revenue numbers for an AI agent company; $1.4B run-rate at $78B valuation (~55x) suggests growth expectations remain extreme. [Read the original](https://www.investing.com/news/stock-market-news/ai-startup-cognition-valued-at-78-billion-in-3-billion-funding-round-5065329)

## Quick hits

- A. Nvidia Kyber Galaxy servers co-designed with SpaceX for Starmind orbital data centers: 72 Rubin GPUs in 1/3 rack volume [The Verge](https://www.theverge.com/tech/1047999/spacex-nvidia-gpus-ai-data-centers-space)
- B. Tech Mahindra deploys Google Gemini to 50,000 employees, adopts agentic AI internally via Client Zero approach [India Today](https://indiatoday.in/technology/news/story/tech-mahindra-is-giving-google-gemini-to-50000-employees-will-deploy-agentic-ai-internally-3052895-2026-12-03)
- C. Anthropic to open applied frontier AI lab in India early 2027, partnering with CERT-In, NeGD, IISc, Digital Green, Pratham [Hindustan Times](https://hindustantimes.com/india-news/anthropic-to-set-up-india-lab-to-apply-ai-to-citizen-services-scientific-research-101796292835220.html)
- D. NixOS 26.11 "Zokor" released: GNOME 51, KDE Plasma 6.8, GCC 16, Linux 7.3, post-quantum SSH host keys [NixOS](https://nixos.org/blog/announcements/2026/nixos-2611/)
- E. India's Jaishankar at Global Tech Summit: AI reshaping global order, world entering "unstable equilibrium," India must leverage scale, diversity, digital foundations [Hindustan Times](https://hindustantimes.com/india-news/ai-to-reshape-global-order-india-needs-stronger-capabilities-trusted-partnerships-jaishankar-101796314458190.html)
- F. UK-India AI partnerships: 4 British developers (Disseqt, Exception, Vortex IQ, Network Science) pilot with Indian firms via UK-India AI Adoption Accelerator [ANI](https://aninews.in/news/business/uk-ai-minister-announces-partnerships-between-4-british-ai-developers-and-indian-tech-firms20261203105408)
- G. Salesforce shares drop 10.5% on weak Q4 outlook despite Q3 beat; SaaS sector dragged down [Reuters](https://www.reuters.com/business/salesforce-tumbles-snowflake-surges-investors-weigh-ai-payoffs-2026-12-03/)
- H. Cloudflare shares jump 10-12% on accelerated post-quantum timeline; SEALSQ, Arqit climb 30%+ [CryptoBriefing](https://cryptobriefing.com/cloudflare-post-quantum-deadline-2027-stock/)
- I. Bitcoin falls 14% to ~$50K, crypto market cap below $2T after Big Tech encryption warning [Reuters](https://www.investing.com/news/economy-news/trading-day-ai-tech-doubts-swirl-5065646)
- J. OpenAI reverses Cursor/Grok Build cutoff, new deal with SpaceX for GPT-6 Astra/Sol access [Economic Times](https://economictimes.indiatimes.com/tech/artificial-intelligence/openai-reverses-plan-to-cut-spacex-owned-grok-build-access-to-its-models/articleshow/136397914.cms)

## Long read

**Anthropic's lattice cryptography papers and the CIRG review: AI-driven cryptanalysis moves from rumor to responsible disclosure**, Fortune / Security Boulevard / CIRG Statement 1 — A rare end-to-end case study of how an AI lab discovered a theoretical attack on standardized post-quantum cryptography, shared it with a newly formed independent review group (CIRG) and the U.S. government weeks before public release, and published machine-checkable Lean 4 proofs. The attack is "galactic" — no practical threat today — but the process establishes a precedent for AI-security intersections that will only grow more consequential. [Read the original](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography)