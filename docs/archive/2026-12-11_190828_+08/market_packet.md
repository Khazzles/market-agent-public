# Market Packet — 2026-12-11T19:08:28.581970+08:00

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
| SPY | 2026-12-10 | 703.50 | -2.93 | -4.83 | -6.19 | -6.21 | -4.32 | 35.71 | 1.88 | 0.00 | 0.06 | BELOW_50_AND_200 |
| QQQ | 2026-12-10 | 632.60 | -3.23 | -5.89 | -6.25 | -8.42 | -7.78 | 40.09 | 2.83 | -0.06 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-10 | 649.34 | -0.28 | 3.48 | 1.24 | -0.91 | 3.52 | 54.02 | 3.84 | 7.43 | 7.49 | BELOW_50_ABOVE_200 |
| AMZN | 2026-12-10 | 249.89 | -2.97 | -3.44 | -7.75 | -2.54 | 0.60 | 44.55 | 3.56 | -1.56 | -1.50 | BELOW_50_ABOVE_200 |
| MU | 2026-12-10 | 709.77 | -3.97 | -6.74 | -2.12 | -14.05 | -10.27 | 47.45 | 8.90 | 4.07 | 4.13 | BELOW_50_AND_200 |
| ORCL | 2026-12-10 | 96.76 | -2.61 | -10.15 | -17.99 | -20.79 | -35.47 | 36.88 | 7.21 | -11.80 | -11.74 | BELOW_50_AND_200 |
| SOFI | 2026-12-10 | 12.65 | -5.10 | -6.16 | -22.72 | -15.06 | -24.31 | 37.01 | 5.49 | -16.53 | -16.48 | BELOW_50_AND_200 |
| IAU | 2026-12-10 | 69.35 | -4.09 | -1.32 | -8.44 | -6.25 | -14.90 | 43.36 | 2.39 | -2.25 | -2.19 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-11 | 25.73 | -1.91 | 18.74 | 37.59 | 24.43 | ABOVE_50_AND_200 |
| ^TNX | 2026-12-10 | 4.93 | -0.16 | -2.90 | -1.08 | -2.35 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-11 | 77.20 | -5.75 | -7.16 | -10.78 | -14.57 | BELOW_50_AND_200 |
| GC=F | 2026-12-11 | 3751.50 | 0.15 | -0.84 | -6.22 | -4.79 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-11 | 105.07 | -0.57 | 0.16 | 2.10 | 2.04 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -1.38 | XLE, XOP, USO |
| semis_ai | -5.07 | SMH, SOXX |
| high_beta | -10.65 | IWM, ARKK, HIBL |
| rates | -0.33 | TLT, TBF, TBT |
| dollar | 1.17 | UUP |
| equity_hedges | 5.29 | SH, PSQ, SQQQ |
| housing_rates | -3.83 | XHB, ITB |
| defensives | -1.77 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | 9.70 | 12.95 | 19.21 | ABOVE_50_AND_200 |
| PSQ | equity_hedges | 3.20 | 5.74 | 7.96 | ABOVE_50_AND_200 |
| SH | equity_hedges | 2.98 | 6.62 | 6.61 | ABOVE_50_AND_200 |
| UUP | dollar | 1.17 | 3.84 | 3.26 | ABOVE_50_AND_200 |
| TLT | rates | 0.59 | 0.83 | 1.62 | MIXED |
| USO | energy | -0.65 | -3.62 | -8.08 | BELOW_50_ABOVE_200 |
| TBF | rates | -0.74 | -1.28 | -1.72 | BELOW_50_ABOVE_200 |
| TBT | rates | -0.86 | -1.67 | -3.56 | BELOW_50_ABOVE_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | -24.40 | -35.95 | -42.47 | BELOW_50_AND_200 |
| SMH | semis_ai | -5.11 | -14.50 | -18.96 | BELOW_50_AND_200 |
| SOXX | semis_ai | -5.02 | -12.18 | -17.59 | BELOW_50_AND_200 |
| ARKK | high_beta | -4.48 | -10.73 | -12.47 | BELOW_50_AND_200 |
| ITB | housing_rates | -3.87 | -5.51 | -0.77 | BELOW_50_AND_200 |
| XHB | housing_rates | -3.78 | -3.29 | 0.07 | MIXED |
| IWM | high_beta | -3.05 | -5.86 | -4.05 | BELOW_50_AND_200 |
| XLU | defensives | -1.92 | -1.94 | 0.13 | MIXED |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
