# Market Packet — 2026-12-24T09:54:20.677665+08:00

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
| SPY | 2026-12-22 | 728.70 | -0.38 | 5.83 | 5.64 | -1.54 | -1.05 | 51.84 | 1.69 | 0.00 | -4.34 | BELOW_50_AND_200 |
| QQQ | 2026-12-22 | 669.19 | -1.30 | 6.81 | 9.98 | -0.88 | -2.71 | 53.03 | 2.47 | 4.34 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-22 | 732.04 | 1.32 | 11.30 | 30.53 | 12.70 | 16.40 | 68.11 | 3.26 | 24.89 | 20.54 | ABOVE_50_AND_200 |
| AMZN | 2026-12-22 | 272.83 | 1.19 | 8.75 | 10.54 | 6.16 | 9.01 | 62.76 | 2.77 | 4.90 | 0.56 | ABOVE_50_AND_200 |
| MU | 2026-12-22 | 773.92 | -3.26 | 4.13 | 30.18 | -1.16 | -4.04 | 51.41 | 7.58 | 24.54 | 20.20 | BELOW_50_AND_200 |
| ORCL | 2026-12-22 | 118.06 | -2.41 | 8.99 | 16.67 | 0.42 | -20.45 | 56.38 | 5.48 | 11.03 | 6.69 | MIXED |
| SOFI | 2026-12-22 | 12.98 | -0.61 | 7.81 | 4.01 | -9.87 | -21.19 | 45.16 | 4.74 | -1.63 | -5.98 | BELOW_50_AND_200 |
| IAU | 2026-12-22 | 67.62 | -0.49 | -2.80 | 2.10 | -6.72 | -15.85 | 39.89 | 2.03 | -3.54 | -7.88 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-23 | 15.68 | -9.63 | -34.03 | -40.52 | -26.72 | BELOW_50_AND_200 |
| ^TNX | 2026-12-23 | 5.03 | 0.34 | 2.72 | 2.24 | 0.74 | ABOVE_50_AND_200 |
| CL=F | 2026-12-23 | 81.34 | -3.56 | 3.83 | 1.46 | -8.21 | BELOW_50_AND_200 |
| GC=F | 2026-12-23 | 3635.00 | 0.77 | -0.10 | -0.45 | -5.81 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-23 | 106.29 | 0.17 | -0.31 | 1.89 | 2.58 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 2.32 | XLE, XOP, USO |
| semis_ai | -4.71 | SMH, SOXX |
| high_beta | -3.74 | IWM, ARKK, HIBL |
| rates | 0.08 | TLT, TBF, TBT |
| dollar | -0.03 | UUP |
| equity_hedges | 1.90 | SH, PSQ, SQQQ |
| housing_rates | 0.22 | XHB, ITB |
| defensives | 0.69 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | 3.93 | -29.21 | -5.46 | BELOW_50_AND_200 |
| USO | energy | 3.37 | 2.12 | -2.47 | BELOW_50_ABOVE_200 |
| XOP | energy | 2.11 | -2.49 | -8.43 | BELOW_50_AND_200 |
| XLE | energy | 1.49 | 1.55 | -3.44 | BELOW_50_ABOVE_200 |
| PSQ | equity_hedges | 1.35 | -9.52 | -0.17 | BELOW_50_ABOVE_200 |
| XLP | defensives | 0.80 | -2.76 | -1.98 | BELOW_50_ABOVE_200 |
| XLU | defensives | 0.58 | 0.94 | -0.01 | BELOW_50_AND_200 |
| ITB | housing_rates | 0.56 | -8.11 | -8.58 | BELOW_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | -8.15 | 25.67 | -17.77 | BELOW_50_AND_200 |
| SMH | semis_ai | -4.74 | 10.95 | -7.92 | BELOW_50_AND_200 |
| SOXX | semis_ai | -4.68 | 13.95 | -4.91 | BELOW_50_AND_200 |
| ARKK | high_beta | -2.31 | 17.89 | -0.40 | BELOW_50_AND_200 |
| IWM | high_beta | -0.75 | 3.50 | -2.58 | BELOW_50_AND_200 |
| TLT | rates | -0.12 | -1.93 | -1.16 | BELOW_50_AND_200 |
| XHB | housing_rates | -0.12 | -1.84 | -5.01 | BELOW_50_AND_200 |
| UUP | dollar | -0.03 | 0.20 | 0.59 | ABOVE_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
