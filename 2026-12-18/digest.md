---
date: 2026-12-18
lead: Lutnick Grilled on Nvidia Chip Exports as Shares Surge 12%
window: 24h
---
# Signals: Friday, 18 Dec 2026
> Washington turns up the heat on Nvidia chip controls while the chipmaker rewrites its business model and Anthropic raises $17B for compute.

## 1. Lutnick Grilled on Nvidia Chip Exports as Shares Surge 12%

*Techmeme · Reuters · CNBC · NYT · 8 min read · Lead*

Commerce Secretary Howard Lutnick faced a combative, bipartisan Senate Banking Committee hearing Thursday on how advanced Nvidia chips reached China under his watch. The centerpiece: Megaspeed, a Singapore-based entity that obtained roughly 127,000 H200 chips despite being on Nvidia's internal "no-sell list" — a voluntary list Lutnick repeatedly conflated with the legally enforceable Commerce Entity List. Senators from both parties pressed Lutnick on why Megaspeed was not added to the Entity List sooner, why enforcement was delayed, and whether his family firm's Nvidia stake (Cantor Fitzgerald holds hundreds of millions in Nvidia stock) created a conflict. Lutnick deflected, blaming the Biden administration for being "star-struck by Jensen Huang," Treasury Secretary Scott Bessent and Trade Rep Jamieson Greer for slow-walking rules, and even the Pentagon for approving some Alibaba chip exports. He denied Huang should be investigated, then reversed course under pressure from Sen. Lisa Blunt Rochester, saying Huang "should be investigated." The hearing produced no smoking gun but exposed a fragmented export-control process where Nvidia effectively self-polices. Nvidia shares jumped 12% Thursday, adding ~$350B in market cap, as investors read the stalemate as a win: no immediate crackdown, no new restrictions announced. What remains unclear: whether the Senate will compel Nvidia board testimony (Chair Tim Scott threatened subpoenas), whether Lutnick's promised rule requiring GPS-like tracking on every chip materializes, and how the incoming House Energy & Commerce Chair Frank Pallone's planned AI CEO hearings will intersect.

