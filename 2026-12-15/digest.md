---
date: 2026-12-15
lead: OpenAI launches Skydive, a voice-driven computer control interface 17× faster than before, on GPT-6.1 Terra
window: 24h
---
# Signals: Tuesday, 15 Dec 2026
> OpenAI releases Skydive to control your Mac by voice at human-beating speed, the UK CMA forces Meta to keep rival AI agents on WhatsApp, Cloudflare signs an $8.6B AI infrastructure deal, and South Korea launches a free domestic AI alternative.

## 1. OpenAI launches Skydive, a voice-driven computer control interface 17× faster than before, on GPT-6.1 Terra

*OpenAI · 12 min read · Lead*

OpenAI released Skydive on December 14, a new interface in the ChatGPT macOS desktop app that lets users control their computer by speaking or typing, with the model executing actions at speeds the company says are 17× faster than its previous computer-use capability (26× on the "Fastest" tier). Skydive runs on GPT-6.1 Terra, a model from the GPT-6 family optimized for real-time audio-visual interaction. Instead of the old screenshot–act–screenshot loop, Skydive streams a live video feed of the entire desktop to the model continuously, while voice input goes straight in as audio tokens. The result: on the OSWorld 2.1 benchmark, tasks that took 11 minutes now take roughly 2 minutes, compared to a human median of 1.6 hours. Accuracy matches the prior system.

Access starts today for ChatGPT Pro users outside the EEA, UK, and Switzerland, plus all Business Premium users globally; Windows support is coming. Usage is metered against existing token limits: Pro 100 gets 5 hours/week, Pro 500 (Default) gets 25 hours/week, and Pro 500 (Fastest) gets 2.7 hours/week. OpenAI says the model, network, and client all must perform at "incredible speeds" — if any component lags, the whole system slows. A redesigned safety stack uses a two-stage probe that examines internal model activations in real time, flagging potential misbehavior for a second reasoning system before an action commits. Images, video, and audio from Skydive sessions are never stored; only transcripts and text summaries may be retained if safeguards trigger.

The product demo showed Skydive editing a Photoshop file, writing an email, and drawing a visual diagram of its own explanation — all by voice. OpenAI also highlighted accessibility: Danny Kurtzman and Steve Way, co-founders of The Good Bad Things (both with muscular dystrophy), demonstrated voice-controlled video editing. "I think we're entering a completely new era where we are now faster than the keyboard and mouse," said Ryan Hileman, who leads Skydive engineering and has a condition causing hand pain. Limitations remain: Skydive still waits for apps and sites to respond, and some apps rate-limit automated actions. OpenAI plans to refine speed and bring Skydive to Windows.

The live-video architecture is a fundamental shift. Previous computer-use systems operated in a discrete loop: request screenshot, receive it, act, request new screenshot. Skydive instead sends a continuous video stream so the model sees the screen evolve in real time, including while its own actions are executing. Voice input bypasses ASR and goes directly to the model as audio tokens. This eliminates the latency of transcription round-trips and gives the model temporal awareness — it can react to changes on screen mid-action. The safety system had to be completely rebuilt: a real-time probe monitors model activations and can halt an action before it executes, a necessity when the model clicks 300 times per minute in Fastest mode.

