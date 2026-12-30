# Market Packet — 2026-12-30T10:13:47.383517+08:00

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
| SPY | 2026-12-28 | 738.58 | -0.22 | 1.54 | 3.05 | 0.09 | 0.16 | 55.86 | 1.48 | 0.00 | -4.00 | ABOVE_50_AND_200 |
| QQQ | 2026-12-28 | 678.67 | -0.32 | 0.11 | 7.06 | 1.01 | -1.49 | 55.70 | 2.16 | 4.00 | 0.00 | MIXED |
| META | 2026-12-28 | 729.11 | -1.06 | 2.34 | 19.55 | 12.39 | 15.71 | 65.64 | 2.97 | 16.49 | 12.49 | ABOVE_50_AND_200 |
| AMZN | 2026-12-28 | 274.04 | -0.06 | 3.65 | 12.11 | 6.18 | 9.09 | 63.48 | 2.40 | 9.06 | 5.06 | ABOVE_50_AND_200 |
| MU | 2026-12-28 | 746.26 | -1.83 | -7.45 | 24.12 | -3.40 | -8.07 | 48.40 | 7.20 | 21.07 | 17.06 | BELOW_50_AND_200 |
| ORCL | 2026-12-28 | 117.71 | -1.94 | -2.28 | 13.31 | 1.02 | -20.37 | 55.23 | 5.07 | 10.26 | 6.26 | MIXED |
| SOFI | 2026-12-28 | 13.15 | -1.57 | 0.15 | 0.61 | -8.09 | -19.80 | 47.15 | 4.31 | -2.44 | -6.45 | BELOW_50_AND_200 |
| IAU | 2026-12-28 | 67.48 | -1.01 | -1.49 | 0.48 | -6.14 | -15.56 | 40.05 | 1.88 | -2.58 | -6.58 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-29 | 15.55 | 0.78 | -8.53 | -34.69 | -26.70 | BELOW_50_AND_200 |
| ^TNX | 2026-12-29 | 5.06 | 0.56 | 1.08 | 2.59 | 1.56 | ABOVE_50_AND_200 |
| CL=F | 2026-12-29 | 78.24 | -2.07 | -4.52 | -5.83 | -10.59 | BELOW_50_AND_200 |
| GC=F | 2026-12-29 | 3561.50 | -1.15 | -2.05 | -2.15 | -6.92 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-29 | 106.79 | 0.36 | 0.59 | 2.67 | 2.80 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -0.12 | XLE, XOP, USO |
| semis_ai | 0.66 | SMH, SOXX |
| high_beta | -1.19 | IWM, ARKK, HIBL |
| rates | 0.14 | TLT, TBF, TBT |
| dollar | 0.34 | UUP |
| equity_hedges | 0.48 | SH, PSQ, SQQQ |
| housing_rates | -0.05 | XHB, ITB |
| defensives | 0.09 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | 0.97 | -22.46 | -11.19 | BELOW_50_AND_200 |
| SMH | semis_ai | 0.72 | 6.96 | -4.84 | BELOW_50_AND_200 |
| SOXX | semis_ai | 0.60 | 11.43 | -2.26 | BELOW_50_AND_200 |
| TBT | rates | 0.41 | 4.77 | 1.54 | ABOVE_50_AND_200 |
| XLE | energy | 0.35 | 2.30 | -1.63 | BELOW_50_ABOVE_200 |
| UUP | dollar | 0.34 | 0.61 | 0.79 | ABOVE_50_AND_200 |
| XLP | defensives | 0.31 | -3.26 | -0.71 | BELOW_50_ABOVE_200 |
| PSQ | equity_hedges | 0.30 | -8.02 | -3.06 | BELOW_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | -1.70 | 17.46 | -12.32 | BELOW_50_AND_200 |
| ARKK | high_beta | -1.54 | 12.84 | 0.72 | MIXED |
| USO | energy | -0.38 | -3.14 | -6.62 | BELOW_50_ABOVE_200 |
| XOP | energy | -0.32 | -2.11 | -7.10 | BELOW_50_AND_200 |
| IWM | high_beta | -0.32 | -0.62 | -1.83 | BELOW_50_AND_200 |
| XLU | defensives | -0.14 | 0.05 | 0.99 | MIXED |
| XHB | housing_rates | -0.09 | -7.66 | -4.17 | BELOW_50_AND_200 |
| ITB | housing_rates | -0.01 | -14.04 | -7.71 | BELOW_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
