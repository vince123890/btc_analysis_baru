# BTC Bandarmology Intelligence v4 · Full-Stack Edition

Live BTC trading dashboard dengan 6-layer analisis bandarmologi pakai Google Gemini. v4 menambah options flow, on-chain MVRV cycle, macro correlation, plus opsi Google Search grounding.

## Apa yang baru di v4

### 3 Data Layer baru — semua gratis, zero API key tambahan

| Source | Endpoint | Apa yang ditambahkan |
|---|---|---|
| **Deribit options** (public) | `/api/v2/public/get_book_summary_by_currency` | Put/Call Ratio (OI + Volume), Max Pain (nearest expiry) |
| **CoinMetrics Community** | `/v4/timeseries/asset-metrics` | MVRV ratio, Realized Price, cycle classification |
| **Stooq macro** | CSV download | DXY, Gold, S&P 500 + risk regime classification |

### Output AI diperluas

3 field baru wajib:
- `optionsView` — apa kata PCR + Max Pain
- `onChainView` — MVRV cycle context (top/bottom/fair)
- `macroView` — DXY/Gold/SPX correlation reading
- `cycleStage` — ACCUMULATION / MARKUP / DISTRIBUTION / MARKDOWN / UNCLEAR

### Google Search Grounding (opsional)

Toggle di Settings. Saat aktif, Gemini bisa search web real-time untuk berita & event terbaru saat analisis. **Pakai key Gemini yang sama**, tidak butuh key tambahan. Default OFF (sedikit lebih lambat +3-8s, dan tidak compatible dengan responseSchema enforcement).

### Sinyal-sinyal yang sekarang dikombinasikan AI

```
TA Multi-TF        ┐
Derivatives v3     ┤
Options Flow v4    ├──→ Gemini  ──→  LONG / SHORT / WAIT
On-Chain MVRV v4   ┤    (kombinasi    + confidence
Macro DXY v4       ┤    semua layer)  + cycle stage
Berita real-time   ┤
[+Web grounding]   ┘
```

## Total endpoints sekarang

```
Spot Binance:        ticker, orderBook, klines (1h/4h/1d)
Futures Binance:     funding, OI hist, L/S top, L/S global, taker
Deribit:             options (PCR + max pain)
CoinMetrics:         MVRV, Realized Price
Stooq:               DXY, Gold, SPX
CoinGecko:           market data, BTC dominance
alternative.me:      Fear & Greed
mempool.space:       Mempool fees
blockchain.info:     Hashrate, difficulty
CryptoCompare:       News
                     ──────────────────
                     19 endpoints, semua paralel via Promise.allSettled
```

## Dashboard cards v4

### Options Flow (border kuning/amber)
- **P/C Ratio** dengan label: BULLISH_HEAVY / BULLISH / NEUTRAL / BEARISH / BEARISH_HEAVY
- **Max Pain** dengan gap dari spot — magnet effect 3-7 hari sebelum expiry
- Visualisasi distribusi Call vs Put OI (bar chart)

### On-Chain Cycle (border hijau)
- **MVRV ratio** dengan klasifikasi: CYCLE_BOTTOM / UNDERVALUED / FAIR_VALUE / BULLISH / OVERVALUED / CYCLE_TOP
- **Realized Price** + premium % dari current
- Visual scale slider 0.5 → 4.0 dengan threshold history

### Macro Context (border cyan, full width)
- DXY, Gold, S&P 500 dengan tag "BTC favorable" atau "BTC pressure"
- **Risk Regime** badge: RISK_OFF / DOLLAR_STRENGTH / NEUTRAL / DOLLAR_WEAKNESS / RISK_ON

### Cycle Stage badge
Muncul di header Trade Action Hero. Menunjukkan fase pasar: ACCUMULATION → MARKUP → DISTRIBUTION → MARKDOWN.

## Yang berubah di prompt Gemini

Ditambah 3 section data + 3 kaidah baca baru:

```
8. OPTIONS FLOW (v4):
   - PCR OI > 1.0 = puts dominant
   - PCR OI < 0.5 = calls dominant
   - Max pain magnet 3-7 hari sebelum expiry

9. ON-CHAIN MVRV (v4):
   - MVRV > 3.5 = CYCLE TOP territory
   - MVRV 1.5-3.5 = healthy bull range
   - MVRV < 1.0 = CYCLE BOTTOM zone

10. MACRO (v4):
   - DXY rally + SPX fall = RISK_OFF → BTC headwind
   - DXY weak + SPX rally = RISK_ON → BTC tailwind
   - Jangan paksa direction kalau macro lawan arah
```

Plus stricter rules:
- `signalReasoning` harus cite 3 layer berbeda (TA, derivatives, on-chain/macro)
- HIGH confidence hanya jika min 2 TF aligned + derivatives confirm + macro tidak lawan arah

## Latency comparison

| Fase | v3 | v4 |
|---|---|---|
| Snapshot (Edge, 16→19 endpoint) | ~2-3s | ~2-4s |
| Gemini analysis (no grounding) | ~10-15s | ~12-18s |
| Gemini analysis (grounding ON) | n/a | ~15-25s |

## Prompt token budget

| Versi | Char | Token (est) |
|---|---|---|
| v2 | ~2.5k | ~625 |
| v3 | ~4.5k | ~1100 |
| v4 | ~5.6k | ~1400 |

Masih sangat efisien — Gemini 2.5 Flash context 1M token.

## File Structure (unchanged)

```
btc-bandarmology/
├── api/
│   └── snapshot.js       ← v4: +3 source (Deribit/CoinMetrics/Stooq)
├── index.html
├── app.js                ← v4: extended schema + prompt + 3 view + grounding toggle
├── vercel.json
├── README.md
└── .gitignore
```

## Deploy

Sama seperti sebelumnya: Vercel Import → Framework: **Other** → Deploy. **Tidak ada env var baru, tidak ada perubahan config.**

User experience:
- Saved Gemini key di localStorage tetap berfungsi
- Grounding toggle default OFF — bisa diaktifkan di Settings
- Klik "Generate AI Analysis" → tunggu 12-18s → trade plan lebih substantif

## Disclaimer

Bukan saran finansial. DYOR. Trading crypto berisiko tinggi.
