# Market Packet — 2026-12-10T17:57:16.718858+08:00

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
| SPY | 2026-12-09 | 724.75 | 0.05 | -1.91 | -3.71 | -3.53 | -1.42 | 43.93 | 1.72 | 0.00 | 0.07 | BELOW_50_AND_200 |
| QQQ | 2026-12-09 | 653.69 | 0.61 | -1.89 | -3.78 | -5.65 | -4.69 | 45.87 | 2.65 | -0.07 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-09 | 651.17 | -1.43 | 0.75 | 1.53 | -0.86 | 3.80 | 54.57 | 3.76 | 5.24 | 5.31 | BELOW_50_ABOVE_200 |
| AMZN | 2026-12-09 | 257.55 | -0.72 | -1.87 | -3.51 | 0.45 | 3.76 | 50.27 | 3.44 | 0.20 | 0.26 | ABOVE_50_AND_200 |
| MU | 2026-12-09 | 739.08 | 11.11 | 2.72 | 0.81 | -11.27 | -6.39 | 49.96 | 8.46 | 4.52 | 4.59 | BELOW_50_AND_200 |
| ORCL | 2026-12-09 | 99.35 | 2.23 | -7.31 | -17.06 | -19.21 | -33.86 | 38.63 | 6.99 | -13.35 | -13.29 | BELOW_50_AND_200 |
| SOFI | 2026-12-09 | 13.33 | 1.91 | -3.27 | -20.42 | -10.87 | -20.39 | 42.08 | 5.06 | -16.71 | -16.64 | BELOW_50_AND_200 |
| IAU | 2026-12-09 | 72.31 | 2.29 | 5.10 | -7.03 | -2.48 | -11.42 | 53.04 | 2.15 | -3.32 | -3.26 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-10 | 21.44 | 3.42 | 16.14 | 22.58 | 5.23 | ABOVE_50_AND_200 |
| ^TNX | 2026-12-09 | 4.94 | -1.34 | -2.74 | 1.50 | -2.33 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-10 | 82.12 | 0.13 | -2.66 | -4.56 | -9.44 | BELOW_50_AND_200 |
| GC=F | 2026-12-10 | 3789.70 | -0.32 | 0.50 | -5.97 | -4.06 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-10 | 104.80 | 0.14 | -0.23 | 2.51 | 1.85 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 0.16 | XLE, XOP, USO |
| semis_ai | 3.28 | SMH, SOXX |
| high_beta | 2.85 | IWM, ARKK, HIBL |
| rates | -0.51 | TLT, TBF, TBT |
| dollar | -0.10 | UUP |
| equity_hedges | -0.81 | SH, PSQ, SQQQ |
| housing_rates | 2.55 | XHB, ITB |
| defensives | -0.32 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | 6.32 | -18.52 | -25.13 | BELOW_50_AND_200 |
| SOXX | semis_ai | 3.51 | -7.64 | -13.90 | BELOW_50_AND_200 |
| SMH | semis_ai | 3.04 | -10.60 | -15.24 | BELOW_50_AND_200 |
| XHB | housing_rates | 2.64 | -2.13 | 4.08 | ABOVE_50_AND_200 |
| ITB | housing_rates | 2.46 | -4.93 | 3.32 | ABOVE_50_AND_200 |
| ARKK | high_beta | 1.52 | -8.76 | -8.84 | BELOW_50_AND_200 |
| TLT | rates | 0.86 | -1.09 | 1.11 | MIXED |
| IWM | high_beta | 0.72 | -3.56 | -1.13 | BELOW_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | -1.86 | 4.81 | 9.45 | MIXED |
| TBT | rates | -1.68 | 1.85 | -2.94 | BELOW_50_ABOVE_200 |
| TBF | rates | -0.70 | 1.14 | -1.09 | BELOW_50_ABOVE_200 |
| XLP | defensives | -0.64 | 0.55 | 3.20 | ABOVE_50_AND_200 |
| PSQ | equity_hedges | -0.57 | 3.11 | 4.92 | ABOVE_50_AND_200 |
| UUP | dollar | -0.10 | 3.28 | 2.17 | ABOVE_50_AND_200 |
| XLU | defensives | 0.00 | -0.16 | 2.26 | MIXED |
| SH | equity_hedges | 0.00 | 3.91 | 3.71 | ABOVE_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
