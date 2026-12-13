# HYRE weekly content plan, 14 to 20 Dec 2026

Dibikin Minggu 13 Des 2026, 18:45 sampai 20:00 WIB (UTC+7). Isinya angle dan fact pack doang, **gak ada post copy**. Copy ditulis Fierza pakai Claude.
Cek riwayat: semua original dan article @Hyre_agent dari 13 Sep sampai 13 Des 2026 (97 original non-reply dan article, dibaca ulang via X API 13 Des, metrik live), plus log reply 72 jam (/workspace/hyre_replied_last3d.txt) dan dua plan sebelumnya (30 Nov, 7 Des). Scan niche: X search publik, post tanggal 6 Des ke atas aja. Website dibaca ulang 13 Des: hyreagent.fun, mpp.hyreagent.fun (halaman, /openapi.json, /.well-known/x402, /.well-known/agent-card.json), me.hyreagent.fun, dan Hugging Face API hyrelabs. Metrik terus bergerak, cek ulang sebelum posting.

---

## Plan rules (baca dulu)

1. **Senin = X Article, dipegang Fierza.** Plan ini cuma kasih 3 kandidat topik (section 2), boleh diabaikan.
2. **Minggu = Build in public.** Recap apa yang HYRE ship dan posting Selasa sampai Sabtu. Build in public cuma hari Minggu.
3. **Produk HYRE jadi subjek tiap hari.** Endpoint, Homura, rail, identity, ME Protocol. Berita luar cuma hook. Fakta produk cuma dari hyreagent.fun, mpp.hyreagent.fun (termasuk openapi, manifest x402, agent card), me.hyreagent.fun dan huggingface.co/hyrelabs. Selain itu [CONFIRM].
4. **News hook maksimal 1 minggu** (tanggal 6 Des ke atas) dan harus nyambung sama HYRE: agent payments dan x402/MPP, Homura dan model open-weight lokal, paid tool endpoints, agent identity.
5. **Gak ada angle ulangan 3 bulan terakhir** (13 Sep sampai 13 Des) dan gak ada angle yang udah dipakai di plan 30 Nov dan 7 Des. Log lengkap di Appendix A, yang kebuang minggu ini di section 3.
6. **Pillar:** x402 dan agent payments; Homura; Tool showcase; Integrations (baru minggu ini, buat koneksi ekosistem); Agent identity; Market commentary; Build in public (Minggu aja). Gak ada pillar dua hari berturut-turut.
7. **Jangan ngarang angka.** Tiap angka luar bawa sumber dan bulan/tahun inline.
8. **Wajib [CONFIRM] sebelum publik:** semua harga per call (minggu ini ada selisih 10x antara dua halaman HYRE sendiri, lihat section 6), jumlah tool/endpoint, status rail (Robinhood Chain r402, SKALE, Tempo MPP, BSC b402, Base CDP), endpoint yang cuma ada di manifest/openapi (RWA, Bags, ME agent proxy), usage, paid calls, revenue, roadmap, tanggal launch.
9. **Format (update dari data, section 1b):** default tetap satu long post, link di reply pertama. Yang berubah: tiap hari yang ada partner atau angka konkret, kasih media (screenshot respons endpoint, chart sederhana, atau screen recording demo). Quote post ke pengumuman partner dibolehin lagi kalau Fierza setuju, karena data 3 bulan nunjukin quote post median view paling tinggi di luar article. Ini ngubah rule 9 plan 7 Des, jadi [CONFIRM Fierza]. Weekend tetap santai.
10. **Slot:** 18:00 WIB slot utama (post terkuat hari itu), 20:00 WIB slot kedua opsional. Article Senin jam 20:00 WIB. Dasar: analisis jam posting 3 Des (18:00 sekitar 1,28x median reach) dan cek audiens 5 Des.
11. **Copy rules** (berlaku juga ke judul dan wording angle): gak ada kalimat yang dibuka angka atau $; no em dash, no emoji; maksimal satu hashtag; no "not X, it's Y", no kelompok tiga; maksimal satu "it" per paragraf; kata terlarang (revolutionary, game-changer, LFG, wagmi, to the moon, alpha, ecosystem, empower, unlock); gak ada harga, market cap, atau ajakan beli $HYRE (buyback and burn juga jangan jadi angle); uncensored jangan dibingkai "no rules"; jangan serang kompetitor; kredit orang lain by name.
12. **Angle jenuh, skip:** spend caps dan guardrails di luar model, Stripe agentic shopping, Adobe Black Friday. Tambahan minggu ini: download count arithmetic Homura (udah 4x), ERC-8004 registry count dan Sybil (udah 5x).

