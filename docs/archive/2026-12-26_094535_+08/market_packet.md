# Market Packet — 2026-12-26T09:45:35.092454+08:00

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
| SPY | 2026-12-24 | 740.23 | 0.79 | 2.93 | 2.98 | 0.22 | 0.43 | 56.78 | 1.60 | 0.00 | -3.71 | ABOVE_50_AND_200 |
| QQQ | 2026-12-24 | 680.84 | 0.53 | 2.02 | 6.70 | 1.19 | -1.12 | 56.59 | 2.32 | 3.71 | 0.00 | MIXED |
| META | 2026-12-24 | 736.89 | 0.91 | 4.70 | 24.93 | 13.56 | 17.03 | 68.64 | 3.15 | 21.95 | 18.24 | ABOVE_50_AND_200 |
| AMZN | 2026-12-24 | 274.21 | 0.35 | 5.70 | 8.69 | 6.41 | 9.30 | 63.69 | 2.63 | 5.70 | 1.99 | ABOVE_50_AND_200 |
| MU | 2026-12-24 | 760.19 | -1.41 | -11.59 | 20.71 | -2.07 | -6.15 | 49.93 | 7.43 | 17.72 | 14.01 | BELOW_50_AND_200 |
| ORCL | 2026-12-24 | 120.04 | 1.88 | 0.03 | 9.63 | 2.73 | -18.91 | 58.15 | 5.19 | 6.64 | 2.93 | MIXED |
| SOFI | 2026-12-24 | 13.36 | 0.41 | 5.95 | 3.89 | -6.87 | -18.63 | 49.52 | 4.38 | 0.90 | -2.81 | BELOW_50_AND_200 |
| IAU | 2026-12-24 | 68.17 | 0.34 | -2.01 | 2.16 | -5.47 | -14.85 | 42.48 | 1.93 | -0.83 | -4.54 | BELOW_50_AND_200 |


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
| energy | 0.21 | XLE, XOP, USO |
| semis_ai | -0.81 | SMH, SOXX |
| high_beta | 0.58 | IWM, ARKK, HIBL |
| rates | 0.14 | TLT, TBF, TBT |
| dollar | -0.24 | UUP |
| equity_hedges | -0.82 | SH, PSQ, SQQQ |
| housing_rates | 0.38 | XHB, ITB |
| defensives | 0.75 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| XLE | energy | 0.88 | 2.70 | -2.11 | BELOW_50_ABOVE_200 |
| XOP | energy | 0.81 | -0.81 | -7.12 | BELOW_50_AND_200 |
| XLU | defensives | 0.78 | 0.67 | 1.22 | MIXED |
| XLP | defensives | 0.72 | -3.12 | -0.97 | BELOW_50_ABOVE_200 |
| HIBL | high_beta | 0.67 | 19.65 | -11.81 | BELOW_50_AND_200 |
| ARKK | high_beta | 0.60 | 14.44 | 2.04 | MIXED |
| TBT | rates | 0.54 | 2.37 | 1.10 | ABOVE_50_AND_200 |
| IWM | high_beta | 0.49 | 0.35 | -1.57 | BELOW_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | -1.42 | -21.72 | -11.95 | BELOW_50_AND_200 |
| USO | energy | -1.05 | 0.44 | -6.54 | BELOW_50_ABOVE_200 |
| SOXX | semis_ai | -0.96 | 10.22 | -3.23 | BELOW_50_AND_200 |
| SMH | semis_ai | -0.67 | 5.13 | -5.94 | BELOW_50_AND_200 |
| SH | equity_hedges | -0.63 | -3.74 | -1.31 | BELOW_50_AND_200 |
| PSQ | equity_hedges | -0.42 | -7.69 | -3.28 | BELOW_50_AND_200 |
| TLT | rates | -0.28 | -2.23 | -1.48 | BELOW_50_AND_200 |
| UUP | dollar | -0.24 | 0.17 | 0.51 | ABOVE_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
