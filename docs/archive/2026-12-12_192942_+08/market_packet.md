# Market Packet — 2026-12-12T19:29:42.471346+08:00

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
| SPY | 2026-12-11 | 705.29 | 0.25 | -3.13 | -7.18 | -5.83 | -4.09 | 36.79 | 1.84 | 0.00 | 0.04 | BELOW_50_AND_200 |
| QQQ | 2026-12-11 | 640.57 | 1.26 | -2.11 | -7.21 | -6.99 | -6.64 | 43.01 | 2.75 | -0.04 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-11 | 687.34 | 5.85 | 9.85 | 9.31 | 5.02 | 9.55 | 62.53 | 3.77 | 16.49 | 16.53 | ABOVE_50_AND_200 |
| AMZN | 2026-12-11 | 252.39 | 1.00 | -0.84 | -5.18 | -1.60 | 1.51 | 46.68 | 3.44 | 2.00 | 2.04 | BELOW_50_ABOVE_200 |
| MU | 2026-12-11 | 756.75 | 6.62 | 4.08 | -6.72 | -7.60 | -4.53 | 51.65 | 8.27 | 0.45 | 0.49 | BELOW_50_AND_200 |
| ORCL | 2026-12-11 | 97.18 | 0.43 | -0.35 | -24.30 | -19.91 | -35.08 | 37.37 | 6.96 | -17.13 | -17.09 | BELOW_50_AND_200 |
| SOFI | 2026-12-11 | 12.74 | 0.71 | -1.55 | -21.70 | -14.10 | -23.62 | 38.07 | 5.35 | -14.52 | -14.48 | BELOW_50_AND_200 |
| IAU | 2026-12-11 | 69.88 | 0.76 | -1.76 | -6.66 | -5.31 | -14.10 | 45.28 | 2.29 | 0.51 | 0.55 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-11 | 23.25 | -11.36 | 7.29 | 24.33 | 12.70 | ABOVE_50_AND_200 |
| ^TNX | 2026-12-11 | 4.88 | -0.93 | -2.77 | -2.30 | -3.13 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-11 | 77.20 | -5.75 | -7.16 | -10.78 | -14.57 | BELOW_50_AND_200 |
| GC=F | 2026-12-11 | 3743.70 | -0.06 | -1.05 | -6.42 | -4.98 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-11 | 105.51 | -0.15 | 0.58 | 2.53 | 2.46 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -5.34 | XLE, XOP, USO |
| semis_ai | 3.58 | SMH, SOXX |
| high_beta | 1.25 | IWM, ARKK, HIBL |
| rates | -0.21 | TLT, TBF, TBT |
| dollar | -0.33 | UUP |
| equity_hedges | -1.65 | SH, PSQ, SQQQ |
| housing_rates | 0.82 | XHB, ITB |
| defensives | -1.60 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SOXX | semis_ai | 3.89 | -13.93 | -13.74 | BELOW_50_AND_200 |
| HIBL | high_beta | 3.40 | -39.50 | -39.47 | BELOW_50_AND_200 |
| SMH | semis_ai | 3.27 | -15.77 | -15.68 | BELOW_50_AND_200 |
| XHB | housing_rates | 0.88 | -2.37 | 0.87 | MIXED |
| ITB | housing_rates | 0.75 | -4.07 | -0.12 | BELOW_50_AND_200 |
| ARKK | high_beta | 0.67 | -11.70 | -11.46 | BELOW_50_AND_200 |
| TLT | rates | 0.28 | 1.06 | 1.80 | MIXED |
| TBF | rates | -0.12 | -1.01 | -1.74 | BELOW_50_ABOVE_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| XOP | energy | -5.75 | -12.71 | -14.30 | BELOW_50_AND_200 |
| USO | energy | -5.47 | -8.91 | -12.86 | BELOW_50_AND_200 |
| XLE | energy | -4.81 | -7.18 | -8.63 | BELOW_50_AND_200 |
| SQQQ | equity_hedges | -3.54 | 17.04 | 14.25 | ABOVE_50_AND_200 |
| XLU | defensives | -2.50 | -4.59 | -2.46 | BELOW_50_AND_200 |
| PSQ | equity_hedges | -1.18 | 6.97 | 6.39 | ABOVE_50_AND_200 |
| TBT | rates | -0.78 | -2.52 | -4.11 | BELOW_50_ABOVE_200 |
| XLP | defensives | -0.70 | -2.37 | 0.40 | ABOVE_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
