# HYRE weekly content plan, 7 to 13 Dec 2026

Built Mon 7 Dec 2026, 13:55 to 15:00 WIB (UTC+7). Angles and fact packs only. No post copy. Fierza drafts with Claude.
History check: every @Hyre_agent original, reply and article from 7 Sep to 7 Dec 2026 (94 originals and articles read in full via the public X API on 7 Dec, plus 1,473 replies from the 1 Dec reply log and 122 replies from 1 to 7 Dec read today). Niche scan: public X search, posts on or after 30 Nov only. Metrics keep moving.

---

## Plan rules (read first)

1. **Monday = X Article, handled by Fierza.** No topic candidates in this plan.
2. **Sunday = Build in public.** Recap of what HYRE shipped and posted Tue to Sat. Build in public is used on Sunday only.
3. **HYRE is the subject every day** (rule added 7 Dec). Each idea is about HYRE's own product: endpoints, Homura, rails, identity. Outside news is only the hook. Product facts come only from hyreagent.fun, mpp.hyreagent.fun and huggingface.co/hyrelabs; anything else about HYRE is [CONFIRM].
4. **News hooks: last 7 days only** (on or after 30 Nov 2026), and only when they fit who HYRE is: agent payments and x402, Homura and open-weight local agent models, paid tool endpoints for agents, agent identity. Older or off-brand hooks are dropped.
5. **No repeat angles from the last 3 months** (7 Sep to 7 Dec). Full log in Appendix A. Overlaps found while planning are in section 3.
6. **HYRE pillars only:** x402 and agent payments; Homura; Tool showcase; Build in public (Sunday only); Market commentary (HYRE link must be real); Agent identity. No pillar two days in a row.
7. **Never invent metrics.** Every outside number carries its source and month/year inline.
8. **Always [CONFIRM] before public:** HYRE pricing, usage, paid calls or revenue; status of Robinhood Chain r402, SKALE and Tempo; quotes from partner posts; any roadmap, launch date or coming-soon feature.
9. **Format:** one long post, link in the first reply. No threads, no quote posts, no graphics unless Fierza asks. Weekends text only, relaxed tone.
10. **Slots changed (since 30 Nov):** 18:00 WIB is the main daily slot and gets the day's strongest post. 20:00 WIB is the second slot. Monday article goes at 20:00 WIB. Same on weekends. Basis: 3 Dec posting-time analysis (18:00 about 1.28x median reach, 20:00 about 1.05x, 21:00 0.96x; /workspace/hyre_posting_time_2026-12-03.md) and the 5 Dec audience check (engaged audience mostly North America and Europe, 18:00 and 20:00 WIB still fit; /workspace/hyre_audience_geo_2026-12-05.md).
11. **Copy rules** on every line, titles and angle wording included: no line or sentence starts with a number or $; no em dashes, no emoji; max one hashtag; no "not X, it's Y" and no groups of three; max one "it" per paragraph; banned words (revolutionary, game-changer, LFG, wagmi, to the moon, alpha, ecosystem, empower, unlock); no $HYRE price, market cap or buy calls; never frame uncensored as "no rules" (the brakes sit in the payment layer); don't attack competitors; credit others by name.
12. **Saturated, skip:** spend caps and guardrails outside the model, Stripe agentic shopping, Adobe Black Friday.

---

## 1. The week at a glance

