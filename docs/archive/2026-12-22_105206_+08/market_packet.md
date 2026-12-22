# Market Packet — 2026-12-22T10:52:06.526599+08:00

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
| SPY | 2026-12-21 | 731.48 | 0.56 | 4.88 | 2.18 | -1.29 | -0.64 | 53.15 | 1.79 | 0.00 | -2.93 | BELOW_50_AND_200 |
| QQQ | 2026-12-21 | 677.99 | 0.01 | 7.31 | 5.11 | 0.20 | -1.39 | 56.19 | 2.53 | 2.93 | 0.00 | MIXED |
| META | 2026-12-21 | 722.49 | 1.41 | 9.61 | 21.18 | 11.19 | 14.96 | 66.53 | 3.52 | 19.00 | 16.07 | ABOVE_50_AND_200 |
| AMZN | 2026-12-21 | 269.62 | 1.98 | 6.45 | 4.76 | 5.02 | 7.85 | 60.69 | 3.05 | 2.58 | -0.35 | ABOVE_50_AND_200 |
| MU | 2026-12-21 | 800.00 | -0.79 | 8.16 | 15.87 | 1.62 | -0.57 | 54.06 | 7.77 | 13.69 | 10.76 | MIXED |
| ORCL | 2026-12-21 | 120.98 | 0.43 | 22.70 | 9.41 | 2.56 | -18.57 | 59.71 | 5.70 | 7.23 | 4.31 | MIXED |
| SOFI | 2026-12-21 | 13.06 | -0.53 | 4.90 | -3.47 | -9.60 | -20.84 | 45.93 | 4.98 | -5.65 | -8.58 | BELOW_50_AND_200 |
| IAU | 2026-12-21 | 67.95 | -0.80 | -1.19 | -1.12 | -6.55 | -15.59 | 40.89 | 2.15 | -3.30 | -6.23 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-21 | 17.00 | -2.24 | -30.92 | -52.63 | -20.48 | BELOW_50_AND_200 |
| ^TNX | 2026-12-21 | 5.01 | 0.62 | 3.11 | -0.83 | 0.21 | ABOVE_50_AND_200 |
| CL=F | 2026-12-21 | 81.56 | 0.38 | 5.21 | -1.98 | -8.42 | BELOW_50_AND_200 |
| GC=F | 2026-12-21 | 3630.70 | -1.28 | -1.60 | -1.49 | -6.47 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-21 | 106.26 | -0.03 | 0.32 | 2.27 | 2.70 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 0.70 | XLE, XOP, USO |
| semis_ai | -0.91 | SMH, SOXX |
| high_beta | 0.62 | IWM, ARKK, HIBL |
| rates | 0.39 | TLT, TBF, TBT |
| dollar | -2.62 | UUP |
| equity_hedges | -0.46 | SH, PSQ, SQQQ |
| housing_rates | -1.13 | XHB, ITB |
| defensives | -1.21 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| TBT | rates | 1.08 | 0.03 | 1.01 | ABOVE_50_AND_200 |
| ARKK | high_beta | 1.04 | 12.43 | 1.63 | MIXED |
| USO | energy | 0.97 | -0.11 | -5.76 | BELOW_50_ABOVE_200 |
| XLE | energy | 0.83 | -0.56 | -4.99 | BELOW_50_ABOVE_200 |
| TBF | rates | 0.54 | -0.08 | 0.65 | ABOVE_50_AND_200 |
| HIBL | high_beta | 0.52 | 8.22 | -11.84 | BELOW_50_AND_200 |
| XOP | energy | 0.31 | -5.56 | -10.62 | BELOW_50_AND_200 |
| IWM | high_beta | 0.29 | 1.28 | -1.93 | BELOW_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| UUP | dollar | -2.62 | 0.20 | 0.67 | ABOVE_50_AND_200 |
| XLP | defensives | -2.11 | -2.89 | -2.68 | BELOW_50_ABOVE_200 |
| ITB | housing_rates | -1.22 | -8.25 | -9.10 | BELOW_50_AND_200 |
| XHB | housing_rates | -1.04 | -3.02 | -4.89 | BELOW_50_AND_200 |
| SMH | semis_ai | -0.99 | 4.12 | -3.93 | BELOW_50_AND_200 |
| SOXX | semis_ai | -0.82 | 6.94 | -0.79 | BELOW_50_AND_200 |
| SQQQ | equity_hedges | -0.58 | -20.62 | -8.73 | BELOW_50_AND_200 |
| SH | equity_hedges | -0.56 | -2.48 | 0.94 | ABOVE_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
