# Market Packet — 2026-12-08T15:16:29.852960+08:00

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
| SPY | 2026-12-07 | 721.14 | -0.95 | -1.61 | -1.62 | -4.22 | -1.86 | 41.96 | 1.79 | 0.00 | -1.17 | BELOW_50_AND_200 |
| QQQ | 2026-12-07 | 644.16 | -1.57 | -2.13 | -0.45 | -7.49 | -6.02 | 42.54 | 2.84 | 1.17 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-07 | 650.60 | 3.98 | 2.70 | 7.52 | -1.37 | 3.74 | 55.11 | 3.85 | 9.14 | 7.97 | BELOW_50_ABOVE_200 |
| AMZN | 2026-12-07 | 255.26 | 0.29 | -1.34 | -1.90 | -0.25 | 3.05 | 48.59 | 3.61 | -0.28 | -1.46 | BELOW_50_ABOVE_200 |
| MU | 2026-12-07 | 678.12 | -6.73 | -1.79 | 3.31 | -19.96 | -13.81 | 43.90 | 9.42 | 4.93 | 3.76 | BELOW_50_AND_200 |
| ORCL | 2026-12-07 | 94.80 | -2.79 | -14.16 | -17.68 | -23.83 | -37.08 | 33.68 | 7.85 | -16.06 | -17.23 | BELOW_50_AND_200 |
| SOFI | 2026-12-07 | 12.69 | -1.93 | -5.86 | -20.89 | -15.76 | -24.45 | 34.59 | 5.52 | -19.27 | -20.44 | BELOW_50_AND_200 |
| IAU | 2026-12-07 | 71.05 | -0.11 | 4.30 | -7.73 | -4.51 | -13.24 | 48.30 | 2.16 | -6.11 | -7.28 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-07 | 23.26 | 7.34 | 5.92 | -9.28 | 15.89 | ABOVE_50_AND_200 |
| ^TNX | 2026-12-07 | 5.00 | -0.36 | 1.65 | 3.45 | -1.23 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-08 | 81.04 | -0.67 | -6.21 | -10.78 | -10.91 | BELOW_50_AND_200 |
| GC=F | 2026-12-08 | 3813.90 | 0.77 | 5.13 | -6.41 | -3.83 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-08 | 104.64 | 0.00 | -0.07 | 2.29 | 1.84 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -1.19 | XLE, XOP, USO |
| semis_ai | -4.07 | SMH, SOXX |
| high_beta | -4.85 | IWM, ARKK, HIBL |
| rates | -0.03 | TLT, TBF, TBT |
| dollar | -0.27 | UUP |
| equity_hedges | 2.51 | SH, PSQ, SQQQ |
| housing_rates | -1.06 | XHB, ITB |
| defensives | -0.37 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | 4.87 | -5.31 | 15.69 | MIXED |
| PSQ | equity_hedges | 1.66 | -0.14 | 6.95 | ABOVE_50_AND_200 |
| SH | equity_hedges | 1.00 | 1.71 | 4.44 | ABOVE_50_AND_200 |
| TLT | rates | 0.15 | -1.59 | 0.68 | MIXED |
| TBF | rates | -0.12 | 1.78 | -0.75 | BELOW_50_ABOVE_200 |
| TBT | rates | -0.13 | 3.28 | -1.94 | BELOW_50_ABOVE_200 |
| XLP | defensives | -0.18 | 1.32 | 4.85 | ABOVE_50_AND_200 |
| UUP | dollar | -0.27 | 3.49 | 2.37 | ABOVE_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | -10.47 | -4.52 | -32.54 | BELOW_50_AND_200 |
| SOXX | semis_ai | -4.17 | -0.03 | -17.40 | BELOW_50_AND_200 |
| SMH | semis_ai | -3.96 | -5.45 | -18.76 | BELOW_50_AND_200 |
| ARKK | high_beta | -2.49 | -4.03 | -11.98 | BELOW_50_AND_200 |
| USO | energy | -2.24 | -8.60 | -9.01 | BELOW_50_ABOVE_200 |
| IWM | high_beta | -1.58 | 0.17 | -1.61 | BELOW_50_AND_200 |
| ITB | housing_rates | -1.28 | -4.60 | 3.03 | MIXED |
| XHB | housing_rates | -0.84 | -1.67 | 2.71 | MIXED |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
