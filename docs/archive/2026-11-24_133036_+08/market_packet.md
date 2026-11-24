# Market Packet — 2026-11-24T13:30:36.622207+08:00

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
| SPY | 2026-11-23 | 722.29 | 4.71 | -2.39 | -4.96 | -4.89 | -1.45 | 41.51 | 2.13 | 0.00 | 2.62 | BELOW_50_AND_200 |
| QQQ | 2026-11-23 | 651.03 | 7.00 | -1.62 | -7.58 | -8.28 | -4.72 | 42.18 | 3.22 | -2.62 | 0.00 | BELOW_50_AND_200 |
| META | 2026-11-23 | 597.60 | 6.55 | -4.60 | -7.01 | -11.51 | -4.88 | 41.75 | 4.11 | -2.05 | 0.57 | BELOW_50_AND_200 |
| AMZN | 2026-11-23 | 255.39 | 3.47 | -0.92 | 2.98 | 0.13 | 4.08 | 48.44 | 4.06 | 7.94 | 10.56 | ABOVE_50_AND_200 |
| MU | 2026-11-23 | 707.70 | 19.04 | -1.57 | -19.36 | -22.05 | -8.58 | 42.45 | 9.39 | -14.40 | -11.78 | BELOW_50_AND_200 |
| ORCL | 2026-11-23 | 113.68 | 12.34 | -4.54 | -9.89 | -13.56 | -25.68 | 43.40 | 7.58 | -4.93 | -2.32 | BELOW_50_AND_200 |
| SOFI | 2026-11-23 | 13.09 | 4.89 | -11.85 | -10.43 | -16.66 | -23.44 | 33.92 | 6.44 | -5.48 | -2.86 | BELOW_50_AND_200 |
| IAU | 2026-11-23 | 68.31 | 3.14 | -5.57 | -9.10 | -10.85 | -17.74 | 32.91 | 2.38 | -4.14 | -1.53 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-11-23 | 26.62 | -25.83 | 16.19 | 36.86 | 42.92 | ABOVE_50_AND_200 |
| ^TNX | 2026-11-23 | 4.92 | 0.12 | -3.96 | -1.40 | -3.11 | BELOW_50_ABOVE_200 |
| CL=F | 2026-11-24 | 79.43 | -0.92 | -7.65 | -21.94 | -14.77 | BELOW_50_AND_200 |
| GC=F | 2026-11-24 | 3633.70 | -0.48 | -5.96 | -10.02 | -11.00 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-11-24 | 104.31 | -0.01 | 0.79 | 2.31 | 2.19 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -2.40 | XLE, XOP, USO |
| semis_ai | 14.33 | SMH, SOXX |
| high_beta | 12.86 | IWM, ARKK, HIBL |
| rates | -0.18 | TLT, TBF, TBT |
| dollar | 0.54 | UUP |
| equity_hedges | -10.50 | SH, PSQ, SQQQ |
| housing_rates | 2.79 | XHB, ITB |
| defensives | 0.69 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | 27.03 | -27.01 | -37.13 | BELOW_50_AND_200 |
| SMH | semis_ai | 15.03 | -12.71 | -15.70 | BELOW_50_AND_200 |
| SOXX | semis_ai | 13.63 | -12.03 | -16.34 | BELOW_50_AND_200 |
| ARKK | high_beta | 8.00 | -15.40 | -16.30 | BELOW_50_AND_200 |
| IWM | high_beta | 3.56 | -3.63 | -4.35 | BELOW_50_AND_200 |
| XHB | housing_rates | 3.23 | 1.36 | 1.27 | MIXED |
| ITB | housing_rates | 2.36 | 3.01 | 3.60 | MIXED |
| XLU | defensives | 1.48 | 1.79 | 3.21 | MIXED |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | -20.23 | 15.78 | 17.79 | MIXED |
| PSQ | equity_hedges | -6.65 | 6.97 | 7.66 | ABOVE_50_AND_200 |
| SH | equity_hedges | -4.62 | 4.93 | 4.90 | ABOVE_50_AND_200 |
| USO | energy | -4.49 | -21.34 | -11.80 | BELOW_50_ABOVE_200 |
| XOP | energy | -1.66 | -18.06 | -11.91 | BELOW_50_AND_200 |
| XLE | energy | -1.06 | -13.64 | -7.33 | BELOW_50_ABOVE_200 |
| TBF | rates | -0.43 | -0.47 | -2.09 | BELOW_50_ABOVE_200 |
| TBT | rates | -0.42 | -0.96 | -4.12 | BELOW_50_ABOVE_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
