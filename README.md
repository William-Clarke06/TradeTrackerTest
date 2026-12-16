# TradeTracker

An autonomous pipeline that tests a simple question: **is trading on public insider filings actually profitable once you account for a realistic entry time?**

Insider purchases and sales are public via SEC Form 4, but by the time a filing is visible to the public the easy edge may already be gone. TradeTracker scrapes new filings, prices each one from the *first moment a retail trader could realistically have acted on it*, and tracks how that position would have performed over the following 60 days — building a clean, point-in-time dataset of outcomes to learn from.

> **Disclaimer:** This is a personal research project, not investment advice. It uses free, delayed data and makes no claim of real-world profitability.

## What it does now

Every night after the US market closes, the pipeline runs end to end with no human involvement:

1. **Scrape** — pulls the latest filings from four [openinsider.com](http://openinsider.com) feeds: cluster buys, insider purchases ($25k+), penny-stock buys, and insider sales ($100k+).
2. **Store** — writes trades to a SQLite database, de-duplicated and cleaned (see below).
3. **Price** — for each trade, looks up a realistic entry price, then a direction-aware peak and latest price via `yfinance`.
4. **Report** — renders a self-contained, sortable HTML report, published through GitHub Pages.

### Entry pricing (the core idea)

The entry price is the **first price tradeable at or after the filing became public (FPTP)** — never a look-ahead price:

- **Intraday filings** use minute-level data at/after the filing timestamp.
- **After-hours filings** use the next session's open.
- If the next session hasn't happened yet, the trade **defers** (entry stays empty) and is retried on a later run, rather than being filled with a stale or guessed price.

Once set, the entry is **frozen** — it's a historical fact. Peak and latest prices refresh every run, and all percentage returns are computed on read, direction-aware:

- **Purchases → long** (profit when the price rises)
- **Sales → short** (profit when the price falls)

### Handling real-world data mess

Free financial data is noisy, so several guards keep the dataset trustworthy:

- **Stock splits** — a split mid-window would otherwise mix pre- and post-split prices and invent fake ±10,000% moves. Fresh prices are converted back into entry-era units using the cumulative split factor, so a split never contaminates a return.
- **Corrupt prices** — filings occasionally carry absurd insider prices (e.g. a $50,000 price on a $1.50 stock); these are detected by ratio and purged each run.
- **Cross-page duplicates** — the same trade can appear on several feeds; the report layer de-duplicates by trade identity while the database keeps every row for later analysis.
- **Resilient fetches** — a single ticker that `yfinance`/Yahoo can't price (delisted names, funds with no intraday data, transient errors) is skipped and retried next run, never crashing the whole pipeline.

## Automation

- **GitHub Actions** runs the pipeline on a nightly cron (after the US close) and commits the updated database and report back to the repo.
- **GitHub Pages** serves the latest report.
- No server to maintain — the repo *is* the application and the datastore.

## Tech stack

- **Python**
- **requests + BeautifulSoup** — scraping
- **yfinance + pandas** — market data and price maths
- **SQLite** — storage
- **GitHub Actions + Pages** — automation and hosting

## Project structure

| File | Role |
|------|------|
| `collector.py` | Scrapes the openinsider feeds into trade records |
| `prices.py` | Entry (FPTP), direction-aware peak/latest, split adjustment |
| `store.py` | Database schema, de-dup, clean-up passes, and the `run()` orchestration |
| `report.py` | Builds the sortable HTML report |
| `.github/workflows/` | Nightly automation |

## Roadmap

The outcome data collected now is the **answer key** for a longer-term goal: scoring new filings *as they appear* and deciding whether they're worth acting on.

- **Point-in-time enrichment** — capture each filing's attributes at ingest (insider title, ownership-change %, cluster size, filing timing vs. market hours). These can't be reconstructed later, so they're worth capturing early.
- **Benchmark-relative returns** — measure each trade's excess return against SPY / its sector, plus max drawdown, for cleaner outcome labels.
- **Faster detection** — move from a daily scrape toward EDGAR-based detection closer to filing time.
- **Scoring model** — combine a trade's own attributes with weights learned from how similar past trades performed, split into hand-coded heuristic weights and learned conditional ones.
- **Alerts** — surface high-scoring filings in near-real time.
