# HYRE weekly content plan, 30 Nov–6 Dec 2026

Prepared Mon 30 Nov 2026, 10:30–11:15 WIB (UTC+7). All X metrics were pulled live through the public X API between about 10:35 and 10:55 WIB today. They will keep moving.
Scope: (A) what performs in HYRE's niche, (B) a recap of 23–30 Nov, and (C) a plan skeleton. **No post copy is included.** Fierza drafts with Claude.

Method:
- **Weekly sweep (23 Nov 00:00 WIB to now):** recency-paged search over about 70 niche accounts: payments (Stripe, Visa/Cuy, Tempo, PayAI, x402, Coinbase, Circle, a16z twins, Pawlan, Stabledash…), local/open-weight (superalesha, Unsloth, Ollama, CerebralCoding_, witcheer, Nous, Thinky, vLLM, simonw…), and Solana/infra (solana, SolanaFndn, Helius, metaplex, OpenRouter, AI.Engineer, swyx…). Topic searches were added for Black Friday agentic data, x402/MPP/Visa CLI/TAP, open-weight releases, ERC-8004/agent identity, and Workspace MCP.
- **Dataset:** 1,208 unique posts. Of those, 658 are niche-relevant posts from accounts under 300k followers inside the week window.
- **Sampling caveat:** the high-volume accounts @MiaAI_lab, @bebuu_ai, @0xBakeer, @pratikg and @niklaslenz_ai were only partly covered, by a relevancy sample. The first ~7.5 h of 23 Nov is thin for the local-AI group. For 2–4 weeks back, only relevancy-sorted topic searches were used, so that part is a sample and not a full sweep.
- **@Hyre_agent originals:** pulled 50 posts covering 25 Oct–29 Nov. No original has been posted since 29 Nov 21:00 WIB, and the "new article tomorrow" from the 29 Nov post is not live as of this scan.
- **Verification:** every number below was checked against web sources (company docs and blogs, reputable media, on-chain dashboards, HF model cards). Status labels: VERIFIED, PARTIALLY VERIFIED, CONFLICT or FALSE.

---

## A. What performs in HYRE's niche

### A1. Headline patterns (from 658 niche posts, 23–30 Nov)

1. **Exact numbers win.** Posts with a concrete figure (tok/s, %, x, GB, ms, $) got a median **0.24 views per follower vs 0.12** without one. That is 2x the reach. Their median bookmark:like ratio was **0.31 vs 0.11**, almost 3x.
2. **Bookmarks come from "save for later" formats:** setup/how-to walkthroughs, market maps, benchmark tables, and model lists. Likes come from memes, short funny video, and outrageous build claims. Replies come from questions and contrarian takes.
3. **Build-log video with an extreme, specific claim is the top viral format.** @superalesha (27k followers) hit 1.46M views on a "24 KB assembly OS runs Qwen3-0.6B 54% faster than llama.cpp" video. That is 53x his follower count, with 13.4k bookmarks.
4. **Contrarian counter-data travels in payments.** Skeptical takes on Stripe's Black Friday numbers (@bobspaysubstack, @vigstar1, @SherifKozman) and Cuy's "$50K/week" quote were the reply magnets of the week. @vigstar1 (2.2k followers) got 18.9k views. Payments is the one sub-niche where reply counts beat bookmarks.
5. **X Articles are few, but they over-index.** The 4 niche Articles in the week had a median **0.50 views per follower and 0.68 bookmarks per like**, the best of any format. Examples: a16z's "B2A Economy", 178k views and 776 bookmarks, and Meta Pool's Breakpoint recap.
6. **Length sweet spot is 140–320 characters**, a standard post with a hook plus one number (median 0.154 views per follower). Short posts under 140 characters get the lowest bookmark ratio (0.09) unless they carry a funny video.
7. **Timing:** of the 60 highest-viewed niche posts, **28 were posted 21:00–02:59 WIB** (US morning to midday ET) and 9 more at 03:00–05:59 WIB. Only 6 were posted 06:00–11:59 WIB. HYRE's habitual **21:00 WIB slot is right**.
8. **Viral does not mean true.** "Qwen 4 27B just dropped" by @bebuu_ai (3,965 followers) got 152k views. No Qwen4-27B weights exist (see fact pack). Fact discipline is a moat for HYRE's company-blog voice.

### A2. Format examples (real posts, live metrics, WIB)

