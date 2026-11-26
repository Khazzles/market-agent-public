# Market Packet — 2026-11-26T11:45:59.914192+08:00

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
| SPY | 2026-11-25 | 716.70 | -0.29 | -1.85 | -6.88 | -5.43 | -2.25 | 39.83 | 2.17 | 0.00 | 5.23 | BELOW_50_AND_200 |
| QQQ | 2026-11-25 | 633.93 | -0.65 | -3.88 | -12.11 | -10.34 | -7.25 | 38.58 | 3.40 | -5.23 | 0.00 | BELOW_50_AND_200 |
| META | 2026-11-25 | 609.89 | 3.40 | -1.05 | -1.66 | -9.30 | -2.81 | 45.70 | 4.16 | 5.22 | 10.45 | BELOW_50_AND_200 |
| AMZN | 2026-11-25 | 244.43 | -3.12 | -8.71 | -3.43 | -4.19 | -0.55 | 41.95 | 4.27 | 3.46 | 8.68 | BELOW_50_AND_200 |
| MU | 2026-11-25 | 601.25 | -4.53 | -14.75 | -35.26 | -32.86 | -22.57 | 35.68 | 11.44 | -28.38 | -23.16 | BELOW_50_AND_200 |
| ORCL | 2026-11-25 | 103.88 | -5.13 | -8.79 | -20.42 | -20.16 | -31.85 | 37.74 | 8.20 | -13.54 | -8.31 | BELOW_50_AND_200 |
| SOFI | 2026-11-25 | 13.07 | 1.63 | -7.37 | -20.30 | -15.93 | -23.18 | 34.94 | 6.53 | -13.42 | -8.20 | BELOW_50_AND_200 |
| IAU | 2026-11-25 | 67.16 | 0.64 | -4.00 | -12.01 | -11.72 | -18.85 | 31.75 | 2.57 | -5.13 | 0.09 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-11-25 | 28.29 | 7.32 | 15.19 | 61.47 | 48.73 | ABOVE_50_AND_200 |
| ^TNX | 2026-11-25 | 4.85 | -1.14 | -4.30 | -2.90 | -4.40 | BELOW_50_ABOVE_200 |
| CL=F | 2026-11-25 | 84.33 | 2.78 | 1.29 | -15.59 | -9.21 | BELOW_50_AND_200 |
| GC=F | 2026-11-25 | 3604.20 | 1.19 | -3.68 | -11.54 | -11.35 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-11-25 | 103.80 | -0.01 | -0.06 | 1.45 | 1.63 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 1.68 | XLE, XOP, USO |
| semis_ai | -0.75 | SMH, SOXX |
| high_beta | 0.21 | IWM, ARKK, HIBL |
| rates | -0.55 | TLT, TBF, TBT |
| dollar | -0.10 | UUP |
| equity_hedges | 0.97 | SH, PSQ, SQQQ |
| housing_rates | 2.63 | XHB, ITB |
| defensives | 0.47 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| USO | energy | 3.29 | -14.64 | -6.96 | BELOW_50_ABOVE_200 |
| ITB | housing_rates | 2.91 | 8.84 | 8.80 | ABOVE_50_AND_200 |
| XHB | housing_rates | 2.36 | 4.55 | 5.06 | MIXED |
| SQQQ | equity_hedges | 1.93 | 34.31 | 26.07 | ABOVE_50_AND_200 |
| XOP | energy | 1.00 | -16.04 | -9.94 | BELOW_50_AND_200 |
| TLT | rates | 0.92 | 0.75 | 2.63 | MIXED |
| XLE | energy | 0.74 | -10.72 | -5.48 | BELOW_50_ABOVE_200 |
| PSQ | equity_hedges | 0.67 | 12.38 | 10.09 | ABOVE_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| TBT | rates | -1.90 | -1.92 | -5.40 | BELOW_50_ABOVE_200 |
| SMH | semis_ai | -1.01 | -24.29 | -21.93 | BELOW_50_AND_200 |
| TBF | rates | -0.67 | -0.55 | -2.52 | BELOW_50_ABOVE_200 |
| SOXX | semis_ai | -0.50 | -24.87 | -22.93 | BELOW_50_AND_200 |
| ARKK | high_beta | -0.15 | -20.55 | -18.08 | BELOW_50_AND_200 |
| UUP | dollar | -0.10 | 1.65 | 1.92 | ABOVE_50_AND_200 |
| HIBL | high_beta | 0.14 | -44.80 | -44.48 | BELOW_50_AND_200 |
| SH | equity_hedges | 0.32 | 7.20 | 5.59 | ABOVE_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
