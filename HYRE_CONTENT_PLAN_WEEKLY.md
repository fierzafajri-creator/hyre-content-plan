# HYRE weekly X content plan, 4 Jan 2027 to 10 Jan 2027

2 Jan 2027 (WIB). Tanpa post copy. CSV = none, **follows unknown**. Kabar builder = none.

Permintaan Fierza (voice call, 2 Jan 2027): buka semua postingan HYRE 3 bulan ke belakang dan cek satu-satu, plan minggu depan cuma bahas yang belum pernah ditulis HYRE, ada bagian pertanyaan, dan semua chain HYRE disebut.

---

## 1. Summary

Minggu ini tiap hari konten pakai topik yang belum pernah ditulis HYRE. Semua post dan artikel original @Hyre_agent dari 1 Okt 2026 sampai 2 Jan 2027 dibaca full text: 84 post dan 10 artikel, plus 33 self-reply. Topik minggu ini (Homura max_tokens, HTTP 206, Xona video, RWA gap risk, nama agent bentrok) dan Google place ID yang ternyata diposting Sabtu 2 Jan juga gak dipakai.

Chain: docs Supported Chains bilang HYRE terima USDC di **Solana, Base, dan SKALE**. Manifest, agent card, dan respons 402 tanpa bayar juga nunjukin **BNB Chain (/bsc/, USD1 lewat b402)**. Jadi yang disebut sebagai chain pembayaran ada empat: Solana, Base, SKALE, BNB Chain. Tempo muncul sebagai challenge MPP di /mpp/, dan Robinhood Chain cuma disebut situs utama sebagai rail r402, tanpa rute pembayaran yang ketemu. Dua itu tetap [CONFIRM] dan gak disebut sebagai chain yang didukung. Perbandingan chain udah pernah ditulis (26 Nov, 10 Des, 13 Des, 23 Des, artikel 28 Des), jadi Selasa pakai angle baru yang tetap nyebut keempatnya: versi x402 dan bentuk network ID di 402 tiap prefix.

Senin = kandidat artikel (dipegang Fierza). Minggu = recap. Yang perlu Fierza atau builder putusin: daftar chain final (BNB Chain, Tempo, Robinhood Chain), partner hari Kamis, dan angka proof.

## 2. Calendar

| Tanggal | Pillar | Masalah builder | Peran HYRE | Format | Slot (WIB) | Skor |
|---|---|---|---|---|---|---|
| Sen 4 Jan | Article | Dipegang Fierza, 3 kandidat di bawah | Ditentukan Fierza | X Article | 20:00 | n/a |
| Sel 5 Jan | x402 dan agent payments | Agent manggil HYRE di chain lain, parser 402-nya nolak | Bentuk 402 di prefix Solana, Base, SKALE, BNB Chain | Long post, link di reply pertama | 18:00 | 8/10 |
| Rab 6 Jan | Homura | File model kebuka, tapi server nolak start | Catatan MTP head di model card Homura-Qwen3.8-27B | Long post, link di reply pertama | 18:00 | 7/10 |
| Kam 7 Jan | Tool showcase (partner) | Agent baca halaman yang isinya dirender JavaScript | Firecrawl Scrape di katalog HYRE | Long post, link di reply pertama | 18:00 | 6/10 |
| Jum 8 Jan | Market commentary | Wallet untung gede, tapi gaya trading-nya gak cocok ditiru | /traders/wallet-intel: archetype dan copy-worthiness | Long post, link di reply pertama | 18:00 | 7/10 |
| Sab 9 Jan | Agent identity | Agent udah jalan di tempat lain dan mau identitas tanpa ganti nama | BYOA passport di ME Protocol | Santai, text only | 18:00 | 6/10 |
| Min 10 Jan | Build in public | Recap minggu | Yang diposting dan ship | Recap santai, text only | 18:00 | n/a |

Pillar gak ada yang dobel dua hari berturut-turut. Skor = masalah pembaca + peran HYRE + timing + ruang reply + layak dikirim, masing-masing 0 sampai 2.

## 3. Day cards

### Senin 4 Jan, Article (kandidat, dipegang Fierza)

