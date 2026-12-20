# KAIROS Fact Refresh — 2026-12-20

## What changed

- Refreshed `data/moments.json` through 2026-12-18.
- Added 2 provisional ARK capital-action rows reported by a secondary tracker citing ARK trade notices: ARKK bought 1,062,650 ACHR shares and sold 1,000 PLTR shares on December 18.
- Updated `ark-risk-on-rebuild` with the continued ACHR add / PLTR trim and kept the signal provisional. No new Moment was promoted.

## Sources

- [ARK Trade Notifications](https://www.ark-funds.com/ark-trade-notifications) — official process and primary-source anchor.
- [ARK ETF Tracker](https://arketftracker.com/) — secondary row-level discovery and cross-check for December 18.
- [ARK Latest Trade File](https://etfs.ark-funds.com/hubfs/idt/trades/ARK_Trades.xls) — intended primary row-level source; direct access was unavailable during this run.
- [Archer Q3 2026 results](https://investors.archer.com/news/news-details/2026/Archer-Announces-Q3-2026-Results-Receives-FAA-Market-Survey-Certificate-Unlocking-LA-Operations-and-Boeing-Deal-Close-Imminent/default.aspx) — existing official operating context retained for ACHR.

## Review items

- Direct official workbook reconciliation is still pending; the two December 18 rows are explicitly labeled secondary and provisional.
- ARK notifications remain unreconciled and incomplete; the rows do not establish motive, dollar net flow or broad risk appetite.
- ACHR's operating context does not establish certification, commercial conversion, valuation or ARK motive; PLTR's small trim does not establish a thesis reversal.
- Public Worker deployment should be checked independently after the GitHub push; manual Wrangler deployment is outside this automation's authorization.
