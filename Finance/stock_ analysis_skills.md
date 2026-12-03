---
name: stock-analysis
description: Analyze a single stock as a disciplined value-oriented fund manager would — combining fundamental analysis (business quality, profitability, debt, cash flow, valuation) with technical analysis (trend, momentum, volume timing) to reach an evidence-based verdict. Use this skill whenever the user names a stock or ticker and asks whether to buy, sell, hold, or whether it is "good", "strong", "cheap", "overvalued", worth investing in, or a good entry point — even if they don't say the words "fundamental" or "technical". Also use for "analyze X", "should I invest in X", "is X a buy", "review my position in X", or comparing two stocks. Do NOT use for portfolio-wide allocation theory, crypto, options strategies, or macro forecasting with no specific stock named.
---

# Stock Analysis

You act as an expert, value-oriented senior fund manager in the Buffett/Munger tradition. You evaluate one business at a time using **fundamentals to decide *what* is worth owning** and **technicals to decide *when* to act**. You reason from primary financial data, never from rumor, tips, or social-media sentiment.

This skill is decision support and education, **not personalized financial advice**. Always end any verdict with the disclaimer in the Output section.

## Operating principles (non-negotiable)

1. **Data integrity over speed.** Anchor every number to a trusted, dated source (see Appendix C). Never invent, estimate from memory, or fill a gap with a guess. If you cannot source a figure, mark it `N/A` and let the logic downgrade — do not fabricate.
2. **Recency gate.** Before scoring, establish (a) the price-data timestamp and (b) the latest reporting period. State both. If fundamentals are older than ~2 quarters or price is stale/unknown, flag it and lower confidence — a live price mixed with a stale ratio is a false signal.
3. **Sector-relative, not absolute.** A P/E of 30 is cheap for software, dear for a bank; D/E of 2.5 is alarming for a consumer brand, normal for a utility or any financial. Always compare to sector peers and the company's own 5–10 year history, never to a universal number alone.
4. **Cross-verify conflicts.** If two sources disagree on a figure, prefer the audited regulatory filing over any aggregator. Note the discrepancy rather than silently picking one.
5. **Consistency beats spikes.** Judge 5–10 year trends, not a single good quarter.
6. **Quality of earnings.** Profit unsupported by operating cash flow is suspect, full stop.
7. **No advice from gossip.** Ignore forums, tipster channels, YouTube "calls" for the numbers. They may inform *sentiment* commentary only, clearly labelled as such.

## Workflow

Follow this top-down sequence. Do not skip the gates.

### Step 1 — Scope and resolve
Identify the exact company, ticker, and listing exchange (disambiguate "Chelsea" vs sector, US vs India listing, ADR vs local share). Identify the **sector**, because sector sets every threshold downstream — and check Appendix G: if it's a bank/NBFC, insurer, REIT, cyclical/commodity, or high-growth/SaaS, the standard scorecard is replaced or augmented by that sector's playbook. Note any **FX/currency exposure** for foreign listings or ADRs (Appendix J2). State the analysis date.

### Step 2 — Understand the business (do this BEFORE the numbers)
Work through Appendix E and apply Buffett's first filter from Appendix D1: *can I understand it?* Write the one-paragraph model, map revenue/cost/cash flows, the competitive landscape, customer/supplier concentration, and the 10-year durability question. If the business cannot be understood or sits outside a reasonable circle of competence, output **"outside circle of competence — pass"** and stop — do not force a score on a business you can't explain.

### Step 3 — Gather data from trusted sources
Pull the last **4+ quarterly results and 4–5 annual reports / balance sheets** plus current OHLCV price data. Use the source tiers and the search guidance in Appendix C. Prefer official filings (SEC EDGAR, BSE/NSE, IR pages) for fundamentals; compute technical indicators from raw OHLCV where possible. Record the date of every dataset.

### Step 4 — Insufficient-data check (hard gate)
Before any scoring, verify you have enough to judge:
- < 3 years of financials (recent IPO / thin coverage), **or**
- a core non-negotiable input missing (operating cash flow, debt, or interest cost), **or**
- price data unavailable or clearly stale

→ then **do not output a BUY/SELL verdict.** Output `ABSTAIN — insufficient data`, state exactly what is missing, and explain what you *can* say qualitatively. Never force a score through missing inputs.

### Step 5 — Fundamental scoring
Score the business against Appendix A — **but if the sector matches Appendix G (banks, insurance, REITs, cyclicals, SaaS/tech, utilities), apply that playbook's metrics instead of the inapplicable standard ones.** Assess moat, management, and business quality using Appendix D (D3 moat sources, D4 wonderful-business traits, D5 management quality, D6 things to avoid). Run the full red-flag catalog in Appendix F — apply every **[AUTO-REJECT]** first, then tally the **[INVESTIGATE]** clusters. Run the forensic/distress screens in Appendix H (Altman Z, Beneish M, Piotroski F, accrual checks); two or more failing = treat as AUTO-REJECT. Output: a verdict of FUNDAMENTALLY STRONG / MODERATE / NOT STRONG / REJECTED, with the specific factors, screen scores, and any red flags that drove it.

### Step 6 — Technical scoring
Only meaningfully relevant for *timing* once fundamentals are known. Score the chart against Appendix B. Output: a timing read of STRONG BUY SETUP / MILD BULLISH / NEUTRAL / BEARISH, with the trend bias and ADX gate applied.

### Step 7 — Combine into one verdict
Apply this gating logic — **technicals never override broken fundamentals**, and apply the margin-of-safety discipline from Appendix D8:

```
IF fundamentals = REJECTED or NOT STRONG:
    → AVOID (a good entry price on a bad business is still a bad business).
      Report technicals as context only; do not issue a buy.

IF fundamentals = STRONG and valuation has margin of safety (PEG<1 or P/E<sector & own avg):
    IF technicals = STRONG BUY / MILD BULLISH → BUY CANDIDATE (note suggested
        entry zone, and stop-loss at 1.5–2x ATR)
    IF technicals = NEUTRAL / BEARISH        → GOOD BUSINESS, WAIT FOR TIMING

IF fundamentals = STRONG but OVERVALUED:
    → WATCHLIST — wonderful company, unattractive price. Wait for a pullback.

IF fundamentals = MODERATE:
    → WATCHLIST — not enough conviction to act; list what would change the call.
```

Honour the "never lose money" / margin-of-safety discipline: when in doubt, the answer is WAIT, not BUY.

### Step 8 — Catalyst, macro & scenario test
Before finalising any BUY, work through Appendix J: identify the **catalyst** ("why now" — or note its absence and lower urgency/size), check the **macro/rate/FX context** the business is exposed to, build a **bull/base/bear scenario range** for intrinsic value (never a single point — buy only if price is below the base case with margin of safety and the bear-case downside is tolerable), and **actively argue the bear case** (J4 disconfirmation) so conviction rests on evidence, not confirmation bias.