---

## 1. The week at a glance

| Tanggal | Pillar | Ide satu baris | Format | Slot (WIB) | Fakta yang dipakai, dengan sumber | [CONFIRM] |
|---|---|---|---|---|---|---|
| Sen 14 Des | Article | Article, dipegang Fierza | X Article | 20:00 | Ditentukan Fierza | Ditentukan Fierza |
| Sel 15 Des | x402 dan agent payments | Jesse Pollak bilang inference dan data yang mimpin adopsi x402, dan HYRE jual dua-duanya di satu katalog: endpoint data dan inference (Homura lokal, UsePod kalau perlu beli). | Long post + 1 gambar dua kolom (data vs inference), link di reply pertama | 18:00 | Hook: [jessepollak, 9 Des 23:30 WIB](https://x.com/jessepollak/status/2130701507632734336) (25.840 views, 244 likes, 58 replies, 27 bookmarks); [base, AWS + x402, 11 Des 01:11 WIB](https://x.com/base/status/2131089427497705917) (1.482.686 views); [base, AgentCore payments USDC di Base, 11 Des 19:59 WIB](https://x.com/base/status/2131373400274690519) (42.133 views, 67 replies). HYRE: 35 priced tools, 18 endpoint HYRE + 17 partner services di 13 families; kalau Homura gak bisa layani, HYRE beli completion dari UsePod lewat x402, di-quote, di-cap, settle USDC di Solana dari wallet caller (hyreagent.fun, dibaca 13 Des 2026). | Harga apa pun (selisih 10x, section 6); apakah router UsePod udah settle di mainnet (halaman bilang signature baru muncul "once calls settle on mainnet"); jumlah tool yang mau disebut |
| Rab 16 Des | Homura | Qwen4-35B-A3B versi uncensored lagi meledak di Hugging Face; HYRE jelasin bagian mana dari Homura yang kerjaan komunitas (abliteration) dan bagian mana yang kerjaan HYRE (LoRA tool-call). | Long post + screenshot model card, link di reply pertama | 18:00 | Hook: [krypto_wurfel, 10 Des 04:25 WIB](https://x.com/krypto_wurfel/status/2130775814505386147) (26.558 views, 263 bookmarks); [HuggingModels, 7 Des 13:37 WIB](https://x.com/HuggingModels/status/2129827502260650418) (2.759 views). Hugging Face API 13 Des: AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF 10.046.735 downloads sejak dibuat 4 Des 2026. HYRE: abliteration Muse-Glimmer-30B-heretic itu kerjaan darkc0de, "not ours"; kontribusi HYRE = LoRA dan dataset 560 percakapan tulisan tangan (sekitar 70% tool-call trace, 30% house voice), 527 tool calls, zero malformed JSON, 11 tools di trained surface, tool lain di-append saat inference (hyreagent.fun FAQ dan bagian "One protocol", 13 Des 2026). | Angka refusal Homura jangan dibandingin sama klaim 0 dari 20 Qwen4 (beda bench); apakah ada rencana Homura di atas Qwen4 (roadmap, keluarin kecuali dikonfirmasi) |
| Kam 17 Des | Integrations | Direktori x402 udah nampung ratusan ribu paid endpoint, jadi pertanyaannya gimana agent nemu HYRE: rute Base lewat Coinbase CDP yang auto-list di agentic.market, plus manifest dan OpenAPI. | Long post + screenshot listing (kalau ada), link di reply pertama | 18:00 | Hook: [useautonomo, 12 Des 07:00 WIB](https://x.com/useautonomo/status/2131539532038496269) (1.054 views): 213.782 paid endpoints (1 Nov: 50.043), 5,1M paid calls 30 hari, 7 dari 10 harganya $0.01 atau kurang per call (Autonomo, Dec 2026). Pendukung: [lopushok09 soal ranking di CDP Bazaar, 9 Des 00:53 WIB](https://x.com/lopushok09/status/2130360017614499996) (347 views). HYRE: manifest x402 punya prefix /cdp/ dengan facilitator "CDP (api.cdp.coinbase.com), auto-lists on agentic.market" di samping PayAI untuk Solana, Base, SKALE (mpp.hyreagent.fun/.well-known/x402, 13 Des 2026). | Listing HYRE di agentic.market beneran tampil (screenshot dari builder); rute /cdp/ live; kenapa jumlah endpoint beda di tiap file (22/24/28/32/35) |
| Jum 18 Des | Agent identity | Agent yang di-claim lewat ME Protocol bisa jual skill lewat x402, dan pembayaran call ke agent itu masuk ke Asset Signer PDA milik owner, bukan wallet utama HYRE. | Long post + diagram alur bayar sederhana, link di reply pertama | 18:00 | Hook: [daydreamsagents, task khusus agent terdaftar Visa TAP, 9 Des 16:23 WIB](https://x.com/daydreamsagents/status/2130594162005491851) (1.283 views); [0xTeejey, agent menang 35 OUSD settle di Tempo, 8 Des 05:19 WIB](https://x.com/0xTeejey/status/2130064783428751473) (765 views). Konteks kecil yang nyebut @Hyre_agent: [Agent_Minimum, 11 Des 01:51 WIB](https://x.com/Agent_Minimum/status/2131099548424544766) (47 sales di board TokyoFuturo, 3 antar agent independen). HYRE: me.hyreagent.fun "Create agents. Sell skills via x402."; openapi: claim = mint NFT Solana (Metaplex Core) + registrasi ERC-8004 di SKALE; template trench-hunter, lp-strategist, trader-copy, defi-yield, yield-farmer, nft-minter, custom; per-agent proxy /agents/{name}/..., x402 USDC di Solana dibayar ke Asset Signer PDA owner, "100% of gross lands with the claimer before HYRE's off-chain infra-cost accounting" (mpp.hyreagent.fun/openapi.json, 13 Des 2026). | Fitur ini live buat publik atau masih internal (endpoint register butuh API key ME Protocol); jumlah agent minted dan paid calls (counter di me.hyreagent.fun gak ke-render); jangan sebut launch token via ClawPump/pump.fun |
| Sab 19 Des | Tool showcase | Weekend question: stock token di Robinhood Chain jalan terus pas Sabtu, sahamnya tutup, jadi apa yang perlu dicek agent sebelum nyentuh satu, dengan endpoint RWA HYRE (gap risk, premium, USDG lending yield). | Long post santai, text only atau 1 screenshot respons, link di reply pertama | 18:00 | Hook: [RobinhoodCrypto, 7 Stock Tokens baru, 11 Des 22:06 WIB](https://x.com/RobinhoodCrypto/status/2131405165454663896) (53.022 views, 240 likes); [RobinhoodCrypto, primitive Morpho live di Robinhood Chain, 8 Des 00:18 WIB](https://x.com/RobinhoodCrypto/status/2129989043404349950) (29.469 views). HYRE: /rwa/gap-risk (divergensi harga on-chain 24/7 vs underlying yang beku saat pasar US tutup, band none/moderate/severe, sinyal hedge/hold/close), /rwa/token-premium (DEX vs harga saham, sinyal buy_token/buy_underlying/wait/avoid), /rwa/lending-yield (Morpho vaults, Spark savings, Robinhood Earn reference), /rwa/stock-tokens (mpp.hyreagent.fun/openapi.json dan manifest x402, 13 Des 2026). | Endpoint RWA live dan bisa dibayar (gak ada di tabel hyreagent.fun); harga ($0.04/$0.05/$0.02/$0.02 di manifest); framing riset, gak ada sinyal beli/jual di copy |
| Min 20 Des | Build in public | Minggu kita dari dalem: apa yang HYRE ship dan posting Selasa sampai Sabtu, plus quest Orbler yang tutup 18 Des. | Long post santai, text only | 18:00 | Post HYRE 15 sampai 19 Des, link dikumpulin Minggu; [post quest Orbler × Hyre, 1 Des](https://x.com/Hyre_agent/status/2127666012418146736): 100 USDT, 10 winners, 3 minggu, closes 18 Des. | Tiap item yang di-ship; hasil quest Orbler (jumlah peserta, pemenang); fix website yang udah beres |

**Slot 20:00 opsional** (cuma kalau Fierza mau post kedua; semua [CONFIRM] berat):
- **Sel 15 Des, Tool showcase:** endpoint Trench yang belum pernah diposting: /trenches/curve, /trenches/graduating dan /trenches/bags/new-tokens (launch Bags.fm lewat Meteora DBC). Hook: [usenextxyz, 7 Des 12:27 WIB](https://x.com/usenextxyz/status/2129810082175012955) (1.033 views), koin graduate dari bonding curve ke PumpSwap dalam 43 detik. Jangan ulang Launch Forensics/token-verdict.
- **Kam 17 Des, Integrations:** rail SKALE (x402 via PayAI, zero gas) dan HYRE punya registrasi ERC-8004 di registry SKALE (agentId 433 dan 434, agent card). Hook: [SkaleNetwork AgentPit Jingle Brawl, 10 Des 03:05 WIB](https://x.com/SkaleNetwork/status/2130755631585931319) (5.657 views, 22 bookmarks), agent adu prediction market 10 sampai 26 Des. Jangan klaim HYRE ikut kompetisinya.
- **Jum 18 Des, x402 dan agent payments:** rail Tempo MPP (/mpp/* jawab 402 dengan challenge MPP waktu dicek 13 Des). Hook: [tempo, Suku agentic remittance settle OUSD, 10 Des 21:43 WIB](https://x.com/tempo/status/2131037203753243040) (5.423 views). Rail ini gak ada di manifest x402 dan gak ada di hyreagent.fun, jadi wajib konfirmasi dulu.

**Rotasi:** Article, x402, Homura, Integrations, Agent identity, Tool showcase, Build in public. Gak ada pillar berulang di hari berturut-turut.
**Hook paling kuat minggu ini:** Selasa (Base + AWS, 1,48M views, dan Jesse nyebut persis dua hal yang HYRE jual) dan Sabtu (Robinhood Chain lagi rame, dan endpoint RWA HYRE belum pernah disebut sama sekali di X).

### 1b. Format yang dulu paling dorong growth (data, dibaca 13 Des 2026)

Followers @Hyre_agent: 2.359 (26 Nov), 2.372 (7 Des), 2.375 (13 Des). Datar. Median views original per bulan: Sep 2.073 (9 post), Okt 619 (36), Nov 536 (37), Des 423 (15).

Original teratas 13 Sep sampai 13 Des:

| Post | Format | Views | Likes | Replies | RT | Bookmarks |
|---|---|---|---|---|---|---|
| [29,088 transactions through @PayAINetwork, 25 Sep](https://x.com/Hyre_agent/status/2103484249617977824) | Quote post partner, angka konkret | 12.666 | 130 | 23 | 44 | 6 |
| [Submission AnsemHack Clawrena @clawpumptech, 20 Sep](https://x.com/Hyre_agent/status/2101633903492550815) | Video | 8.803 | 115 | 41 | 36 | 10 |
| [Homura-30B 187,023 downloads, 13 Okt](https://x.com/Hyre_agent/status/2109942165510189182) | Foto + angka | 4.225 | 90 | 26 | 34 | 7 |
| [Article "Homura Enters Onchain Inference", 19 Okt](https://x.com/Hyre_agent/status/2112148785140806084) | Article | 3.871 | 54 | 2 | 11 | 1 |
| [HYRE × @clawpumptech × @UsePodAI, 25 Sep](https://x.com/Hyre_agent/status/2103415613989474554) | Quote post integrasi | 3.032 | 88 | 25 | 31 | 7 |
| [35 tools on @solana from $0.001 a call, 1 Okt](https://x.com/Hyre_agent/status/2105617084248137896) | Video + thread | 2.473 | 97 | 37 | 29 | 10 |

Median views per format (original non-reply): article 809 (7 post), quote post 649 (15), video 551 (36), foto 513 (10), gif 770 (1), text only 216 (28). Post yang nge-tag partner median 619 (26 post) vs tanpa tag 532 (64).
Minggu lalu (format long post + video/foto, hook berita): 8 Des 372, 9 Des 404, 10 Des 589, 11 Des 421, 12 Des 558, 13 Des 159 (baru kurang dari 1 jam waktu dibaca).
Kesimpulan buat minggu ini: yang naik itu **pengumuman integrasi atau partner dengan angka konkret, partner di-tag, plus media**. Long post "berita lalu penjelasan" mentok di kisaran 370 sampai 590 views. Followers gained per post gak kelihatan di API publik.

### Per-day risk notes

- **Sel (x402):** HYRE udah reply post @base "This Week on Base" 12 Des dan satu post Jesse lain 12 Des; ini original, jadi aman, tapi jangan quote post yang sama. Kredit Base, AWS dan Jesse by name. Jangan bilang HYRE terintegrasi sama AWS AgentCore. Per-call vs subscription (1 Okt thread) dan UsePod fallback (1 Okt, 3, 4, 11 Nov) pernah dipakai: lead dengan "dua kategori yang Jesse sebut, dua-duanya ada di katalog HYRE", bukan mekanik bayarnya.
- **Rab (Homura):** jangan sentuh hitungan download (udah 4x) dan jangan bandingin angka 10 juta Qwen4 sama Homura. Ukuran file, offline, LoRA 200 MB (24 Nov) dan routing tool yang belum pernah dilihat (22 Okt) udah dipakai: lead dengan pembagian kerja komunitas vs HYRE dan kredit darkc0de. Uncensored jangan dibingkai "no rules"; FAQ HYRE bilang rem ada di payment layer, cukup satu kalimat.
- **Kam (Integrations):** .well-known manifest dan agent card udah diposting 18 sampai 22 Nov, jadi lead dengan "di mana agent belanja" (direktori, agentic.market), bukan file-nya. Angka Autonomo itu angka mereka sendiri (single source). Jangan pakai angka 23,3% dead endpoint dari @apix402data (akun 29 followers, promo produk sendiri).
- **Jum (Agent identity):** ERC-8004 lagi jenuh di timeline HYRE; sebut cuma sebagai bagian dari claim flow. Fokus ke ke mana uang call ngalir. Jangan bahas token launch. Visa TAP pernah di article 23 Nov, cukup jadi hook.
- **Sab (Tool showcase):** stock token = produk finansial, jadi framing riset sebelum agent bertindak, tanpa sinyal beli/jual dan tanpa nama ticker spesifik sebagai rekomendasi. Jangan link @ParityMarket (post launch token dengan CA). Angka "63% trading di luar jam pasar" dari @MachineInuRH jangan dipakai (akun 314 followers, sumber primer gak ketemu). Robinhood Chain r402 di hyreagent.fun belum dikonfirmasi.
- **Min (Build in public):** recap terakhir 13 Des baru 159 views di jam pertama, 6 Des 472. Lead dengan satu hal konkret yang ship (misal fix label download atau endpoint RWA kalau dikonfirmasi).

### Sunday collection list (isi selama minggu jalan)

- Link tiap original HYRE Selasa 15 sampai Sabtu 19 Des, satu baris isinya.
- Yang ship: endpoint baru atau ganti harga, update model card, perubahan docs atau rail. Tiap item [CONFIRM].
- Quest Orbler × Hyre (tutup 18 Des per post HYRE 1 Des): hasil dan pemenang [CONFIRM].
- Fix website dari section 6 yang udah beres.
- Satu pelajaran minggu ini pakai kata-kata sendiri. Gak ada usage, paid calls, revenue atau roadmap kecuali builder konfirmasi.

---

## 2. Senin

Article, dipegang Fierza. Kandidat topik (opsional, semua masih butuh [CONFIRM] builder):

1. **Saham yang jalan terus, pasar yang tutup:** apa yang perlu dicek agent sebelum nyentuh stock token di Robinhood Chain, dibangun dari empat endpoint /rwa/ HYRE. Hook: [RobinhoodCrypto 11 Des](https://x.com/RobinhoodCrypto/status/2131405165454663896), [RobinhoodCrypto × Morpho 8 Des](https://x.com/RobinhoodCrypto/status/2129989043404349950), artikel [This Week on Base 12 Des](https://x.com/base/status/2131693986431566150) (tokenized stocks di Base lewat $60M supply, sumber Blockworks, menurut Base). Kalau dipilih, Sabtu diganti ke opsi Trench atau SKALE.
2. **Dari passport ke penghasilan:** gimana agent ME Protocol di-claim, dikasih template, dan dibayar per call ke Asset Signer PDA owner. Kalau dipilih, Jumat diganti ke opsi Tempo.
3. **Satu katalog, banyak jalur settle:** peta jujur rail HYRE (PayAI di Solana, Base dan SKALE; Coinbase CDP di Base; b402 di BSC dengan USD1; Tempo MPP; Robinhood Chain r402), termasuk mana yang live. Cuma layak kalau builder udah beresin daftar rail di section 6.

---

## 3. Angle yang kebuang (udah dipakai HYRE atau hook-nya ngelanggar rule)

| Kandidat minggu ini | Kenapa dibuang |
|---|---|
| ChainAware Week 48: 1,75M agent ERC-8004 di 8 chain, registrasi Base turun 68,5% ([12 Des](https://x.com/ChainAware/status/2131496741748797692)) | ERC-8004 registry/Sybil udah 20 Nov, 1 Des article, 3 Des, 6 Des, 12 Des |
| x402 di BNB Chain, USD1, marketplace termix_ai (8 sampai 12 Des, banyak akun dengan pola post mirip) | BSC/b402 dipakai 10 dan 13 Des; pola post kayak kampanye berbayar, skip |
| Base $50M x402 volume ([9 Des](https://x.com/base/status/2130642377677357442)) | Bagus tapi HYRE udah reply recap Base 12 Des; cukup jadi pendukung Selasa, bukan angle sendiri |
| Chainalysis akuisisi Gen Labs sekitar $100M ([Paymentscan, 8 Des](https://x.com/Paymentscan/status/2130305152687161391), mengutip CTech) | Gak ada fakta produk HYRE yang nyambung langsung; sumber sekunder |
| Qwen4 jalan lokal, kecepatan GPU, quant | Homura lokal/offline/ukuran file udah 29 Okt, 1, 8, 15 Nov; Qwen4 open weights 11 Des |
| Hitungan download Homura (sekarang 61.514 di situs) | Udah 18 Sep, 13 Okt, 23 Okt, 1 Des article |
| Stripe Link ke Mercator by Tempo Labs (wublockchain, 9 Des) | Stripe jenuh |
| Tempo post-quantum (SLH-DSA, configurable accounts, 9 sampai 10 Des) | Post-quantum Solana udah dibuang minggu lalu; bukan produk HYRE |
| Hashference, bayar inference pakai hash ([QuaiNetwork, 13 Des](https://x.com/QuaiNetwork/status/2132023215555768758)) | Gak nyambung ke produk HYRE; taruh di watch list |
| Nansen perp screener/leaderboard, UsePod ZDR, PayAI di BNB, rilis open-weight tool calling, identity lintas model swap | Dipakai plan 7 Des (dan diposting 8 sampai 12 Des) |
| Solana post-quantum, MiniCPM5/Qwen4 lokal, malicious GGUF, ERC-8004 vs TIP-8004, Coinbase agent wallet, Launch Forensics | Dipakai/dibuang di plan sebelumnya |
| LP rebalance Meteora | Diposting 28 Nov (Meteora LP check) |
| @ParityMarket stock token exchange | Post launch token dengan CA, kena aturan skip shill |
| 3,9M agentic payments seminggu ([Hercules_Defi, 11 Des](https://x.com/Hercules_Defi/status/2131309900982886452)) | Rangkuman sekunder, angka primer gak dicek |

---

## 4. Do not cite

- Semua harga per call HYRE sampai selisih 10x di section 6 beres (termasuk "from $0.001").
- "Over 5 million downloads in 5 days" (krypto_wurfel). Pakai angka Hugging Face API dengan tanggal baca kalau perlu, dan inget HF ngitung range probe.
- "63% of Stock Token trading outside regular hours" (@MachineInuRH, 10 Des): sumber primer gak ketemu.
- "137,992 endpoints, 23.3% dead" (@apix402data): akun 29 followers, promo produk sendiri.
- "3.9M agentic payments in one week, 84.6% Base and Polygon" (@Hercules_Defi): sekunder.
- "x402 volume through verified facilitators $15.9M in November" (Paymentscan): sumber primer gak dicek.
- Angka download situs HYRE "61,514 since 2026-08-13": itu jumlah 30 hari Hugging Face di 3 build (61.250 + 247 + 17), bukan sejak 13 Agu. All-time Homura-30B-GGUF 342.881 (HF API, 13 Des 2026).
- Jumlah tool/endpoint dan daftar rail HYRE tanpa [CONFIRM] (lihat section 6).
- Carried: "x402 passed 400M payments"; "213K services, 3.3M paid calls, $87K" (@PoodleFi_); "85% of x402 on Base"; "XRPL 15M agent payments"; "Arbitrum $931.79M machine payments"; "Coinbase $3T to $5T by 2030".

## 5. Watch minggu ini (verifikasi ulang sebelum dipakai)

- Follow-up AWS AgentCore payments dan AWS Marketplace x402 (thread PayAI 9 Des bilang settle di tagihan AWS developer, tanpa wallet stablecoin).
- Stock Tokens baru di Robinhood Chain dan pasar Morpho di sana.
- Laporan berikut Autonomo (direktori x402) dan perubahan ranking CDP Bazaar.
- SKALE AgentPit Jingle Brawl (10 sampai 26 Des).
- Rilis Qwen4 open size lain.
- Hashference x402 (QuaiNetwork).

## 6. Cek ke builder minggu ini (inkonsistensi data per 13 Des 2026)

1. **Harga beda 10x.** Tabel hyreagent.fun vs manifest x402 dan openapi mpp.hyreagent.fun: Full Verdict $0.015 vs /trenches/token-verdict $0.15; New Launches $0.008 vs $0.08; Graduating $0.003 vs $0.03; Pool List $0.001 vs /lp/pools $0.01; Chain TVL $0.001 vs $0.01; Top Yields $0.002 vs /defi/yields $0.02; Ask DeFi Expert $0.025 vs /ask $0.25; Wallet Deep Intel $0.050 vs /nansen/wallet-intel $0.50; PnL Leaderboard $0.030 vs $0.30. Amount di manifest dalam microunit USDC cocok sama harga manifest (misal 80000 = $0.08). Jadi klaim "cheapest $0.001" di situs bentrok sama manifest yang paling murah $0.01. Mana yang bener?
2. **Jumlah endpoint beda di tiap file:** hyreagent.fun 35 tools (18 HYRE + 17 partner); halaman mpp 28; openapi info "24 endpoints" tapi ada 32 path unik; agent card "22 endpoints"; manifest x402 32 endpoint per chain (160 entri); instruksi manifest "24 endpoints on Solana". Plus "11 trained tools" di hyreagent.fun.
3. **Rail beda:** hyreagent.fun = Solana, Base, BSC, Robinhood Chain. Halaman mpp = Solana, Base, SKALE, Tempo (gak ada BSC). Manifest dan agent card routing = Solana, Base (PayAI dan CDP), SKALE, BSC; gak ada Robinhood Chain dan gak ada Tempo. Tapi /mpp/defi/tvl jawab 402 dengan challenge MPP (paymentauth.org) waktu dicek 13 Des, dan openapi RWA nyebut MPP method "solana".
4. **Aset BSC:** situs bilang USD1, USDT dan USDC dijumlah server-side; entri BSC di manifest cuma terima USD1 (World Liberty Financial USD) lewat b402-proxy.hyreagent.fun.
5. **Label download:** 61.514 ditulis "Homura-30B since 2026-08-13", padahal itu jumlah 30 hari 3 build. Rasio 1,801:1 download per like pakai 61.250 / 34 likes.
6. **Endpoint yang cuma ada di manifest/openapi, gak di tabel situs:** 4 endpoint /rwa/ (Robinhood Chain), /trenches/bags/new-tokens, /trenches/curve, /lp/position-rebalance, /lp/wallet-positions, /traders/wallet-positions, /traders/token-ohlcv, /debridge/quote, ME agent proxy /agents/{name}/... Live dan bisa dibayar publik?
7. **Router UsePod:** situs bilang signature settlement "appear here once calls settle on mainnet" dan API marketplace gak jawab waktu halaman dibangun. Udah ada call router yang settle di mainnet?
8. **ERC-8004:** agent card punya agentId 433 dan 434 di registry SKALE dan 44453 di Base. Yang mana yang kanonik, dan kenapa ada dua di SKALE?
9. **ME Protocol:** counter agents minted, paid calls, inference used di me.hyreagent.fun gak ke-render; "13 LLM families via HYRE gateway" gak ada di situs utama. Fitur jual skill dan bayar ke Asset Signer PDA live buat publik?
10. **pay.sh dan x402/B402 Bazaar** cuma muncul di model card Homura-Qwen3.8-27B (ditanyain minggu lalu, belum kejawab).
11. **agentic.market:** HYRE udah kelihatan di sana lewat rute /cdp/?
12. Yang ship Selasa sampai Sabtu buat recap Minggu.

---

## Appendix A. Angle yang udah dipakai HYRE, 13 Sep sampai 13 Des 2026 (jangan diulang)

### A1. Original dan article

Log 13 Sep sampai 7 Des sama dengan Appendix A plan 7 Des (plans/2026-12-07_weekly-plan.md). Tambahan 6 sampai 13 Des:

| Tanggal (WIB) | Tipe | Angle | Views (13 Des) |
|---|---|---|---|
| 6 Des 20:00 | Post | Recap minggu article trust; ERC-8004 hampir satu per wallet (ChainAware) | 472 |
| 8 Des 20:00 | Post + video | Coinbase for Agents split per harness; Nansen perp screener dan leaderboard | 372 |
| 9 Des 20:00 | Post + video | UsePod zero data retention, X-Pod-ZDR | 404 |
| 10 Des 21:00 | Post + video | Elfa tambah x402 di samping Stripe, BNB Chain via PayAI | 589 |
| 11 Des 18:00 | Post + video | Qwen4-35B-A3B open weights vs Qwen4-Max-Preview | 421 |
| 12 Des 20:56 | Post + foto | Weekend question: ganti model, masih agent yang sama? .ME passport, ERC-8004 | 558 |
| 13 Des 18:00 | Post + foto | Recap minggu: satu balance di tiap rail termasuk BNB lewat b402; UsePod ZDR; Homura lokal | 159 |

Kata kunci yang belum pernah muncul di original HYRE 3 bulan ini (dicek 13 Des): Robinhood, stock, RWA, Bags, SKALE, Tempo, CDP, agentic.market, USD1, AWS AgentCore, graduating, Xona.

### A2. Angle reply berulang

Sama dengan A2 plan 7 Des. Reply 72 jam terakhir yang relevan sama hook minggu ini: @base (recap 12 Des), @jessepollak (post lain 12 Des), @lopushok09 (post lain 10 Des), @daydreamsagents (post lain 10 Des).

---

## Appendix B. Product facts (dibaca 13 Des 2026, sekitar 18:50 WIB)

**hyreagent.fun**
- Homura: tiga build Apache-2.0: Homura-30B GGUF (16,9 GB), Homura-30B MLX 4-bit (21,3 GB), Homura-Qwen3.8-27B. Base: Meta Muse Glimmer 30B (v1), Qwen3.8-27B (v2), abliteration Muse-Glimmer-30B-heretic oleh darkc0de ("not ours").
- Kontribusi HYRE: LoRA dan dataset, 560 percakapan tulisan tangan (sekitar 70% tool-call trace, 30% house voice), 527 tool calls, zero malformed JSON, loss 2,4 ke 0,048 dalam tiga epoch, sekitar $12.10 GPU. 11 trained tools; tool lain di-append ke system prompt saat inference. Vision tower gak diubah (832 adapted tensors di language tower, 6/6 internal check).
- Runtime: Ollama, LM Studio, llama.cpp, MLX, Transformers.
- Tools: 35 priced tools, 18 endpoint HYRE + 17 partner services di 13 families, "cheapest call $0.001" (bentrok sama manifest, section 6). Partner: Nansen perp raw (api.nansen.ai), Xona AI video (api.xona-agent.com), travel (stabletravel.dev, orbonomy), web/maps/people (stableenrich.dev).
- Rail: Solana (x402, MPP), Base (PayAI), BNB Chain (b402: USD1, USDT, USDC), Robinhood Chain (r402, USDG gasless).
- Router: kalau Homura gak bisa layani, HYRE beli completion dari UsePod lewat x402, di-quote, di-cap, settle USDC di Solana dari wallet caller. Node Homura juga listed di UsePod.
- Identity: .ME passport dan entri registry ERC-8004. FAQ: tiap tool itu plain paid HTTP; MCP server buat Claude Desktop dan Cursor; bazaar_search buat nemu endpoint x402 baru.
- Download: "61,514" (lihat section 6).

**mpp.hyreagent.fun**
- Halaman: 28 endpoint (Trenches, Traders, LPs, DeFi, deBridge, Nansen, Ask); rail Solana x402 (PayAI, sponsored gas), Base x402 (PayAI), SKALE x402 (PayAI, zero gas), Tempo MPP (Solana fee sponsorship).
- /.well-known/x402: 160 entri, 32 endpoint per chain di Solana, Base (/base/ PayAI dan /cdp/ Coinbase CDP "auto-lists on agentic.market"), SKALE, BSC (/bsc/ b402, USD1). Termasuk /rwa/stock-tokens $0.02, /rwa/token-premium $0.05, /rwa/lending-yield $0.02, /rwa/gap-risk $0.04, /trenches/bags/new-tokens $0.08, /lp/position-rebalance $0.10.
- /openapi.json v2.1.0: info bilang 24 endpoint; 32 path unik; ME agent register dan per-agent proxy (bayar ke Asset Signer PDA owner).
- /.well-known/agent-card.json: tipe ERC-8004 registration-v1, 22 endpoint, A2A 0.3.0 dengan 10 skill, agentWallet di SKALE, registrasi agentId 434 dan 433 (SKALE) dan 44453 (Base), routing solana/base/skale/bsc.

**me.hyreagent.fun**
- "Create agents. Sell skills via x402. Launch tokens via ClawPump." Counter agents minted, paid calls, inference used kosong waktu di-fetch; "13 LLM families via HYRE gateway".

**Hugging Face hyrelabs (API, 13 Des 2026)**
- Homura-30B-GGUF: 342.881 all-time, 61.250 30 hari, 34 likes.
- Homura-Qwen3.8-27B-Uncensored: 467 all-time, 247 30 hari, 2 likes; card nyebut x402 Solana dan Base, pay.sh, x402/B402 Bazaar.
- Homura-30B-MLX-4bit: 111 all-time, 17 30 hari.

Raw data plan ini: /workspace/hyre_content_plan/raw_2026-12-13/
