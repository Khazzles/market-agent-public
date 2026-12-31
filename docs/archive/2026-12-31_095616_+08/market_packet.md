# Market Packet — 2026-12-31T09:56:16.624298+08:00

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
| SPY | 2026-12-29 | 736.27 | -0.31 | 0.65 | 1.09 | -0.15 | -0.20 | 54.54 | 1.47 | 0.00 | -2.55 | BELOW_50_AND_200 |
| QQQ | 2026-12-29 | 674.72 | -0.58 | -0.48 | 3.65 | 0.53 | -2.12 | 54.03 | 2.15 | 2.55 | 0.00 | MIXED |
| META | 2026-12-29 | 722.07 | -0.97 | -0.06 | 14.80 | 11.26 | 14.49 | 62.97 | 3.01 | 13.71 | 11.16 | ABOVE_50_AND_200 |
| AMZN | 2026-12-29 | 273.99 | -0.02 | 1.62 | 7.82 | 5.97 | 8.92 | 63.41 | 2.37 | 6.73 | 4.17 | ABOVE_50_AND_200 |
| MU | 2026-12-29 | 712.35 | -4.54 | -10.96 | 10.11 | -7.39 | -12.40 | 44.78 | 7.27 | 9.02 | 6.46 | BELOW_50_AND_200 |
| ORCL | 2026-12-29 | 115.26 | -2.08 | -4.73 | 7.59 | -0.86 | -21.93 | 52.27 | 5.13 | 6.50 | 3.94 | BELOW_50_AND_200 |
| SOFI | 2026-12-29 | 12.78 | -2.81 | -2.14 | -4.41 | -10.45 | -21.93 | 43.21 | 4.31 | -5.50 | -8.06 | BELOW_50_AND_200 |
| IAU | 2026-12-29 | 66.50 | -1.45 | -2.13 | -2.98 | -7.19 | -16.64 | 36.83 | 1.86 | -4.07 | -6.62 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-30 | 16.82 | 8.17 | -3.05 | -23.41 | -20.68 | BELOW_50_AND_200 |
| ^TNX | 2026-12-30 | 5.06 | -0.16 | 0.90 | 2.70 | 1.43 | ABOVE_50_AND_200 |
| CL=F | 2026-12-30 | 77.74 | -1.51 | -7.83 | -5.66 | -10.65 | BELOW_50_AND_200 |
| GC=F | 2026-12-30 | 3521.60 | -1.20 | -2.38 | -3.93 | -7.65 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-30 | 106.98 | 0.16 | 0.82 | 2.48 | 2.89 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 0.38 | XLE, XOP, USO |
| semis_ai | -1.79 | SMH, SOXX |
| high_beta | -1.12 | IWM, ARKK, HIBL |
| rates | 0.21 | TLT, TBF, TBT |
| dollar | 0.47 | UUP |
| equity_hedges | 0.96 | SH, PSQ, SQQQ |
| housing_rates | -0.55 | XHB, ITB |
| defensives | -0.07 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | 1.82 | -14.42 | -9.58 | BELOW_50_AND_200 |
| XOP | energy | 1.59 | -1.70 | -5.27 | BELOW_50_AND_200 |
| XLE | energy | 1.30 | 2.33 | -0.19 | BELOW_50_ABOVE_200 |
| PSQ | equity_hedges | 0.68 | -4.97 | -2.45 | BELOW_50_AND_200 |
| TBF | rates | 0.51 | 0.70 | 0.55 | ABOVE_50_AND_200 |
| UUP | dollar | 0.47 | 0.67 | 1.20 | ABOVE_50_AND_200 |
| TBT | rates | 0.40 | 2.96 | 1.96 | ABOVE_50_AND_200 |
| SH | equity_hedges | 0.39 | -1.97 | -0.89 | BELOW_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | -2.54 | 1.95 | -13.80 | BELOW_50_AND_200 |
| SOXX | semis_ai | -1.85 | 4.40 | -3.75 | BELOW_50_AND_200 |
| USO | energy | -1.75 | -3.37 | -7.89 | BELOW_50_AND_200 |
| SMH | semis_ai | -1.74 | 0.90 | -6.11 | BELOW_50_AND_200 |
| ARKK | high_beta | -0.59 | 8.72 | 0.29 | MIXED |
| ITB | housing_rates | -0.56 | -14.84 | -8.18 | BELOW_50_AND_200 |
| XHB | housing_rates | -0.54 | -8.91 | -4.70 | BELOW_50_AND_200 |
| TLT | rates | -0.28 | -2.24 | -1.73 | BELOW_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