**Verdict:** Read in full — a new interaction paradigm ships today to millions of Pro users; the 17× speedup and live video architecture reset expectations for AI computer control. [Read the original](https://openai.com/index/meet-skydive/)

## Also today

### 2. Cloudflare signs seven-year, $8.6B+ deal with unnamed US AI lab; $7.9B for CPU infrastructure

*Reuters · 8 min read · Core*

Cloudflare announced on December 14 a seven-year agreement worth more than $8.6 billion with an unnamed US-based AI company, its first deal dedicating hardware to a single customer. The contract includes $7.9 billion for CPU computing infrastructure and an expanded commitment of more than $750 million for cloud services. Cloudflare plans to deliver about 45% of the computing capacity by the end of Q2 2027 and be fully deployed by the end of 2027, spending roughly $2.3 billion on new equipment using cash on hand. The company raised its Q4 revenue target to $875–876 million (from $845–846 million) and its full-year outlook to $2.993–2.994 billion (from $2.963–2.964 billion). Shares rose over 3% in extended trading. The customer is widely speculated to be one of the major frontier labs (OpenAI, Anthropic, Google, or xAI) given the scale and CPU focus — GPU-heavy training clusters typically go to specialized neoclouds, while CPU inference and orchestration at this magnitude suggests a lab building out its own serving stack. Cloudflare's edge network and R2 storage give it a differentiated position for low-latency agent serving globally.

The CPU-heavy nature of the deal is notable. Frontier model training has concentrated on GPU clusters from neoclouds like CoreWeave, but inference serving — especially for agents that need low-latency orchestration, tool calling, and memory across distributed users — benefits from CPU-dense infrastructure at the edge. Cloudflare's network spans 330+ cities, and its Workers AI platform already runs models on GPUs at the edge. This deal signals a customer wants dedicated, sovereign-grade CPU capacity for agent orchestration, not just model inference. The seven-year term and $2.3B equipment spend imply Cloudflare is building bespoke capacity, not just reselling existing inventory.

**Verdict:** Read in full — the largest single-customer infrastructure deal in Cloudflare's history signals sustained hyperscaler-grade demand shifting to edge-native providers. [Read the original](https://www.streetinsider.com/Reuters/Cloudflare+signs+%248.6+billion+AI+deal%2C+raises+revenue+forecasts/27470466.html)

### 3. Oracle's contracted backlog falls to $638B despite $42B in new deals; US chip export rule removes contracts

*Reuters · 7 min read · Core*

Oracle reported Q2 FY2027 revenue of $22.1B (+38% YoY) and non-GAAP EPS of $2.04, both above estimates, but its Remaining Performance Obligations (RPO) — a measure of contracted backlog — fell to $638B from $664B last quarter, even as the company signed $42B in new contracts. CFO Hilary Maxson said the decline reflected new contracts, some backlog converting to revenue, and the removal of contracts tied to a November Commerce Department rule requiring licenses to supply advanced AI chips to overseas data centers serving major Chinese customers. "We've closed enough contracts in value to close off the entirety of the value of those removal of certain contracts," Maxson told analysts. The new contracts include cloud infrastructure deals with Google and Meta. Oracle forecast Q3 revenue growth of 36–40% (vs. 35.8% estimate) and said more than $110B in committed customer prepayments and vendor financing will offset data center spending into FY2029. Free cash flow in H2 FY2027 is expected to be about negative $5B, after negative $24.4B in Q2 as capex was brought forward. Oracle also completed its gigawatt-scale Abilene, Texas campus, with early delivery contributing to cloud revenue growth. The stock has fallen to its lowest close in over three years after reports that OpenAI missed internal revenue targets; the cost of insuring Oracle's debt hit a record.

This is the first concrete evidence that the US remote-access rule — which requires licenses for advanced AI chips destined for data centers serving major Chinese customers — is forcing measurable backlog write-downs at a major cloud provider. The rule, effective November 2026, targets the "neocloud" model where Chinese entities access US chips via third-party data centers in Southeast Asia and the Middle East. Oracle's $42B in new deals (including Google and Meta) couldn't offset the removals, and the RPO decline of $26B quarter-over-quarter is the first contraction in years. Investors are now questioning whether other hyperscalers and neoclouds face similar hidden exposure.

**Verdict:** Read in full — first concrete evidence that US remote-access chip controls are forcing measurable backlog write-downs at a major cloud provider. [Read the original](https://www.streetinsider.com/Reuters/Oracles+contracted+backlog+falls+despite+%2442+billion+in+new+deals/27470380.html)

### 4. ClickHouse raises $500M Series E at $25.5B valuation; expects $500M ARR by year-end, eyes 2028 IPO

*Bloomberg · 6 min read · Core*

ClickHouse announced a $500M Series E led by Goldman Sachs, valuing the database management startup at $25.5B including new capital. CEO Aaron Katz told Bloomberg the company expects to pass $500M in annualized revenue by the end of 2026, up from $250M in May — a 100% run-rate increase in seven months. The company could go public as soon as 2028. ClickHouse's columnar OLAP database has become a default choice for real-time analytics at scale, used by Uber, Cloudflare, Spotify, and thousands of others. The funding round also included Coatue, Altimeter, and existing investors. The valuation implies a ~51× forward ARR multiple, reflecting the premium for agentic-AI-era data infrastructure: as AI agents generate and query massive event streams, ClickHouse's sub-second query performance on petabyte-scale data becomes critical. The company recently launched ClickHouse Cloud and is expanding into streaming ingest and ML feature stores.

The growth trajectory is exceptional: $250M to $500M ARR in seven months implies a revenue doubling time of roughly six months. At $500M ARR, ClickHouse would join an elite club of infrastructure companies (Snowflake, Databricks, MongoDB) that reached half-billion run-rates before IPO. The agentic AI tailwind is real — agents produce exponentially more telemetry, logs, and event data than human-driven applications, and ClickHouse's merge-tree architecture is purpose-built for high-cardinality, high-velocity time-series analytics. Goldman Sachs leading the round also signals IPO preparation; the bank typically takes lead-left on high-profile tech listings.

**Verdict:** Read in full — $500M ARR at this pace is rare; the 2028 IPO timeline makes ClickHouse a bellwether for the next wave of data-infrastructure exits. [Read the original](https://www.bloomberg.com/news/articles/2026-12-14/clickhouse-lands-500-million-eyes-2028-ipo)

### 5. Perplexity closes financing at $35B valuation with Nvidia participation; valuation up 75% since August

*TechCrunch/Reuters · 6 min read · Core*

Perplexity CEO Aravind Srinivas confirmed on December 14 that the AI search startup closed a new financing round at a $35B valuation, with "substantial backing" from Nvidia. The company was last valued at $20B in August — a 75% increase in four months. Perplexity's answer-engine approach (citations, real-time web search, structured responses) has gained traction as an alternative to traditional search and chat interfaces. The Nvidia investment is strategic: Perplexity's query volume drives GPU inference demand, and the startup has been a visible customer of Nvidia's hardware and software stack. The round also included IVP, NEA, and others. Perplexity recently launched Perplexity Shopping and Perplexity Finance, expanding from pure search into transactional and analytical use cases. Revenue is not disclosed but is reportedly in the tens of millions ARR. The valuation implies investors are betting on Perplexity becoming a primary consumer AI interface, competing with Google Search and ChatGPT.

Nvidia's participation follows a pattern: the chipmaker has invested in CoreWeave, Nebius, Lambda, and now Perplexity — companies whose growth directly increases GPU demand. Perplexity's differentiation is its citation-first architecture, which makes it suitable for professional and enterprise use cases where hallucination risk is unacceptable. The Shopping and Finance verticals expand the query surface into high-commercial-intent territory. At $35B, Perplexity is valued above many public SaaS companies with far more revenue, but the bet is on it becoming the "answer layer" for the agentic web.

**Verdict:** Read in full — Nvidia backing a search competitor at $35B underscores the strategic value of owning the query layer in the agentic era. [Read the original](https://techcrunch.com/2026/12/14/perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia/)

### 6. Google rolls out Gemini agent free for personal use in US, Canada, Australia, South Korea; 70+ languages on Live

*Google Blog/Reuters · 7 min read · Core*

Google began a global rollout of its Gemini agent for personal use on December 14, available free to eligible users in the US, Canada, Australia, and South Korea, with more countries coming early next year. The agent lives in a new "Agent" tab in the Gemini app and can draft Gmail replies, compare prices, track deals, complete purchases via Google Pay (US only), and call businesses on the user's behalf (select markets). Users must approve actions like sending messages or purchases. Separately, Google added agentic capabilities to Gemini Live on Android and iOS in 70+ languages: users can share camera or screen and hand off tasks that keep running after the session ends. This personal agent is distinct from the enterprise Gemini agent (announced December 9) which operates inside Workspace apps with "minis" AI coworkers and third-party model choice. Google's strategy differentiates on free access, consumer reach via Android, and integration with Pay, Maps, and Search.

The free tier is a direct competitive response to OpenAI's Dots (ChatGPT Plus, $20/mo) and Anthropic's computer use (API only). Google can subsidize agent compute via its search advertising monopoly and Android distribution. The 70-language Live support with camera/screen sharing is a technical leap — real-time multimodal agent interaction at that language breadth requires massive edge inference capacity. Purchase and calling capabilities via Google Pay and Duplex technology give Google a transactional moat: once an agent can buy things and make reservations, switching costs rise sharply. The enterprise agent's third-party model choice (Claude, OpenAI) is a unique governance feature for regulated industries.

**Verdict:** Read in full — Google's free personal agent with purchase/call capabilities and 70-language Live support is the broadest consumer agent launch yet. [Read the original](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)

### 7. UK CMA imposes interim order requiring Meta to allow rival AI agents on WhatsApp; investigation ongoing

*GOV.UK/Reuters · 8 min read · Need to know*

The UK Competition and Markets Authority imposed interim measures on December 14 requiring Meta to let rival AI agents operate on WhatsApp on the same terms as before the investigation opened on December 9. The CMA is concerned Meta may be abusing its dominant position (WhatsApp holds ~92% UK messaging share per Ofcom) by restricting third-party AI agents while promoting its own Muse agent (launched in the UK November 23). The interim order prevents Meta from removing competing agents during the investigation. Under the Competition Act, non-compliance can draw fines up to 5% of worldwide turnover plus daily penalties. The European Commission is investigating similar conduct and has imposed its own interim measures. Florida AG James Uthmeier also sent Meta a subpoena over Muse, joining other states investigating whether the platform improperly accessed users' personal data. The CMA's wider programme on AI agents aims to ensure consumers can choose agents, aren't locked in, and benefit from competitive markets; UK developers also gain a fairer shot at distribution.

This is the first major regulatory test of whether messaging platforms must open their AI agent distribution. The remedy — forcing Meta to maintain rival agent access — treats WhatsApp as essential infrastructure for AI distribution, analogous to how app stores are treated. If the CMA ultimately finds infringement, structural remedies could include mandating an open agent API or even separating Muse from WhatsApp. The US has not yet taken comparable action, though the FTC and DOJ are monitoring. Meta's argument will likely center on security and privacy: that unvetted agents on WhatsApp could access user messages or metadata. The CMA's interim order suggests it finds that risk manageable compared to the competition harm.

**Verdict:** Read in full — first major regulatory test of whether messaging platforms must open AI agent distribution; WhatsApp's 92% UK share makes the remedy consequential. [Read the original](https://www.gov.uk/government/news/cma-orders-meta-to-allow-rival-ai-agents-access-to-whatsapp)

### 8. South Korea launches free "AI for All" service using domestic models; challenges foreign AI dominance

*Reuters · 6 min read · Discovery*

South Korea on December 14 unveiled "AI for All," a free government-backed AI service rolling out December 15 via apps, websites, phone, SMS, messenger, and TV. Telecom giants SK Telecom and KT plus tech company Kakao provide the service using domestically developed models: SK Telecom's agent can make calls, obtain public certificates, and book KTX tickets; Kakao uses its Kanana model and LG's EXAONE; KT offers specialized agents in real estate, finance, welfare, and public administration. Science Minister Bae Kyung-hoon claimed the service reaches "almost 90% of the performance of paid foreign AI services" (unnamed benchmarks). Artificial Analysis scores the underlying models at 8–11 on its intelligence index vs. 65 for the top Anthropic model. South Korea ranks among the top five markets for paid ChatGPT Pro subscribers. A 16-day public trial (Dec 15–30) will collect feedback on accuracy, bias, and safety. Data dividends or payback for users are deferred until after 2028; the government pledges free access remains unchanged. Red-teaming and a feedback team are in place.

This is a sovereign AI play by a country that is both a top-5 paid-AI market and a semiconductor powerhouse. The 90% claim is testable: if domestic models truly approach frontier performance on Korean-language tasks, it validates the "sovereign model" strategy. If not, the service becomes a subsidized inferior alternative. The multi-modal distribution (TV, phone, SMS) targets demographics beyond smartphone users — elderly, rural, digitally excluded. SK Telecom's agent making calls and booking tickets shows agentic depth. The 16-day trial with public feedback on bias and safety is unusually transparent for a government AI launch. Nvidia's H100/Blackwell supply to Korea is secure (Korea is a US ally), so compute isn't the bottleneck — model quality is.

**Verdict:** Read in full — a sovereign AI play by a top-5 paid-AI market; the 90% claim and 16-day trial are testable markers for domestic-model viability. [Read the original](https://www.livemint.com/technology/south-korea-to-launch-free-homegrown-ai-service-in-challenge-to-foreign-rivals-11797224990109.html)

### 9. UK PM Burnham receives "significant moment in human history" warning; pushes "Manchester Compact" for AI guardrails at G20

*Reuters · 7 min read · Discovery*

British Prime Minister Andy Burnham disclosed on December 14 that an unnamed tech industry leader called him on a Saturday night in November while he was watching "Strictly Come Dancing" to warn that "one of the most significant moments in human history" could come very early next year. Burnham said the call, plus conversations with Anthropic's Dario Amodei and DeepMind's Demis Hassabis, and a warning from Canadian PM Mark Carney, convinced him to put AI safety at the top of Britain's G20 presidency. He aims for a "Manchester Compact" at a G20 summit in November 2027 but stressed "everyone says that would be too long — we have to produce some guardrails pretty much now." Burnham met Tim Cook, Marc Benioff, Sam Altman, and Anthropic's Tino Cuellar in Miami alongside his AI minister Kanishka Narayan, and plans to meet Xi Jinping. His four principles: human control at every level, developer transparency, independent verification, and AI "for good." Burnham acknowledged his rapid conversion: last month he had not anticipated the urgency. US President Trump signaled openness to "guardrails" on 60 Minutes; China portrays global governance as countering a "US-led AI Iron Curtain."

The private warning from a frontier lab leader — likely Amodei or Hassabis given the subsequent meetings — suggests insiders see a capability threshold approaching in early 2027. Burnham's pivot from "not anticipating urgency" to making AI safety the centerpiece of a G20 presidency in weeks is remarkable. The "Manchester Compact" framing echoes the 2009 London G20 financial crisis response. The UK's AI Security Institute (formerly AI Safety Institute) and AI minister Kanishka Narayan give it institutional capacity. But the US-China dynamic is the real constraint: Trump's "guardrails" comment was vague, and China's "AI Iron Curtain" rhetoric suggests it will build a parallel governance regime. The G20 may fracture into competing blocs rather than produce a single compact.

**Verdict:** Read in full — a G20 presidency pivot driven by private warnings from frontier labs; the "Manchester Compact" timeline and US-China dynamics will shape 2027 governance. [Read the original](https://www.livemint.com/technology/a-saturday-night-warning-fuels-burnhams-global-ai-push-11797279665819.html)

### 10. Monzo raises $500M led by D.E. Shaw at $9.4B valuation; 17M customers, eyes Europe expansion

*Reuters · 4 min read · Worth knowing*

UK neobank Monzo announced on December 14 a $500M funding round led by D.E. Shaw, valuing the company at $9.4B — up from $5.9B in October 2024. Monzo now has 17M customers and plans to expand further into Europe. The round included existing investors and new capital. Monzo's revenue grew to £880M in FY2026 (ended Feb 2026), with the bank turning profitable on an annual basis. The higher valuation reflects investor confidence in Monzo's lending and subscription revenue streams, and its path to a potential IPO. The UK fintech sector has seen a resurgence after a 2023–24 downturn, with Revolut also reportedly preparing a share sale at a $40B+ valuation.

**Verdict:** Skim — strong round for a profitable neobank; the 59% valuation step-up in 14 months signals fintech rebound. [Read the original](https://www.reuters.com/business/finance/uk-bank-monzo-raises-500-million-94-billion-valuation-2026-12-14/)

### 11. OpenAI explores Telangana investment roadmap for AI computing, data centers, and digital security suite

*Economic Times · 4 min read · Worth knowing*

OpenAI's compute CTO Uday Ruddarraju led a delegation meeting Telangana Chief Minister A. Revanth Reddy on December 13 to discuss an investment roadmap covering AI computing infrastructure, data centers, large language models, and a possible partnership to develop a next-generation digital security suite for governments and businesses with other tech companies. Telangana (Hyderabad) has aggressively courted AI investment with land, power, and policy incentives. OpenAI already has a presence in India via its developer relations and policy teams. The security-suite angle is notable: it suggests OpenAI sees sovereign/enterprise demand for hardened, compliant AI infrastructure beyond pure model access.

**Verdict:** Skim — early-stage talks, but OpenAI committing compute-leadership time signals serious India infrastructure intent. [Read the original](https://economictimes.indiatimes.com/tech/artificial-intelligence/openai-to-finalise-massive-investment-roadmap-for-telangana/articleshow/136698645.cms)

### 12. DeepSeek releases V4.1-Flash-1214, MIT-licensed 550B MoE with parallel tool calls and expanded computer control

*DeepSeek/Interconnects · 4 min read · Worth knowing*

DeepSeek released DeepSeek-V4.1-Flash-1214 on December 14, an MIT-licensed 550B Mixture-of-Experts model showing rapid benchmark gains in coding and recursive self-improvement (RSI) tasks compared to frontier models. The update adds parallel tool calls and expanded computer-control capabilities. DeepSeek says it trained the model using a hybrid setup of unnamed Nvidia chips and domestic Huawei Ascend 950DT GPUs, as US curbs expand. The model is available on Hugging Face and OpenRouter. At 155 days since the previous release, the cadence is accelerating. Artificial Analysis and other benchmarks will test the claimed coding/RSI improvements; if validated, DeepSeek becomes the first Chinese lab to openly release a model competitive on agentic coding benchmarks under a permissive license.

**Verdict:** Skim — MIT license + 550B MoE + claimed agentic coding gains = a release worth tracking; verify on third-party benchmarks. [Read the original](https://the-decoder.com/deepseeks-v4-1-flash-1214-update-speeds-up-agents-with-parallel-tool-calls-and-expanded-computer-control/)

## Quick hits

- A. Microsoft Azure outage (Host Agent failure) disrupts Teams, Outlook, OneDrive globally; IndiGo cancels 297 flights in India. [Moneycontrol](https://www.moneycontrol.com/technology/microsoft-azure-outage-affects-storage-services-across-multiple-regions-database-platforms-report-recovery-article-14102959.html)
- B. Apple releases iOS 27.3: redesigned Health app, expanded Siri AI, face unlock for iPhone Duo, Adaptive Dark Mode for Safari. [9to5Mac](https://9to5mac.com/2026/12/14/ios-27-3-new-iphone-features/)
- C. Nscale-Ionic Digital merger talks collapse; Nscale explored Nvidia financial guarantee for Anthropic-serving data center. [Reuters](https://www.reuters.com/technology/nscale-explored-ionic-digital-merger-recent-days-financial-pressures-mounted-2026-12-14/)
- D. Trump Media shareholders approve all-stock merger with TAE Technologies (fusion); 99% vote, combined co to keep TMTG name. [FT](https://www.ft.com/content/a8e673c4-2763-442a-8576-5835e762ce70)
- E. Anthropic co-founder Tom Brown pledges ~$2B in shares to ~20M US children via "Trump accounts"; stock rises. [TechCrunch](https://techcrunch.com/2026/12/11/anthropic-co-founder-tom-brown-is-giving-kids-a-piece-of-the-ai-boom/)
- F. UK Atomic Energy Authority confirms contained cyber incident; fusion research org latest critical infrastructure target. [FT](https://www.ft.com/content/)
- G. Ryanair, Jet2, Virgin Atlantic confirm data breach via payment processor Apexx; ~500K Ryanair passengers affected. [FT](https://www.ft.com/content/)
- H. Counterpoint: Huawei HiSilicon doubles global smartphone chipset share to 6% in Q3, driven by Kirin 9050 Pro in Mate 90. [SCMP](https://www.scmp.com/tech/article/)
- I. China rare earth export restrictions send prices soaring abroad, some elements 100× China price, threatening AI supply chain. [NYT](https://www.nytimes.com/2026/12/14/business/china-rare-earth-exports.html)
- J. UN panel publishes 10 AI risk areas for children (sexual exploitation, privacy violations) to guide safety regulations. [NYT](https://www.nytimes.com/2026/12/14/technology/un-ai-children-risks.html)

## Long read

**Inside a week of upheaval in math: Anthropic settles the invariant subspace problem, an anonymous 4.5M-line Lean proof resolves singularities, and more**, Quanta Magazine, 16 hours ago — Konstantin Kakaes reports on a remarkable concentration of breakthroughs: Anthropic researchers used Claude to settle the invariant subspace problem (a decades-old operator theory question); an anonymous 4.5-million-line Lean 4 proof resolves singularities in algebraic geometry; and multiple other long-standing problems fell to AI-assisted formal verification. The piece connects these results to the emerging practice of "AI mathematicians" that combine LLM intuition with proof-assistant rigor. Worth the time for the intersection of frontier AI and foundational mathematics. [Read the original](https://www.quantamagazine.org/inside-a-week-of-upheaval-in-math-anthropic-settles-the-invariant-subspace-problem-20261214/)