| Format | Post | WIB | Views | Likes | RTs | Replies | Bookmarks | Why it worked |
|---|---|---|---:|---:|---:|---:|---:|---|
| Build-log video, extreme specific claim | [@superalesha – Qwen3-0.6B in 24 KB assembly OS](https://x.com/superalesha/status/2125682626056839259) (27k fol) | Thu 26 Nov 03:06 | 1,462,495 | 15,250 | 1,674 | 769 | 13,381 | Size number + speed % + "beats llama.cpp" |
| Practical "hidden value" tip + video | [@superalesha – your Gemini sub = 96 GB RTX PRO 6000 in Colab](https://x.com/superalesha/status/2126011712692224264) | Fri 27 Nov 00:54 | 506,902 | 5,792 | 330 | 227 | 10,023 | Bookmarks > likes (1.73) because it's a how-to |
| List / ranking (text) | [@pengsonal – Top 10 uncensored models](https://x.com/pengsonal/status/2125542566024396941) (26k) | Wed 25 Nov 17:50 | 846,908 | 8,030 | 1,053 | 76 | 9,056 | Save-worthy list |
| Launch from product lead | [@cuysheffield – new Visa CLI](https://x.com/cuysheffield/status/2124555774320062807) (39k) | Mon 23 Nov 00:29 | 180,869 | 1,008 | 113 | 176 | 662 | Big-brand launch, plain language |
| Long-form research (X Article) | [@venturetwins – "Welcome to the B2A Economy"](https://x.com/venturetwins/status/2124963980481556930) | Tue 24 Nov 03:31 | 177,945 | 507 | 138 | 223 | 776 | 11k+ agent tests, data-driven |
| Official dev launch (clear spec list) | [@_philschmid – Workspace MCP + gwscli GA](https://x.com/_philschmid/status/2125296446459056156) (133k) | Wed 25 Nov 01:32 | 177,512 | 1,350 | 116 | 79 | 1,341 | Bullet specs, "no billing card" |
| Data chart, counter-intuitive split | [@OpenRouter – why price/token fell 83%](https://x.com/OpenRouter/status/2126685067229769892) | Sat 28 Nov 21:30 | 130,936 | 590 | 83 | 60 | 358 | One chart, three numbers |
| Benchmark, exact hardware (brand) | [@UnslothAI – Inkling 2 Mini 125 tok/s on RTX Pro 6000](https://x.com/UnslothAI/status/2124898356770263382) | Mon 23 Nov 23:10 | 100,226 | 1,525 | 115 | 92 | 692 | Speed number + hardware + "no accuracy loss" |
| Market map (image) | [@DavidPawlan – 262-agent market map](https://x.com/DavidPawlan/status/2125234858960285843) (6.3k) | Tue 24 Nov 21:27 | 42,803 | 340 | 33 | 78 | 419 | 6.8x followers; bookmarks > likes |
| How-to/setup walkthrough | [@witcheer – how I run Nous work with Obsidian + Hermes Agent](https://x.com/witcheer/status/2126390853027443001) (25k) | Sat 28 Nov 02:01 | 30,679 | 570 | 22 | 35 | 1,007 | Bookmark ratio 1.77 |
| Policy explainer w/ date | [@witcheer – Google requires Workspace MCP/gwscli from 1 Feb 2027](https://x.com/witcheer/status/2127153377008341029) | Mon 30 Nov 04:31 | 10,967 | 190 | 9 | 35 | 217 | Concrete deadline |
| Contrarian (small account) | [@vigstar1 – bearish on agentic payments](https://x.com/vigstar1/status/2125751910997320071) (2.3k) | Thu 26 Nov 07:42 | 18,891 | 126 | 4 | 43 | 89 | 8.4x followers, operator credibility |
| Counter-data (small account) | [@bobspaysubstack – Stripe numbers vs Adobe](https://x.com/bobspaysubstack/status/2126816957399789741) (3.4k) | Sun 29 Nov 06:14 | 9,468 | 54 | 2 | 13 | 40 | Uses a second dataset to reframe |
| Benchmark, exact hardware (small) | [@CerebralCoding_ – Inkling 2 Mini 254 tok/s, 452 across 8 users](https://x.com/CerebralCoding_/status/2125877745158607113) (2.7k) | Thu 26 Nov 16:02 | 13,841 | 204 | 6 | 22 | 150 | 5.2x followers |
| Benchmark, everyday hardware (small) | [@CerebralCoding_ – 8 coding agents on a 64 GB M5 Pro Mac mini](https://x.com/CerebralCoding_/status/2126593935338344826) | Sat 28 Nov 15:27 | 10,239 | 125 | 5 | 19 | 118 | "Your Mac mini was never too small" hook |
| Question / poll-style | [@niklaslenz_ai – RTX 5090 vs DGX Spark for your desk?](https://x.com/niklaslenz_ai/status/2127010023322648596) (3.7k) | Sun 29 Nov 19:01 | 27,096 | 128 | 1 | 86 | 38 | Reply magnet (7.4x followers) |
| Data drop (identity) | [@ChainAware – ERC-8004 W45–W47 registrations](https://x.com/ChainAware/status/2126791061913923765) (79k) | Sun 29 Nov 04:31 | 11,207 | 199 | 15 | 1 | 1 | Numbers but no takeaway → no saves |
| Meme video (giant) | [@venturetwins – "Claude whenever you try to do ML research"](https://x.com/venturetwins/status/2126411028238041195) | Sat 28 Nov 03:21 | 761,500 | 12,905 | 1,132 | 320 | 1,806 | Pure humor, likes-heavy |
| Partner/peer micro-launch | [@ZeroLuxAgents – Tempo agents can hire Zero Lux agents via MPP](https://x.com/ZeroLuxAgents/status/2126675173856174430) (344) | Sat 28 Nov 20:50 | 488 | 34 | 3 | 17 | 1 | Peer-scale reference for HYRE |

Older (2–4 weeks back), for comparison:
- [@Prince_Canuma – 1T model (Mistral Large 4) on 2 M3 Ultras, 20 tok/s](https://x.com/Prince_Canuma/status/2117367797462315150): 3 Nov 04:26 WIB, 11,667 views, 93 likes, 22 bookmarks.
- [@DavidPawlan – "who to follow in agentic commerce"](https://x.com/DavidPawlan/status/2117366101289934984): 3 Nov 04:19 WIB, 22,193 views, 221 bookmarks. Its bookmark:like ratio is 1.59.
- [@TokenizedPod – "Know Your Agent is the most important problem in payments"](https://x.com/TokenizedPod/status/2120909495337411046): 12 Nov 23:00 WIB, 19,463 views.

### A3. What drives bookmarks vs likes
- **High bookmarks (b/l ≥ 0.7):** tool/setup walkthroughs (witcheer 1.77, superalesha Colab 1.73), lists (pengsonal 1.13), market maps (Pawlan 1.23), benchmark tables (CerebralCoding_ 0.74–0.94), and research Articles (B2A 1.53).
- **High likes, low bookmarks:** memes, Thanksgiving/personal posts, news headlines without a usable takeaway (ChainAware b/l 0.01), and launch announcements from big brands (Thinky Vera CPU 0.11).
- **High replies:** direct questions (niklaslenz 86 replies), contrarian takes on popular data (vigstar1 43, swyx "agentic payments is divisive" 190), and giveaway/promo posts. Promo replies are low-quality, so skip that tactic.

### A4. @Hyre_agent's own originals (25 Oct–29 Nov, 45 roots + thread parts)
- **Median by format:** Article 726 views / 19 likes (n=5), text 552 / 15 (n=16), video 536 / 16 (n=21), photo 359 / 12 (n=3).
- **Trend:** the last two weeks (16–29 Nov, 14 roots) had median 474 views. Before that (31 roots), median 571. Reach is drifting down.
- **Bookmarks are 0–2 on almost every post.** The niche winners above get bookmarks ≥ 0.5x likes. That gap is the main growth lever.
- **Best:**
  - [Weekend trip budget, no bank password](https://x.com/Hyre_agent/status/2120522182304428292): video, Wed 11 Nov 21:21. 1,156 views, 20 likes, 4 RTs.
  - [Article "Agents will buy the wrong thing. Plan for it."](https://x.com/Hyre_agent/status/2122650828742017352): Tue 17 Nov 18:19. 1,021 views, 13 likes.
  - [Cloud subscriptions out, local hardware in](https://x.com/Hyre_agent/status/2121968462054805828): Sun 15 Nov 21:08. 850 views, 40 likes, 24 replies.
  - [Article "Who do you call when your agent's payment fails?"](https://x.com/Hyre_agent/status/2117241840047099910): Mon 2 Nov 20:06. 764 views, 24 likes.
- **Weakest roots:**
  - [Sunday recap 29 Nov](https://x.com/Hyre_agent/status/2127039886570274990): 21:00, 245 views, 9 likes, 0 bookmarks.
  - [Link-only post 21 Nov](https://x.com/Hyre_agent/status/2124140777378836681): 21:00, 130 views.
  - Thread follow-ups get 45–190 views (e.g. the 30 Oct curl audit steps, 45–151 views), so the key info should sit in the root post.
- **Last week's dailies (all 21:00 WIB):**
  - 23 Nov: Article, 641 views.
  - 24 Nov: LoRA, video, 653.
  - 25 Nov: Stripe 80x, video, 323.
  - 26 Nov: Homura chain test, video, 480.
  - 27 Nov: Adobe BF, video, 326.
  - 28 Nov: Meteora LP, photo, 359.
  - 29 Nov: Sunday recap, text, 245.
  - News-commentary posts that restate big-brand data (Stripe, Adobe) underperformed HYRE's own test or demo posts.
- **Takeaways for HYRE (angles, not copy):**
  1. Lead with HYRE's own measured number on a named machine or endpoint.
  2. Make 1–2 posts a week save-worthy: a checklist, a how-to-call-it, or a comparison table image.
  3. When citing big-brand data, add a second dataset or a counter-number instead of restating it.
  4. Ask one real question on weekends.
  5. Keep 21:00 WIB.

---

## B. Weekly recap, 23–30 Nov 2026 (by pillar)

### P1 Payments / rails (x402, MPP, Visa CLI/TAP, Stripe, Black Friday)
- **Visa CLI new version** (agent wallet: verify agent with a US Visa card, earn/pay OUSD on Tempo over MPP, TAP signature on every paid request).
  - X: [@cuysheffield](https://x.com/cuysheffield/status/2124555774320062807), 23 Nov 00:29 WIB.
  - Sources: [Tempo blog](https://tempo.com/blog/visa-cli-brings-verified-agents-to-mpp-with-trusted-agent-protocol/) and [Visa CLI docs: status](https://app.visacli.sh/docs/status). New agents' keys have been in the production Visa Agent Directory since 18 Nov. The limit is 25 agents per card. **VERIFIED**
- **Stripe Link Agent Wallet, Black Friday** (Ernie Tedeschi, Stripe chief economist, X article 28 Nov US time):
  - Volume **+36%** vs the previous record day (Wed 25 Nov). Transaction count +32%.
  - Spend **+95%** and purchases **+71%** vs the prior Friday (20 Nov). Agent shoppers **+49%** week over week.
  - **One third** were first-time agent buyers. Retail's share was 2x its October average. No dollar totals were given.
  - X: [@venturetwins](https://x.com/venturetwins/status/2126769979509149838), 29 Nov 03:07 WIB, 28.6k views. [@JonathanCordeau](https://x.com/JonathanCordeau/status/2126820111906681100).
  - Sources: [The Decoder](https://the-decoder.com/some-shoppers-let-ai-agents-spend-more-than-10000-on-black-friday-stripe-data-shows/), [AgenticFeed](https://agenticfeed.io/stripe-link-black-friday-agentic-spending-record/), [Sulat](https://news.sulat.com/2026/11/29/stripe-link-agent-black-friday/). **VERIFIED** (company source via X article, plus 3 independent reports).
  - "~99x / nearly 100x vs 1 Sept": reported by AgenticFeed from the same article. It was not seen on a stripe.com page. **PARTIALLY VERIFIED**
  - The earlier 20 Nov figure, "nearly 80x since early Sept (7-day avg)", is **VERIFIED** ([Dealroom](https://dealroom.co/news/174811-stripe-says-ai-agent-spending-jumped-80x-since-september/), [Sulat](https://news.sulat.com/2026/11/22/stripe-link-agent-spend/)).
- **Adobe Black Friday:**
  - US online spend **$13.1B, +11.1% YoY**, beating the $12.9B forecast. Cyber Monday is forecast at **$15.1B**.
  - AI traffic to retail sites rose **+100% YoY** on BF. AI visits converted **68% better** (38% in 2025) and brought **126% more revenue per visit**.
  - Sources: [Adobe holiday report](https://business.adobe.com/resources/holiday-shopping-report.html), Reuters via [Investing.com](https://www.investing.com/news/stock-market-news/black-friday-online-shopping-rises-to-131-billion-in-the-us-adobe-analytics-data-shows-5054328), [CMSWire](https://www.cmswire.com/digital-experience/who-won-black-friday-conversions-ai-in-a-landslide/). **VERIFIED**
  - Counter-take: [@bobspaysubstack](https://x.com/bobspaysubstack/status/2126816957399789741), 29 Nov 06:14 WIB.
- **Visa's Cuy Sheffield: on-chain agent payments over x402 + MPP are "around $50,000 a week", flat for 6–8 months.** This comes from Visa's internal weekly report and excludes card-based agent spend.
  - Said on the Stabledash Neo show, 24 Nov. X: [@stabledash](https://x.com/stabledash/status/2126409570645950718), 28 Nov 03:15 WIB.
  - Sources: [Stabledash episode](https://live.stabledash.com/shows/neo/episodes/visas-cuy-sheffield-on-ai-agents-stablecoins-and-what-comes-fA6zAvjGuMk), [OneSafe write-up with quote/timestamp](https://www.onesafe.io/blog/visa-agentic-payments-volume-50k-week-x402-mpp). **VERIFIED** (interview quote; the underlying report is not public).
- **x402 "2,000+ services in a month"** (PayAI citing @XenBH). X: [@PayAINetwork](https://x.com/PayAINetwork/status/2126345250751086749), 27 Nov 22:59 WIB.
  - Independent counts use different scopes: x402scan-based index **1,700 paid Base sellers in 30 days** (as of 11 Nov, [asundial](https://asundial.com/sellers)), other scans 1,831–1,992. **PARTIALLY VERIFIED**
- **Tempo:**
  - Machine-payments/x402 **facilitator**: accept USDC on Base, settle as OUSD on Tempo. Launched 19–20 Nov.
    - [Tempo docs](https://developers.tempo.xyz/docs/guide/machine-payments/x402-facilitator). X: [@brendan_j_ryan](https://x.com/brendan_j_ryan/status/2125716715397152768), 26 Nov 05:22 WIB. **VERIFIED** (docs; launch date from secondary reports).
  - **Tempo Zones** compliance controls: [@tempo](https://x.com/tempo/status/2126376485372268578), 28 Nov 01:03 WIB. Company post only. **UNVERIFIED beyond X** (not checked further).
- **BNB Chain new L1 litepaper** (26 Nov): payments + AI agents, native account abstraction with scoped agent permissions and spend limits. DevNet now, testnet targeted Q1 2027. [BNB Chain blog](https://www.bnbchain.org/en/blog/introducing-bnb-chains-new-l1-litepaper). **VERIFIED** (competitor context).
- **Peer signal:** [@ZeroLuxAgents](https://x.com/ZeroLuxAgents/status/2126675173856174430), 28 Nov 20:50 WIB. Tempo/Visa CLI agents can buy Zero Lux credit over MPP. X only.

### P2 Homura / local open-weight
- **Inkling 2 Mini** (Thinking Machines): released 20 Nov, Apache 2.0, **26.4B total / 3.4B active**, ~20 GB checkpoint, needs 32 GB+ memory, 1M context. [HF model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini). **VERIFIED**. This week was its local-ecosystem wave:
  - **Unsloth:** GGUF **125 tok/s on RTX PRO 6000**, ~1.9x faster. [Unsloth docs](https://unsloth.ai/docs/models/inkling-2-mini). X: [@UnslothAI](https://x.com/UnslothAI/status/2124898356770263382), 23 Nov 23:10 WIB. **VERIFIED**
  - **Ollama v0.40.18** adds Windows/Linux support. [GitHub release](https://github.com/ollama/ollama/releases/tag/v0.40.18). X: [@ollama](https://x.com/ollama/status/2125780317747466548), 26 Nov 09:34 WIB. **VERIFIED**
  - **Unsloth free fine-tune notebook** (22 GB VRAM): [@UnslothAI](https://x.com/UnslothAI/status/2125243469094605071), 24 Nov 22:01 WIB. X only.
  - **Community benchmarks** (X only, not independently re-measured): [@CerebralCoding_ 254 tok/s](https://x.com/CerebralCoding_/status/2125877745158607113), [@MiaAI_lab DGX Spark prefill +60%](https://x.com/MiaAI_lab/status/2127071029084233985), [@qiweiiiy 25 tok/s decode on 32 GB M2](https://x.com/qiweiiiy/status/2124503443297739200).
- **GLM-5.4** (Z.ai), released 23 Nov. Weights and model card **not yet published** ("after safety hardening"). [Z.ai blog](https://z.ai/blog/glm-5.4). **VERIFIED**. Related: [@superalesha](https://x.com/superalesha/status/2124760699188441227), [@simonw](https://x.com/simonw/status/2125017693917155424).
- **"Qwen 4 27B just dropped"**: [@bebuu_ai](https://x.com/bebuu_ai/status/2125808088527872254), 26 Nov 11:25 WIB, 152k views. **FALSE / unconfirmed.** As of 28 Nov no Qwen4-27B weights or official HF repo existed ([SwissGPU](https://www.swissgpu.ch/news/qwen-4-27b-release-date), [Alibaba Qwen4-Max release](https://home.alibabagroup.com/en-US/document-2060139246777270272)). Do not cite.
- **Malicious GGUF scan** (Malspark, 26–27 Nov):
  - **3,273,389** public HF repos scanned, **5 malicious GGUF** repos, **2,428 downloads**, 2 actors.
  - Payloads: a Windows RAT appended after the last tensor, and poisoned chat templates that instruct shell-capable agents.
  - Source: [Malspark](https://malspark.com/blog/malicious-gguf-models-hugging-face/). X: [@not_sacke](https://x.com/not_sacke/status/2126786799708078224), 29 Nov 04:14 WIB. **VERIFIED** (single primary research source).
- **OpenRouter:**
  - Effective price per paid token **fell 83%** (5 Jan → 16 Nov: $0.84 → $0.15 per M tokens). Drivers: **caching 47%**, **shift to open-weight 30%**, list-price cuts **<1%**.
  - Tokens are up **44x** YTD while spend is up **7.6x**.
  - X: [@OpenRouter](https://x.com/OpenRouter/status/2126685067229769892), 28 Nov 21:30 WIB. Sources: [OpenRouter blog](https://openrouter.ai/blog/insights/is-jevons-paradox-holding/), [OfficeChai](https://officechai.com/ai/caching-not-price-cuts-drove-the-83-fall-in-price-per-token-on-openrouter-this-year/). **VERIFIED**
  - **Open-weight share of spend is 35%**, up from 15% in January (DeepSeek 10%, Moonshot 8%, Zai 7%). X: [@OpenRouter](https://x.com/OpenRouter/status/2125297504858305021), 25 Nov 01:36 WIB. Source: [HuggingNews](https://huggingnews.com/ai/open-weight-ai-models-now-account-for-35percent-of-openrouter-spend-4a8bf789). **VERIFIED** (company post + secondary).
- **Local build-log virality:** superalesha's assembly-OS, hypervisor and eBPF agent-exfiltration videos ([1](https://x.com/superalesha/status/2125682626056839259), [2](https://x.com/superalesha/status/2126420450737610808), [3](https://x.com/superalesha/status/2126747754898579601)). These are format references only. The claims are his own and were not independently checked.

### P3 Endpoint / architecture
- **Google Workspace MCP servers + `gwscli` GA (24–25 Nov):**
  - 8 servers. Personal mode needs no billing card.
  - The Standard Tier is free at **5,000 requests/day per project per product**.
  - From **1 Feb 2027**, AI agents accessing Workspace data **must use Workspace MCP or gwscli**.
  - From **1 Apr 2027**, Scaled Tier billing applies, and Scaled MCP usage is billed from the first request.
  - Sources: [Google dev docs: usage tiers](https://developers.google.com/workspace/guides/quota-usage-tiers), [Workspace Updates blog](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html). X: [@_philschmid](https://x.com/_philschmid/status/2125296446459056156), [@witcheer](https://x.com/witcheer/status/2127153377008341029). **VERIFIED**
- **Hermes Agent** v0.23.4 and setup surveys: [@witcheer](https://x.com/witcheer/status/2125259648685027530), 24 Nov 23:06 WIB, and [setup post](https://x.com/witcheer/status/2126390853027443001). X only.
- **a16z "B2A economy"** (11k+ agent tests on how agents pick products): [@venturetwins](https://x.com/venturetwins/status/2124963980481556930). X Article; numbers not re-checked.
- **OpenRouter "deslop via MCP" tip:** [@OpenRouter](https://x.com/OpenRouter/status/2126425604614681050). X only.

### P4 Agent identity (ME Protocol .me / ERC-8004 / TAP)
- **ERC-8004 registrations** (ChainAware, Base):
  - Weekly: **W45 33,173**, **W46 52,716**, **W47 44,689** (−15.2% WoW).
  - Agents per owner is **1.024**, flagged by ChainAware as a Sybil pattern for the 5th week.
  - **68%** of 1.75M indexed agents have untraceable owner funding.
  - Source: [ChainAware W47 tracker](https://chainaware.ai/blog/erc-8004-agent-trust-tracker-week-47-2026-sybil-pattern-fifth-week/). X: [@ChainAware](https://x.com/ChainAware/status/2126791061913923765), 29 Nov 04:31 WIB. **VERIFIED** (single primary indexer; not cross-checked on 8004scan).
- **Visa TAP inside MPP:** the agent's TAP signature covers the MPP credential and is checked before settlement. Unknown or revoked agents are refused and nothing is charged. Source: [Tempo blog](https://tempo.com/blog/visa-cli-brings-verified-agents-to-mpp-with-trusted-agent-protocol/). **VERIFIED**
  - Visa CLI docs say plainly that the card step "isn't a KYC, KYB or sanctions check" ([docs](https://app.visacli.sh/docs/your-visa-card)). **VERIFIED**
- **Opinion signal:** [@WillPapper](https://x.com/WillPapper/status/2124592917285146819), "Visa has one of the most compelling approaches to agent identity", 23 Nov 02:56 WIB, 11.6k views.
- **Noise to avoid:** Binance Agent ID / TermiX shill threads and $KYA memecoin posts dominated "agent identity" search volume. Low quality.

### P5 Solana AI / Solana rails
- **Samsung Wallet: USDC on Solana** for about **82M compatible US Galaxy devices**. Note: it went **live 2 Nov**, so this is not new this week. SF repeated it on 29 Nov.
  - Sources: [solana.com](https://solana.com/news/samsung-wallet-solana), [PR Newswire](https://www.prnewswire.com/news-releases/samsung-partners-with-solana-to-natively-deliver-stablecoins-in-samsung-wallet-to-82-million-us-galaxy-devices-302901200.html). X: [@SolanaFndn](https://x.com/SolanaFndn/status/2127055566304645226), 29 Nov 22:02 WIB. **VERIFIED**
- **SF quote: "$6T stablecoin volume YTD, over $18B stablecoins".** X: [@SolanaFndn](https://x.com/SolanaFndn/status/2126692376970400226), 28 Nov 21:59 WIB.
  - $6T: only the SF quote plus reprints. CryptoBriefing reported $5T earlier. **PARTIALLY VERIFIED**
  - $18B: **CONFLICT.** DefiLlama shows Solana stablecoin supply at **$12.8B on 30 Nov** (peak $16.3B, Dec 2025) ([DefiLlama](https://defillama.com/stablecoins/solana)). Do not cite $18B as current.
- **SBI Solana Global** began operations 25 Nov (SBI + SMBC + Solana Foundation; stablecoin payments, tokenization). Sources: [SBI Solana Global](https://sbisolana.co.jp/en/news/2026-11-sbi-solana-global-launch/), [The Block](https://www.theblock.co/news/business/2026-11-25-japans-sbi-smfg-tap-solana-stablecoin-tokenization-joint-venture-446131). **VERIFIED**
- **Tokenized stocks "$85M+" on Thanksgiving:** [@solana weekly recap](https://x.com/solana/status/2127039882094641286), 29 Nov 21:00 WIB, 84k views. **CONFLICT**: Sunrise says >$85M (Blockworks), Sunrise also says >$100M, and Kamino says $104M (Token Terminal) ([Solana Hub](https://solanahub.de/en/news/thanksgiving-tokenisierte-aktien-volumen/)).
- **Solana Playground with an AI agent in the browser IDE:** [@solana](https://x.com/solana/status/2126148670769009006), 27 Nov 09:58 WIB, 101k views. X only.
- **PayAI framing "millions of tiny payments per request; x402 settles on Solana, Base…":** [@PayAINetwork](https://x.com/PayAINetwork/status/2126732603764162641), 29 Nov 00:39 WIB. Opinion.

---

## C. Verified fact pack

| # | Fact | Number | Source | Status |
|---|---|---|---|---|
| 1 | Stripe Link agentic volume, BF vs prior record day (25 Nov) | +36% (count +32%) | Ernie Tedeschi X article; The Decoder; AgenticFeed; Sulat | VERIFIED |
| 2 | Stripe Link BF vs prior Friday | spend +95%, purchases +71%, shoppers +49% WoW | same | VERIFIED |
| 3 | First-time agent shoppers on BF | 1 in 3 | same | VERIFIED |
| 4 | Stripe agent spend vs 1 Sept | ~80x (20 Nov); ~99x (28 Nov, 7-day) | Dealroom/Sulat; AgenticFeed | 80x VERIFIED / 99x PARTIALLY |
| 5 | Adobe BF US online spend | $13.1B, +11.1% YoY; Cyber Monday fcst $15.1B | Adobe report; Reuters; CMSWire | VERIFIED |
| 6 | Adobe AI traffic on BF | +100% YoY; converts 68% better; +126% revenue/visit | CMSWire; Media Play News; Reuters | VERIFIED |
| 7 | On-chain agent payments x402+MPP (Visa internal) | ~$50K/week, flat 6–8 months | Stabledash episode; OneSafe | VERIFIED (quote) |
| 8 | x402 paid services/sellers | "2,000+ in a month" (PayAI/XenBH) vs 1,700 Base sellers 30d (x402scan index) | PayAI X; asundial | PARTIALLY |
| 9 | Visa CLI | card-verified agents, OUSD on Tempo over MPP, TAP sig on every paid request, 25 agents/card | Tempo blog; Visa CLI docs | VERIFIED |
| 10 | Tempo x402 facilitator | Base USDC in, OUSD on Tempo out | Tempo docs | VERIFIED |
| 11 | Google Workspace MCP | GA; free 5,000 req/day/product; agents must use MCP/gwscli from 1 Feb 2027; billing 1 Apr 2027 | Google dev docs; Workspace blog | VERIFIED |
| 12 | OpenRouter price/token | −83% ($0.84→$0.15/M); caching 47%, open-weight 30%, list cuts <1%; tokens 44x, spend 7.6x | OpenRouter X + blog; OfficeChai | VERIFIED |
| 13 | OpenRouter open-weight share of spend | 35% (15% in Jan) | OpenRouter X; HuggingNews | VERIFIED |
| 14 | Inkling 2 Mini | 20 Nov, Apache 2.0, 26.4B/3.4B active, ~20 GB, 32 GB+ | HF model card | VERIFIED |
| 15 | Unsloth Inkling 2 Mini GGUF | 125 tok/s on RTX PRO 6000 (~1.9x) | Unsloth docs; HF discussion | VERIFIED |
| 16 | Ollama Inkling 2 Mini Win/Linux | v0.40.18 | GitHub release | VERIFIED |
| 17 | GLM-5.4 | released 23 Nov, no weights/model card yet | Z.ai blog | VERIFIED |
| 18 | "Qwen 4 27B dropped" | no weights as of 28 Nov | SwissGPU; Alibaba release | FALSE |
| 19 | Malicious GGUF on HF | 3,273,389 repos scanned; 5 malicious; 2,428 downloads | Malspark | VERIFIED (single primary) |
| 20 | ERC-8004 registrations | W45 33,173; W46 52,716; W47 44,689; 1.024 agents/owner | ChainAware W47 | VERIFIED (single primary) |
| 21 | Samsung Wallet USDC on Solana | ~82M US Galaxy devices; live 2 Nov | solana.com; PR Newswire | VERIFIED |
| 22 | Solana stablecoin volume YTD | $6T | SF quote only | PARTIALLY |
| 23 | Solana stablecoin supply | SF says ">$18B"; DefiLlama $12.8B (30 Nov) | DefiLlama | CONFLICT |
| 24 | Tokenized stocks on Solana, Thanksgiving | $85M+ vs $100M+ vs $104M | Solana Hub | CONFLICT |
| 25 | SBI Solana Global launch | 25 Nov | SBI Solana Global; The Block | VERIFIED |
| 26 | BNB Chain new L1 for payments/agents | litepaper 26 Nov; testnet Q1 2027 | BNB Chain blog | VERIFIED |

Link checks (curl, 30 Nov):
- Most source URLs returned 200.
- Adobe (no response), Investing/Reuters (403), The Block (403) and solana.com (429) blocked the bot. Their content was read through search and fetch during verification.

---

## D. Weekly plan skeleton (Mon 30 Nov – Sun 6 Dec)

Slot time: **21:00 WIB** daily (= 09:00 ET). This matches HYRE's habit, and 28 of the top-60 niche posts landed 21:00–02:59 WIB. The Article goes on Monday at **20:00–21:00 WIB**, because the 29 Nov post promised "new article tomorrow". Quote-posts work best within ~12 h of the source post.

| Day | Pillar | Slot / format | Angle (no copy) | Fact pack to use | Time (WIB) |
|---|---|---|---|---|---|
| Mon 30 Nov (Cyber Monday) | P1 | **Weekly X Article** | "Black Friday's agentic numbers, read with two datasets". Stripe's growth multiples vs Visa's ~$50K/week on-chain vs Adobe AI-referral conversion. Point: growth is real but the base is small and mostly card rails, so per-call stablecoin rails are a different market. Close on where HYRE sits (402 pay-per-call, brake in the payment layer). | #1–#8 (+ Stripe's own caveat: no dollar totals) | 20:00–21:00 |
| Tue 1 Dec | P3 | Daily Original (explainer + one image with 3 dates) | Google routes agent access through MCP/CLI with tiers and dates. Contrast "agent access by policy and quota" with "agent access by a 402 and a per-call price". What a builder should note before 1 Feb / 1 Apr 2027. | #11 | 21:00 |
| Wed 2 Dec | P2 | Daily Original / **benchmark** (video or table) | Homura on one named machine: HYRE's own measured tok/s / latency / RAM, plus one honest caveat. Use the format of Unsloth/CerebralCoding_ (hardware + number + before/after). Only use numbers HYRE measured itself. Context line: open-weight is now 35% of OpenRouter spend. | #13, #14–#15 (context only) | 21:00 |
| Thu 3 Dec | P4 | Quote-Post or Micro-Take (chart image) | "Registry count ≠ trust". ERC-8004 W47 is 44,689 regs at 1.024 agents/owner, which ChainAware calls a Sybil pattern. Visa's TAP checks a signature before settlement but says it is not KYC. Where `.me` passports fit: identity checked at payment time. | #20, #9 | 21:00 |
| Fri 4 Dec | P1/P3 | High-signal Quote-Post of @OpenRouter's 83% chart (or Daily Original) | Per-token price fell mostly from caching and model mix, not list cuts. Agent workloads are cache-heavy. What that means for pricing an agent call per request vs per token. Optional second data point: Tempo facilitator / x402 seller counts. | #12, #10, #8 (label as partial) | 21:00 |
| Sat 5 Dec | P2 | Weekend Micro-Take (light, "touch grass" tone) + a question | GGUF supply-chain check before the weekend download. 5 poisoned GGUFs found in 3.27M repos (2,428 downloads). One real question for replies: what do you check before loading a model? Tie to how Homura is published (only if true). | #19 | 21:00 |
| Sun 6 Dec | P5 | Sunday recap, upgraded into a **save-worthy list** (not a diary). Sunday recap had the lowest views (245). | "5 numbers from the agent-payments week" with links: Stripe Cyber Monday update (if published Tue 1 Dec), Adobe final Cyber Monday, Samsung/Solana USDC (82M devices, live since 2 Nov), SBI Solana Global, BNB's agent L1 as competitor context. Do not use the $18B or $85M figures. | #5, #21, #25, #26 (+ new Cyber Monday data if published and checked) | 21:00 |

Things to watch this week (re-verify before using):
- Stripe's Cyber Monday / Travel Tuesday agentic update. Tedeschi said Stripe will keep tracking.
- Adobe's final Cyber Monday number (forecast $15.1B).
- Whether Qwen4 small open weights or GLM-5.4 weights ship.
- ChainAware W48 ERC-8004 numbers.
- Any official x402 Foundation or x402scan monthly figure.

Not to cite: "Qwen 4 27B dropped", Solana ">$18B stablecoins" as current supply, tokenized stocks "$85M+" as a single settled number, and the "100x" Stripe figure without the "per AgenticFeed, 7-day avg vs 1 Sept" caveat.
