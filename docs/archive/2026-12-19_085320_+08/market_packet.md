# Market Packet — 2026-12-19T08:53:20.049472+08:00

## Manifest

- AS_OF policy: latest available market close per yfinance.

- Run timezone: Asia/Kuala_Lumpur

- Objective: public research packet only; no portfolio sizes, holdings, cost basis, or private notes.

- Core universe: SPY, QQQ, META, AMZN, MU, ORCL, SOFI, IAU

- Data source: yfinance for market prices and OHLCV-derived indicators.

- Interpretation layer: intended for downstream ChatGPT manager/supervisor review.


## Data Status

No missing ticker metrics detected in this run.


## Core Universe Technical Evidence

| Ticker | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | vs SMA200 % | RSI14 | ATR14 % | RS vs SPY 21D | RS vs QQQ 21D | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SPY | 2026-12-18 | 727.39 | 1.15 | 3.13 | -0.38 | -1.97 | -1.15 | 51.47 | 1.88 | 0.00 | -3.17 | BELOW_50_AND_200 |
| QQQ | 2026-12-18 | 677.90 | 1.57 | 5.83 | 2.79 | -0.03 | -1.34 | 56.17 | 2.62 | 3.17 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-18 | 712.46 | 1.23 | 3.65 | 15.59 | 9.66 | 13.44 | 64.84 | 3.59 | 15.97 | 12.80 | ABOVE_50_AND_200 |
| AMZN | 2026-12-18 | 264.38 | 1.91 | 4.75 | -1.25 | 3.03 | 5.88 | 57.08 | 3.18 | -0.87 | -4.04 | ABOVE_50_AND_200 |
| MU | 2026-12-18 | 806.37 | -6.22 | 6.56 | 14.33 | 1.83 | 0.49 | 54.70 | 8.05 | 14.72 | 11.55 | ABOVE_50_AND_200 |
| ORCL | 2026-12-18 | 120.46 | 0.38 | 23.96 | 5.77 | 1.77 | -19.01 | 59.31 | 5.81 | 6.15 | 2.98 | MIXED |
| SOFI | 2026-12-18 | 13.13 | 4.12 | 3.06 | -6.95 | -9.46 | -20.56 | 46.57 | 5.10 | -6.56 | -9.73 | BELOW_50_AND_200 |
| IAU | 2026-12-18 | 68.50 | -1.54 | -1.97 | -2.09 | -6.07 | -15.06 | 42.52 | 2.22 | -1.70 | -4.88 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-18 | 17.39 | -14.67 | -25.20 | -38.85 | -18.52 | BELOW_50_AND_200 |
| ^TNX | 2026-12-18 | 4.98 | 0.16 | 1.97 | -1.72 | -0.50 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-18 | 81.05 | -0.56 | 4.99 | -2.65 | -9.19 | BELOW_50_AND_200 |
| GC=F | 2026-12-18 | 3675.10 | -1.59 | -1.83 | -1.79 | -5.61 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-18 | 106.44 | 0.37 | 0.88 | 2.49 | 2.96 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 1.61 | XLE, XOP, USO |
| semis_ai | 0.24 | SMH, SOXX |
| high_beta | 2.01 | IWM, ARKK, HIBL |
| rates | -0.24 | TLT, TBF, TBT |
| dollar | 0.49 | UUP |
| equity_hedges | -2.50 | SH, PSQ, SQQQ |
| housing_rates | -0.42 | XHB, ITB |
| defensives | 0.93 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | 3.00 | 0.76 | -13.67 | BELOW_50_AND_200 |
| XLE | energy | 2.32 | -2.02 | -5.91 | BELOW_50_AND_200 |
| ARKK | high_beta | 2.31 | 7.94 | 0.26 | MIXED |
| XOP | energy | 2.08 | -6.74 | -11.20 | BELOW_50_AND_200 |
| XLP | defensives | 1.27 | -2.24 | -0.50 | BELOW_50_ABOVE_200 |
| IWM | high_beta | 0.71 | -1.23 | -2.30 | BELOW_50_AND_200 |
| XLU | defensives | 0.59 | -1.33 | -0.15 | BELOW_50_AND_200 |
| SMH | semis_ai | 0.50 | 2.41 | -3.51 | BELOW_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | -4.57 | -14.87 | -7.92 | BELOW_50_AND_200 |
| PSQ | equity_hedges | -1.51 | -3.53 | -0.94 | BELOW_50_AND_200 |
| SH | equity_hedges | -1.42 | 0.03 | 1.63 | ABOVE_50_AND_200 |
| ITB | housing_rates | -0.75 | -9.00 | -8.00 | BELOW_50_AND_200 |
| TLT | rates | -0.30 | 0.15 | -0.50 | BELOW_50_AND_200 |
| TBT | rates | -0.26 | -1.41 | -0.19 | BELOW_50_ABOVE_200 |
| TBF | rates | -0.15 | -0.62 | 0.05 | ABOVE_50_AND_200 |
| XHB | housing_rates | -0.09 | -4.78 | -3.88 | BELOW_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
