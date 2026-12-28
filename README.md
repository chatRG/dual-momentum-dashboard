# Broad Equal-Thirds ETF Core — what to buy

Single-page dashboard for the final Indian-market strategy from `chatRG/prop-desk-factory`.

**Live page:** https://chatrg.github.io/dual-momentum-dashboard/

## Strategy

- **1/3 NIFTY 500** — Motilal Oswal Nifty 500 Index Fund Direct Growth (or MONIFTY500 ETF)
- **1/3 NIFTY Next 50** — JUNIORBEES
- **1/3 Gold** — GOLDBEES
- Rebalance to 33.3% each on the **last NSE trading day of the month at the close**, executed **next session at the close**.
- No momentum signal, no cash filter, no leverage, no options, no international ETFs.
- After tax, 2013-2026: **12.07% CAGR / 0.47 Sharpe / −25.72% maxDD / ₹10L → ₹49.12L** at 0.25% TER.

The previous dual-momentum page is superseded: F2 (static core + 9m dual momentum) was the runner-up but the 9m lookback was fragile; options and MCX were tested on real data and rejected (0 of 515 options configurations pass after tax).

## Page

- Shows the current equal-weight buy plan for fresh money.
- Enter current values for the three sleeves to get the monthly buy/sell orders.
- Live NAV via `api.mfapi.in`: NIFTY 500 fund `147625`, JUNIORBEES `140085`, GOLDBEES `140088`, MONIFTY500 ETF `152106`; falls back to the 24-Dec-2026 snapshot.
- Next signal/execution dates are computed from the current month.

Data: AMFI NAVs via api.mfapi.in. Not investment advice.
