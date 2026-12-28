# HYRE weekly X content plan, 29 Dec 2026 to 3 Jan 2027

28 Des 2026 (WIB). Tanpa post copy. CSV = none, **follows unknown**. Kabar builder = none.

Revisi 28 Des malam (Claude, diminta Fierza): opening Selasa, Rabu, Kamis, dan backup Jumat. Topik dan hari tetap.

---

## 1. Summary

Taruhan minggu ini: buka dari momen gagal di agent pembaca, taruh HYRE di kalimat pertama atau kedua, berita di tengah. Ide terkuat ada di Jumat 1 Jan: bursa saham AS tutup pas Tahun Baru, stock token di Robinhood Chain tetap trading, dan HYRE punya /rwa/gap-risk buat ngecek selisihnya. Endpoint RWA boleh disebut (Fierza, 28 Des), r402 masih [CONFIRM]. Fierza perlu mutusin: angka proof Kamis, dan hari partner Xona, karena kabar Xona minggu ini soal campaign yang ditutup.

## 2. Calendar

| Tanggal | Pillar | Masalah builder | Peran HYRE | Format | Slot (WIB) | Skor |
|---|---|---|---|---|---|---|
| Sel 29 Des | Homura | Agent berhenti manggil tool, jatah token habis buat mikir | Homura, catatan max_tokens | Long post | 18:00 | 8/10 |
| Rab 30 Des | x402 dan agent payments | Terima 206, pakai field yang mana | Kode 206 nunjuk ke `data` yang lengkap | Long post | 18:00 | 8/10 |
| Kam 31 Des | Tool showcase (partner: Xona) | Malam tahun baru, agent belum punya video ucapan | Xona AI Video Generation per call | Long post | 18:00 | 6/10 |
| Jum 1 Jan | Market commentary | Stock token jalan saat bursa AS tutup | /rwa/gap-risk | Long post | 18:00 | 9/10 |
| Sab 2 Jan | Agent identity | Dua agent mau nama sama | Register nolak nama milik wallet lain (409) | Santai, text only | 18:00 | 6/10 |
| Min 3 Jan | Build in public | Recap minggu | Yang diposting dan ship | Recap santai, text only | 18:00 | n/a |


## 3. Day cards

### Selasa 29 Des, Homura

- **Opening direction:** Open on the reader's own agent that stopped calling tools because a reasoning model spent its token budget on thinking, then bring in Homura in line 2 as the model card that writes the number down.
- **Kenapa builder follow:** Aturan serving-nya layak dikirim ke teman tim.
- **Kenapa minggu ini:** Model open-weight baru buat agent keluar minggu ini (Ling-3.3-flash, GLM-5.4). Beritanya di tengah.
- **Fakta:**
  - CHECKED. Homura-Qwen3.8-27B model card, https://huggingface.co/hyrelabs/Homura-Qwen3.8-27B-Uncensored, 28 Des 2026: "A tight `max_tokens` truncates the reply *before* the tool-call JSON is emitted, which is indistinguishable from a model that cannot call tools. Allow ~900 tokens for tool turns."
  - CHECKED. Model card yang sama: "This is a reasoning model, and thinking is spent from the same token budget."
  - CHECKED. Ant Ling di X, 25 Des 2026, https://x.com/AntLingAGI/status/2136548667024883920: "Today we're open-sourcing Ling-3.3-flash, a native multimodal MoE model with 560B total parameters, 25B active per token and a 1M-token context window."
  - CHECKED. Z.ai di X, 23 Des 2026, https://x.com/Zai_org/status/2135764857261838341: "GLM-5.4 is now open-weight."
- **Pertanyaan terbuka:** How much room does your agent give a reasoning model before it decides the model can't call tools?
  - "We cap output at a few hundred tokens to save cost." Jawaban: model card minta sekitar 900 token buat giliran tool, karena thinking ikut kepakai.
  - "Ours returns broken JSON instead." Jawaban: kalau kepotong sebelum JSON keluar, balasannya keliatan kayak teks biasa.
