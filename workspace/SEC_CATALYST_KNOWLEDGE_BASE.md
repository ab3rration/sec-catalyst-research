# SEC CATALYST & INSIDER FILING DRIFT KNOWLEDGE BASE

All autonomous agents (`scout`, `quant`, `auditor`) MUST follow these domain rules and anti-leakage guardrails.

---

## 1. TARGET RESEARCH DOMAIN (SEC CATALYST & INSIDER FILING DRIFT)

Explore **only** strategies driven by public SEC EDGAR filings (`efts.sec.gov` & `data.sec.gov`) paired with `yfinance` daily OHLCV:
1. **`Form 4` Open-Market Insider Cluster Purchases:** `>= 2` distinct C-suite/director insiders buying open-market (`transactionCode == 'P'`, NOT grants/awards/tax-withholding) within `<= 10` trading days.
2. **`SC 13D` / `SC 13D/A` New Activist Stake Disclosures:** `>= 5%` beneficial ownership with activist Item 4 purpose (board seats, strategic review, sale, capital return).
3. **`8-K` Item `5.02` Executive Turnover / Turnaround Shocks:** CEO/CFO departure, termination, or replacement post-filing drift or overreaction mean-reversion.
4. **`8-K` Item `1.01` / `7.01` Material Agreements & Regulatory Catalysts:** Major contract wins, FDA/regulatory updates, or strategic alternative reviews.

---

## 2. EXPLICIT EXCLUSIONS (DO NOT TEST)

- **Pre-earnings strategies:** Excluded (`pre-earnings-research` domain, including `8-K` Item 2.02 pre-print drift, buyback blackout, peer sympathy).
- **Live corporate-arb scanner strategies:** Excluded (`SC TO-I` odd-lot tenders, `CEF` tenders, `SC 13E-3` going-private cash-outs, `8-K` reverse-split round-ups — already live in `scanner_live_80.py`).
- **Index deletion / migration reversals:** Excluded (already falsified).

---

## 3. CRITICAL ANTI-LEAKAGE & EXECUTION RULES

1. **Strict Post-Filing Entry (`acceptanceDateTime` -> `America/New_York` ET):**
   - Entry **MUST** occur strictly **after** the SEC EDGAR `acceptanceDateTime` (or `file_date` + 1 trading day Open if intraday timestamp is unavailable).
   - `>= 16:00 ET` (`AMC`) or weekend/holiday -> earliest entry is **next trading day Open (`T+1 Open`)**.
   - `< 09:30 ET` (`BMO`) -> earliest entry is **same trading day Open (`T Open`)** (or `T Close` / `T+1 Open`).
   - `09:30–16:00 ET` (`INTRADAY`) -> earliest entry on daily bars is **`T Close`** or **`T+1 Open`** (never `T Open`!).
2. **ZERO Synthetic / Mock Data (HARD KILL):**
   - NEVER generate synthetic prices, fake filing dates, `np.random` return series, or `hashlib` dummy timestamps if EDGAR/Yahoo returns fewer events. If real data is insufficient, report the true low `N` or exit with an explicit error.
3. **Retail Cash Account Realism:**
   - Long-only, `$0` commissions, no margin/shorting, `T+1` settled cash, fractional/whole-share execution (`$80–$500` per position on `< $2,000` account).
   - Round-trip slippage: `10–15 bps` for liquid large/mega-cap (`ADV > $20M`), `30–40 bps` for mid/small-cap (`ADV $3M–$20M`).
4. **Hard Out-of-Sample (2025–2026) Kill Gates:**
   - `OOS Events >= 60`
   - `OOS Net Profit Factor >= 1.25` (after slippage)
   - `OOS Net Expectancy > 0` and `t-stat >= 2.0`
   - Beats matched non-event calendar control group by `>= +0.25%` per trade
   - Zero look-ahead bias or synthetic data fallbacks.
