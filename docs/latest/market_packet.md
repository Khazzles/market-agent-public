# Market Packet — 2026-12-16T17:37:13.617988+08:00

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
| SPY | 2026-12-14 | 697.43 | -1.11 | -3.29 | -7.88 | -6.70 | -5.16 | 34.10 | 1.88 | 0.00 | 0.31 | BELOW_50_AND_200 |
| QQQ | 2026-12-14 | 631.80 | -1.37 | -1.92 | -8.19 | -7.95 | -7.93 | 40.66 | 2.74 | -0.31 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-14 | 659.14 | -4.10 | 1.31 | 5.70 | 0.92 | 5.04 | 54.47 | 3.97 | 13.58 | 13.89 | ABOVE_50_AND_200 |
| AMZN | 2026-12-14 | 253.28 | 0.35 | -0.78 | -5.29 | -1.27 | 1.78 | 47.46 | 3.35 | 2.59 | 2.90 | BELOW_50_ABOVE_200 |
| MU | 2026-12-14 | 739.65 | -2.26 | 9.07 | -7.36 | -8.94 | -6.88 | 50.08 | 8.26 | 0.52 | 0.83 | BELOW_50_AND_200 |
| ORCL | 2026-12-14 | 98.60 | 1.46 | 4.01 | -22.43 | -18.15 | -34.03 | 39.12 | 7.19 | -14.55 | -14.24 | BELOW_50_AND_200 |
| SOFI | 2026-12-14 | 12.45 | -2.28 | -1.89 | -20.35 | -15.68 | -25.24 | 35.97 | 5.38 | -12.46 | -12.15 | BELOW_50_AND_200 |
| IAU | 2026-12-14 | 68.77 | -1.59 | -3.21 | -5.52 | -6.59 | -15.31 | 42.06 | 2.25 | 2.36 | 2.67 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-16 | 24.25 | -1.46 | 11.09 | 5.85 | 15.50 | ABOVE_50_AND_200 |
| ^TNX | 2026-12-14 | 4.86 | -0.49 | -2.90 | -4.78 | -3.44 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-16 | 76.16 | 0.11 | -7.13 | -11.15 | -14.96 | BELOW_50_AND_200 |
| GC=F | 2026-12-16 | 3675.50 | -1.67 | -3.32 | -4.61 | -6.04 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-16 | 106.24 | 0.30 | 1.43 | 2.74 | 3.01 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -0.45 | XLE, XOP, USO |
| semis_ai | -3.06 | SMH, SOXX |
| high_beta | -1.52 | IWM, ARKK, HIBL |
| rates | -0.35 | TLT, TBF, TBT |
| dollar | 0.43 | UUP |
| equity_hedges | 2.19 | SH, PSQ, SQQQ |
| housing_rates | -2.72 | XHB, ITB |
| defensives | 0.28 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | 4.05 | 20.64 | 17.95 | ABOVE_50_AND_200 |
| PSQ | equity_hedges | 1.37 | 8.08 | 7.51 | ABOVE_50_AND_200 |
| SH | equity_hedges | 1.14 | 8.57 | 7.17 | ABOVE_50_AND_200 |
| XLU | defensives | 0.81 | -3.79 | -1.78 | BELOW_50_AND_200 |
| TLT | rates | 0.68 | 3.29 | 2.37 | MIXED |
| USO | energy | 0.54 | -11.30 | -12.18 | BELOW_50_AND_200 |
| UUP | dollar | 0.43 | 2.99 | 3.18 | ABOVE_50_AND_200 |
| ARKK | high_beta | -0.25 | -9.65 | -11.20 | BELOW_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | -3.44 | -38.43 | -40.41 | BELOW_50_AND_200 |
| SOXX | semis_ai | -3.28 | -16.54 | -15.85 | BELOW_50_AND_200 |
| ITB | housing_rates | -3.05 | -5.32 | -3.20 | BELOW_50_AND_200 |
| SMH | semis_ai | -2.85 | -17.31 | -17.37 | BELOW_50_AND_200 |
| XHB | housing_rates | -2.39 | -3.03 | -1.57 | BELOW_50_AND_200 |
| TBT | rates | -1.08 | -6.39 | -4.91 | BELOW_50_ABOVE_200 |
| XOP | energy | -0.99 | -14.97 | -14.88 | BELOW_50_AND_200 |
| XLE | energy | -0.92 | -9.40 | -9.34 | BELOW_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