**Verdict:** Read in full — the defining Washington vs. Silicon Valley showdown of the week, with real regulatory and market stakes. [Read the original](https://www.reuters.com/world/china/nvidia-shares-jump-as-lutnick-defends-china-chip-controls-2026-12-17)

## Also today

### 2. Nvidia Proposes Revenue-Sharing Model to Cloud Providers, Retains Server Ownership

*Bloomberg · 4 min read · Core*

Nvidia has begun pitching cloud providers on a new model: Nvidia owns the servers (running its upcoming Vera Rubin 200 chips) installed outside the U.S., and splits revenue with the cloud operator. Under draft terms, Nvidia takes roughly the first $5/hour of GPU rental revenue; the cloud provider keeps the next ~$3/hour (up to ~$8/hour); beyond that, revenue is split. The model seeks multi-year commitments and aims to prevent chip smuggling by keeping title and control with Nvidia. Jensen Huang signaled this shift last week during the Lutnick hearing fallout. If adopted, Nvidia becomes a global gatekeeper of AI compute, financing and operating infrastructure rather than merely selling chips. The move also deepens Nvidia's balance-sheet exposure: it already guarantees up to $105B of OpenAI's Ohio data-center leases and has $118B in maximum guarantee exposure per its latest 10-Q. Cloud providers' willingness to cede ownership and margin will test whether the industry accepts Nvidia as landlord as well as chipmaker.

**Verdict:** Read in full — a potential structural shift in AI infrastructure economics with smuggling prevention as the stated rationale. [Read the original](https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers)

### 3. Anthropic in Talks to Raise $17B for Nvidia Chips via New Financing Platform

*Reuters · Bloomberg · 3 min read · Core*

Anthropic is negotiating a ~$17B financing package with Apollo, Blackstone, and Goldman Sachs to purchase Nvidia chips — the first major deal under Nvidia's $500B financing platform announced in August. Nvidia has the option to backstop up to 25% of losses. The deal would fund Anthropic's compute needs as it competes with OpenAI and Google; Anthropic's annualized revenue is reportedly far below OpenAI's ~$50B run rate. Critics note the circularity: Nvidia finances its own customer, who buys Nvidia chips, with Nvidia absorbing potential losses. The financing reflects a broader shift where AI labs' compute bills exceed equity fundraising capacity, pushing the industry toward structured credit. Blackstone and Apollo are also lending to neoclouds; TeraWulf's $5.25B bond priced at 10.25% only cleared because Anthropic agreed to pay 1.69 percentage points of the coupon on a campus it leases. The vendor is credit-enhancing its buyers; the tenant is credit-enhancing its landlord.

**Verdict:** Read in full — signals the financial engineering now underpinning the AI buildout and the growing interdependence of labs, chipmakers, and private credit. [Read the original](https://www.reuters.com/legal/transactional/goldman-apollo-talks-anthropics-17-billion-chip-financing-bloomberg-news-reports-2026-12-16/)

### 4. Mistral Unveils Mistral 5 Nano and Flash: "NemoChonks" Challenge Open-Weight Frontier

*Mistral AI · Ars Technica · 5 min read · Core*

Mistral released two open-weight MoE models developed with Nvidia: Mistral 5 Nano (95B params, 7B active) and Mistral 5 Flash (422B, 24B active). Flash scores 40.4 on the Artificial Analysis Intelligence Index, tying leading Chinese open models (DeepSeek, GLM, Qwen) and outperforming all U.S.-built open weights. Nano delivers frontier-class intelligence at ~1/10th the size, runs on a single H100, and leads open models on cyber defense refusal rates. Both models are priced aggressively: Flash at $0.21/$0.60 per M input/output tokens; Nano at $0.105/$0.30. Mistral reports Flash solves 77% of internal coding tasks (vs. 60% for Mistral Large 4) and Nano outperforms Large 4 at 15x speed. The release underscores a 2026 trend: open models closed the capability gap with proprietary leaders while undercutting them on cost, driving enterprise adoption (Red Hat shifted 70% of inference traffic to GLM-5.3 in a pilot). The "NemoChonks" are preview releases under a modified MIT license (free unless you're a big commercial hoster).

**Verdict:** Read in full — the strongest signal yet that open-weight models are becoming viable alternatives for production workloads, not just ideological choices. [Read the original](https://mistral.ai/news/mistral-5/)

### 5. Andy Jassy: Amazon's $220B AI Bet, Custom Silicon, and the Battle for Agentic Commerce

*Stratechery · 8 min read · Core*

In a wide-ranging Stratechery interview, Amazon CEO Andy Jassy defended nearly $220B in 2026 capex ("meaningfully more" in 2027), framing it as a disciplined replay of AWS's founding economics — but 440x faster (AWS GenAI hit $25B ARR in 3 years vs. $57M for original AWS). Jassy described AI demand as a barbell: frontier labs and breakout apps at one end, enterprise productivity at the other, with a vast middle of production workloads waiting for inference costs to drop an order of magnitude. Amazon's answer: 30-year data-center assets, 2-3 year server payback, and custom silicon (Trainium3SR, Graviton5) that avoids the ~3,500 bps operating margin penalty of neocloud leases. On agentic commerce, Jassy argued retailer-native agents (Alexa for Shopping, now 400M+ users) will beat horizontal chatbots because they combine real-time catalog depth, visual comparison, and ad-subsidized pricing. He pushed back on Ben Thompson's critique that Amazon restricts third-party agents, saying Amazon is negotiating "fair exchange of value" with all major AI platforms but won't compromise the customer experience. Jassy also confirmed Amazon is a deep partner with both Anthropic and OpenAI, calling the Anthropic deal "one of the greatest investment deals of all time" — OpenAI lacked contractual flexibility for Bedrock; Anthropic wanted in.

**Verdict:** Read in full — the most detailed public articulation of the hyperscaler economics driving the largest capex cycle in corporate history. [Read the original](https://stratechery.com/2026/12/17/an-interview-with-amazon-ceo-andy-jassy-about-ai-investment-and-agentic-commerce/)

### 6. EU Fines TikTok $2 Billion Under DSA for Addictive Design Harming Minors

*Ars Technica · EC · 4 min read · Need to know*

The European Commission imposed a $2B fine on TikTok — the largest yet under the Digital Services Act — for failing to assess risks of its addictive design (infinite scroll, autoplay, personalized "for you" feeds) to 189M EU users, a significant share of whom are minors. The EC cited data showing 15% of minors spend 4+ hours daily on TikTok; 29% of 13-17 year olds log in at night, harming sleep. Research links such use to loss of self-control, poorer attention, anxiety, and depression. The EC ordered TikTok to disable infinite scroll, implement effective screen-time breaks, and block minors from nighttime scrolling by May 2027, or face periodic penalties. TikTok plans to appeal, calling the decision "political" and arguing time spent ≠ harm (54% of 18-24 year olds learned a new skill). The ruling sets a precedent: design choices can be regulated as systemic risks under the DSA, not just content. Other platforms with similar mechanics (Reels, Shorts) are on notice.

**Verdict:** Read in full — a landmark regulatory move that treats product design as a legal liability, with ripple effects across social media. [Read the original](https://arstechnica.com/tech-policy/2026/12/tiktok-fined-2-billion-largest-yet-under-strict-eu-tech-law/)

### 7. Anthropic Launches "Claude Conjectures": AI-Generated Biology Hypotheses with $100M Grants

*Anthropic · 5 min read · Discovery*

Anthropic published "Claude Conjectures," a curated catalog of several hundred AI-generated biological hypotheses derived from agents analyzing public genomics data via "genome gazing" — feeding Claude up to 64,000 letters of raw DNA and asking it to find patterns without specialist tools. Conjectures include: a genetic code read eight letters at a time (not three), a previously overlooked gene active in the human brain, naturally occurring gene editors, a form of RNA splicing linked to post-viral autoimmune disease, and a new olfactory receptor family that may explain sharks' keen smell. Four conjectures have preliminary experimental support, including novel RNA-guided DNA-cutting enzymes. Anthropic is offering up to $100M in grants ($120K cash + $100K Claude credits per project) for scientists to pursue them, with no fixed deadline. The effort signals a shift: AI not just as a tool for analysis but as a generator of novel scientific ideas at scale. External scientists (Johns Hopkins, Institute of Evolutionary Biology, UChicago) are already engaging.

**Verdict:** Read in full — a genuine novelty: AI as independent hypothesis generator in biology, backed by real funding and open collaboration. [Read the original](https://www.anthropic.com/conjectures)

### 8. California Cops Recover $200M in Stolen Nvidia Chips; Cargo Theft Ring Exposed

*Ars Technica · ABC News · 3 min read · Discovery*

Fontana Police intercepted a stolen tractor-trailer carrying Nvidia chips valued at ~$200M — the largest high-tech cargo theft on record (previous highs: $10-13M). Two suspects charged with grand theft; ICE alleges both are Indian nationals in the U.S. illegally. The FBI is investigating as a "potential national security matter." The theft comes amid intense scrutiny of Nvidia chip smuggling to China; unsealed texts previously showed an alleged Chinese spy (Alice Huang) possibly funneling chips via Megaspeed. Highway thieves have grown sophisticated: spoofing GPS, hacking freight-broker accounts, posting fake shipments to lure bids, then stealing credentials. Since June, ~$100M in data-center gear stolen across CA, TX, UT. Experts warn AI firms must invest in supply-chain security and driver vetting. Nvidia recovered all chips, but the investigation may reveal another smuggling pathway.

**Verdict:** Read in full — connects physical crime to the geopolitical chip-control struggle; a rare window into the black-market logistics of AI hardware. [Read the original](https://arstechnica.com/tech-policy/2026/12/california-cops-arrest-cargo-thieves-accused-of-stealing-nvidia-chips-worth-200m/)

### 9. Apple and Micron Announce $8.5B Deal for U.S.-Made Memory Starting 2028

*Ars Technica · 2 min read · Worth knowing*

Apple committed ~$8.5B to Micron's Manassas, Virginia facility for memory production dedicated to Apple's in-house modems, with output expected from 2028. The deal secures domestic supply for a critical component as data-center demand drives memory prices up — the same scarcity that pushed iPhone prices higher this year is being redistributed from Chinese hyperscalers (cutting Samsung/SK Hynix orders) to American buyers, not relieved. Micron's Manassas fab is part of the CHIPS Act-fueled U.S. memory resurgence.

**Verdict:** Skim — a significant supply-chain lock-in with geopolitical undertones; read if you track semiconductor sovereignty or Apple's vertical integration. [Read the original](https://arstechnica.com/gadgets/2026/12/apple-and-micron-announce-8-5-billion-deal-for-american-made-memory/)

### 10. OpenAI Reportedly Delays Smart Speaker Launch to Reassess Business Use Cases

*Ars Technica · Techmeme · 2 min read · Worth knowing*

OpenAI canceled plans to unveil a smart speaker this year, per The Information and Ars Technica. The device, rumored to integrate the "Dots" agent, was expected to debut at a Seoul pop-up store (Dec 17-20). OpenAI is reportedly reevaluating whether a consumer hardware play makes sense versus licensing its agent tech to partners. The delay follows a pattern: OpenAI's hardware ambitions (previously a Jony Ive device) have repeatedly shifted. The Seoul pop-up will still proceed for ChatGPT demos.

**Verdict:** Skip unless curious — hardware is a distraction from OpenAI's core model/API business; the delay is unsurprising. [Read the original](https://arstechnica.com/gadgets/2026/12/openai-reportedly-delays-smart-speaker-as-it-mulls-potential-business-use/)

### 11. Anthropic Joins Nasdaq-100 on December 21, First Pure-Play AI Company in Index

*Economic Times · Reuters · 2 min read · Worth knowing*

Nasdaq confirmed Anthropic will enter the Nasdaq-100 before market open Dec 21, alongside General Motors, Hilton, Kimberly-Clark, and Medline. CoreWeave, Alnylam, DexCom, Microchip Technology, and Old Dominion Freight Line exit. Anthropic's inclusion triggers index-fund buying but comes after a bumpy post-IPO ride; it remains the first pure-play AI lab in the index, forcing investors to grapple with valuing a company whose compute bills (~$17B new financing) rival its revenue.

**Verdict:** Skim — a milestone for AI public markets; read if you track index mechanics or Anthropic's stock. [Read the original](https://economictimes.indiatimes.com/tech/technology/anthropic-to-join-tech-heavyweights-in-nasdaq-100-on-december-21/articleshow/136672188.cms)

### 12. Open Models Had a Moment in 2026: The Year Cost Forced Enterprises to Look Beyond Frontier APIs

*Ars Technica · 6 min read · Worth knowing*

A deep dive by Samuel Axon on how 2026 became the year open-weight models went mainstream. Trigger: Uber spent its entire annual cloud budget on Anthropic by April; Salesforce capped employee AI spend at $1K/month after projecting $300M on Anthropic alone. Enterprises piloted open models (GLM-5.3, DeepSeek, Qwen) at a fraction of inference cost. Red Hat shifted 70% of pilot traffic to GLM in two weeks with a $300/month engineer quota vs. $15K for Anthropic. The piece explores definitional debates (OSI vs. "open weights"), licensing (OpenMDW), and the 80/20 future: most tasks at the edge on open models, a few big ones centralized on frontier APIs. Chinese labs lead the open frontier; U.S. labs (Mistral/Nvidia, Nvidia/Nemotron) are catching up. Sovereignty and data privacy drive government adoption.

**Verdict:** Read in full — the best synthesis of the 2026 open-model inflection, with practitioner quotes and economic reality. [Read the original](https://arstechnica.com/ai/2026/12/open-models-had-a-moment-this-year-heres-what-you-need-to-know-about-them/)

## Quick hits

- A. Nvidia shares jump 12% Thursday as Lutnick hearing seen as stalemate — $350B market cap recovered [Reuters](https://www.reuters.com/world/china/nvidia-shares-jump-as-lutnick-defends-china-chip-controls-2026-12-17)
- B. Four state AGs sue Anthropic, OpenAI, Google, Meta, SpaceX seeking court-appointed safety monitors and 10% compute for safety research [Superhuman AI](https://news.jamesraybould.me/)
- C. Google agrees to $1B FTC settlement, will offer AI-free search to schools [Daily Record](https://www.dailyrecordnews.com/ap_news/hitech/google-says-it-will-let-schools-turn-off-its-ai-features-following-a-1b-settlement/article_6cba4145-8bbf-5f8d-a445-52b51a65c89e.html)
- D. U.S. may exempt India and three allies from quantum-tech export curbs under STA-1 status [Economic Times](https://economictimes.indiatimes.com/news/economy/foreign-trade/us-set-to-exempt-india-from-quantum-tech-curbs/articleshow/136739363.cms)
- E. Nvidia acquires 14% stake in L&T's AI infra subsidiary LTN Compute for ₹218.6 crore [Economic Times](https://economictimes.indiatimes.com/markets/stocks/news/larsen-toubro-shares-in-focus-as-nvidia-acquires-14-stake-in-ai-infra-subsidiary-for-rs-218-6-crore/articleshow/136745069.cms)
- F. ECB digital euro pilot targets 2027 launch with offline payments and cash protections [ECB](https://www.ecb.europa.eu/euro/digital_euro/progress/html/ecb.depro261202.en.html)
- G. California AB1609 requires human customer service option by 2027 for companies >$500M revenue [Ars Technica](https://arstechnica.com/tech-policy/2026/12/california-to-chatbot-weary-customers-starting-in-2027-you-can-demand-a-human-agent/)
- H. SpaceX clears key hurdle for $50B "Colossus 3" Arizona data center (6GW, 1300 acres) [Bloomberg Law](https://news.bloomberglaw.com/artificial-intelligence/spacex-clears-key-hurdle-toward-50-billion-arizona-data-center)
- I. ClickHouse raises $500M at $25.5B valuation, eyes 2028 IPO [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-14/clickhouse-lands-500-million-eyes-2028-ipo)
- J. Perplexity raises at $35B valuation with Nvidia participation, 75% increase since August [TechCrunch](https://techcrunch.com/2026/12/14/perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia/)

## Long read

**An Interview With Amazon CEO Andy Jassy About AI Investment and Agentic Commerce**, Stratechery — Ben Thompson's 13,000-word conversation with Jassy covers the AWS origin story, the COVID overbuild as precedent for AI capex, custom silicon economics (3,500 bps neocloud penalty), the barbell demand model, Anthropic vs. OpenAI partnership dynamics, and a philosophical debate on whether retailer-native or horizontal agents win commerce. Essential for understanding the strategic logic behind the largest corporate investment cycle in history. [Read the original](https://stratechery.com/2026/12/17/an-interview-with-amazon-ceo-andy-jassy-about-ai-investment-and-agentic-commerce/)