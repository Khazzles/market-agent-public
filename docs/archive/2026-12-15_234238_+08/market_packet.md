# Market Packet — 2026-12-15T23:42:38.772271+08:00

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
| SPY | 2026-12-15 | 695.63 | -0.26 | -3.97 | -7.79 | -6.74 | -5.41 | 33.49 | 1.82 | 0.00 | -0.88 | BELOW_50_AND_200 |
| QQQ | 2026-12-15 | 632.92 | 0.18 | -2.59 | -6.91 | -7.45 | -7.79 | 41.11 | 2.69 | 0.88 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-15 | 670.51 | 1.73 | 1.50 | 4.49 | 2.89 | 6.84 | 56.88 | 3.89 | 12.28 | 11.40 | ABOVE_50_AND_200 |
| AMZN | 2026-12-15 | 255.10 | 0.72 | -1.67 | -4.33 | -0.58 | 2.42 | 49.09 | 3.26 | 3.45 | 2.58 | BELOW_50_ABOVE_200 |
| MU | 2026-12-15 | 761.18 | 2.91 | 14.44 | -2.20 | -5.59 | -4.38 | 52.05 | 8.02 | 5.59 | 4.71 | BELOW_50_AND_200 |
| ORCL | 2026-12-15 | 107.91 | 9.45 | 11.05 | -13.91 | -9.91 | -27.70 | 49.13 | 6.51 | -6.12 | -7.00 | BELOW_50_AND_200 |
| SOFI | 2026-12-15 | 12.27 | -1.45 | -6.19 | -20.43 | -16.49 | -26.19 | 34.69 | 5.37 | -12.64 | -13.52 | BELOW_50_AND_200 |
| IAU | 2026-12-15 | 69.32 | 0.80 | -1.94 | -4.88 | -5.62 | -14.47 | 44.18 | 2.19 | 2.90 | 2.02 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-15 | 25.10 | 1.99 | 14.98 | 9.56 | 19.45 | ABOVE_50_AND_200 |
| ^TNX | 2026-12-15 | 4.86 | 0.08 | -2.82 | -5.65 | -3.19 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-15 | 76.28 | -1.60 | -7.30 | -13.87 | -15.08 | BELOW_50_AND_200 |
| GC=F | 2026-12-15 | 3707.10 | 0.47 | -2.37 | -4.61 | -5.47 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-15 | 105.91 | -0.01 | 1.12 | 2.42 | 2.70 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -1.06 | XLE, XOP, USO |
| semis_ai | 0.16 | SMH, SOXX |
| high_beta | 0.46 | IWM, ARKK, HIBL |
| rates | 0.16 | TLT, TBF, TBT |
| dollar | 0.03 | UUP |
| equity_hedges | -0.09 | SH, PSQ, SQQQ |
| housing_rates | -1.26 | XHB, ITB |
| defensives | 0.08 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | 1.08 | -34.68 | -38.56 | BELOW_50_AND_200 |
| ARKK | high_beta | 1.04 | -6.87 | -9.75 | BELOW_50_AND_200 |
| TBT | rates | 0.51 | -6.84 | -4.17 | BELOW_50_ABOVE_200 |
| SOXX | semis_ai | 0.40 | -13.01 | -14.77 | BELOW_50_AND_200 |
| XLU | defensives | 0.36 | -3.95 | -1.53 | BELOW_50_AND_200 |
| TBF | rates | 0.36 | -3.24 | -1.81 | BELOW_50_ABOVE_200 |
| SH | equity_hedges | 0.28 | 8.41 | 7.22 | ABOVE_50_AND_200 |
| UUP | dollar | 0.03 | 2.75 | 3.12 | ABOVE_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| ITB | housing_rates | -1.62 | -7.09 | -4.80 | BELOW_50_AND_200 |
| USO | energy | -1.35 | -12.20 | -13.18 | BELOW_50_AND_200 |
| XOP | energy | -0.98 | -16.58 | -15.40 | BELOW_50_AND_200 |
| XHB | housing_rates | -0.90 | -4.60 | -2.48 | BELOW_50_AND_200 |
| XLE | energy | -0.83 | -11.03 | -9.93 | BELOW_50_AND_200 |
| IWM | high_beta | -0.75 | -6.69 | -5.51 | BELOW_50_AND_200 |
| SQQQ | equity_hedges | -0.41 | 15.83 | 16.53 | ABOVE_50_AND_200 |
| TLT | rates | -0.38 | 3.33 | 1.86 | MIXED |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