1. **Membaca 402 sebelum bayar, di tiap chain.** Isi 402 per prefix: versi x402, network ID, nama aset, maxTimeoutSeconds, fee payer. Harus beda dari Selasa: Selasa soal parser yang nolak, artikel ini checklist lengkap sebelum tanda tangan. Risiko: deket sama 3 Nov (isi 402) dan 17 Des (manifest).
2. **Apa yang agent pelajari dari satu wallet.** PnL, archetype, copy-worthiness, dan batasnya. Cuma kalau Jumat gak pakai wallet intel.
3. **Menjalankan model agent di llama.cpp.** Flag serving dari model card (--jinja, temperature, ukuran konteks). Risiko: serving Homura udah sering disentuh (16 Okt, 29 Des).

### Selasa 5 Jan, x402 dan agent payments, semua chain

- **Opening direction:** Open on the reader's agent calling the same HYRE tool on another chain and getting a 402 its parser refuses, because that 402 is shaped differently from the Solana one.
- **Kenapa builder follow:** Satu aturan buat teman tim: parser 402 harus nerima x402Version 1 dan 2, dan network ID bentuk lama ("solana", "base") maupun CAIP-2 ("eip155:1187947933").
- **Kenapa minggu ini:** Fierza minta semua chain HYRE disebut. Chain udah pernah dibahas, jadi angle-nya baru: bentuk 402 per prefix, bukan milih chain.
- **Chain yang disebut:** Solana, Base, SKALE, BNB Chain. Tempo dan Robinhood Chain jangan disebut kecuali builder konfirmasi.
- **Fakta:**
  - CHECKED. HYRE docs, Supported Chains, https://docs.hyreagent.fun/payment/supported-chains.md, 2 Jan 2027: "HYRE accepts USDC payments on Solana, Base, and SKALE." Dan: "HYRE accepts x402 payments on three chains. All chains return identical API data -- the only difference is the payment network and gas cost."
  - CHECKED. Halaman yang sama, tabel: Network ID Solana `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`, Base `eip155:8453`, SKALE `eip155:1187947933`. Prefix: root, `/base/`, `/skale/`. SKALE: "SKALE offers zero gas fees through its sFUEL mechanism."
  - CHECKED. HYRE docs, x402 Protocol, https://docs.hyreagent.fun/payment/x402-protocol.md, 2 Jan 2027: "Root paths (`/`) only accept Solana payments. Use `/base/*` for Base and `/skale/*` for SKALE. Sending an EVM payment to a root path returns a 402 redirect hint."
  - CHECKED. Request tanpa bayar (GET, gak ada pembayaran dikirim), 2 Jan 2027 sekitar 18:10 WIB:
    - https://mpp.hyreagent.fun/defi/tvl: body `"x402Version":1`, `"network":"solana"`, `"maxTimeoutSeconds":60`, `extra.feePayer` ada. Header `payment-required` di respons yang sama bawa `"x402Version":2` dan `"network":"solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp"`.
    - https://mpp.hyreagent.fun/base/defi/tvl: `"x402Version":1`, `"network":"base"`, `"maxTimeoutSeconds":300`, `extra.name` "USD Coin".
    - https://mpp.hyreagent.fun/skale/defi/tvl: `"x402Version":2`, `"network":"eip155:1187947933"`, `"maxTimeoutSeconds":300`, `extra.name` "Bridged USDC (SKALE Bridge)".
    - https://mpp.hyreagent.fun/bsc/defi/tvl: `"x402Version":2`, `"network":"eip155:56"`, `"maxTimeoutSeconds":300`, `extra.name` "World Liberty Financial USD", `assetTransferMethod` "eip3009".
  - CHECKED. Agent card, https://mpp.hyreagent.fun/.well-known/agent-card.json, 2 Jan 2027: "Each chain has its own endpoint prefix. Root paths accept Solana only. Use /base/* for Base, /skale/* for SKALE, /bsc/* for BSC (USD1 via b402)."
  - CHECKED. Manifest, https://mpp.hyreagent.fun/.well-known/x402, 2 Jan 2027: 160 resource. Network per prefix: root Solana (32), /base/ Base (dari 64 entri Base termasuk /cdp/), /skale/ SKALE (32), /bsc/ eip155:56 (32). /cdp/ juga Base.
- **Pertanyaan terbuka:** When your agent calls a paid API on a second chain, does it read the 402 again or reuse what it learned on the first chain?
  - "We reuse the first 402." Jawaban: versi dan bentuk network ID bisa beda antar prefix.
  - "Our parser only accepts CAIP-2." Jawaban: body 402 Base masih nulis "base", dan root nulis "solana".
