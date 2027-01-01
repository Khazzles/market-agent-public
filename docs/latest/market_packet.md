# Market Packet — 2027-01-01T10:07:53.026088+08:00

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
| SPY | 2026-12-30 | 729.61 | -0.90 | 0.12 | -0.45 | -0.96 | -1.15 | 50.79 | 1.49 | 0.00 | -2.20 | BELOW_50_AND_200 |
| QQQ | 2026-12-30 | 669.63 | -0.75 | 0.07 | 1.74 | -0.08 | -2.91 | 51.88 | 2.14 | 2.20 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-30 | 705.19 | -2.34 | -3.67 | 11.32 | 8.66 | 11.75 | 56.97 | 2.99 | 11.77 | 9.58 | ABOVE_50_AND_200 |
| AMZN | 2026-12-30 | 271.84 | -0.78 | -0.36 | 5.06 | 5.06 | 7.94 | 60.42 | 2.34 | 5.51 | 3.32 | ABOVE_50_AND_200 |
| MU | 2026-12-30 | 698.22 | -1.98 | -9.78 | 1.12 | -8.74 | -14.27 | 43.33 | 7.13 | 1.58 | -0.62 | BELOW_50_AND_200 |
| ORCL | 2026-12-30 | 113.42 | -1.60 | -3.93 | 2.70 | -2.17 | -23.06 | 50.09 | 5.11 | 3.15 | 0.95 | BELOW_50_AND_200 |
| SOFI | 2026-12-30 | 12.70 | -0.63 | -2.16 | -5.79 | -10.81 | -22.31 | 42.39 | 4.21 | -5.33 | -7.53 | BELOW_50_AND_200 |
| IAU | 2026-12-30 | 66.10 | -0.60 | -2.25 | -2.97 | -7.45 | -17.00 | 35.57 | 1.89 | -2.51 | -4.71 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-31 | 17.69 | 5.17 | 12.82 | -8.15 | -16.66 | BELOW_50_AND_200 |
| ^TNX | 2026-12-31 | 5.20 | 2.85 | 3.42 | 2.89 | 4.29 | ABOVE_50_AND_200 |
| CL=F | 2026-12-31 | 80.64 | 5.61 | -0.80 | -6.68 | -6.83 | BELOW_50_AND_200 |
| GC=F | 2026-12-31 | 3588.90 | 1.56 | -0.82 | -1.07 | -5.62 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-31 | 107.45 | 0.42 | 1.01 | 2.60 | 3.23 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -1.37 | XLE, XOP, USO |
| semis_ai | -1.54 | SMH, SOXX |
| high_beta | -1.69 | IWM, ARKK, HIBL |
| rates | 0.20 | TLT, TBF, TBT |
| dollar | 0.13 | UUP |
| equity_hedges | 1.32 | SH, PSQ, SQQQ |
| housing_rates | -2.07 | XHB, ITB |
| defensives | -1.32 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | 2.27 | -9.45 | -7.64 | BELOW_50_AND_200 |
| SH | equity_hedges | 0.93 | -0.59 | -0.05 | BELOW_50_ABOVE_200 |
| PSQ | equity_hedges | 0.75 | -3.15 | -1.80 | BELOW_50_AND_200 |
| TBT | rates | 0.71 | 3.87 | 2.71 | ABOVE_50_AND_200 |
| TBF | rates | 0.23 | 1.29 | 0.81 | ABOVE_50_AND_200 |
| UUP | dollar | 0.13 | 0.44 | 1.27 | ABOVE_50_AND_200 |
| TLT | rates | -0.35 | -2.87 | -2.06 | BELOW_50_AND_200 |
| XLE | energy | -0.70 | 0.72 | -0.72 | BELOW_50_ABOVE_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| ITB | housing_rates | -2.37 | -14.74 | -10.29 | BELOW_50_AND_200 |
| HIBL | high_beta | -2.34 | -7.48 | -14.97 | BELOW_50_AND_200 |
| USO | energy | -2.12 | -5.21 | -9.46 | BELOW_50_AND_200 |
| XHB | housing_rates | -1.77 | -8.98 | -6.38 | BELOW_50_AND_200 |
| SMH | semis_ai | -1.55 | -2.69 | -7.13 | BELOW_50_AND_200 |
| IWM | high_beta | -1.55 | -4.08 | -3.49 | BELOW_50_AND_200 |
| SOXX | semis_ai | -1.54 | -0.07 | -4.84 | BELOW_50_AND_200 |
| XLU | defensives | -1.35 | -1.29 | -0.61 | BELOW_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