- **Post HYRE terdekat:** [16 Okt](https://x.com/Hyre_agent/status/2111099594457407996), template generic. Bedanya: itu format prompt, ini budget token.
- **Do not say:** Jangan bandingin Homura sama Ling atau GLM. Jangan bahas temperature. Jangan framing "no rules". Tulis sebagai sifat reasoning model secara umum.
- **[CONFIRM]:** Apakah ~900 token juga berlaku buat Homura-30B. Fallback: sebut "Homura-Qwen3.8-27B".
- Pakai draft lama "Homura tool calls cut off by the token limit", diperbaiki.

### Rabu 30 Des, x402 dan agent payments

- **Opening direction:** Open on the reader's agent reading a paid answer and having to pick a field to act on, then show that HYRE uses HTTP 206 to point it to `data`, which carries the full upstream data.
- **Kenapa builder follow:** Aturan buat teman tim: kalau status 206, pakai `data`, jangan pakai `signal`.
- **Kenapa minggu ini:** 28 Des, Octio nulis soal agent yang bingung setelah pembayaran bermasalah. Di sini pembayarannya beres, dan status code ngasih tahu agent field mana yang dipakai.
- **Fakta:**
  - CHECKED. HYRE docs, https://docs.hyreagent.fun/architecture/llm-cascade.md, 28 Des 2026: "If all models fail, raw data is returned with `insight: null` and HTTP 206 status."
  - CHECKED. Halaman yang sama: "HTTP 206 (Partial Content) indicates the data was fetched successfully but the LLM enrichment failed. The `data` field contains the full upstream data. The `signal` field falls back to `neutral` with `confidence: 0`."
  - CHECKED. Octio di X, 28 Des 2026, https://x.com/octiohq/status/2137371829060722814: "When an AI agent's onchain payment times out or gets turned back, it shouldn't have to guess whether to pay again."
- **Pertanyaan terbuka:** When a paid API answers with data but no interpretation, does your agent stop, retry or carry on?
  - "We retry until we get the insight." Jawaban: `data` udah lengkap.
  - "Neutral means hold, right?" Jawaban: di 206, neutral dengan confidence 0 itu nilai default, jadi baca `data`.
- **Post HYRE terdekat:** [15 Des](https://x.com/Hyre_agent/status/2132838095938597318), field respons normal. Bedanya: ini status 206 dan field yang dipakai agent.
- **Do not say:** Jangan bilang call 206 di-refund (UNKNOWN). Jangan ulang retry. Jangan sebut harga. Fokus ke `data` yang lengkap.
- **[CONFIRM]:** Apakah call yang balasannya 206 tetap ditagih. Fallback: jangan bahas tagihan.

### Kamis 31 Des, Tool showcase, hari partner Xona

- **Opening direction:** Open on New Year's Eve and an agent that still owes someone a greeting, then show that one text prompt to Xona's video tool in the HYRE catalog returns a video URL.
- **Kenapa builder follow:** Tool partner yang belum pernah diposting.
- **Kenapa minggu ini:** 31 Des itu malam tahun baru, jadi video ucapan punya alasan tayang hari itu.
- **Fakta:**
  - CHECKED. hyreagent.fun, https://hyreagent.fun, 28 Des 2026: "Xona AI Video Generation", "Generate a short AI video from a text prompt (Grok Imagine Video). Returns video URL.", served by "api.xona-agent.com".
- **Pertanyaan terbuka:** What would you put in the prompt for your agent's New Year greeting?
  - "What comes back?" Jawaban: katalog bilang "Returns video URL."
- **Post HYRE terdekat:** [8 Des, Nansen perp](https://x.com/Hyre_agent/status/2130286276184007120), showcase partner. Bedanya: partner Xona, output video.
- **Do not say:** Jangan sebut harga Xona. Jangan sebut campaign Xona. Jangan bilang HYRE bikin videonya.
- **[CONFIRM]:** Apakah Xona masih live, dan oke disebut sebagai partner. Fallback: backup 1 atau 2.
- **Proof idea [CONFIRM]:** Satu angka pemakaian Xona lewat HYRE yang boleh dipublikasi. Fallback tanpa angka: jelasin input (text prompt) dan output (video URL).
- Pakai draft lama "Xona's video tool".

### Jumat 1 Jan, Market commentary

- **Opening direction:** Open on an agent holding a tokenized US stock on New Year's Day, while the stock market is closed and the token keeps trading.
- **Kenapa builder follow:** Momen nyata di hari libur, plus satu cek buat teman tim.
- **Kenapa minggu ini:** NYSE tutup Jumat 1 Jan 2027.
- **Fakta:**
  - CHECKED. NYSE, https://www.nyse.com/markets/hours-calendars, 28 Des 2026: "New Year's Day", "Friday, January 1" (kolom 2027).
  - CHECKED. HYRE OpenAPI, https://mpp.hyreagent.fun/openapi.json, 28 Des 2026: "/rwa/gap-risk/{symbol}", "Divergence between the 24/7 on-chain price and the frozen underlying while US markets are closed — gap band (none | moderate | severe) plus an AI hedge/hold/close verdict."
  - CHECKED. Request tanpa bayar ke https://mpp.hyreagent.fun/rwa/gap-risk/AAPL, 28 Des 2026: HTTP 402 "X-PAYMENT header is required". Bukan bukti settlement r402.
- **Pertanyaan terbuka:** If your agent holds a tokenized stock over a market holiday, what does it check before it acts?
  - "We pause the agent on holidays." Jawaban: token tetap trading, jeda gak ngasih tahu seberapa jauh harganya geser.
  - "We compare to the last close." Jawaban: gap-risk ngasih band none, moderate atau severe plus verdict.
- **Post HYRE terdekat:** [25 Des](https://x.com/Hyre_agent/status/2136416682654769427), bank tutup pas Natal. Bedanya: itu pembayaran, ini harga stock token.
- **Do not say:** Jangan kasih sinyal beli atau jual. Framing riset.
- **[CONFIRM]:** Endpoint RWA boleh disebut (Fierza, 28 Des). Status r402 Robinhood Chain belum pasti, jadi jangan sebut r402 atau harga. Fallback kalau endpoint mati di hari H: backup 3, karena backup 1 pilarnya sama dengan Kamis. Jangan ganti jadi pertanyaan market tanpa HYRE.

### Sabtu 2 Jan, Agent identity, santai

- **Opening direction:** Open on a builder whose agent finds another agent using the same name, and ask what their agent should be able to prove.
- **Kenapa builder follow:** Jawabannya soal identitas di luar nama.
- **Kenapa minggu ini:** Timing lemah, jadi santai.
- **Fakta:**
  - CHECKED. HYRE OpenAPI, https://mpp.hyreagent.fun/openapi.json, 28 Des 2026, POST /agents/register: "Idempotent for the same (name, ownerWallet); 409 if another wallet owns the name."
  - CHECKED. hyreagent.fun, 28 Des 2026: "Agents carry a .ME passport and ERC-8004 registry entry, so the thing calling your endpoint can be identified across runs."
- **Pertanyaan terbuka:** If two agents show up with the same name, how does your service tell which one it dealt with last time?
  - "Names are unique on our platform." Jawaban: register ME Protocol nolak nama milik wallet lain dengan 409.
  - "We key everything on the wallet." Jawaban: HYRE nyebut passport .ME dan ERC-8004 buat ngenalin caller lintas run.
- **Post HYRE terdekat:** [25 Okt](https://x.com/Hyre_agent/status/2114357562246328748), nanya nama agent. Bedanya: ini soal nama bentrok.
- **Do not say:** Jangan nuduh akun tertentu sebagai peniru. Jangan ulang ERC-8004 count.
- **[CONFIRM]:** Apakah 409 berlaku juga di claim me.hyreagent.fun. Jangan bilang agent publik yang manggil endpoint ini. Fallback: tulis "on HYRE's agent register endpoint".
- Dari draft lama "copycat agent", diubah.

### Minggu 3 Jan, Build in public

Struktur: pembuka dari sisi builder; article 28 Des "Don't let the SDK pick the chain"; satu baris per post Selasa sampai Sabtu; yang ship kalau dikonfirmasi; satu pelajaran.
Kumpulin: link article dan original minggu ini; follows per post (atau follows unknown); shipping news [CONFIRM]; jawaban [CONFIRM]; hasil test. Jangan ngarang hasil.

## 4. Test, backup, Ask the builder

**Test:** Rabu dibuka dengan momen agent pembaca, satu-satunya yang diubah. Pertahankan kalau bawa follows dua minggu berturut-turut, buang kalau dua minggu nol.

**Backup 1, Tool showcase:** field `model_used`. 6/10. Risiko: 24 Des nyebut "which LLM wrote the answer".
**Backup 2, x402:** ticker salah ke endpoint RWA ditolak 400 sebelum bayar (OpenAPI: "400 on malformed ticker (pre-payment)"). 6/10. Jangan seminggu dengan Jumat, sama-sama RWA.
**Backup 3, Market commentary (cuma buat Jumat):** builder nanya agent-nya sendiri apakah agent bakal banyak bayar di 2027, dan jawabannya ragu. Agent yang sama bisa bayar tool HYRE hari itu juga. Bukti: HashKey Group dan tim HKUST, 480 agent, "AI Agent Payments Move Toward Commercialization" dapet 43.9%, 21 Des 2026 (PR Newswire, dimuat juga di https://www.scmp.com/presented/business/banking-finance/topics/hashkey-hkust-2027-ai-outlook/article/3379063/hashkey-and-hkust-unveil-2027-digital-asset-outlook-using-480-ai-agents). Wajib sebut ini estimasi subjektif dari AI. Link ke HYRE lemah, jadi cadangan doang.

**Ask the builder (@cryptoeights):**
1. Status r402 Robinhood Chain. (/rwa/ boleh disebut, Fierza 28 Des.)
2. Apakah Xona video masih live dan oke disebut partner.
3. Apakah call dengan balasan 206 tetap ditagih.
4. Apakah ~900 token berlaku buat Homura-30B.
5. Apakah 409 berlaku di claim me.hyreagent.fun. OpenAPI bilang POST /agents/register "Called by the ME Protocol frontend" dan "Requires `Authorization: Bearer <ME_PROTOCOL_API_KEY>`", jadi jangan bilang agent publik manggil endpoint ini.
6. Angka pemakaian yang boleh dipublikasi.
7. Harga situs vs manifest masih beda (Full Verdict $0.015 vs $0.1500). Harga dikeluarin dari angle.
8. Jumlah endpoint beda antar halaman (22, 24, 28, 35).
9. Facilitator Solana: docs bilang Dexter, manifest dan agent card bilang PayAI.
10. /v1/trenches/stats balikin mints_24h 0 pada 28 Des 2026. Jangan jadi proof.
11. hyreagent.fun/SKILL.md timeout, gak kebaca.

---

## 5. Appendix

### Coverage ledger

Daftar topik habis di brief tetap berlaku. Isi bacaan 90 hari:

| Tanggal (UTC) | Link | Topik | Klaim yang dipakai |
|---|---|---|---|
| 1 Okt | [post](https://x.com/Hyre_agent/status/2105617084248137896) | Katalog, per call | 35 tools, no API key |
| 13, 23 Okt | [13](https://x.com/Hyre_agent/status/2109942165510189182), [23](https://x.com/Hyre_agent/status/2113621713066061919) | Download Homura | Range probe |
| 16 Okt | [post](https://x.com/Hyre_agent/status/2111099594457407996) | Tool protocol | Generic ~2/5, temp 0.3 |
| 16, 17, 18 Okt | [16](https://x.com/Hyre_agent/status/2111122440042737799), [17](https://x.com/Hyre_agent/status/2111411913494045180), [18](https://x.com/Hyre_agent/status/2111658790999474326) | Quote dulu, spend cap | Cap di luar model |
| 19 Okt | [article](https://x.com/Hyre_agent/status/2112148785140806084) | Onchain inference | UsePod |
| 20 Okt | [a](https://x.com/Hyre_agent/status/2112547384739709150), [b](https://x.com/Hyre_agent/status/2112558320099971227) | Situs blokir agent, refusal list | Budget, network |
| 21 Okt | [post](https://x.com/Hyre_agent/status/2112900263342375129) | Token verdict | confidence cuma hint |
| 22 Okt | [post](https://x.com/Hyre_agent/status/2113274748985893103) | Tool baru pay.sh | 7 of 8 |
| 24 Okt | [post](https://x.com/Hyre_agent/status/2113996180711723220) | Listing x402 | Median 2 calls |
| 25 Okt | [post](https://x.com/Hyre_agent/status/2114357562246328748) | Nama agent | .me handle |
| 26, 27 Okt | [article](https://x.com/Hyre_agent/status/2114700899583225910), [post](https://x.com/Hyre_agent/status/2115085609106821233) | Budget harian, upto | Reserve sebelum sign |
| 28 Okt, 1 Des | [28 Okt](https://x.com/Hyre_agent/status/2115475427883893057), [1 Des](https://x.com/Hyre_agent/status/2127764668311654710) | Launch Forensics | clean/suspect/rigged |
| 29 Okt, 1 Nov | [29](https://x.com/Hyre_agent/status/2115816676482859464), [1](https://x.com/Hyre_agent/status/2116893018632618229) | Router lokal, Homura lokal | Scaled to zero |
| 30 Okt | [thread](https://x.com/Hyre_agent/status/2116209564425302459) | Audit terminal | Manifest, 402, receipt |
| 2 Nov | [article](https://x.com/Hyre_agent/status/2117241840047099910) | Payment gagal | Receipt fields |
| 3 Nov | [post](https://x.com/Hyre_agent/status/2117633146607026347) | Isi 402 | OutputSchema, fee payer |
| 4, 5 Nov | [4](https://x.com/Hyre_agent/status/2118011137174249607), [5](https://x.com/Hyre_agent/status/2118357166176502168) | Receipt, injection | Guardrail di payment layer |
| 6 Nov | [post](https://x.com/Hyre_agent/status/2118720812954104139) | Bank blokir agent | Tanpa password |
| 7 Nov | [post](https://x.com/Hyre_agent/status/2119079425551798706) | Migration Advisor | Break-even |
| 9, 10, 11 Nov | [article](https://x.com/Hyre_agent/status/2119817059198783842), [10](https://x.com/Hyre_agent/status/2120147715032252516), [11](https://x.com/Hyre_agent/status/2120522182304428292) | Finance agent | Privasi, handoff |
| 12 Nov | [post](https://x.com/Hyre_agent/status/2120874755175895224) | Identitas | .me, manifest |
| 13 Nov | [post](https://x.com/Hyre_agent/status/2121249155574378557) | Nansen flow | Siapa beli |
| 17 Nov | [article](https://x.com/Hyre_agent/status/2122650828742017352), [post](https://x.com/Hyre_agent/status/2122687953000419473) | Salah beli, API key caps | Per call vs key |
| 18, 24 Nov | [18](https://x.com/Hyre_agent/status/2123076017464164672), [24](https://x.com/Hyre_agent/status/2125227940707484025) | LoRA, biaya | $12.10 |
| 19, 28 Nov | [19](https://x.com/Hyre_agent/status/2123405659874132306), [28](https://x.com/Hyre_agent/status/2126677497379008765) | Meteora LP | In range |
| 20 Nov | [post](https://x.com/Hyre_agent/status/2123774613381619911) | Manifest, card, MCP | Discovery |
| 21 Nov | [post](https://x.com/Hyre_agent/status/2124140776644886761) | Sejarah 402 | IETF draft |
| 23 Nov | [article](https://x.com/Hyre_agent/status/2124868725258265078) | Visa CLI | TAP, MPP |
| 26 Nov | [post](https://x.com/Hyre_agent/status/2125952723023466974) | Chain argument | 4/4 |
| 1 Des | [article](https://x.com/Hyre_agent/status/2127611363593994441) | Trust, Sybil | Repeat buyer |
| 3 Des | [Visa](https://x.com/Hyre_agent/status/2128444141558280611), [ERC-8004](https://x.com/Hyre_agent/status/2128474346582573335) | Volume, registrasi | $50,000 |
| 4 Des | [post](https://x.com/Hyre_agent/status/2128876012989776353) | Caching | OpenRouter |
| 5 Des | [post](https://x.com/Hyre_agent/status/2129208734534742425) | GGUF malware | sha256 |
| 8 Des | [post](https://x.com/Hyre_agent/status/2130286276184007120) | Nansen perps | Harness |
| 9 Des | [post](https://x.com/Hyre_agent/status/2130648670269780007) | UsePod ZDR | Lokal |
| 10, 13 Des | [10](https://x.com/Hyre_agent/status/2131026148423504249), [13](https://x.com/Hyre_agent/status/2132068013369335982) | BNB b402 | USD1 |
| 11, 12 Des | [11](https://x.com/Hyre_agent/status/2131343257166577725), [12](https://x.com/Hyre_agent/status/2131750079052837111) | Qwen4, model swap | Passport |
| 14 Des | [article](https://x.com/Hyre_agent/status/2132493045576966612) | Discovery x402 | /cdp/, MCP |
| 15 Des | [post](https://x.com/Hyre_agent/status/2132838095938597318) | Isi respons | insight, confidence, sources |
| 16 Des | [post](https://x.com/Hyre_agent/status/2133155181713907955) | Kredit Homura | darkc0de |
| 17 Des | [post](https://x.com/Hyre_agent/status/2133547768488595787) | Manifest gratis | Timeout |
| 18 Des | [post](https://x.com/Hyre_agent/status/2133879955780239382) | ME payout | PDA, template 403 |
| 19 Des | [post](https://x.com/Hyre_agent/status/2134242353967747268) | Bags, curve | Fee share |
| 21 Des | [article](https://x.com/Hyre_agent/status/2135009618614997334) | Income agent | ME |
| 22 Des | [post](https://x.com/Hyre_agent/status/2135329520286937157) | Cascade-3 | Spend discipline |
| 23 Des | [post](https://x.com/Hyre_agent/status/2135691891031372139) | Currency | 4 follows |
| 24 Des | [post](https://x.com/Hyre_agent/status/2136054310945411260) | deBridge | execute/wait/avoid, 1 follow |
| 25 Des | [post](https://x.com/Hyre_agent/status/2136416682654769427) | Bank tutup | 2 follows |
| 26 Des | [post](https://x.com/Hyre_agent/status/2136779076446933160) | Form bank | 44453 |
| 20, 27 Des | [20](https://x.com/Hyre_agent/status/2134604741489610968), [27](https://x.com/Hyre_agent/status/2137141440870560128) | Recap | Ringkasan |

Dibaca full text: 75 post original dan 9 article (84), 1 Okt sampai 27 Des 2026. Reply dicek lewat keyword; reply 16 sampai 19 Okt udah nyebut generic template. 28 Des cuma ada reply HYRE. Article 28 Des belum kelihatan.
Gak kebuka: https://hyreagent.fun/SKILL.md (timeout). Plan lama yang dibaca: 30 Nov, 7 Des, 14 Des.

**Hasil minggu lalu:** Post yang buka dengan masalah konkret di agent pembaca dan naruh HYRE di awal bawa follows (23 Des 4, 25 Des 2, 24 Des 1). Post yang buka dengan berita orang lain lalu daftar fakta bawa nol. Reply hampir gak bawa follows. Sampel kecil, jadi ini taruhan terbaik saat ini. CSV: follows unknown.

### Kandidat

| # | Kandidat | Hasil |
|---|---|---|
| 1 | Homura tool call kepotong max_tokens | Selasa, 8/10 |
| 2 | Respons 206, signal neutral | Rabu, 8/10 |
| 3 | Xona video tool | Kamis, 6/10 |
| 4 | Gap risk stock token, NYSE tutup 1 Jan | Jumat, 9/10 |
| 5 | Nama agent bentrok, 409 | Sabtu, 6/10 |
| 6 | Field model_used | Backup, 6/10 |
| 7 | 400 sebelum bayar, ticker salah | Backup, 6/10 |
| 8 | Temperature Homura | Ditolak, udah dipakai 3x |
| 9 | Generic tool template | Ditolak, udah dipakai 16 Okt |
| 10 | Migration Advisor | Ditolak, udah dipakai 7 Nov |
| 11 | Error reason setelah payment gagal | Ditolak, deket retry/double charge |
| 12 | Meteora Partial Withdrawals | Ditolak, LP checks habis |
| 13 | PayAI x402 di BNB | Ditolak, BNB habis |
| 14 | UsePod Claude Opus 5.6 | Ditolak, UsePod habis |
| 15 | Coinbase split payments Solana | Ditolak, link lemah, di luar 7 hari |
| 16 | Agents forecasting agent payments | Backup 3 buat Jumat, link ke HYRE lemah |
| 17 | Coinbase prediction markets | Ditolak, nyerempet trading signal |
| 18 | Ling atau GLM sebagai topik utama | Ditolak, buka dengan berita orang lain |
| 19 | Travel, web search, people search | Ditolak, link lemah, tanpa timing |
| 20 | Signal vocabulary per endpoint | Ditolak, 24 Des dan 15 Des udah nyentuh |

Skor = masalah pembaca + peran HYRE + timing + ruang reply + layak dikirim, masing-masing 0 sampai 2.
