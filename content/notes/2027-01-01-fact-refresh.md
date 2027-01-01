# KAIROS Fact Refresh — 2027-01-01

## What changed

- Published `data/moments.json` with `updatedAt: 2026-12-31`.
- Added 12 selected capital-action rows for December 30-31, taking the published total from 545 to 557 actions.
- The selected rows cover the largest or most thesis-relevant visible changes: TSLA/SPCX/RKLB reductions on December 30; TXG/TEM additions on December 30; LUNR reduction and RKLB/SPCX/CRCL/COIN/CRSP additions on December 31.
- Updated `ark-risk-on-rebuild`; no new Moment was promoted.

## Evidence and limits

- Primary source checked: ARK Trade Notifications page, which states that trade files are unofficial, unreconciled, non-comprehensive, and may be posted later.
- Discovery and row-level confirmation: ARK Tracker pages for 2026-12-30 and 2026-12-31, plus ARK ETF Tracker's current daily/weekly summaries.
- The official `ARK_Trades.xls` URL was linked from ARK's page but could not be opened by the available fetcher in this run. Therefore all 12 new rows remain `secondary tracker` and provisional.
- The two-day tape shows selective year-end rotation, not proof of ARK motive, net portfolio flow, broad risk appetite, valuation, clinical success, or commercialization.
- Unresolved review item: reconcile the 12 selected rows against the official workbook when direct access is available; decide whether the remaining unselected tracker rows merit later inclusion.

## Verification

- JSON was generated from the published GitHub main baseline and written through the connected GitHub API.
- Data commit: `441b502571da720cc0b2d002e46bf39993fc2136`.
- Public Worker deployment convergence was not independently verified in this run.
