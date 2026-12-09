# Market Packet — 2026-12-09T14:08:09.802947+08:00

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
| SPY | 2026-12-08 | 724.36 | 0.45 | -1.99 | -1.49 | -3.68 | -1.45 | 43.71 | 1.72 | 0.00 | -0.52 | BELOW_50_AND_200 |
| QQQ | 2026-12-08 | 649.73 | 0.86 | -3.03 | -0.97 | -6.45 | -5.24 | 44.47 | 2.71 | 0.52 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-08 | 660.62 | 1.54 | 1.95 | 8.27 | 0.32 | 5.32 | 57.40 | 3.72 | 9.76 | 9.24 | ABOVE_50_AND_200 |
| AMZN | 2026-12-08 | 259.43 | 1.63 | -1.16 | 0.05 | 1.27 | 4.62 | 51.79 | 3.48 | 1.54 | 1.02 | ABOVE_50_AND_200 |
| MU | 2026-12-08 | 665.15 | -1.91 | -9.08 | -3.60 | -20.76 | -15.59 | 42.89 | 9.25 | -2.11 | -2.63 | BELOW_50_AND_200 |
| ORCL | 2026-12-08 | 97.18 | 2.51 | -11.03 | -16.30 | -21.47 | -35.41 | 36.27 | 7.41 | -14.81 | -15.33 | BELOW_50_AND_200 |
| SOFI | 2026-12-08 | 13.08 | 3.07 | -5.56 | -19.31 | -12.84 | -22.01 | 39.24 | 5.23 | -17.82 | -18.34 | BELOW_50_AND_200 |
| IAU | 2026-12-08 | 70.69 | -0.51 | 4.26 | -7.45 | -4.82 | -13.54 | 47.03 | 2.09 | -5.96 | -6.48 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-08 | 21.83 | -6.15 | 13.34 | 9.59 | 8.15 | ABOVE_50_AND_200 |
| ^TNX | 2026-12-08 | 5.00 | 0.00 | -0.99 | 2.98 | -1.13 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-09 | 82.21 | -0.10 | -5.49 | -5.34 | -9.51 | BELOW_50_AND_200 |
| GC=F | 2026-12-09 | 3780.10 | -0.45 | 2.73 | -8.13 | -4.48 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-09 | 104.78 | 0.04 | -0.05 | 3.08 | 1.90 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 0.37 | XLE, XOP, USO |
| semis_ai | -0.39 | SMH, SOXX |
| high_beta | 0.83 | IWM, ARKK, HIBL |
| rates | 0.10 | TLT, TBF, TBT |
| dollar | 0.07 | UUP |
| equity_hedges | -1.32 | SH, PSQ, SQQQ |
| housing_rates | -1.50 | XHB, ITB |
| defensives | -0.75 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | 1.71 | -10.13 | -30.49 | BELOW_50_AND_200 |
| USO | energy | 1.25 | -7.57 | -7.71 | BELOW_50_ABOVE_200 |
| ARKK | high_beta | 1.11 | -5.94 | -10.60 | BELOW_50_AND_200 |
| TBT | rates | 0.38 | 3.24 | -1.45 | BELOW_50_ABOVE_200 |
| XLE | energy | 0.27 | 1.69 | -2.73 | BELOW_50_ABOVE_200 |
| TBF | rates | 0.23 | 2.01 | -0.47 | BELOW_50_ABOVE_200 |
| UUP | dollar | 0.07 | 2.81 | 2.36 | ABOVE_50_AND_200 |
| SMH | semis_ai | -0.10 | -8.85 | -18.29 | BELOW_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | -2.60 | -4.19 | 12.09 | MIXED |
| ITB | housing_rates | -1.92 | -4.40 | 0.97 | MIXED |
| XHB | housing_rates | -1.07 | -1.23 | 1.53 | MIXED |
| XLU | defensives | -1.00 | 1.37 | 2.45 | MIXED |
| PSQ | equity_hedges | -0.89 | 0.14 | 5.76 | ABOVE_50_AND_200 |
| SOXX | semis_ai | -0.69 | -4.09 | -17.39 | BELOW_50_AND_200 |
| XLP | defensives | -0.51 | 2.11 | 4.09 | ABOVE_50_AND_200 |
| SH | equity_hedges | -0.47 | 1.51 | 3.83 | ABOVE_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