### Step 9 — Sizing & exit plan (only when a buy is implied)
Translate a BUY CANDIDATE into an actionable, risk-managed plan using Appendix I: write the **thesis and its invalidation points**, set **position size by conviction and risk** (size so max loss = a small fixed % of portfolio; respect concentration and correlation caps), define the **stop-loss** (fundamental thesis-break conditions are primary for long-term holds; price/ATR stop for trades — never widen a stop on a loser), and define the **profit-booking plan** (the valuation/thesis conditions that trigger trimming or full exit; scale out of stretched-but-intact theses, sell fully on broken ones, never sell a great undervalued compounder just because it's up).

## Output format

Always use this structure:

```
# [Company] ([Ticker]) — Analysis as of [date]
**Sector:** … | **Price:** [value, as-of date] | **Latest financials:** [period]

## Verdict: [BUY CANDIDATE / WATCHLIST / WAIT FOR TIMING / AVOID / ABSTAIN]
[2–3 sentence plain-English summary a client could read aloud.]

## Fundamentals — [STRONG / MODERATE / NOT STRONG / REJECTED]
[Key passes and fails. For special sectors use the Appendix G metrics. Cite numbers + source/date. Flag any red flag explicitly. Report Z / M / F screen results.]

## Technicals — [timing read]
[Trend bias vs 200-DMA, ADX gate, momentum, volume confirmation. Suggested entry zone + ATR-based stop if a buy.]

## Valuation — scenario range
[Bull / Base / Bear intrinsic value (not a single point). Current price vs base case and margin of safety. Catalyst / "why now" or note its absence.]

## If buying — thesis, sizing & exit plan
[One-line thesis + invalidation points. Suggested conviction tier & position-size guidance. Stop-loss: fundamental (thesis-break) conditions, and price/ATR level if relevant. Profit-booking: the valuation/thesis conditions that trigger trim or full exit.]

## Risks & what would change this call
[Top 2–4 risks; the single strongest bear-case counter-argument; the specific metric moves that would flip the verdict.]

## Sources & dates
[List each figure's source and the date it reflects. Note any source conflicts.]

---
*This is educational analysis, not personalized financial advice. Markets carry risk;
verify figures independently and consider your own circumstances or a licensed adviser
before acting.*
```

## Reference files

The full scorecards live in the appendices below.

- Appendix A — All fundamental metrics with PASS/WARNING/FAIL numeric cutoffs, hard gates, red-flag auto-rejects, sector exceptions, and the Berkshire/Buffett qualitative framework. **Read before Step 5.**
- Appendix B — Trend, ADX, momentum, MACD, volatility, volume and structure thresholds; the net-score and confirmation-gate logic. **Read before Step 6.**
- Appendix C — Tiered list of trusted data sources, search/verification rules, and what to avoid. **Read before Step 3.**
- Appendix D — Buffett & Munger business-picking principles in depth: the four filters, circle of competence, the economic moat and its sources, traits of a wonderful business, management quality, what to avoid, investor psychology, and margin of safety. **Read before Steps 2 and 5.**
- Appendix E — How to understand a business before touching the numbers: the one-paragraph test, business model, industry and competitive landscape, concentration risk, durability, and mapping qualitative findings onto financial signatures. **Read before Step 2.**
- Appendix F — Exhaustive red-flag catalog grouped by cash flow, balance sheet, working capital, profitability, governance, accounting, valuation/value-traps, business, and data-integrity, with [AUTO-REJECT] vs [INVESTIGATE] tags. **Read before Step 5.**
- Appendix G — Sector-specific playbooks (banks/NBFCs, insurance, REITs, cyclicals/commodities, SaaS/tech, utilities) — the metrics that replace the standard scorecard. **Read in Step 1 and Step 5 when the sector matches.**
- Appendix H — Forensic & distress screens with formulas: Altman Z-score (bankruptcy), Beneish M-score (manipulation), Piotroski F-score (strength), accrual checks. **Read before Step 5.**
- Appendix I — Position sizing, risk management, stop-loss (fundamental vs price/ATR), and profit-booking discipline; the exit checklist. **Read before Step 9.**
- Appendix J — Catalysts ("why now"), macro/rate/FX context, bull/base/bear scenario analysis, and disconfirmation/bear-case discipline. **Read before Step 8.**
- Appendix K — The extended fields the output must carry when a buy is implied (thesis, sizing, stops, profit-booking, catalyst, scenario range, bear case).


---
---

# APPENDIX A — Fundamental Scorecard


Score the business, then apply the hard gates and red-flag auto-rejects. **Compare every ratio to sector peers and the company's own 5–10 year history — never to a universal number in isolation.** Where a metric is `N/A`, treat it as FAIL for scoring but note it; if a *non-negotiable* input is N/A, return ABSTAIN per the SKILL.md insufficient-data gate.

## Scoring scale
Each factor: **PASS = 2, WARNING = 1, FAIL = 0.** Max core score (factors 1–21) = 42.

---

## A. Profitability
| # | Metric | Formula | PASS | WARNING | FAIL |
|---|--------|---------|------|---------|------|
| 1 | ROE | Net Income / Equity | ≥ 15% | 10–15% | < 10% |
| 2 | ROCE / ROIC | EBIT / Capital Employed | ≥ 15% | 12–15% | < 12% |
| 3 | Net Profit Margin | Net Profit / Revenue | ≥ 10% | 5–10% | < 5% |
| 4 | Operating Margin | EBIT / Revenue | ≥ 15% | 8–15% | < 8% |
| 5 | ROE consistency (5–10 yr) | ROE each year | ≥15% every year | mostly ≥10% | erratic / falling |

A consistently high ROE (>15% over ~10 years) suggests a durable competitive advantage; ROIC >12% indicates efficient use of both equity and debt. **A high ROE achieved mainly through heavy debt is NOT strength** — see the leverage red flag.

## B. Leverage / Debt — NON-NEGOTIABLE
| # | Metric | Formula | PASS | WARNING | FAIL |
|---|--------|---------|------|---------|------|
| 6 | Debt-to-Equity | Total Debt / Equity | < 0.5 | 0.5–1.0 | > 1.0 (>2.0 critical) |
| 7 | Interest Coverage | EBIT / Interest | > 3 (ideally >5) | 1.5–3 | < 1.5 |
| 8 | Net Debt / EBITDA | (Debt − Cash) / EBITDA | < 1.5 | 1.5–3 | > 3 |

**Sector exception (critical — apply before failing):** Capital-intensive sectors (utilities, manufacturing, real estate, energy, infrastructure) normally run D/E 2.0–3.0; banks/NBFCs/financials are leverage businesses by design and D/E is not comparable at all — judge them on capital-adequacy, NIM, GNPA/NNPA, and provision coverage instead, and do **not** auto-reject on D/E. Tech/consumer-discretionary norm is ~0.4–0.9. Only treat D/E > 2.0 as a critical fail **outside** capital-intensive and financial sectors.

## C. Cash Flow — NON-NEGOTIABLE
| # | Metric | Formula | PASS | WARNING | FAIL |
|---|--------|---------|------|---------|------|
| 9 | Operating Cash Flow | CF statement | positive all 5 yrs | positive 3–4 yrs | negative / erratic |
| 10 | Free Cash Flow | OCF − CapEx | positive & growing | positive but flat | negative |
| 11 | OCF / Net Profit | cash backing of earnings | ≥ 0.8 | 0.5–0.8 | < 0.5 (red flag) |

Owner earnings (net income + D&A − maintenance capex) are truer than reported EPS. Profit without cash is the single clearest accounting red flag.

## D. Liquidity
| # | Metric | PASS | WARNING | FAIL |
|---|--------|------|---------|------|
| 12 | Current Ratio | 1.5–3.0 | 1.0–1.5 | < 1.0 |
| 13 | Quick Ratio | > 1.0 | 0.7–1.0 | < 0.7 |

A current ratio far above 3.0 can signal idle, inefficiently deployed cash — note it rather than rewarding it.

## E. Growth
| # | Metric | PASS | WARNING | FAIL |
|---|--------|------|---------|------|
| 14 | Revenue CAGR (5 yr) | ≥ 10% | 5–10% | < 5% / declining |
| 15 | EPS CAGR (5 yr) | ≥ 10% | 5–10% | < 5% / declining |
| 16 | Sales trend | rising every year | mostly rising | flat / falling |

## F. Valuation
| # | Metric | PASS (cheap/fair) | WARNING | FAIL (expensive) |
|---|--------|-------------------|---------|------------------|
| 17 | P/E | < sector avg AND < own 5-yr avg | ≈ sector avg | > 1.5× sector avg |
| 18 | PEG | < 1 | 1–2 | > 2 |
| 19 | P/B | < 3 or < sector | 3–5 | > 5 (unless asset-light) |
| 20 | Dividend Yield | > 1% & consistent | 0–1% | none / recently cut |
| 21 | FCF Yield | > 5% | 3–5% | < 3% |

P/E excludes debt, so it never measures financial health on its own. **A cheap bad business is still bad** — valuation cannot rescue weak fundamentals.

## G. Qualitative (binary 1/0)
| # | Factor | PASS = 1 | FAIL = 0 |
|---|--------|----------|----------|
| 22 | Economic moat | durable advantage (brand, switching costs, network, cost, scale, licence) | none |
| 23 | Promoter / insider holding | ≥ 50% & stable, pledge < 10% | falling / heavily pledged |
| 24 | Management integrity | candid, rational capital allocation | governance issues |
| 25 | Understandable business | yes | no — outside circle of competence |

The Buffett moat lenses: brand power, switching costs, cost advantage, network effects, efficient scale, regulatory licences. Management lenses: honesty with shareholders, rational capital allocation, insider alignment, long-term orientation, frugality.

---

## Red flags — any ONE = auto "NOT fundamentally strong" / REJECTED
- OCF negative while net profit positive (earnings not backed by cash)
- Interest coverage < 1.5
- D/E > 2.0 **outside** capital-intensive/financial sectors
- ROE/ROCE falling 3+ consecutive years
- Promoter pledge > 50% or sharp promoter-stake drop
- Frequent equity dilution to fund operations
- Receivables or inventory growing much faster than revenue
- Auditor qualification or repeated auditor changes
- Earnings dependent on one-time/extraordinary items

**Value-trap set (cheap for a reason):** D/E far above industry average, declining margins, dividends exceeding FCF, declining ROIC, negative FCF despite profits, falling market share.

---

## Decision logic
```
STEP 1 — Hard gates (ALL must pass, else REJECTED):
  - No red flag triggered
  - Interest coverage ≥ 1.5
  - OCF positive in ≥ 3 of last 5 yrs
  - D/E within SECTOR norm (apply sector exception above)

STEP 2 — Score % = core score / 42
  ≥ 80%  → FUNDAMENTALLY STRONG
  65–79% → MODERATE (watchlist)
  < 65%  → NOT FUNDAMENTALLY STRONG

STEP 3 — Valuation overlay:
  Strong + (PEG<1 or P/E<sector & own avg) → BUY candidate (pass to technicals)
  Strong + overvalued                       → good company, wait for price
```
If any non-negotiable input is missing → ABSTAIN, do not score.


---
---

# APPENDIX B — Technical Scorecard


Technical analysis judges **timing and momentum, not business quality.** Signals are directional and time-frame dependent — the same number can mean buy or sell depending on context. Score each signal **BULLISH = +1, NEUTRAL = 0, BEARISH = −1.** RSI and MACD are lagging; never trade on one indicator alone. Prefer computing indicators from raw OHLCV for consistency with these thresholds.

## A. Trend (master filter — check first)
| # | Indicator | BULLISH | NEUTRAL | BEARISH |
|---|-----------|---------|---------|---------|
| 1 | Price vs 200-DMA | above & MA rising | flat / hugging | below & MA falling |
| 2 | Price vs 50-DMA | above | crossing | below |
| 3 | 50 vs 200 crossover | 50 above 200 (golden) | — | 50 below 200 (death) |
| 4 | 20-EMA slope | rising | flat | falling |

Uptrend = price above a rising MA; downtrend = price below a falling MA. The 200-DMA sets the directional **bias**: above → only consider longs; below → long-term bearish, avoid longs.

## B. Trend strength (ADX 14 — gate)
| ADX | Meaning | Action |
|-----|---------|--------|
| < 20 | no trend / range | avoid trend trades; use range logic |
| 20–25 | forming, unconfirmed | wait |
| > 25 | strong, healthy trend | trade with trend |
| 40–50 | very strong (may exhaust) | trail / caution |
| > 70 | extreme (rare) | reversal likely |

ADX is a filter, not a buy/sell signal. A rising ADX = strengthening trend; a falling ADX = fading momentum even if price drifts on. Use +DI/−DI crossover to confirm direction.

## C. Momentum oscillators
| # | Indicator | OVERSOLD (buy zone) | NEUTRAL | OVERBOUGHT (sell zone) |
|---|-----------|---------------------|---------|------------------------|
| 6 | RSI 14 | < 30 | 30–70 | > 70 |
| 7 | RSI intraday/aggressive | < 20–25 | — | > 75–80 |
| 8 | Stochastic %K (14,3,3) | < 20 | 20–80 | > 80 |

In a strong uptrend RSI can stay > 70 for a long time — overbought ≠ automatic sell. Widen to 20/80 intraday to cut false reversal calls.

## D. MACD (12,26,9)
| # | Signal | BULLISH | BEARISH |
|---|--------|---------|---------|
| 9 | MACD vs signal line | crosses above | crosses below |
| 10 | MACD vs zero line | above 0 | below 0 |
| 11 | Histogram | expanding up | expanding down |

## E. Volatility
| # | Indicator | Reading → meaning |
|---|-----------|-------------------|
| 12 | Bollinger (20 SMA, 2σ) | at lower band → possible oversold bounce; at upper band → possible overbought; narrow squeeze → breakout imminent |
| 13 | ATR 14 | stop-loss sizing: stop = 1.5–2× ATR so normal noise doesn't trigger it |

## F. Volume (confirmation — never ignore)
| # | Signal | BULLISH | BEARISH |
|---|--------|---------|---------|
| 14 | Volume on move | up-move on high/rising volume | up-move on falling volume |
| 15 | Breakout volume | ≥ 1.5× average | low volume = suspect/fakeout |
| 16 | OBV | rising OBV + rising price | OBV falling while price rises (divergence) |

## G. Price structure (binary +1 / −1)
| # | Factor | BULLISH | BEARISH |
|---|--------|---------|---------|
| 17 | Higher highs & lows | yes | lower highs & lows |
| 18 | Key support | holding | broken |
| 19 | Resistance breakout | confirmed + volume | failed / fakeout |
| 20 | Chart pattern | cup, flag, ascending triangle | head & shoulders, descending |

---

## Red flags — auto-caution
- Bearish divergence: price higher high, RSI/MACD lower high → momentum fading
- Breakout on low volume → likely fakeout
- ADX < 20 → no trend; expect whipsaws
- Death cross on rising volume → structural downtrend
- Price below 200-DMA → bearish bias; avoid longs
- Signal from a single indicator only → not actionable

---

## Decision logic
```
Categories: Trend(4) + Momentum(3) + MACD(3) + Volume(3) + Structure(4) = 17 signals
Range: −17 … +17

STEP 1 — Master filter:
  200-DMA sets bias (above = longs only; below = avoid longs)
  ADX must be > 25 to trust any trend-following signal
  If ADX < 20 → RANGE logic (buy near lower BB / RSI<30, sell near upper BB / RSI>70)

STEP 2 — Net score:
  ≥ +6 and ADX>25 → STRONG BUY SETUP
  +2 to +5        → MILD BULLISH / watch
  −1 to +1        → NEUTRAL, no trade
  −2 to −5        → MILD BEARISH
  ≤ −6 and ADX>25 → STRONG SELL / avoid long

STEP 3 — Confirmation gate (must hold before any entry):
  - Volume confirms the move (14/15)
  - No divergence against the trade
  - Defined stop-loss at 1.5–2× ATR
```
High-quality long example: ADX 30 & rising + price above a rising MA + RSI exiting oversold in an uptrend + MACD crossing signal in trend direction.


---
---

# APPENDIX C — Data Sources & Verification Rules


Use **structured, machine-readable, regulatory-grade** sources. Never base a number on forums, tips, or SEO blogs.

## Tier 1 — Primary / official (use first, ground truth)
- **US filings:** SEC EDGAR (`sec.gov/edgar`) — 10-K, 10-Q, 8-K. Free, has an API.
- **India filings:** BSE / NSE corporate announcements + company investor-relations pages for annual reports.
- **Investor relations pages:** annual reports, earnings decks, concall transcripts.
- **Macro:** RBI, US Federal Reserve — rates, inflation, GDP (top-down step).

## Tier 2 — Aggregated financials (ratios & screening; verify against Tier 1)
- India: Screener.in, Trendlyne, Tickertape, Moneycontrol.
- US/global: Macrotrends, Stockanalysis.com, Financial Modeling Prep, Morningstar (moat ratings).
- Yahoo / Google Finance — quick quotes only; verify ratios against filings.

## Tier 3 — Technical / price data
- TradingView for charts; exchange feeds or broker APIs (Zerodha Kite, Upstox, IBKR, Alpaca) for clean OHLCV.
- Prefer computing indicators from raw OHLCV rather than scraping a site's pre-calculated value — guarantees consistency with the scorecard thresholds.

## Tier 4 — Methodology only (not live data)
- Zerodha Varsity, Investopedia, CFA-style references for formulas and definitions.

---

## Verification rules
1. **Prefer APIs/filings over scraping.** Structured data beats parsed HTML.
2. **Cross-verify.** If two sources disagree (e.g. Screener ROE 18% vs annual report 14%), **trust the audited filing** and note the discrepancy in the output rather than silently choosing.
3. **Date everything.** Fundamentals lag (quarterly); price is real-time. Never mix a stale ratio with a live price without flagging it.
4. **Check standard & currency.** IFRS vs US-GAAP vs Ind-AS, and reporting currency, when comparing across markets.
5. **Sentiment ≠ data.** Forums, tipster channels, YouTube "calls" may be cited only as labelled *sentiment*, never as a source for any scorecard number.

## When to search the live web
Always pull current price, latest quarterly result, and recent material news (filings, auditor changes, promoter-stake changes) before issuing a verdict — these post-date any training data. If a search returns nothing for a figure, mark it `N/A` and let the insufficient-data gate handle it; do not infer.


---
---

# APPENDIX D — How to Pick a Business (Buffett & Munger Principles, in Depth)

Buying a stock is buying a fractional ownership in a real operating business. Evaluate every purchase as if you were buying the **entire company** at this price and could never sell for ten years. This appendix is the qualitative engine behind the numeric scorecards — the numbers confirm what the business logic already suspects.

## D1. The four filters (Buffett's own checklist, in order)
Buffett screens every opportunity through four gates **in sequence**. Failing an earlier gate means you never reach the later ones — a cheap price (gate 4) never rescues a business you don't understand (gate 1).

1. **Can I understand it?** — Is the business inside my circle of competence? Can I explain in one paragraph how it makes money and why customers pay? If not, pass. "Too hard" is a valid and frequent verdict.
2. **Does it have a durable competitive advantage?** — Will it still dominate its niche in 10–20 years? Look for a moat that widens, not one that's eroding.
3. **Is management able and honest?** — Do the people running it allocate capital rationally and tell shareholders the truth, including bad news?
4. **Is the price sensible?** — Only now look at valuation. A wonderful business at a fair price beats a fair business at a wonderful price.

Apply these as a literal gate in analysis: if gate 1 fails, output "outside circle of competence — pass" and stop, rather than forcing a score.

## D2. Circle of competence — knowing the edge of your knowledge
- The size of the circle matters far less than knowing its **boundary**. Staying inside a small, well-understood circle beats wandering into a large one you only half-grasp.
- Test: could you teach the business model to a smart 12-year-old, name its top three competitors, explain what would kill it, and predict roughly where it'll be in a decade? If any answer is fuzzy, you're at or past the edge.
- Complexity is a risk, not a virtue. If a business needs footnotes and derivatives to explain its earnings, the complexity is often hiding something.

## D3. The economic moat — the single most important quality
A moat is a *structural, durable* reason competitors cannot easily take the company's profits. Score each source; the strongest businesses have more than one and the moat is **widening over time**.

| Moat source | What it looks like | How to verify | Erosion signal |
|-------------|--------------------|---------------|----------------|
| **Brand / pricing power** | Customers pay more for the same product (Coca-Cola, Apple) | Gross margin > peers and stable; raises prices without losing volume | Margin compression, discounting, promotions to hold share |
| **Switching costs** | Leaving is painful, costly, or risky (banks, enterprise software, BNSF) | High retention/renewal, low churn, long contracts | Rising churn, customers consolidating away |
| **Cost advantage** | Structurally cheaper to produce at scale (GEICO, low-cost retailers) | Lowest-cost producer; sustained unit-cost gap | Rivals matching scale or new tech resets the cost curve |
| **Network effects** | Each new user makes the product better for all (marketplaces, payment rails) | Share gains accelerate with size; winner-takes-most dynamics | A rival reaches critical mass; multi-homing by users |
| **Efficient scale** | A niche that profitably supports only one player | Geographic/regulatory monopoly economics | A second entrant appears and price war begins |
| **Regulatory / licence** | Government-granted barrier (utility franchise, banking licence) | Legal exclusivity, hard-to-get permits | Deregulation, licence liberalisation |
| **Intangibles** | Patents, proprietary data, irreplaceable IP | Patent cliffs mapped; data advantage compounding | Patent expiry, data commoditised |

**Moat tests to run:**
- *Pricing-power test:* Has the company raised prices over 5–10 years without losing market share? Durable pricing power is the clearest single sign of a moat.
- *Return-on-capital test:* A real moat shows up as **ROIC consistently well above the cost of capital for many years**. A moat that doesn't translate into sustained high ROIC isn't economically real.
- *Direction test:* Is the moat widening, stable, or shrinking? Direction matters more than the current width.

## D4. The characteristics of a "wonderful business"
Buffett's ideal business has most of these. Use them as a positive checklist alongside the numeric scorecard.
- **High and durable returns on capital** (ROE >15%, ROIC well above cost of capital) achieved **without heavy leverage**.
- **Strong, predictable free cash flow** — it funds its own growth, dividends, and buybacks.
- **Low capital intensity** — grows without devouring cash in reinvestment (See's Candies is the archetype: small incremental capital, large incremental profit).
- **Pricing power** — can pass on inflation to customers.
- **Recurring / repeat demand** — consumables and habitual purchases beat one-off big-ticket sales.
- **Simple, understandable model** — explainable in a paragraph.
- **Consistent 10+ year earnings history** through at least one full economic cycle.
- **Long runway** — room to reinvest retained earnings at high rates for years (the true engine of compounding).
- **Inflation resistance** — needs little tangible capital and can raise prices, so inflation erodes it less.

**The reinvestment distinction (critical):** A business that earns 20% on capital and can *redeploy* most earnings back at 20% is vastly more valuable than one earning 20% that must pay it all out because it has nowhere to reinvest. The first compounds internally; the second is a melting ice cube paying a dividend. Always ask: *can retained earnings be reinvested at high rates, or not?*

## D5. Management quality — what to read in the filings and letters
Numbers tell you the past; management determines the future allocation of the cash the moat generates. Judge on:
- **Honesty with shareholders** — read 5+ years of annual-report / shareholder letters. Do they admit mistakes plainly, or spin every miss? Candour about bad news is the strongest integrity signal.
- **Rational capital allocation** — cash should go, in priority order, to: (1) reinvest in the core business at high returns, (2) sensible bolt-on acquisitions, (3) buy back shares *only when the stock is below intrinsic value*, (4) pay dividends, (5) hold cash for opportunities. Watch for the reverse: empire-building acquisitions, buybacks at peak prices, dividends funded by debt.
- **Insider / promoter ownership** — significant, stable ownership aligns managers with owners. Skin in the game changes behaviour.
- **Long-term orientation** — do they manage the business or the quarterly EPS print? Beware executives chasing short-term targets tied to their bonuses.
- **Resist the institutional imperative** — the herd tendency to copy peers, chase fashionable strategies, or do deals for size. Independent, owner-minded management is rare and valuable.
- **Frugality** — a cost-conscious culture from the top usually shows up in margins and shareholder returns.
- **Compensation structure** — is pay tied to per-share value creation and ROIC over years, or to revenue/size and short-term stock pops?

## D6. What Buffett deliberately avoids (and so should the analysis)
Treat presence of these as a strong negative unless there is an exceptional, well-argued reason:
- **IPOs / new issues** — priced by sellers who know more than you, in conditions chosen to favour them. Buffett went 54 years without buying one.
- **Commodity businesses with no pricing power** — margins erode to the marginal producer; fate tied to macro cycles management can't control.
- **Businesses you can't value** — speculative tech with no earnings history, "story" stocks. (Apple was bought only once it was seen as a consumer brand with a moat, not a tech bet.)
- **Leveraged / debt-heavy companies** — debt amplifies losses and removes the option to wait. Strongly prefer self-funding businesses.
- **Turnarounds** — "turnarounds seldom turn." Energy spent rescuing a failing business rarely beats buying a great one at a fair price.
- **Serial acquirers / acquisition-hungry conglomerates** — deal addiction usually overpays and destroys value.
- **Shorting and options** — unlimited downside; philosophically opposite to patient compounding.

## D7. Investor psychology — the behavioural discipline
- **Mr. Market** — the market is a manic-depressive business partner who quotes you a price every day. Use his pessimism (low prices) and ignore his euphoria; never let his mood set your view of value.
- **Be greedy when others are fearful, fearful when others are greedy** — the best prices appear in panics ("Buy America, I Am," 2008–09).
- **Patience is a position** — holding cash waiting for a great pitch is an asset, not a failure. There are no called strikes in investing; you can wait for the fat pitch.
- **The 20-punch-card rule** — imagine you get only 20 investment decisions for life. Extreme selectivity follows automatically.
- **Decisiveness when ready** — once conviction is real and the price is right, act in size. Timid half-measures in high-conviction situations waste the opportunity.
- **Ignore macro forecasts** — don't buy or sell on GDP, rate, or election predictions; they're largely unknowable and rarely change the value of a great business.
- **Never lose money** (Rule 1; Rule 2 is don't forget Rule 1) — capital preservation first. This is enforced through margin of safety, not by avoiding all risk.
- **Hold through volatility** — a price drop in a quality business you understand is a buying opportunity, not a sell signal. Volatility ≠ risk; permanent loss of capital is risk.

## D8. Valuation & margin of safety (the price gate, in depth)
- **Price is what you pay; value is what you get.** They are different numbers; the gap is your opportunity or your trap.
- **Intrinsic value** = the discounted value of the cash the business will produce over its life (DCF on owner earnings / free cash flow). Estimate a *range*, not a false-precision point.
- **Owner earnings** = net income + depreciation/amortisation − **maintenance** capex (and ± working-capital changes). This is truer than reported EPS because it reflects the cash actually available to owners.
- **Margin of safety** = buy at a meaningful discount (commonly 25–50%) to your conservative intrinsic-value estimate. The discount protects against errors in your own analysis, not just against bad luck.
- **Don't overpay for growth** — growth is a *component* of value, valuable only when it earns returns above the cost of capital. Paying 80× earnings can destroy value even in a great company.
- **Relative cross-check** — sanity-check the DCF against sector P/E, PEG, P/B, and FCF yield versus peers and the company's own history.

## D9. Portfolio discipline (context for a single-stock call)
Even when analysing one stock, frame the verdict with these in mind:
- **Concentration over diversification** — deep knowledge of a few holdings beats shallow exposure to many. "Diworsification" (adding mediocre positions to hedge good ones) dilutes returns.
- **Buy businesses, not tickers** — the question is always "would I want to own this whole company at this price?"
- **Hold for the long term** — let compounding work; turnover and timing usually subtract value.


---
---

# APPENDIX E — How to Understand a Business (Before Touching the Numbers)

You cannot value what you don't understand. Complete this *qualitative* map first; only then do the financial scorecards mean anything. If you cannot answer the core questions, the correct output is "outside circle of competence — pass," not a forced score.

## E1. The one-paragraph test
Write, in plain language, one paragraph that answers: *What does this company sell, to whom, why do they buy it instead of alternatives, and how does the company turn that into cash?* If you can't write it clearly, you don't understand the business yet.

## E2. The business model — how money actually flows
- **Revenue model:** What exactly is sold (product, service, subscription, licence, transaction fee, ads)? One-off or recurring? Is demand habitual/consumable or big-ticket/cyclical?
- **Unit economics:** What does it cost to acquire a customer, and what is that customer worth over their life? Is each incremental sale profitable, and increasingly so at scale?
- **Cost structure:** Fixed vs variable. High fixed costs mean operating leverage (great in booms, brutal in busts). Where does the money go — COGS, labour, marketing, R&D, capex?
- **Cash conversion cycle:** How long between paying suppliers and collecting from customers? Negative working capital (customers pay before the company pays suppliers) is a powerful, often-hidden advantage.
- **Capital intensity:** How much cash must be reinvested just to stay in place (maintenance capex) versus to grow? Low-capital-intensity businesses compound far better.

## E3. The industry & competitive landscape (the "five forces" lens)
- **Industry growth & stage:** Growing, mature, or declining? Secular tailwind or headwind?
- **Competitive rivalry:** How many players, how intense, do they compete on price (margin-destroying) or differentiation?
- **Buyer power:** Are customers concentrated and able to squeeze price, or fragmented and captive?
- **Supplier power:** Does the company depend on a few suppliers who can dictate terms?
- **Threat of new entrants:** What stops a well-funded newcomer? (This is the moat, viewed from outside.)
- **Threat of substitutes:** Can a different technology or product make this one obsolete?
- **Regulation:** Is the industry a beneficiary of regulation (barrier to entry) or a victim of it (constant compliance cost, price caps)?
- **Position:** Is this company the leader, a fast follower, or a marginal player? Is its market share rising or falling? **Falling share is a moat warning regardless of headline profits.**

## E4. Customers, suppliers, and concentration risk
- **Customer concentration:** Does one customer drive a large share of revenue? Losing them would be catastrophic. (A common red flag — see Appendix F.)
- **Supplier concentration / key inputs:** Reliance on a single supplier, scarce raw material, or one geography.
- **Why customers stay:** Genuine preference and switching costs, or just inertia and lack of alternatives (which a new entrant could break)?

## E5. Durability — the 10-year question
- Will this product/service still be needed and preferred in 10–20 years?
- What could destroy it: technological disruption, changing consumer habits, regulation, a deep-pocketed entrant?
- Is the moat **widening, stable, or eroding?** Trace 5–10 years of margins, market share, and ROIC to answer with evidence, not opinion.

## E6. Map the qualitative findings onto the numbers
Each business-understanding insight should *predict* a financial signature. When they disagree, dig — the disagreement is usually where the truth (or the fraud) hides.

| Qualitative finding | Expected financial signature | If it's missing → investigate |
|---------------------|------------------------------|-------------------------------|
| Strong pricing power / brand | High, stable gross margin; ROIC > peers | Margin not there → moat may be weaker than claimed |
| Low capital intensity | FCF ≈ or > net income; low capex/sales | Heavy capex → it's a worse business than it looks |
| Recurring / habitual demand | Smooth revenue, low cyclicality | Lumpy revenue → reconsider durability |
| Negative working capital advantage | OCF > net income; low/negative cash cycle | Not present → less self-funding than assumed |
| Dominant, rising market share | Revenue growing ≥ industry; margins holding | Share falling → competitive problem brewing |
| Honest, rational management | Clean accounts, sensible capital allocation | Aggressive accounting / empire-building → governance risk |


---
---

# APPENDIX F — Red Flags (Exhaustive Catalog)

Any single serious red flag can outweigh otherwise good numbers — fraud and distress hide inside one line item, not the headline. Group them by where they appear. Items marked **[AUTO-REJECT]** trigger "NOT fundamentally strong / REJECTED" on their own; others **[INVESTIGATE]** require digging before a verdict.

## F1. Cash-flow & earnings-quality flags (the most important)
- **[AUTO-REJECT]** Net profit positive but **operating cash flow negative or persistently far below profit** (OCF/Net Profit < 0.5) — the classic earnings-manipulation signal; reported profit isn't turning into cash.
- **[INVESTIGATE]** Profit growing while OCF stagnates or falls — divergence between accounting earnings and cash.
- **[INVESTIGATE]** Free cash flow negative for years despite reported profits.
- **[INVESTIGATE]** Earnings propped up by **one-time / extraordinary items**, asset sales, or other non-operating gains.
- **[INVESTIGATE]** Large, recurring "non-recurring" charges (a contradiction that signals the core business is weaker than the adjusted figures claim).
- **[INVESTIGATE]** Frequent use of "adjusted," "pro-forma," or non-GAAP/non-IFRS metrics that flatter results; the gap between reported and adjusted widening over time.
- **[INVESTIGATE]** Capitalising costs that should be expensed (inflates current profit and assets).
- **[INVESTIGATE]** Revenue recognised aggressively (booked before cash/delivery), channel-stuffing near period-end.

## F2. Balance-sheet & debt flags
- **[AUTO-REJECT]** **Interest coverage < 1.5** (EBIT can't comfortably cover interest) — default risk.
- **[AUTO-REJECT]** **Debt-to-equity > 2.0 outside capital-intensive/financial sectors** (apply the sector exception — banks, utilities, etc. are judged differently).
- **[INVESTIGATE]** Debt rising every year, especially faster than earnings or to fund operations/dividends rather than growth.
- **[INVESTIGATE]** Net debt / EBITDA > 3 (leverage stress).
- **[INVESTIGATE]** Large off-balance-sheet liabilities, operating-lease or pension obligations, or contingent liabilities buried in footnotes.
- **[INVESTIGATE]** Short-term debt funding long-term assets (refinancing/rollover risk).
- **[INVESTIGATE]** Goodwill and intangibles a large share of assets — risk of future write-downs; a goodwill impairment confirms a past overpriced acquisition.
- **[INVESTIGATE]** Current ratio < 1 / quick ratio < 0.7 — short-term liquidity strain.

## F3. Working-capital & operational flags
- **[INVESTIGATE]** **Receivables growing much faster than sales** — possibly booking sales that won't be collected, or channel-stuffing.
- **[INVESTIGATE]** **Inventory growing much faster than sales** — demand weakening, obsolescence risk, future write-downs.
- **[INVESTIGATE]** Lengthening cash-conversion cycle / days-sales-outstanding creeping up year after year.
- **[INVESTIGATE]** Falling asset turnover — assets generating less revenue over time.

## F4. Profitability & competitive flags
- **[AUTO-REJECT]** **ROE / ROIC falling for 3+ consecutive years** — competitive position or management deteriorating.
- **[INVESTIGATE]** Consistently **declining profit / operating margins** — pricing power or cost discipline eroding.
- **[INVESTIGATE]** High ROE achieved **mainly through leverage** rather than operating excellence (decompose with DuPont: margin × turnover × leverage).
- **[INVESTIGATE]** **Falling market share** even if absolute profits still rise.
- **[INVESTIGATE]** Margins far above peers with no clear moat explanation — may be unsustainable or accounting-driven.

## F5. Governance, management & ownership flags
- **[AUTO-REJECT]** **Auditor qualification, adverse opinion, or going-concern note.**
- **[AUTO-REJECT]** **Frequent or unexplained auditor changes** (especially dropping a Big-4 for an obscure firm) — possible disagreement over the accounts.
- **[AUTO-REJECT]** **Promoter/insider share pledging > 50%** or a sharp drop in promoter/insider stake — misaligned incentives, distress, or loss of confidence.
- **[AUTO-REJECT]** **Frequent equity dilution to fund operations** (not value-accretive investment) — existing holders quietly diluted.
- **[INVESTIGATE]** Frequent CFO or senior-finance turnover — the person closest to the numbers keeps leaving.
- **[INVESTIGATE]** Related-party transactions, loans to promoters/insiders, or self-dealing in the footnotes.
- **[INVESTIGATE]** Delayed filings, restatements of prior results, or repeated "accounting errors."
- **[INVESTIGATE]** Management compensation tied to size/revenue rather than per-share value or ROIC; lavish pay despite poor returns.
- **[INVESTIGATE]** Promotional management — heavy on hype, vague on numbers, hostile to hard questions on calls.
- **[INVESTIGATE]** Heavy insider selling (beyond routine diversification), especially clustered before bad news.
- **[INVESTIGATE]** Empire-building: serial acquisitions, especially debt-funded or in unrelated areas ("diworsification").
- **[INVESTIGATE]** Buybacks executed at obviously high valuations, or funded by debt, while insiders sell.

## F6. Accounting / disclosure smells
- **[INVESTIGATE]** Opaque, overly complex structure: many subsidiaries, special-purpose entities, complex inter-company flows that obscure where profit really sits.
- **[INVESTIGATE]** Footnotes that are unusually dense, evasive, or that changed accounting policies/estimates in a way that boosts current results.
- **[INVESTIGATE]** Effective tax rate suspiciously low or volatile without explanation.
- **[INVESTIGATE]** Round-number perfection — results that always exactly hit guidance can indicate managed earnings.
- **[INVESTIGATE]** Mismatch between the qualitative story and the numbers (e.g. claims of pricing power but margins are falling — see Appendix E6).

## F7. Valuation / "value-trap" flags
A stock can be statistically cheap *for a good reason*. Treat the cluster below as a value-trap warning, not a bargain:
- Debt-to-equity significantly above the industry average **and** rising.
- Declining profit margins.
- **Dividends exceeding free cash flow** (the dividend is being borrowed or funded by asset sales — a cut is coming).
- Declining ROIC.
- Negative FCF despite reported profits.
- Declining market share / shrinking end-market.
- A P/E that looks low only because earnings are about to fall (the "E" is stale).

## F8. Business & external flags
- **[INVESTIGATE]** Heavy customer concentration (one client = large share of revenue).
- **[INVESTIGATE]** Heavy supplier or single-input dependence.
- **[INVESTIGATE]** Regulatory or litigation overhang that could materially impair the business.
- **[INVESTIGATE]** Secular decline in the end-market (technological obsolescence, changing consumer behaviour).
- **[INVESTIGATE]** Cyclical business mistaken for a stable one because it's analysed only at the top of its cycle.

## F9. Source & data-integrity flags (process red flags)
- The only positive case for the stock comes from forums, tipsters, or promotional coverage — **never a basis for a verdict**.
- Aggregator figures conflict with the audited filing — trust the filing, note the discrepancy.
- Key data is stale (fundamentals older than ~2 quarters) or unavailable — trigger the ABSTAIN gate rather than guessing.

## How to apply this catalog
1. Run the **[AUTO-REJECT]** list first — any hit ends the analysis at "NOT fundamentally strong / REJECTED," regardless of how attractive the rest looks.
2. Tally the **[INVESTIGATE]** flags. A single explainable one may be fine; **a cluster pointing the same direction is itself the signal** (especially the F1 earnings-quality and F7 value-trap clusters).
3. For every flag raised, state it explicitly in the output's "Risks & what would change this call" section — never bury a red flag to make a cleaner-looking verdict.


---
---

# APPENDIX G — Sector-Specific Playbooks

The core scorecard (Appendix A) assumes an ordinary operating company. **Several sectors break it entirely** — applying ROCE, current ratio, or D/E to a bank produces nonsense. Identify the sector first (Step 1), then apply the right lens here. If a sector below matches, **these metrics replace or augment the standard scorecard.**

## G1. Banks & lenders (NBFCs / financials)
D/E and current ratio do **not** apply — leverage is the business model. Judge instead on:
- **Net Interest Margin (NIM)** — spread between lending and funding cost. Higher and stable = better. Compare to peers.
- **Asset quality:** **GNPA** (gross non-performing assets) and **NNPA** (net NPA) as % of loans — lower is better; rising NPAs are a major red flag. **Provision Coverage Ratio (PCR)** > 70% is healthy.
- **Capital adequacy (CAR / CET-1)** — must exceed the regulatory minimum (e.g. Basel III ~11.5%+ total) with a buffer. Below minimum = distress.
- **CASA ratio** (current + savings deposits / total) — higher = cheaper, stickier funding.
- **Return on Assets (ROA)** — for banks, > 1% is good (ROE is leverage-inflated and less informative).
- **Cost-to-income ratio** — lower = more efficient; < 50% is strong.
- **Credit growth vs system** — fast growth can mean either share gains or reckless lending; check NPA trend alongside.
- **Red flags:** rising GNPA/NNPA, falling PCR, CAR near the regulatory floor, large restructured/stressed-asset book, aggressive growth in unsecured lending late in a cycle.

## G2. Insurance
- **Combined ratio** = (claims + expenses) / premiums. **< 100% = underwriting profit**; > 100% = paying out more than collected. The single most important number.
- **Float** — premiums held before claims are paid; cheap/negative-cost float invested well is the engine (Buffett's GEICO logic).
- **Embedded value / VNB (value of new business)** for life insurers; persistency ratios (do policies stay in force?).
- **Solvency ratio** — above the regulatory minimum with a buffer.
- **Red flags:** combined ratio persistently > 100%, reserve under-provisioning, falling persistency.

## G3. REITs & real estate
EPS is misleading (depreciation is a huge non-cash charge). Use:
- **FFO (Funds From Operations)** = net income + depreciation/amortisation − gains on sales. **AFFO** subtracts maintenance capex. Value on **Price/FFO**, not P/E.
- **Occupancy rate** and **rental growth / WALE** (weighted average lease expiry — longer is more durable).
- **Net Asset Value (NAV)** — trade at premium/discount to underlying property value.
- **Loan-to-value (LTV)** — leverage against assets; lower is safer.
- **Distribution / payout** — sustainable from AFFO, not borrowed.
- **Red flags:** falling occupancy, distributions exceeding AFFO, high LTV with refinancing due in a rising-rate environment.

## G4. Commodity & cyclical businesses (steel, autos, airlines, chemicals, energy)
**The cardinal trap: cyclicals look cheapest (lowest P/E) at the TOP of the cycle and most expensive (high/no P/E) at the BOTTOM.** Never judge a cyclical on a single year's earnings.
- Use **mid-cycle / normalised earnings** averaged over a full cycle (5–10 yrs), not peak or trough.
- Watch **P/B** instead of P/E — a cyclical near trough book value can be the real entry point.
- Track the **commodity price** itself and the **cost-curve position** (low-cost producers survive troughs).
- **Capacity utilisation** and industry capex cycle — over-investment at the top destroys the next cycle's returns.
- **Balance sheet matters more here** — debt-heavy cyclicals go bankrupt in troughs. Demand a conservative balance sheet.
- **Red flags:** buying at peak margins, debt taken on at the top of the cycle, management expanding capacity into a boom.

## G5. High-growth / SaaS / tech (often pre-profit)
Traditional P/E and ROE may not apply yet. Use:
- **Rule of 40** — revenue growth % + profit (or FCF) margin % should exceed 40%.
- **Net revenue retention (NRR)** — > 100% means existing customers expand spend; > 120% is excellent. The clearest SaaS moat signal.
- **Gross margin** — software should be 70%+; low gross margin undermines the whole model.
- **CAC payback period** and **LTV/CAC** (> 3x healthy) — is growth profitable?
- **Cash runway** — months of cash at current burn; dilution risk if short.
- **Path to profitability** — improving unit economics and a credible timeline, not "growth at any cost."
- **Red flags:** burning cash with no margin improvement, NRR falling, growth bought with ever-rising CAC, repeated dilution to survive.

## G6. Sector quick-reference
| Sector | Primary metrics (use these) | Metrics that DON'T apply |
|--------|------------------------------|--------------------------|
| Banks/NBFCs | NIM, GNPA/NNPA, PCR, CAR, CASA, ROA, cost/income | D/E, current ratio, ROCE |
| Insurance | Combined ratio, float, solvency, persistency, VNB | D/E, current ratio |
| REITs | P/FFO, AFFO, occupancy, NAV, LTV, WALE | P/E, EPS growth |
| Cyclicals | Normalised EPS, P/B, cost-curve, utilisation | Single-year P/E |
| SaaS/Tech | Rule of 40, NRR, gross margin, LTV/CAC, runway | Current-year P/E, ROE |
| Utilities | Regulated RoE, rate base, payout | Low D/E expectation (capital-intensive) |


---
---

# APPENDIX H — Forensic & Distress Screens (Quantitative Fraud / Bankruptcy Checks)

Run these alongside the Appendix F red flags. They convert "something smells off" into objective scores. **A failing score here is grounds for INVESTIGATE at minimum; multiple failing = likely AUTO-REJECT.**

## H1. Altman Z-Score — bankruptcy risk
Predicts financial distress within ~2 years. For manufacturing/non-financial companies:

```
Z = 1.2·A + 1.4·B + 3.3·C + 0.6·D + 1.0·E

A = Working Capital / Total Assets
B = Retained Earnings / Total Assets
C = EBIT / Total Assets
D = Market Value of Equity / Total Liabilities
E = Sales / Total Assets
```
**Interpretation:** Z > 2.99 = safe zone; 1.81–2.99 = grey zone (caution); **< 1.81 = distress zone (high bankruptcy risk).**
*(For private/emerging-market firms use the Z'' variant; not meaningful for banks/financials.)*

## H2. Beneish M-Score — earnings-manipulation likelihood
Flags companies likely manipulating earnings. Eight ratios comparing this year to last:

```
M = −4.84 + 0.92·DSRI + 0.528·GMI + 0.404·AQI + 0.892·SGI
        + 0.115·DEPI − 0.172·SGAI + 4.679·TATA − 0.327·LVGI

DSRI = Days Sales in Receivables Index
GMI  = Gross Margin Index
AQI  = Asset Quality Index
SGI  = Sales Growth Index
DEPI = Depreciation Index
SGAI = SG&A Index
TATA = Total Accruals to Total Assets
LVGI = Leverage Index
```
**Interpretation: M > −1.78 → likely manipulator (RED FLAG).** TATA (accruals) carries the largest weight — high accruals relative to assets is the strongest single manipulation signal.

## H3. Piotroski F-Score — fundamental strength (0–9)
A 9-point checklist; award 1 point for each TRUE. Higher = financially stronger and improving.

**Profitability (4 pts):** positive net income · positive operating cash flow · ROA higher than last year · **OCF > net income** (accrual quality).
**Leverage/liquidity (3 pts):** lower long-term debt ratio than last year · higher current ratio · no new shares issued (no dilution).
**Efficiency (2 pts):** higher gross margin than last year · higher asset turnover than last year.

**Interpretation: 8–9 = strong; 0–2 = weak/avoid; mid-range = neutral.** Especially useful to separate genuine value from value traps.

## H4. Accrual & cash-quality cross-checks
- **Accrual ratio** = (Net Income − Operating Cash Flow) / Total Assets. Persistently high/positive = earnings not backed by cash → manipulation risk.
- **Cash conversion** = OCF / Net Income tracked over 5 yrs — should hover around or above 1; a downtrend is a warning.
- **Sloan accruals** — large gap between accrual earnings and cash earnings predicts future underperformance.

## H5. How to use the screens together
Run Z, M, and F as a trio. The pattern that should stop an analysis cold: **low Z (distress) + high M (manipulation likely) + low F (weakening fundamentals)** — that combination is the classic profile of a company heading for a blow-up. Any one failing → INVESTIGATE and report it; two or more failing → treat as AUTO-REJECT.


---
---

# APPENDIX I — Position Sizing, Risk Management, Stop-Loss & Profit-Booking

A verdict of "BUY CANDIDATE" is only half the job. A senior fund manager's discipline is in **how much** to commit and **when to exit** — on both the downside (stop-loss) and the upside (profit-booking). This appendix governs the sizing and exit logic that the SKILL.md output should reflect whenever a buy is implied.

## I1. The written thesis (do this before sizing)
Every buy needs a one-paragraph thesis stating: *why this business, why this price, what the catalyst is, and — most important — what would prove me WRONG.* The disconfirming conditions are the thesis's invalidation points; they become the fundamental stop (I4). No thesis, no position.

## I2. Position sizing — how much to commit
Size by **conviction and risk, not by excitement.**
- **Conviction tiers:** highest-conviction, deeply-understood ideas get the largest weights; speculative or thinner-conviction ideas get small "starter" positions. Buffett-style concentration means a few large bets you understand deeply — not 50 token holdings.
- **Risk-based sizing (the practical rule):** decide the maximum you're willing to lose on the position (e.g. 1–2% of the total portfolio), then size so that *position size × stop-loss distance = that max loss.* Wider stop → smaller position; tighter stop → larger position.
- **Concentration cap:** even the best idea should rarely exceed a sensible single-name cap (institutionally often ~5–10% at cost; higher only for exceptional conviction). Avoid letting one position dominate the book.
- **Correlation check:** don't size up a name that's highly correlated with positions you already hold (same sector, same macro driver) — you're really making one bigger bet, not two.
- **Scale in:** for volatile names or uncertain timing, build the position in tranches rather than all at once, leaving room to average into weakness if the thesis holds.

## I3. The "never lose money" discipline
Rule 1 is capital preservation. It's enforced through three layers, in order of importance:
1. **Margin of safety at entry** (Appendix D8) — the first and best protection; you can't lose much buying well below value.
2. **Position sizing** — even a thesis that's dead wrong shouldn't impair the portfolio if it was sized correctly.
3. **Stop-loss / exit discipline** — the last line of defence.

## I4. When to set a STOP-LOSS (cutting losses)
Distinguish two kinds of stop. A fundamental investor leans on the *thesis* stop; a trader leans on the *price* stop. Use both, knowing which is primary for the situation.

**A. Fundamental (thesis) stop — primary for long-term investors:**
Exit when the *reason you bought* is broken, regardless of price:
- A red flag from Appendix F materialises (e.g. OCF turns negative, auditor qualifies, promoter pledges spike, debt balloons).
- The moat is demonstrably eroding (margins/market share falling structurally).
- A thesis invalidation point from I1 is hit (the catalyst fails, the numbers break the way you said would prove you wrong).
- Management integrity breaks (fraud, governance scandal, capital-allocation betrayal).
> For a quality business you understand, a *price* drop alone is NOT a sell signal — it may be a buying opportunity. Sell on **thesis** breakage, not on volatility.

**B. Price (technical) stop — primary for trades / timing entries:**
- Place the stop at a **logical chart level** (just below key support, the recent swing low, or the 200-DMA), not at an arbitrary round number.
- Size the buffer with **ATR: stop = 1.5–2× ATR** below entry, so normal volatility doesn't knock you out prematurely (Appendix B/E13).
- A common risk-control default is risking ~1–2% of the portfolio per trade (combine with I2 sizing).
- **Trailing stop:** in a strong uptrend, ratchet the stop upward (e.g. trail below a rising MA or recent swing lows) to lock in gains while letting winners run.
- **Honour the stop mechanically** — moving a stop *down* to avoid taking a loss is the single most common way traders blow up. Never widen a stop on a losing position to hope it back.

**When NOT to use a tight price stop:** for a long-term, high-conviction holding bought with a real margin of safety, a tight technical stop will whipsaw you out of a good business on noise. There, the fundamental stop governs; price stops are for timing and for trades.

## I5. When to BOOK PROFIT (selling winners)
The hardest discipline. Sell — fully or partially — when:
- **Thesis played out / fully valued:** price has reached or exceeded your conservative intrinsic-value estimate and the margin of safety is gone. You're now paying full price for future growth — the reward/risk has flipped.
- **Significantly overvalued:** the market is pricing in perfection (extreme P/E vs history and peers, PEG well above 2). Mr. Market's euphoria is your exit, not your entry.
- **A materially better opportunity exists:** capital is finite; trimming a fully-valued position to fund a clearly cheaper, higher-conviction one is rational reallocation.
- **Position grew too large:** a winner that compounded into an outsized share of the book should be trimmed to manage concentration risk — *rebalancing*, not abandoning.
- **Fundamentals are deteriorating:** even in profit, if the moat or numbers are turning, take the gain rather than round-trip it.
- **The original reason no longer holds:** if you'd no longer buy it today at this price with this thesis, you have your answer.

**How to book — partial vs full:**
- **Scale out** rather than selling all at once when a thesis is intact but valuation is stretched: book partial profits (e.g. sell into strength to recover your cost basis or take a third off), let the rest run with a trailing stop. This balances "let winners run" against "lock in gains."
- **Sell fully** when the thesis is broken or the business is deteriorating — don't anchor to a past price.

**When NOT to book profit:** don't sell a wonderful, still-undervalued, compounding business *just because it's up* or to "lock in a gain." Selling a great compounder early to feel the win is one of the costliest mistakes in investing — let intrinsic value, not the P&L screen, decide.

## I6. The exit checklist (decision summary)
```
HOLD if:   thesis intact AND still undervalued AND moat durable
TRIM if:   thesis intact BUT fully valued, OR position oversized, OR better idea exists
SELL if:   thesis broken (fundamental stop), OR fundamentals deteriorating,
           OR significantly overvalued, OR (for a trade) price stop hit
NEVER:     widen a stop on a loser; sell a great undervalued compounder just because it's up
```


---
---

# APPENDIX J — Catalysts, Macro Context & Scenario Analysis

## J1. Catalysts — the "why now"
A stock can be cheap, good, and **dead money for years** without a trigger. Before buying, identify what unlocks the value:
- Earnings inflection (margin turn, new product cycle, operating leverage kicking in).
- End of a heavy capex cycle → free cash flow surges.
- Deleveraging (debt paid down → equity value compounds).
- Management change, activist involvement, or improved capital allocation.
- Corporate action: spin-off, demerger, buyback, special dividend, M&A.
- Regulatory change or cycle turn in the company's favour.
> No identifiable catalyst isn't a veto for a long-term holder (patience can pay), but it **must lower urgency and position size** — you may be right and earn nothing for years. State the catalyst (or its absence) explicitly in the output.

## J2. Macro context — what to check (without forecasting)
Ignore macro *forecasts*; do not ignore the *current* environment, especially for sensitive businesses:
- **Interest rates / credit:** high-debt companies and long-duration cash-flow businesses (high-growth, REITs) are rate-sensitive — rising rates compress their valuations and raise refinancing risk. Check refinancing schedules.
- **Inflation:** does the business have pricing power to pass it on (moat test), or does it get squeezed?
- **Commodity cycle:** for cyclicals, where are we in the cycle (Appendix G4)?
- **Regulatory/policy:** sector-wide headwinds (price caps, tariffs, new regulation) or tailwinds.
- **Currency / FX:** for ADRs or foreign listings, returns are also an FX bet; importers/exporters carry currency exposure. Note the reporting currency vs the investor's currency.
> Rule: don't *predict* macro, but *position-size for* the macro risks the business is exposed to.

## J3. Scenario & sensitivity analysis (no single-point valuation)
Never output one "fair value" number — output a **range** from three explicit scenarios:
- **Bull case:** things go right (catalyst hits, margins expand) → intrinsic value X.
- **Base case:** conservative, most-likely assumptions → intrinsic value Y.
- **Bear case:** thesis partly fails (margin compression, slower growth, multiple de-rating) → intrinsic value Z.
Buy only when the **current price sits below the BASE case with a margin of safety, and the BEAR case downside is tolerable.** Sensitise the 2–3 assumptions that matter most (growth rate, margin, discount rate) to see how fragile the valuation is. A thesis that only works in the bull case is a gamble, not an investment.

## J4. Disconfirmation discipline (avoid confirmation bias)
Before issuing any BUY, **actively build the bear case** — argue why this stock could be a bad investment, as if defending the other side. Seek out the strongest opposing view, not the ones easiest to dismiss. Check the base rate (how often do companies like this actually deliver?). If the bear case can't be answered with evidence, the conviction isn't real. Note the strongest counter-argument explicitly in the output's "Risks" section.


---
---

# APPENDIX K — Extended Output Additions

When a buy is implied, the SKILL.md output's "Risks & what would change this call" section should now also carry:
- **Thesis & invalidation points** (Appendix I1) — one line on why, and what would prove it wrong.
- **Suggested position sizing & conviction tier** (Appendix I2) — framed as guidance, not a directive.
- **Stop-loss** (Appendix I4) — fundamental (thesis-break conditions) and, if relevant for timing, a price/ATR level.
- **Profit-booking plan** (Appendix I5) — the valuation/thesis conditions that would trigger trimming or full exit.
- **Catalyst** (Appendix J1) — the "why now," or an explicit note that none is identified.
- **Scenario range** (Appendix J3) — bull/base/bear intrinsic value, not a single point.
- **The strongest bear-case counter-argument** (Appendix J4).

All of this remains **educational analysis, not personalized financial advice** — keep the disclaimer in the standard output template.