| Date | Pillar | One-line idea | Format | Slot (WIB) | Facts used, with sources | [CONFIRM] items |
|---|---|---|---|---|---|---|
| Mon 7 Dec | Article | Article, handled by Fierza | X Article | 20:00 | Set by Fierza | Set by Fierza |
| Tue 8 Dec | Tool showcase | Coinbase sees agents on some harnesses lean into derivatives, and HYRE sells an agent Nansen's perp screener and perp leaderboard one call at a time before it acts. | Long post, link in first reply | 18:00 | Coinbase for Agents: Claude, Codex and Muse traders go for derivatives, while Grok Bot, Grok and Custom CLI traders lean spot ([CoinbaseDev, 5 Dec 01:46 WIB](https://x.com/CoinbaseDev/status/2128923884489732258); Coinbase Developer Platform on X, Dec 2026). HYRE live catalogue lists Nansen Perp Screener (raw) at $0.025 and Nansen Perp Leaderboard (raw) at $0.075 per call, served by api.nansen.ai over x402 in USDC, "direct from Nansen, no enrichment" (hyreagent.fun, read 7 Dec 2026). | Both perp endpoints live on the day at those prices; which rail serves them; any usage figure; whether HYRE adds anything on top of the raw Nansen data |
| Wed 9 Dec | Homura | UsePod's new zero data retention mode never routes to marketplace GPU operators, a group that includes the node serving Homura, so we walk through where a HYRE prompt goes on each route. | Long post, link in first reply | 18:00 | ZDR live on UsePod ([UsePodAI, 7 Dec 02:49 WIB](https://x.com/UsePodAI/status/2129664470607958455)). Per-request header `X-Pod-ZDR: true`; fails closed with a 503 and never falls back to a non-ZDR route; marketplace GPU operators and resold keys are never used; UsePod calls ZDR a contractual guarantee resting on upstream terms, with the gateway processing requests in plaintext in memory (docs.usepod.ai/using/zero-data-retention, Dec 2026). HYRE: when Homura cannot serve a call, HYRE buys the completion from the UsePod marketplace over x402; the node that answers is also listed on UsePod; on the local route no request leaves the machine unless it is a paid call you chose (hyreagent.fun, Dec 2026). | Whether the Homura node counts as a marketplace GPU operator on UsePod; whether HYRE's router sends `X-Pod-ZDR` on fallback calls; what HYRE's gateway stores per call (receipt fields only?); whether the Homura node's own terms say anything about retention |
| Thu 10 Dec | x402 and agent payments | x402 went live on BNB Chain through PayAI this week, and HYRE's BSC rail already lets an agent pay in whichever dollar stablecoin it holds from one balance. | Long post, link in first reply | 18:00 | x402 payments live on BNB Chain ([PayAINetwork, 4 Dec 23:00 WIB](https://x.com/PayAINetwork/status/2128882017672794332)). Elfa became PayAI's first BNB Chain merchant with 5,147 payments settled through PayAI ([PayAINetwork, 4 Dec 22:35 WIB](https://x.com/PayAINetwork/status/2128875824589987972)); 12% of Elfa consumer-app payments now go through x402, per Elfa (PayAI case study, Dec 2026). HYRE settles BSC through b402, accepts USD1 and USDT next to USDC summed server-side, and "the chain only picks the stablecoin" (hyreagent.fun, Dec 2026). | BSC rail live status; b402 vs PayAI as the BSC facilitator, and any plan to switch (roadmap); why mpp.hyreagent.fun lists SKALE and Tempo but no BSC |
| Fri 11 Dec | Market commentary | Two open-weight releases this week led with tool calling, and HYRE's paid tools answer any model that can present payment, with Homura as the one we run ourselves. | Long post, link in first reply | 18:00 | Qwen4-35B-A3B on Hugging Face since 3 Dec: Apache-2.0, 35B total with 3B activated, native 1,000,000-token context (Qwen model card, Dec 2026). Flint 1.1: tool-calling scores up 10% on Terminal Bench 2.1 and 22% on MCP Atlas (filtered) ([josh_tobin_, 3 Dec 00:24 WIB](https://x.com/josh_tobin_/status/2128178572154265604); Recursive, Dec 2026). HYRE FAQ: every tool is plain paid HTTP, so any model or script that can present payment can call it; MCP server installs in Claude Desktop or Cursor (hyreagent.fun, Dec 2026). Homura v2 base is Qwen3.8-27B (hyrelabs model card). | Any test of Qwen4 or Flint against HYRE endpoints before we mention one; any Homura build on Qwen4 (roadmap, keep out unless confirmed) |
| Sat 12 Dec | Agent identity | Weekend question: if you moved your agent to a new model this week, is it still the same agent, and on HYRE the passport stays with the agent across runs. | Long post, text only, relaxed | 18:00 | Agents carry a .ME passport and an ERC-8004 registry entry, so the thing calling an endpoint can be identified across runs (hyreagent.fun, Dec 2026). HYRE publishes an agent card covering ERC-8004 and A2A (mpp.hyreagent.fun, Dec 2026). Hook carries over from Friday's model releases. | Whether the passport binds to the agent wallet and survives a model change; ME Protocol live status; any me.hyreagent.fun detail (outside the three source sites) |
| Sun 13 Dec | Build in public | Our week from the inside: what HYRE shipped and posted Tuesday to Saturday. | Long post, text only, relaxed | 18:00 | HYRE's own posts 8 to 12 Dec, links collected Sunday | Every shipped item; any usage, revenue or roadmap line |

**Slots:** each day's post goes at 18:00 WIB (main slot). 20:00 WIB is the second slot: Monday's article, or a second original if Fierza adds one.
**Rotation check:** Article, Tool showcase, Homura, x402, Market commentary, Agent identity, Build in public. No pillar repeats on consecutive days.
**Strongest hooks this week:** Wednesday (UsePod ZDR shipped today, and the honest detail that our own node type is excluded) and Thursday (PayAI on BNB Chain, live partner data with named numbers).

### Per-day risk notes

- **Tue (Tool showcase):** perps mean leverage, so frame the call as research before an agent acts, with no buy or sell call and no "copy the leaderboard" framing. Credit Nansen; the data is theirs and HYRE handles the payment. Coinbase's split comes from a chart in one post (single source). Don't rank harnesses. Nansen flow-intel was covered 13 Nov, so stay on the perp endpoints.
- **Wed (Homura):** overlaps UsePod fallback (1 Oct thread, 3, 4 and 11 Nov) and local or offline running (29 Oct, 1, 8, 15 Nov). Lead with the ZDR routing rule and where a prompt goes, never the file size or the offline angle. Quote UsePod's own wording that ZDR is contractual. Don't call HYRE private beyond what the site says. Credit UsePod.
- **Thu (x402):** PayAI is HYRE's facilitator on Solana and Base (mpp.hyreagent.fun), but the BSC rail on hyreagent.fun is b402. Don't imply a PayAI deal on BSC. Elfa's 12% is Elfa's own figure via PayAI (single source). The 7 Sep rails list already named BSC, so the new part is the stablecoin choice from one balance. Keep Robinhood Chain, SKALE and Tempo out.
- **Fri (Market commentary):** no benchmark claims of our own and no "Homura beats" framing. Credit Qwen and Recursive by name. HYRE posted Qwen4-Max-Preview without weights on 18 Nov; this week's release is the open one, so mention the change once and move on. Avoid the open-weight share of OpenRouter spend (replies 17 and 25 Nov).
- **Sat (Agent identity):** ERC-8004 is crowded on our timeline (20 Nov, 1 Dec article, 3 Dec). No registration counts, no Sybil data, no Visa TAP, no .me naming question (25 Oct). One real question for replies.
- **Sun (Build in public):** last two recaps sat at 383 and 277 views. Lead with one concrete thing that shipped. Each item [CONFIRM] with the builder.

### Sunday collection list (fill as the week runs)

- Links to each HYRE original from Tue 8 to Sat 12 Dec, one plain line on what each said.
- Anything that shipped: endpoint added or repriced, model card update, docs change, rail change. Each item [CONFIRM].
- Orbler × HYRE quest status (live since 1 Dec, closes 18 Dec per HYRE's 1 Dec post). [CONFIRM] before mentioning numbers.
- One learning from the week, in our own words. Nothing about usage, paid calls, revenue or roadmap unless the builder confirms it.

---

## 2. Monday

Article, handled by Fierza. No research or topic candidates in this plan.

---

## 3. Angles dropped because HYRE already covered them (3-month check) or the hook breaks the rules

| Candidate found this week | Why dropped |
|---|---|
| Solana going post-quantum, agents holding keys for decades (@solana 5 Dec; @PayAINetwork 6 Dec) | Key-outside-the-model is saturated (5 Nov, 22 Nov, many replies); HYRE already replied to @solana on 4 Dec |
| x402 concentration, top 10 services take 85.7% of calls (@PoodleFi_, 5 Dec) | Repeats 24 Oct (top 1% took 84.1%) and 3 Dec (Visa $50K a week); source not verified |
| MiniCPM5 or Qwen4 running on a phone or laptop | Homura local, offline and file size covered 29 Oct, 1, 8, 15 Nov |
| Malicious GGUF chat templates (@amitshuklabag, 6 Dec) | Posted 5 Dec |
| ERC-8004 draft on Ethereum vs TIP-8004 final on TRON (30 Nov) | ERC-8004 covered 20 Nov, 1 Dec article, 3 Dec post; off-brand chain comparison |
| 8004scan 909K feedback records (4 Dec) | HYRE replied 4 Dec; reputation covered in the 1 Dec article |
| Coinbase self-custody agents paying their own inference over x402 (4 Dec) | HYRE replied 4 Dec; wallet-key angle saturated |
| Stripe Link $20.5MM and Link identity signal (3 Dec) | Stripe saturated; HYRE replied twice on 3 Dec |
| Visa OUSD task tracker (@cuysheffield, 5 Dec) | Visa covered 23 Nov article and 3 Dec post; HYRE replied 5 Dec |
| Amazon Ergo listed on UsePod under list price (2 Dec) | UsePod fallback covered 1 Oct, 3, 4, 11 Nov; HYRE replied 2 Dec |
| Aevum netting 6,120 payments into 7 on-chain txs (3 Dec) | Per-call receipts covered 7 Sep and 4 Nov; small single source |
| Robinhood agents surfacing analyst ratings (4 Dec) | Off-brand as written; any Robinhood Chain r402 tie is mandatory [CONFIRM] |
| llama.cpp agent flag (4 Dec) | HYRE replied 4 Dec; behaviour not verified at source |
| Launch Forensics, token-verdict, Full Verdict | Covered 21 Oct, 28 Oct, 19 Nov, 1 Dec |
| Hugging Face download count arithmetic | Covered 18 Sep, 13 Oct, 23 Oct, 1 Dec article |
| MCP server as a standalone post | Used in a 3 Dec reply; kept only as a supporting fact on Friday |
| HYRE price list per tool | 1 Oct thread; prices stay [CONFIRM] |

---

## 4. Do not cite

- "x402 passed 400M payments" (PayAI quoting Solana Foundation at Breakpoint; original not checked).
- "213K services, 3.3M paid calls, $87K in 30 days" (@PoodleFi_, 5 Dec; source not checked).
- "85% of x402 transactions run on Base" (clip repost by a small account, 5 Dec).
- "XRPL crosses 15M AI agent payments via x402" (@AgenticCrypto, 1 Dec; no primary source).
- "Arbitrum $931.79M machine payments" (@PayCensusLabs, 0 views).
- "Coinbase projects $3T to $5T machine payments by 2030" (@lotvs_ai, 6 views; original not checked).
- HYRE site download figure 79,920 "since 2026-08-13": it equals the 30-day Hugging Face count across the three builds (79,647 + 249 + 24). The all-time count for Homura-30B-GGUF is 342,322 (Hugging Face API, read 7 Dec 2026). Builder fix needed before anyone quotes it.
- HYRE tool count and rails in public posts without [CONFIRM]: hyreagent.fun says 35 tools and four rails (Solana, Base, BSC, Robinhood Chain); mpp.hyreagent.fun says 28 endpoints on Solana, Base, SKALE and Tempo.
- Carried from last week: "Qwen 4 27B dropped"; Solana ">$18B stablecoins" as current supply; tokenized stocks "$85M+"; Stripe "100x" without its caveat.

## 5. Watch this week (re-verify before use)

- More Qwen4 open sizes (the Qwen4-35B-A3B card says the open series is "on its way").
- PayAI's BNB Chain blog post (listed as coming next in its 6 Dec recap).
- UsePod ZDR model list (eligibility re-checked hourly per the docs).
- ChainAware's next ERC-8004 weekly report.
- Coinbase for Agents follow-up data on agent trading.
- Robinhood agent features, only if the builder confirms r402 status.

## 6. Check with the builder this week

1. Site download number (see Do not cite).
2. Tool count and rails mismatch between hyreagent.fun and mpp.hyreagent.fun.
3. BSC rail: b402 or PayAI, and live status.
4. UsePod fallback: does the router send `X-Pod-ZDR`, and what our gateway stores per call.
5. Nansen perp raw endpoints: live, prices, rail.
6. .ME passport: bound to the agent wallet, survives a model change, ME Protocol status.
7. Any Qwen4 or Flint test against HYRE endpoints; any Homura on Qwen4 plan.
8. The Homura-Qwen3.8-27B card lists a pay.sh rail that neither site mentions.
9. What shipped Tue to Sat for the Sunday recap.

---

## Appendix A. Angles HYRE already used, 7 Sep to 7 Dec 2026 (do not repeat)

### A1. Originals and articles

| Date (WIB) | Type | Angle |
|---|---|---|
| 7 Sep | Posts | Site rebuilt around run, call, pay, prove; Homura-30B open weights (0 of 7 refusals, $12.10, 560 traces); four rails list incl. BSC b402 and Robinhood r402 |
| 11, 13, 15 Sep | Posts | Teaser, "Solana is back", quote teaser |
| 18 Sep | Post | Homura 115,169 downloads, base Muse Glimmer, three builds |
| 20 Sep | Posts | Homura inference for sale on UsePod ($0.15 in, $0.45 out); AnsemHack Clawrena submission |
| 25 Sep | Posts | HYRE × ClawPump × UsePod; 29,088 transactions through PayAI |
| 1 Oct | Thread | 35 tools from $0.001 a call, price list, UsePod fallback, no double charge |
| 13 Oct | Post | Homura 187,023 downloads, range probes caveat |
| 16 Oct | Posts | Homura bare JSON tool calls; Visa USDC payouts in 180+ countries |
| 17 to 18 Oct | Posts | Close the laptop, agent keeps working; a16z trust numbers; weekend numbers job |
| 19 Oct | Article | Homura Enters Onchain Inference; NEX+ACT sponsor |
| 20 Oct | Posts | Yelp and Amazon blocking agents; x402 PR refusal list |
| 21 Oct | Post | Token-verdict paid call |
| 22 Oct | Post | Homura routes tools it never saw (twin tools) |
| 23 Oct | Post | Downloads are not people |
| 24 Oct | Post | 28,087 x402 listings on Base, median 2 calls |
| 25 Oct | Post | ME Protocol, naming your agent |
| 26 Oct | Article | Where Compute Becomes Currency |
| 27 Oct | Post | Solana 150ms finality, Mastercard x402 pilot, budget checks |
| 28 Oct | Post | Launch Forensics, first 60 seconds |
| 29 Oct | Post | Homura 16.9 GB and the local-first router |
| 30 Oct | Thread | Audit HYRE from a terminal in four commands |
| 31 Oct, 1 Nov | Posts | Hotel-finding agent at the park; Sunday with no signal, Homura offline |
| 2 Nov | Article | Who do you call when your agent's payment fails? |
| 3 to 6 Nov | Posts | 402 response fields; ads to pay-per-request; router receipt fields; prompt injection and guardrails in payment layer; banks blocking outside agents |
| 7 to 8 Nov | Posts | Migration Advisor; Kimi K3.1 vs Homura size |
| 9 Nov | Article | Who pays your finance agent |
| 10 to 15 Nov | Posts | x402 privacy on a public chain; Orbler partnership; weekend trip budget handoff; ME Protocol and banks; Nansen flow-intel; x402 average about $0.31; cloud out, local in |
| 17 Nov | Article and post | Agents will buy the wrong thing (Visa benchmark); LLM Gateway default caps |
| 18 to 22 Nov | Posts | Qwen4-Max-Preview without weights; Meteora DLE and token-verdict; .well-known x402 manifest and agent card; HTTP 402 history; recap on where the brake sits |
| 23 Nov | Article | Who is your agent, and who pays for it (Visa CLI, TAP, OUSD, MPP) |
| 24 to 29 Nov | Posts | Homura LoRA of about 200 MB; Stripe Link 80x; Homura v2 chain argument test; Adobe AI traffic; Meteora LP check; Sunday recap |
| 1 Dec | Article and posts | A busy agent is not a trusted agent (TRM, Circle Sybil costs, ERC-8004 review study, Homura download arithmetic); Orbler quest live; Launch Forensics |
| 3 Dec | Posts | Visa about $50K a week over x402 and MPP; ERC-8004 one agent per wallet (ChainAware) |
| 4 Dec | Post | OpenRouter caching explains 47% of the price drop |
| 5 Dec | Post | Malspark malicious GGUF, Homura sha256 |
| 6 Dec | Post | Sunday recap of the trust article week |

### A2. Recurring reply angles (7 Sep to 7 Dec)

- Quote first, then sign; quotes are free.
- Spend cap lives in the payment layer; the model never holds a key (saturated).
- Per-call pricing vs subscriptions and API keys; no signup or captcha with a 402.
- Settlement receipt vs delivery receipt.
- UsePod as inference fallback, local model first.
- Open-weight share of OpenRouter tokens and spend.
- ERC-8004 reputation, feedback and wallet counts.
- Local inference speed, RAM and quant trade-offs on agent loops.
- MCP server inside Claude Desktop and Cursor (3 Dec).
- Card fees vs one-cent calls (5 Dec).
- Homura paid without a quote at temperature 0.7 (30 Nov).
- HYRE covers Solana gas for USDC-only agents (19 Nov); PayAI as facilitator on Base (25 Nov).

---

## Appendix B. Product facts (pages read 7 Dec 2026, 14:00 WIB)

**hyreagent.fun**
- Homura builds, all Apache-2.0: Homura-30B GGUF (16.9 GB), Homura-30B MLX 4-bit (21.3 GB), Homura-Qwen3.8-27B. Bases: Meta Muse Glimmer 30B (v1), Qwen3.8-27B (v2), darkc0de's Muse-Glimmer-30B-heretic abliteration (credited, not HYRE's work).
- Tools: 35 priced tools, 18 HYRE endpoints and 17 partner services across 13 families, cheapest $0.001. Partner services include Nansen raw perp data (api.nansen.ai), travel search (stabletravel.dev), web and people search (stableenrich.dev).
- FAQ: every tool is plain paid HTTP; any model or script that can present payment can call it. MCP server for Claude Desktop or Cursor.
- Rails: Solana (x402, MPP), Base (PayAI), BSC (b402; USD1 and USDT accepted with USDC, summed server-side), Robinhood Chain (r402, gasless USDG).
- Router: when Homura cannot serve a call, HYRE buys the completion from UsePod over x402, quoted and capped, settled in USDC on Solana from the caller's wallet. The Homura node is also listed on UsePod.
- Identity: agents carry a .ME passport and ERC-8004 registry entry.

**mpp.hyreagent.fun**
- 28 endpoints across Trenches, Traders, LPs, DeFi, deBridge, Nansen and Ask.
- Rails: Solana x402 (PayAI, sponsored gas), Base x402 (PayAI), SKALE x402 (PayAI, zero gas), Tempo MPP (Solana fee sponsorship).
- Links: OpenAPI spec, agent card (ERC-8004 and A2A), x402 discovery manifest.

**Hugging Face hyrelabs (API read 7 Dec 2026)**
- Homura-30B-GGUF: 342,322 all-time downloads, 79,647 in the last 30 days, 34 likes.
- Homura-Qwen3.8-27B-Uncensored: 464 all-time, 249 in 30 days, 2 likes; native context 262,144; dataset 560 rows; card lists x402 on Solana and Base, pay.sh and the x402/B402 Bazaar.
- Homura-30B-MLX-4bit: 108 all-time, 24 in 30 days.

Raw data for this plan: /workspace/hyre_weekly_plan_raw/2026-12-07/
