# Market Packet — 2026-12-04T18:48:06.644596+08:00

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
| SPY | 2026-12-03 | 739.18 | 0.04 | 3.14 | -2.01 | -2.05 | 0.65 | 49.64 | 1.78 | 0.00 | -0.10 | BELOW_50_ABOVE_200 |
| QQQ | 2026-12-03 | 672.16 | 0.89 | 6.03 | -1.91 | -3.98 | -1.87 | 50.36 | 2.77 | 0.10 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-03 | 627.51 | -2.91 | 2.89 | 1.04 | -5.60 | 0.04 | 49.23 | 3.84 | 3.05 | 2.96 | BELOW_50_ABOVE_200 |
| AMZN | 2026-12-03 | 258.78 | -1.41 | 5.87 | 3.23 | 1.21 | 4.68 | 51.04 | 3.81 | 5.24 | 5.14 | ABOVE_50_AND_200 |
| MU | 2026-12-03 | 761.10 | 5.78 | 26.59 | -10.99 | -11.74 | -2.91 | 50.81 | 8.38 | -8.98 | -9.08 | BELOW_50_AND_200 |
| ORCL | 2026-12-03 | 107.69 | 0.47 | 3.67 | -14.66 | -14.62 | -28.79 | 41.75 | 6.82 | -12.65 | -12.75 | BELOW_50_AND_200 |
| SOFI | 2026-12-03 | 13.48 | -2.18 | 3.14 | -19.62 | -11.42 | -20.05 | 40.07 | 5.45 | -17.61 | -17.70 | BELOW_50_AND_200 |
| IAU | 2026-12-03 | 70.28 | 2.15 | 4.65 | -4.60 | -6.02 | -14.43 | 45.55 | 2.28 | -2.59 | -2.69 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-04 | 20.47 | 10.89 | -14.03 | -27.36 | 2.85 | ABOVE_50_AND_200 |
| ^TNX | 2026-12-03 | 5.08 | 0.00 | 4.70 | 2.50 | 0.07 | ABOVE_50_AND_200 |
| CL=F | 2026-12-04 | 82.58 | -2.11 | -0.60 | -6.29 | -9.65 | BELOW_50_AND_200 |
| GC=F | 2026-12-04 | 3665.50 | -2.80 | 0.71 | -10.00 | -7.93 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-04 | 105.25 | 0.20 | 1.19 | 3.68 | 2.56 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -2.34 | XLE, XOP, USO |
| semis_ai | 3.68 | SMH, SOXX |
| high_beta | 1.64 | IWM, ARKK, HIBL |
| rates | -0.04 | TLT, TBF, TBT |
| dollar | 0.27 | UUP |
| equity_hedges | -1.19 | SH, PSQ, SQQQ |
| housing_rates | 0.39 | XHB, ITB |
| defensives | 0.18 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | 5.26 | -12.34 | -17.90 | BELOW_50_AND_200 |
| SOXX | semis_ai | 4.35 | -4.97 | -8.98 | BELOW_50_AND_200 |
| SMH | semis_ai | 3.02 | -9.52 | -11.14 | BELOW_50_AND_200 |
| XHB | housing_rates | 0.72 | 1.04 | 3.84 | MIXED |
| XLU | defensives | 0.34 | 2.83 | 5.33 | ABOVE_50_AND_200 |
| UUP | dollar | 0.27 | 3.55 | 2.94 | ABOVE_50_AND_200 |
| TLT | rates | 0.09 | -1.53 | -0.21 | BELOW_50_AND_200 |
| ITB | housing_rates | 0.05 | 1.19 | 3.89 | MIXED |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| USO | energy | -3.63 | -11.37 | -6.19 | BELOW_50_ABOVE_200 |
| SQQQ | equity_hedges | -2.70 | -3.16 | 3.29 | MIXED |
| XOP | energy | -2.11 | -10.14 | -7.04 | BELOW_50_AND_200 |
| XLE | energy | -1.27 | -5.77 | -2.43 | BELOW_50_ABOVE_200 |
| PSQ | equity_hedges | -0.88 | 0.82 | 3.00 | MIXED |
| TBT | rates | -0.25 | 2.90 | -0.40 | BELOW_50_ABOVE_200 |
| ARKK | high_beta | -0.24 | -7.11 | -7.39 | BELOW_50_AND_200 |
| IWM | high_beta | -0.09 | -1.10 | 0.18 | MIXED |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
