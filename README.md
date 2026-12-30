# Autonomous SEC Catalyst & Insider Filing Research (`nanobot-ai`)

Zero-cost autonomous research pipeline using `HKUDS/nanobot` (`nanobot-ai`), SEC EDGAR (`efts.sec.gov` / `data.sec.gov`), and `yfinance`, running hourly on GitHub Actions (`0 * * * *`).

## Research Domain
- `Form 4` open-market insider cluster purchases (`>= 2` distinct insiders within `<= 10` trading days)
- `SC 13D` / `SC 13D/A` new activist stake disclosures (`>= 5%` with activist Item 4 purpose)
- `8-K` Item `5.02` CEO/CFO departure or replacement shocks
- `8-K` Item `1.01` / `7.01` material contracts, FDA/regulatory updates, or strategic reviews

*(Excludes pre-earnings strategies and live corporate-arb tenders/cash-outs/reverse splits.)*

## Architecture & Kill Gates
- **`scout` -> `quant` -> `auditor`** sequential gated pipeline in `run_research_cycle.py`
- **Free-Tier Resilience:** `gemini/gemini-3.5-flash-lite` -> `gemini/gemini-3.5-flash` -> `openrouter` `:free` models -> local `ollama`, plus `tenacity` backoff on `429`/5xx.
- **Hard OOS Kill Gates (2025–2026):** `N >= 60`, Net PF `>= 1.25`, Net Expectancy `> 0`, `t-stat >= 2.0`, beats matched non-event control by `>= +0.25%`, zero look-ahead bias, and zero synthetic data fallbacks.
