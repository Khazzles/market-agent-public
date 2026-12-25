# Market Packet — 2026-12-25T09:48:47.746753+08:00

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
| SPY | 2026-12-23 | 734.44 | 0.79 | 5.50 | 1.68 | -0.64 | -0.31 | 54.34 | 1.62 | 0.00 | -2.35 | BELOW_50_AND_200 |
| QQQ | 2026-12-23 | 677.26 | 1.21 | 6.00 | 4.03 | 0.51 | -1.59 | 55.50 | 2.33 | 2.35 | 0.00 | MIXED |
| META | 2026-12-23 | 730.22 | -0.25 | 7.72 | 22.19 | 12.53 | 16.05 | 67.46 | 3.18 | 20.51 | 18.16 | ABOVE_50_AND_200 |
| AMZN | 2026-12-23 | 273.24 | 0.15 | 9.17 | 6.99 | 6.20 | 9.04 | 63.03 | 2.63 | 5.31 | 2.96 | ABOVE_50_AND_200 |
| MU | 2026-12-23 | 771.03 | -0.37 | -3.84 | 8.95 | -1.06 | -4.61 | 51.11 | 7.33 | 7.27 | 4.92 | BELOW_50_AND_200 |
| ORCL | 2026-12-23 | 117.82 | -0.20 | 4.80 | 3.64 | 0.65 | -20.53 | 56.10 | 5.28 | 1.96 | -0.39 | MIXED |
| SOFI | 2026-12-23 | 13.30 | 2.50 | 11.06 | 1.64 | -7.37 | -19.09 | 48.90 | 4.40 | -0.04 | -2.39 | BELOW_50_AND_200 |
| IAU | 2026-12-23 | 67.94 | 0.47 | -1.15 | -0.54 | -6.02 | -15.29 | 41.38 | 1.94 | -2.22 | -4.57 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-24 | 14.82 | -5.48 | -27.28 | -47.61 | -30.63 | BELOW_50_AND_200 |
| ^TNX | 2026-12-24 | 5.03 | 0.00 | 1.15 | 2.53 | 0.80 | ABOVE_50_AND_200 |
| CL=F | 2026-12-24 | 80.93 | -0.44 | -0.71 | -1.36 | -8.38 | BELOW_50_AND_200 |
| GC=F | 2026-12-24 | 3646.70 | 0.78 | -2.35 | 2.38 | -5.28 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-24 | 106.06 | -0.29 | 0.01 | 2.17 | 2.29 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -1.21 | XLE, XOP, USO |
| semis_ai | 1.78 | SMH, SOXX |
| high_beta | 1.90 | IWM, ARKK, HIBL |
| rates | -0.70 | TLT, TBF, TBT |
| dollar | 0.24 | UUP |
| equity_hedges | -3.16 | SH, PSQ, SQQQ |
| housing_rates | 0.61 | XHB, ITB |
| defensives | 0.53 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | 3.89 | 2.77 | -13.32 | BELOW_50_AND_200 |
| SOXX | semis_ai | 1.79 | 2.08 | -2.71 | BELOW_50_AND_200 |
| SMH | semis_ai | 1.76 | -1.85 | -5.77 | BELOW_50_AND_200 |
| ARKK | high_beta | 1.36 | 10.64 | 1.24 | MIXED |
| XHB | housing_rates | 0.70 | -4.25 | -4.37 | BELOW_50_AND_200 |
| XLU | defensives | 0.60 | 0.07 | 0.53 | MIXED |
| ITB | housing_rates | 0.53 | -9.75 | -8.09 | BELOW_50_AND_200 |
| XLP | defensives | 0.47 | -2.22 | -1.61 | BELOW_50_ABOVE_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | -5.22 | -15.89 | -10.59 | BELOW_50_AND_200 |
| USO | energy | -3.59 | 3.08 | -5.77 | BELOW_50_ABOVE_200 |
| PSQ | equity_hedges | -2.51 | -5.51 | -2.80 | BELOW_50_AND_200 |
| SH | equity_hedges | -1.74 | -2.63 | -0.63 | BELOW_50_AND_200 |
| TBT | rates | -1.14 | 2.25 | 0.47 | ABOVE_50_AND_200 |
| TBF | rates | -0.96 | 0.82 | -0.20 | BELOW_50_ABOVE_200 |
| XOP | energy | -0.17 | -1.02 | -8.21 | BELOW_50_AND_200 |
| TLT | rates | 0.01 | -2.20 | -1.18 | BELOW_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
