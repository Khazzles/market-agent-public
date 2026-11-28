# Market Packet — 2026-11-28T11:30:42.206682+08:00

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
| SPY | 2026-11-27 | 728.32 | 1.62 | 1.74 | -5.70 | -3.81 | -0.68 | 45.04 | 2.11 | 0.00 | 4.59 | BELOW_50_AND_200 |
| QQQ | 2026-11-27 | 650.99 | 2.69 | 0.92 | -10.28 | -7.76 | -4.78 | 44.01 | 3.26 | -4.59 | 0.00 | BELOW_50_AND_200 |
| META | 2026-11-27 | 628.96 | 3.13 | 5.49 | 2.69 | -6.31 | 0.26 | 50.34 | 4.05 | 8.38 | 12.97 | BELOW_50_ABOVE_200 |
| AMZN | 2026-11-27 | 254.12 | 3.96 | -1.26 | -0.19 | -0.41 | 3.29 | 48.64 | 4.12 | 5.51 | 10.10 | BELOW_50_ABOVE_200 |
| MU | 2026-11-27 | 646.95 | 7.60 | -6.30 | -34.20 | -27.22 | -16.81 | 40.33 | 10.46 | -28.51 | -23.92 | BELOW_50_AND_200 |
| ORCL | 2026-11-27 | 107.13 | 3.13 | -3.11 | -25.88 | -17.11 | -29.61 | 40.59 | 7.63 | -20.19 | -15.60 | BELOW_50_AND_200 |
| SOFI | 2026-11-27 | 13.37 | 2.30 | -1.18 | -22.00 | -13.63 | -21.25 | 38.01 | 6.19 | -16.30 | -11.71 | BELOW_50_AND_200 |
| IAU | 2026-11-27 | 68.54 | 2.05 | -0.26 | -10.49 | -9.59 | -17.05 | 37.33 | 2.49 | -4.79 | -0.20 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-11-27 | 23.81 | -11.16 | -33.66 | 38.43 | 22.56 | ABOVE_50_AND_200 |
| ^TNX | 2026-11-27 | 4.94 | 1.82 | -2.30 | -2.16 | -2.66 | BELOW_50_ABOVE_200 |
| CL=F | 2026-11-27 | 83.08 | -0.72 | -0.16 | -19.17 | -10.18 | BELOW_50_AND_200 |
| GC=F | 2026-11-27 | 3668.50 | 3.75 | -0.46 | -9.46 | -9.41 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-11-27 | 104.01 | 0.33 | 0.11 | 1.78 | 1.77 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 0.30 | XLE, XOP, USO |
| semis_ai | 4.46 | SMH, SOXX |
| high_beta | 5.76 | IWM, ARKK, HIBL |
| rates | 0.77 | TLT, TBF, TBT |
| dollar | 0.41 | UUP |
| equity_hedges | -3.96 | SH, PSQ, SQQQ |
| housing_rates | 0.60 | XHB, ITB |
| defensives | 0.34 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | 12.29 | -40.80 | -37.03 | BELOW_50_AND_200 |
| SOXX | semis_ai | 4.76 | -22.94 | -18.89 | BELOW_50_AND_200 |
| SMH | semis_ai | 4.17 | -22.48 | -18.31 | BELOW_50_AND_200 |
| ARKK | high_beta | 3.18 | -19.30 | -15.12 | BELOW_50_AND_200 |
| TBT | rates | 2.17 | -1.18 | -3.35 | BELOW_50_ABOVE_200 |
| IWM | high_beta | 1.83 | -2.67 | -1.13 | BELOW_50_AND_200 |
| TBF | rates | 1.30 | -0.16 | -1.25 | BELOW_50_ABOVE_200 |
| XLE | energy | 1.26 | -9.90 | -4.20 | BELOW_50_ABOVE_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | -7.74 | 26.13 | 15.89 | MIXED |
| PSQ | equity_hedges | -2.55 | 10.21 | 7.12 | ABOVE_50_AND_200 |
| SH | equity_hedges | -1.59 | 5.85 | 3.83 | ABOVE_50_AND_200 |
| USO | energy | -1.52 | -17.29 | -8.15 | BELOW_50_ABOVE_200 |
| TLT | rates | -1.18 | 0.35 | 1.43 | MIXED |
| XLU | defensives | 0.28 | 2.92 | 3.87 | MIXED |
| ITB | housing_rates | 0.38 | 10.92 | 8.96 | ABOVE_50_AND_200 |
| UUP | dollar | 0.41 | 2.27 | 2.24 | ABOVE_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
