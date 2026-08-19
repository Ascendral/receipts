# Receipts Short #1 — "The Buy Low Sell High Bot" — PRODUCTION PACKAGE

Source of truth: `crypto-bot/backtest.py` + `crypto-bot/README.md`, run 2026-08-18.
Every number below is measured. Perplexity assembles; it does NOT generate facts.

---

## LOCKED FACTS (verbatim — no tool may alter these)

- Test: real Coinbase daily price data, Jan 1 2021 → Aug 18 2026 (2,056 days), BTC and ETH, $10,000 starting capital, trading fees included (0.10% per trade — the cheapest realistic tier; results were also confirmed at 0.25% and 0.60%).
- **Buy and hold (do nothing):** BTC $10,000 → $21,969 (+120%). ETH $10,000 → $26,195 (+162%).
- **The classic "buy low sell high" bot (RSI indicator: buy when "oversold," sell when "overbought" — the exact strategy sold in courses and bot marketplaces):** BTC $10,000 → $7,183 (−28%). ETH $10,000 → $6,986 (−30%).
- **Buy every 10% dip, sell at +10% profit:** BTC +117%, ETH +48% — loses to doing nothing on both.
- **Buy every 20% dip, sell at +20%:** BTC +149%, ETH +131% — beat holding on ONE coin out of two. Coin-flip, not an edge. Its "100% win rate" is fake-by-design: it never sells at a loss, it just holds losing bags (worst drop: −72.8%).
- **Trend following (moving-average crossover):** BTC +66%, ETH −11% — loses to doing nothing on both.
- Fees are NOT the reason these lose. Same losing order at every fee level tested.
- Even the winner is brutal: holding meant sitting through a 77–79% crash at some point.

## FORBIDDEN
- No numbers other than the locked facts. No "up to," no rounding beyond what's written.
- No price predictions, no "what to buy," no financial advice, no affiliate anything.
- No claim that we tested "all bots" — we tested these named strategies, period.

---

## VIDEO SPEC (YouTube Short, vertical 9:16, 55–60 s)

**Title (pick one):**
1. Expose the "Buy Low Sell High" Bot Lie #Shorts
2. I Tested the Crypto Bot Every Guru Sells #Shorts
3. This "Winning" Bot Lost 30% — I Have the Receipts #Shorts

**Script (voiceover — fast, high-energy, amused-not-angry; ~150 words):**

> [0:00] I built the trading bot every crypto guru sells — and ran it on five
> years of real Bitcoin data. It lost a THIRD of the money.
> [0:06] Here's the test. Ten thousand dollars. Real Coinbase prices,
> 2021 to now. Fees included. Four strategies, one boring baseline.
> [0:14] The baseline: buy once and do absolutely nothing.
> Bitcoin: ten grand becomes twenty-two. Ethereum: twenty-six. Just… sitting there.
> [0:22] Now the famous one — "buy low, sell high." Buy oversold, sell
> overbought. The strategy in every course, every bot marketplace.
> [0:30] Bitcoin: ten grand shrinks to seventy-one hundred. Ethereum: seventy
> hundred. Minus thirty percent — while doing NOTHING made plus one-twenty.
> [0:38] Dip buying? Lost to doing nothing. Trend following? Lost to doing
> nothing. One version squeaked past on one coin — a coin flip, not an edge.
> And its "100% win rate"? It just never admits a loss. It holds the bag.
> [0:50] So when someone sells you a bot: ask for the receipts.
> I publish mine — code, data, every number. Link in the description.
> Follow for the next claim we test.

**On-screen text beats (sync to VO):**
- 0:00 — "I tested the bot the gurus sell" → "IT LOST 30%"
- 0:14 — "$10,000 + DO NOTHING → $21,969 (BTC)"
- 0:30 — "$10,000 + 'BUY LOW SELL HIGH' → $7,183"
- 0:38 — "'100% win rate' = never admits a loss"
- 0:50 — "RECEIPTS: code + data public"

**Visual direction:** dark background, gold accent (#f4a93d — Ascendral gold),
big animated numbers/bar comparisons, NOT stock-footage crypto b-roll. The
star of the video is the two bars: $21,969 vs $7,183.

**Description:**
Tested on 5 years of real Coinbase data (2021–2026), $10,000 start, fees
included. "Buy low sell high" (RSI mean reversion) lost 28–30% while buy-and-
hold made 120–162%. Code and data: [REPO LINK]. Not financial advice — it's a
measurement. Receipts: we independently test the claims vendors make.
#crypto #tradingbot #bitcoin #backtest #receipts

**Pinned comment:** "Every number in this video comes from a backtest you can
run yourself in one command. Repo: [REPO LINK]. Tell me which claim to test next."

---

## CHANNEL REBRAND (do once)

- **Name:** Receipts
- **Handle:** keep @AlexPinkevich (or @GetTheReceipts if free)
- **Description:** "Vendors claim. We measure. Independent tests of the
  numbers behind trading bots, AI products, and 'guaranteed' strategies —
  real data, public code, every receipt published. New test every week."
- **Banner text:** "CLAIM vs. MEASURED — we test it so you don't pay to."
- **Banner style:** black, gold #f4a93d, A24-minimal (existing Ascendral brand).

---

## PERPLEXITY MASTER PROMPT (paste everything between the lines)

------------------------------------------------------------------
You are producing a 55-second vertical YouTube Short from a FINISHED script
and LOCKED facts. Your job is production polish only.

STRICT RULES:
- Use the script below verbatim or with minimal flow edits. You may NOT
  change, add, round, or "improve" any number, date, percentage, or claim.
- If any sentence needs a fact not listed, CUT the sentence. Never invent.
- No financial advice, no price predictions, no "buy" recommendations.

DELIVERABLES:
1. Final VO script with per-second timing (55–60 s total, hook in first 2 s).
2. Shot list: one line per beat — on-screen text, animation (animated bar
   charts comparing the dollar figures), transitions. Style: black background,
   gold #f4a93d accents, bold numbers. No stock crypto footage, no Lambos.
3. YouTube title, description, tags (use the provided ones; you may reorder).
4. Thumbnail-frame concept: two bars, "$21,969 DID NOTHING" vs "$7,183 THE BOT",
   title text "THE RECEIPTS."

[PASTE THE "LOCKED FACTS" SECTION HERE]
[PASTE THE "SCRIPT" SECTION HERE]
------------------------------------------------------------------
