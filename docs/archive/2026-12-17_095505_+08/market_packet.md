# Market Packet — 2026-12-17T09:55:05.461515+08:00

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
| SPY | 2026-12-15 | 688.57 | -1.27 | -4.94 | -8.72 | -7.67 | -6.37 | 31.32 | 1.88 | 0.00 | -0.87 | BELOW_50_AND_200 |
| QQQ | 2026-12-15 | 626.53 | -0.83 | -3.57 | -7.85 | -8.37 | -8.71 | 39.28 | 2.74 | 0.87 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-15 | 657.72 | -0.22 | -0.44 | 2.50 | 0.96 | 4.81 | 54.09 | 3.95 | 11.22 | 10.35 | ABOVE_50_AND_200 |
| AMZN | 2026-12-15 | 250.87 | -0.95 | -3.30 | -5.92 | -2.20 | 0.73 | 45.53 | 3.30 | 2.80 | 1.93 | BELOW_50_ABOVE_200 |
| MU | 2026-12-15 | 743.26 | 0.49 | 11.74 | -4.50 | -7.77 | -6.62 | 50.42 | 8.29 | 4.22 | 3.35 | BELOW_50_AND_200 |
| ORCL | 2026-12-15 | 108.32 | 9.86 | 11.46 | -13.59 | -9.57 | -27.42 | 49.49 | 6.66 | -4.86 | -5.74 | BELOW_50_AND_200 |
| SOFI | 2026-12-15 | 12.04 | -3.29 | -7.95 | -21.92 | -18.03 | -27.57 | 33.17 | 5.41 | -13.20 | -14.07 | BELOW_50_AND_200 |
| IAU | 2026-12-15 | 69.57 | 1.16 | -1.58 | -4.54 | -5.29 | -14.16 | 45.09 | 2.24 | 4.18 | 3.31 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-16 | 23.77 | -6.42 | 14.66 | -6.64 | 12.16 | ABOVE_50_AND_200 |
| ^TNX | 2026-12-16 | 4.89 | 1.16 | -0.85 | -4.41 | -2.40 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-16 | 79.15 | 4.04 | -3.49 | -7.66 | -11.68 | BELOW_50_AND_200 |
| GC=F | 2026-12-16 | 3690.10 | -1.28 | -2.94 | -4.23 | -5.68 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-16 | 106.49 | 0.73 | 1.76 | 2.84 | 3.17 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -2.09 | XLE, XOP, USO |
| semis_ai | -1.01 | SMH, SOXX |
| high_beta | -0.87 | IWM, ARKK, HIBL |
| rates | -0.03 | TLT, TBF, TBT |
| dollar | -0.13 | UUP |
| equity_hedges | 1.57 | SH, PSQ, SQQQ |
| housing_rates | -2.96 | XHB, ITB |
| defensives | -0.95 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | 2.55 | 19.27 | 19.91 | ABOVE_50_AND_200 |
| SH | equity_hedges | 1.29 | 9.51 | 8.28 | ABOVE_50_AND_200 |
| PSQ | equity_hedges | 0.87 | 7.64 | 8.06 | ABOVE_50_AND_200 |
| ARKK | high_beta | 0.46 | -7.40 | -10.25 | BELOW_50_AND_200 |
| TBT | rates | 0.03 | -7.29 | -4.62 | BELOW_50_ABOVE_200 |
| TLT | rates | -0.01 | 3.72 | 2.23 | MIXED |
| TBF | rates | -0.12 | -3.70 | -2.27 | BELOW_50_ABOVE_200 |
| UUP | dollar | -0.13 | 2.58 | 2.95 | ABOVE_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| ITB | housing_rates | -3.44 | -8.81 | -6.53 | BELOW_50_AND_200 |
| XHB | housing_rates | -2.48 | -6.13 | -4.01 | BELOW_50_AND_200 |
| XOP | energy | -2.33 | -17.71 | -16.53 | BELOW_50_AND_200 |
| XLE | energy | -2.26 | -12.32 | -11.21 | BELOW_50_AND_200 |
| USO | energy | -1.68 | -12.49 | -13.46 | BELOW_50_AND_200 |
| IWM | high_beta | -1.67 | -7.56 | -6.37 | BELOW_50_AND_200 |
| HIBL | high_beta | -1.42 | -36.30 | -40.06 | BELOW_50_AND_200 |
| XLP | defensives | -1.29 | -4.82 | -1.49 | BELOW_50_ABOVE_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