- **Post HYRE terdekat:** [artikel 28 Des](https://x.com/Hyre_agent/status/2137534713690738806), SDK milih chain dari dompet yang kosong. [10 Des](https://x.com/Hyre_agent/status/2131026148423504249), BNB Chain dan USD1. [23 Des](https://x.com/Hyre_agent/status/2135691891031372139), token dan desimal. Bedanya: ini bentuk 402 yang dibaca parser, dan SKALE disebut.
- **Do not say:** Jangan bahas harga. Jangan bilang SKALE, BNB Chain, Tempo, atau Robinhood Chain didukung tanpa nyebut sumber. Jangan ulang SDK selector atau desimal. Jangan bandingin kecepatan chain.
- **[CONFIRM]:** Apakah BNB Chain masih mau disebut sebagai chain HYRE, karena docs Supported Chains gak nyebut BNB Chain. Fallback: sebut Solana, Base, SKALE, dan tulis BNB Chain cuma kalau builder oke. Juga [CONFIRM] apakah versi 1 di body dan versi 2 di header itu disengaja.

### Rabu 6 Jan, Homura

- **Opening direction:** Open on a builder whose agent model downloaded fine, then watch llama.cpp refuse to start it because a small set of tensors is missing from the file.
- **Kenapa builder follow:** Satu cek sebelum nyalahin model atau hardware: file hasil konversi bisa kehilangan MTP head.
- **Kenapa minggu ini:** Awal tahun banyak orang nyoba model lokal baru. Beritanya di tengah, jangan jadi pembuka.
- **Fakta:**
  - CHECKED. Homura-Qwen3.8-27B model card, https://huggingface.co/hyrelabs/Homura-Qwen3.8-27B-Uncensored, 2 Jan 2027: "Loading the checkpoint through `AutoModelForImageTextToText` and re-saving it drops those tensors — the model class has no field for them — so the merged model converts to a GGUF that declares the MTP layer while its weights are absent, and llama.cpp refuses to load it (`blk.64.attn_norm.weight not found`)."
  - CHECKED. Model card yang sama: "Those 15 tensors were restored from the base GGUF rather than by re-merging." Dan: "The tool used is published as `graft_mtp.py`; it refuses to run if either premise fails."
  - CHECKED. Model card yang sama, Limitations: "The MTP head is preserved but was not exercised by this release's testing."
  - CHECKED. Model card yang sama, Serving: "`--jinja` is required for the chat template. Needs a llama.cpp build carrying the `qwen35` architecture."
- **Pertanyaan terbuka:** When a model file downloads fine but won't start, what does your setup check first?
  - "We redownload it." Jawaban: download ulang file yang sama tetap kehilangan tensor yang sama.
  - "We update llama.cpp." Jawaban: error-nya soal tensor yang hilang dari file, dan model card nyebut langkah restore dari base GGUF.
- **Post HYRE terdekat:** [5 Des](https://x.com/Hyre_agent/status/2129208734534742425), cek sha256 sebelum load GGUF. [29 Des](https://x.com/Hyre_agent/status/2137866218698907884), max_tokens. Bedanya: ini file yang gagal dimuat karena konversi.
- **Do not say:** Jangan framing "no rules". Jangan bahas temperature atau max_tokens. Jangan bilang MTP bikin lebih cepat, karena belum dites.
- **[CONFIRM]:** Apakah graft_mtp.py publik. Fallback: sebut "the model card describes how the 15 tensors were restored".

### Kamis 7 Jan, Tool showcase, hari partner

- **Opening direction:** Open on the reader's agent asked to read a page that comes back almost empty, because the content only appears after JavaScript runs.
- **Kenapa builder follow:** Tool partner yang belum pernah diposting, dan masalah yang sering kejadian di agent riset.
- **Kenapa minggu ini:** Timing lemah. Partner di katalog yang belum dipakai: Firecrawl, Exa, flight search, hotel search.
- **Fakta:**
  - CHECKED. hyreagent.fun, katalog, https://hyreagent.fun, 2 Jan 2027: "Firecrawl Scrape", "Scrape a single URL with JS rendering — returns page content.", served by "stableenrich.dev", rail x402.
  - CHECKED. Katalog yang sama: "Exa Neural Search", "Neural web search — semantic results for research-style queries", stableenrich.dev.
  - CHECKED. Post 2 Jan, https://x.com/Hyre_agent/status/2139315773550239999: "Credit to ＠agentcashdev for the maps tools in our catalog." Jadi keluarga agentcash dikreditkan ke agentcashdev.
- **Pertanyaan terbuka:** When your agent reads a page and gets almost nothing back, how does it tell an empty page from one that needs JavaScript?
  - "We run a headless browser ourselves." Jawaban: Firecrawl Scrape di katalog nyebut "JS rendering".
  - "We skip the page." Jawaban: itu pilihan, tapi agent kehilangan isi yang cuma muncul setelah render.
- **Post HYRE terdekat:** [2 Jan](https://x.com/Hyre_agent/status/2139315773550239999), maps dan place ID, keluarga agentcash juga. [31 Des](https://x.com/Hyre_agent/status/2138590997047062698), Xona video. Bedanya: tool web scrape, masalah halaman kosong.
- **Do not say:** Jangan sebut harga. Jangan bilang HYRE yang scrape. Jangan ulang place ID.
- **[CONFIRM]:** Apakah Firecrawl Scrape masih live dan oke disebut sebagai partner. Fallback: Exa Neural Search, atau backup 1.
- **Proof idea [CONFIRM]:** Satu contoh hasil scrape halaman yang dirender JS, atau angka pemakaian yang boleh dipublikasi. Fallback tanpa angka: jelasin input (satu URL) dan output (isi halaman).

### Jumat 8 Jan, Market commentary

- **Opening direction:** Open on the reader's agent finding a Solana wallet with a big profit, then show that HYRE's wallet intel also labels how that wallet trades and how long it holds.
- **Kenapa builder follow:** Satu aturan buat teman tim: sebelum niru wallet, cek gaya dan lama hold, bukan cuma profit.
- **Kenapa minggu ini:** Timeline penuh klaim wallet yang naik puluhan kali pakai agent. Itu suasana, bukan sumber.
- **Fakta:**
  - CHECKED. HYRE docs, Wallet Intelligence, https://docs.hyreagent.fun/api-reference/traders/wallet-intel.md, 2 Jan 2027: "Analyzes 30 days of transaction history to determine the trader's archetype, win rate, specialty, and copy-worthiness."
  - CHECKED. Halaman yang sama, archetype: "`sniper` | Buys tokens within minutes of launch, exits quickly", "`swing_trader` | Holds positions for hours to days", "`lp_farmer` | Primarily provides liquidity for yield", "`inactive` | Fewer than 5 trades in the analysis period".
  - CHECKED. Halaman yang sama: "A score above 7.0 is considered \"follow-worthy\". Scores below 4.0 suggest the wallet is not worth copying. The signal field reflects this threshold."
  - CHECKED. Halaman yang sama, bobot copy-worthiness: Win rate 30%, Risk-adjusted returns 25%, Consistency 20%, Trade frequency 15%, Max drawdown 10%.
  - CHECKED. Halaman yang sama, signal: `follow` | `ignore`. Contoh respons di docs adalah contoh, jangan dipakai sebagai data wallet asli.
- **Pertanyaan terbuka:** Before your agent copies a wallet, what does it check besides profit?
  - "We check win rate." Jawaban: win rate cuma 30% dari skor, dan archetype ngasih tahu gaya trading-nya.
  - "We look at the last few trades." Jawaban: profilnya 30 hari, termasuk avg_hold_hours.
- **Post HYRE terdekat:** [13 Nov](https://x.com/Hyre_agent/status/2121249155574378557), Nansen flow, siapa yang beli. Bedanya: ini profil satu wallet dan gaya trading-nya.
- **Do not say:** Jangan kasih sinyal beli atau jual. Jangan janji profit. Framing riset. Jangan pakai angka contoh docs sebagai hasil nyata.
- **[CONFIRM]:** Apakah wallet intel masih live. Fallback: backup 2.

### Sabtu 9 Jan, Agent identity, santai

- **Opening direction:** Open on a builder whose agent already runs somewhere else and already has a name people know, and ask whether giving it an identity should mean renaming it.
- **Kenapa builder follow:** Jawaban yang gampang dikirim ke teman: agent yang udah ada bisa dapet passport tanpa ganti nama.
- **Kenapa minggu ini:** Timing lemah, jadi santai. Nama bentrok udah jadi topik minggu ini, jadi jangan ke arah itu.
- **Fakta:**
  - CHECKED. ME Protocol docs, https://docs.hyreagent.fun/me/overview.md, 2 Jan 2027: "Already running an agent? Register a passport-only identity — Core NFT named after your agent verbatim (no `.me` suffix), ERC-8004 registration, and a discovery listing. Your agent keeps its own name."
  - CHECKED. ME API reference, https://docs.hyreagent.fun/me/api-reference.md, 2 Jan 2027: "BYOA passports additionally carry `"kind": "byoa"` and `"displayName"` (the agent's original-casing name — its Core asset has no `.me` suffix)."
  - CHECKED. Artikel HYRE 21 Des, https://x.com/Hyre_agent/status/2135009618614997334: "Agents already running somewhere else can register passport-only identities and keep their own names." Cuma satu kalimat, belum jadi topik.
- **Pertanyaan terbuka:** If your agent already has a name somewhere else, would you give it a new one to get an identity?
  - "We'd rename it." Jawaban: BYOA nyimpen nama asli agent, tanpa akhiran .me.
  - "Our agent doesn't need a name." Jawaban: passport juga bawa ERC-8004 registration dan listing discovery.
- **Post HYRE terdekat:** [12 Des](https://x.com/Hyre_agent/status/2131750079052837111), passport setelah ganti model. [21 Des](https://x.com/Hyre_agent/status/2135009618614997334), satu kalimat BYOA. Bedanya: ini agent yang udah punya nama di tempat lain.
- **Do not say:** Jangan bahas 409 atau nama bentrok. Jangan ulang ERC-8004 count. Jangan janji fitur yang belum live.
- **[CONFIRM]:** Apakah registrasi BYOA live buat publik. Fallback: backup 2 kalau pillar cocok, atau geser wallet intel.

### Minggu 10 Jan, Build in public

Struktur: pembuka dari sisi builder; artikel Senin 4 Jan kalau ada; satu baris per post Selasa sampai Sabtu; yang ship kalau dikonfirmasi; satu pelajaran. Masukin juga recap Minggu 3 Jan kalau ada.
Kumpulin: link artikel dan original minggu ini; follows per post (atau follows unknown); shipping news [CONFIRM]; jawaban [CONFIRM]. Jangan ngarang hasil.

## 4. Test, backup, Ask the builder

**Test:** Selasa nyebut semua chain dalam satu post, dibuka dari masalah parser di agent pembaca. Lihat follows dan profile visits dibanding post chain sebelumnya.

**Backup 1, Homura:** balasan tool call bisa datang sebagai bare JSON, JSON di dalam fence, atau XML native, dan helper `parse_tool_call()` nerima ketiganya (model card Homura-30B). 6/10.
**Backup 2, Tool showcase:** /ask, "Ask any DeFi question. LLM orchestrates multiple data sources to answer." Belum pernah diposting. 5/10, link ke masalah pembaca lemah.
**Backup 3, x402:** Launch Forensics balikin `data.available=false` kalau birth window gak terekam (OpenAPI). 5/10, Launch Forensics udah dipakai 28 Okt dan 1 Des.

**Ditolak:**
- Google place ID: diposting 2 Jan.
- Nama agent bentrok / 409, Homura max_tokens, HTTP 206, Xona video, RWA gap risk: minggu ini.
- Field model_used dan 400 sebelum bayar: backup minggu lalu, dan model_used deket 24 Des.
- LP strategy brief: LP checks udah 19 dan 28 Nov.
- Graduating: disebut 19 Des, dan ambang beda antara situs (>70%) dan OpenAPI (>85%).
- Per-agent proxy 403: udah 18 Des.
- Gas sponsorship: disebut 3 Nov, dan docs soal gas Base beda dengan OpenAPI.
- Travel, people search: link lemah.

**Ask the builder (@cryptoeights):**
1. Daftar chain final yang boleh disebut: Solana, Base, SKALE, BNB Chain? Status Tempo (/mpp/ balikin challenge method "tempo", chainId 4217) dan Robinhood Chain r402 (situs utama nyebut, rute pembayaran gak ketemu).
2. Kenapa docs Supported Chains gak nyebut BNB Chain, padahal manifest, agent card, dan 402 /bsc/ masih aktif.
3. Apakah body 402 versi 1 dan header payment-required versi 2 di root itu disengaja.
4. Apakah graft_mtp.py publik.
5. Partner Kamis: Firecrawl Scrape atau Exa, masih live dan oke disebut partner.
6. Apakah wallet intel dan registrasi BYOA live buat publik.
7. Angka pemakaian yang boleh dipublikasi.
8. Artikel Senin 4 Jan: topiknya apa, atau gak ada.

## 5. Appendix

### Coverage ledger

Dibaca full text: 84 post original dan 10 artikel (94), 1 Okt 2026 sampai 2 Jan 2027, diambil ulang dari timeline X 2 Jan 2027. Self-reply (33) kebanyakan link sumber. Reply ke akun lain gak dihitung sebagai original. Tanggal dalam WIB.

| Tanggal | Link | Topik | Klaim yang dipakai |
|---|---|---|---|
| 1 Okt | [thread](https://x.com/Hyre_agent/status/2105617084248137896) | Katalog, per call | 35 tools, Solana, no API key |
| 13 Okt | [post](https://x.com/Hyre_agent/status/2109942165510189182) | Download Homura | Range probe |
| 16 Okt | [post](https://x.com/Hyre_agent/status/2111099594457407996) | Tool protocol | Generic ~2/5, temp 0.3 |
| 16 Okt | [post](https://x.com/Hyre_agent/status/2111122440042737799) | Quote dulu | 402, bayar, retry |
| 17 Okt | [post](https://x.com/Hyre_agent/status/2111411913494045180) | Harga sebelum bayar | Solana atau Base, key di luar model |
| 18 Okt | [post](https://x.com/Hyre_agent/status/2111658790999474326) | Spend cap | Cap di luar model |
| 18 Okt | [post](https://x.com/Hyre_agent/status/2111808767125774376) | Kerjaan weekend | Yield, LP |
| 19 Okt | [artikel](https://x.com/Hyre_agent/status/2112148785140806084) | Onchain inference | UsePod, tiga layer |
| 19 Okt | [post](https://x.com/Hyre_agent/status/2112213685275898218) | Sponsor NEX+ACT | Event |
| 20 Okt | [post](https://x.com/Hyre_agent/status/2112547384739709150) | Situs blokir agent | Dexter, PayAI |
| 20 Okt | [post](https://x.com/Hyre_agent/status/2112558320099971227) | Refusal list client | Budget, mint, network |
| 21 Okt | [post](https://x.com/Hyre_agent/status/2112900263342375129) | Token verdict | confidence cuma hint |
| 22 Okt | [post](https://x.com/Hyre_agent/status/2113088176856478184) | Solana | Satu baris |
| 22 Okt | [post](https://x.com/Hyre_agent/status/2113274748985893103) | Tool pay.sh | 7 of 8 |
| 23 Okt | [post](https://x.com/Hyre_agent/status/2113621713066061919) | Download Homura | Base dan Solana via PayAI |
| 24 Okt | [post](https://x.com/Hyre_agent/status/2113996180711723220) | Listing x402 | Median 2 calls |
| 25 Okt | [post](https://x.com/Hyre_agent/status/2114357562246328748) | Nama agent | .me handle |
| 26 Okt | [artikel](https://x.com/Hyre_agent/status/2114700899583225910) | Inference, upto | Reserve sebelum sign |
| 27 Okt | [post](https://x.com/Hyre_agent/status/2115085609106821233) | Budget harian | Limit di luar model |
| 28 Okt | [post](https://x.com/Hyre_agent/status/2115475427883893057) | Launch Forensics | clean/suspect/rigged |
| 29 Okt | [post](https://x.com/Hyre_agent/status/2115816676482859464) | Router lokal | Scaled to zero |
| 30 Okt | [thread](https://x.com/Hyre_agent/status/2116209564425302459) | Audit terminal | Manifest, 402, receipt |
| 31 Okt | [post](https://x.com/Hyre_agent/status/2116530642980663413) | Hotel | Limit |
| 1 Nov | [post](https://x.com/Hyre_agent/status/2116893018632618229) | Homura lokal | Offline |
| 2 Nov | [artikel](https://x.com/Hyre_agent/status/2117241840047099910) | Payment gagal | Receipt fields |
| 3 Nov | [post](https://x.com/Hyre_agent/status/2117633146607026347) | Isi 402 | OutputSchema, fee payer, timeout 60 |
| 4 Nov | [post](https://x.com/Hyre_agent/status/2117942775270543388) | Iklan | Bayar per request |
| 4 Nov | [post](https://x.com/Hyre_agent/status/2118011137174249607) | Receipt | Signature kosong |
| 5 Nov | [post](https://x.com/Hyre_agent/status/2118357166176502168) | Injection | Guardrail di payment layer |
| 6 Nov | [post](https://x.com/Hyre_agent/status/2118720812954104139) | Bank blokir agent | Tanpa password |
| 7 Nov | [post](https://x.com/Hyre_agent/status/2119079425551798706) | Migration Advisor | Break-even |
| 8 Nov | [post](https://x.com/Hyre_agent/status/2119429741140922741) | Ukuran download | 16.9 GB |
| 9 Nov | [artikel](https://x.com/Hyre_agent/status/2119817059198783842) | Finance agent | Privasi |
| 10 Nov | [post](https://x.com/Hyre_agent/status/2120000652298600585) | Media saja | 👀 |
| 10 Nov | [post](https://x.com/Hyre_agent/status/2120147715032252516) | Privasi ledger | Receipt di Solana |
| 11 Nov | [post](https://x.com/Hyre_agent/status/2120474436885414295) | Orbler | Partner |
| 11 Nov | [post](https://x.com/Hyre_agent/status/2120522182304428292) | Handoff finance agent | Receipt per agent |
| 12 Nov | [post](https://x.com/Hyre_agent/status/2120874755175895224) | Identitas | .me, manifest |
| 13 Nov | [thread](https://x.com/Hyre_agent/status/2121249155574378557) | Nansen flow | Siapa beli |
| 14 Nov | [post](https://x.com/Hyre_agent/status/2121615386139398147) | Micropayment | Weekend |
| 15 Nov | [post](https://x.com/Hyre_agent/status/2121968462054805828) | Lokal | Pay-per-call |
| 17 Nov | [artikel](https://x.com/Hyre_agent/status/2122650828742017352) | Salah beli | Per call vs key |
| 17 Nov | [post](https://x.com/Hyre_agent/status/2122687953000419473) | API key caps | 10,000 requests, $50 |
| 18 Nov | [post](https://x.com/Hyre_agent/status/2123076017464164672) | LoRA | $12.10 |
| 19 Nov | [post](https://x.com/Hyre_agent/status/2123405659874132306) | Meteora | Verdict, yields, pools |
| 20 Nov | [post](https://x.com/Hyre_agent/status/2123774613381619911) | Discovery | Manifest, card, MCP |
| 21 Nov | [post](https://x.com/Hyre_agent/status/2124140776644886761) | Sejarah 402 | IETF draft |
| 22 Nov | [post](https://x.com/Hyre_agent/status/2124499388739510633) | Recap | Brake |
| 23 Nov | [artikel](https://x.com/Hyre_agent/status/2124868725258265078) | Visa CLI | TAP, MPP, Tempo disebut |
| 24 Nov | [post](https://x.com/Hyre_agent/status/2125227940707484025) | LoRA, biaya | Vision tower |
| 25 Nov | [post](https://x.com/Hyre_agent/status/2125590340635619428) | Stripe Link | Travel |
| 26 Nov | [post](https://x.com/Hyre_agent/status/2125952723023466974) | Chain argument | Solana 4/4, Base 4/4 |
| 27 Nov | [post](https://x.com/Hyre_agent/status/2126315118359150787) | Adobe | Black Friday |
| 28 Nov | [post](https://x.com/Hyre_agent/status/2126677497379008765) | Meteora LP | In range |
| 29 Nov | [post](https://x.com/Hyre_agent/status/2127039886570274990) | Recap | Chain |
| 1 Des | [artikel](https://x.com/Hyre_agent/status/2127611363593994441) | Trust, Sybil | Repeat buyer |
| 1 Des | [post](https://x.com/Hyre_agent/status/2127666012418146736) | Orbler quest | Giveaway |
| 1 Des | [post](https://x.com/Hyre_agent/status/2127764668311654710) | Launch Forensics | Rug-risk score |
| 3 Des | [post](https://x.com/Hyre_agent/status/2128444141558280611) | Volume Visa | $50,000 |
| 3 Des | [post](https://x.com/Hyre_agent/status/2128474346582573335) | ERC-8004 | Registrasi |
| 4 Des | [post](https://x.com/Hyre_agent/status/2128876012989776353) | Caching | OpenRouter |
| 5 Des | [post](https://x.com/Hyre_agent/status/2129208734534742425) | GGUF malware | sha256 |
| 6 Des | [post](https://x.com/Hyre_agent/status/2129561495847530588) | Recap | Sinyal kecil |
| 8 Des | [post](https://x.com/Hyre_agent/status/2130286276184007120) | Nansen perps | Harness |
| 9 Des | [post](https://x.com/Hyre_agent/status/2130648670269780007) | UsePod ZDR | Lokal |
| 10 Des | [post](https://x.com/Hyre_agent/status/2131026148423504249) | BNB b402 | USD1, USDT, USDC |
| 11 Des | [post](https://x.com/Hyre_agent/status/2131343257166577725) | Qwen4 | Model apa pun bisa bayar |
| 12 Des | [post](https://x.com/Hyre_agent/status/2131750079052837111) | Model swap | Passport |
| 13 Des | [post](https://x.com/Hyre_agent/status/2132068013369335982) | Recap | Satu balance, semua rail |
| 14 Des | [artikel](https://x.com/Hyre_agent/status/2132493045576966612) | Discovery x402 | Prefix /skale/, /cdp/, /bsc/ |
| 15 Des | [post](https://x.com/Hyre_agent/status/2132838095938597318) | Isi respons | insight, confidence, sources |
| 16 Des | [post](https://x.com/Hyre_agent/status/2133155181713907955) | Kredit Homura | darkc0de |
| 17 Des | [post](https://x.com/Hyre_agent/status/2133547768488595787) | Manifest gratis | Timeout 300 |
| 18 Des | [post](https://x.com/Hyre_agent/status/2133879955780239382) | ME payout | PDA, template 403 |
| 19 Des | [post](https://x.com/Hyre_agent/status/2134242353967747268) | Bags, curve | Fee share |
| 20 Des | [post](https://x.com/Hyre_agent/status/2134604741489610968) | Recap | Ringkasan |
| 21 Des | [artikel](https://x.com/Hyre_agent/status/2135009618614997334) | Income agent | ME, satu kalimat BYOA |
| 22 Des | [post](https://x.com/Hyre_agent/status/2135329520286937157) | Cascade-3 | Spend discipline |
| 23 Des | [post](https://x.com/Hyre_agent/status/2135691891031372139) | Currency | USD1 18 desimal |
| 24 Des | [post](https://x.com/Hyre_agent/status/2136054310945411260) | deBridge | execute/wait/avoid |
| 25 Des | [post](https://x.com/Hyre_agent/status/2136416682654769427) | Bank tutup | USDC 99.6% |
| 25 Des | [post](https://x.com/Hyre_agent/status/2136477067990733251) | Natal | Ucapan |
| 26 Des | [post](https://x.com/Hyre_agent/status/2136779076446933160) | Form bank | 44453 |
| 27 Des | [post](https://x.com/Hyre_agent/status/2137141440870560128) | Recap | Ringkasan |
| 28 Des | [artikel](https://x.com/Hyre_agent/status/2137534713690738806) | SDK pilih chain | Selector default, Solana dan Base |
| 28 Des | [post](https://x.com/Hyre_agent/status/2137564247722745910) | SDK pilih chain | Dompet kosong di Base |
| 29 Des | [post](https://x.com/Hyre_agent/status/2137866218698907884) | Homura max_tokens | ~900 token |
| 30 Des | [post](https://x.com/Hyre_agent/status/2138228620531491219) | HTTP 206 | data lengkap, signal neutral |
| 31 Des | [post](https://x.com/Hyre_agent/status/2138461694624231541) | vet402 | 58 calls delivered |
| 31 Des | [post](https://x.com/Hyre_agent/status/2138590997047062698) | Xona video | Timeout render |
| 31 Des | [post](https://x.com/Hyre_agent/status/2138621198074564787) | Pirate Face | Magnet Homura |
| 31 Des | [post](https://x.com/Hyre_agent/status/2138651455011569927) | Recap 2026 | Solana, Base, BNB Chain |
| 1 Jan | [post](https://x.com/Hyre_agent/status/2138953404844036517) | RWA gap risk | updatedAt, gap band |
| 2 Jan | [post](https://x.com/Hyre_agent/status/2139315773550239999) | Google place ID | Maps, agentcashdev |

Catatan: plan minggu ini nyiapin nama agent bentrok / 409 buat Sabtu 2 Jan, tapi yang diposting soal Google place ID. Dua-duanya dianggap terpakai.

Plan lama yang dibaca: 30 Nov, 7 Des, 14 Des, 29 Des (commit e1ac124). Cadence repo: Senin artikel, Minggu recap, jadi minggu depan 4 sampai 10 Jan 2027.

Gak kebuka: https://hyreagent.fun/SKILL.md (timeout).
