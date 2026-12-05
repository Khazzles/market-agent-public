# Market Packet — 2026-12-05T11:04:27.648510+08:00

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
| SPY | 2026-12-04 | 728.08 | -1.50 | -0.03 | -5.05 | -3.42 | -0.89 | 44.75 | 1.81 | 0.00 | 0.37 | BELOW_50_AND_200 |
| QQQ | 2026-12-04 | 654.41 | -2.64 | 0.53 | -5.43 | -6.28 | -4.50 | 45.23 | 2.86 | -0.37 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-04 | 625.70 | -0.29 | -0.52 | -0.68 | -5.44 | -0.23 | 48.76 | 3.90 | 4.37 | 4.74 | BELOW_50_AND_200 |
| AMZN | 2026-12-04 | 254.52 | -1.65 | 0.16 | -4.33 | -0.50 | 2.85 | 48.03 | 3.79 | 0.72 | 1.10 | BELOW_50_ABOVE_200 |
| MU | 2026-12-04 | 727.08 | -4.47 | 12.39 | -8.57 | -14.99 | -7.44 | 47.85 | 8.69 | -3.52 | -3.14 | BELOW_50_AND_200 |
| ORCL | 2026-12-04 | 97.52 | -9.44 | -8.97 | -21.18 | -22.17 | -35.39 | 35.20 | 7.80 | -16.13 | -15.76 | BELOW_50_AND_200 |
| SOFI | 2026-12-04 | 12.94 | -4.01 | -3.22 | -25.55 | -14.54 | -23.11 | 36.24 | 5.63 | -20.50 | -20.12 | BELOW_50_AND_200 |
| IAU | 2026-12-04 | 71.13 | 1.21 | 3.78 | -6.86 | -4.65 | -13.28 | 48.58 | 2.24 | -1.81 | -1.44 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-04 | 21.67 | 17.39 | -8.99 | -23.10 | 8.75 | ABOVE_50_AND_200 |
| ^TNX | 2026-12-04 | 5.02 | -1.06 | 1.74 | 2.62 | -0.94 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-04 | 83.07 | -1.53 | -0.01 | -5.73 | -9.13 | BELOW_50_AND_200 |
| GC=F | 2026-12-04 | 3783.30 | 0.33 | 3.95 | -7.11 | -5.03 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-04 | 104.90 | -0.14 | 0.85 | 3.34 | 2.23 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | -0.45 | XLE, XOP, USO |
| semis_ai | -6.32 | SMH, SOXX |
| high_beta | -4.81 | IWM, ARKK, HIBL |
| rates | -0.50 | TLT, TBF, TBT |
| dollar | -0.10 | UUP |
| equity_hedges | 4.09 | SH, PSQ, SQQQ |
| housing_rates | 0.34 | XHB, ITB |
| defensives | 0.23 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | 8.07 | 7.65 | 11.04 | MIXED |
| PSQ | equity_hedges | 2.66 | 4.44 | 5.50 | ABOVE_50_AND_200 |
| SH | equity_hedges | 1.55 | 5.12 | 3.56 | ABOVE_50_AND_200 |
| XLP | defensives | 1.00 | 0.74 | 5.29 | ABOVE_50_AND_200 |
| TLT | rates | 0.80 | -1.53 | 0.56 | MIXED |
| ITB | housing_rates | 0.72 | -4.98 | 4.48 | ABOVE_50_AND_200 |
| XLE | energy | 0.13 | -0.96 | -2.31 | BELOW_50_ABOVE_200 |
| XHB | housing_rates | -0.05 | -4.21 | 3.66 | MIXED |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | -10.60 | -19.55 | -25.73 | BELOW_50_AND_200 |
| SOXX | semis_ai | -6.59 | -8.35 | -14.44 | BELOW_50_AND_200 |
| SMH | semis_ai | -6.05 | -12.59 | -16.00 | BELOW_50_AND_200 |
| ARKK | high_beta | -3.51 | -10.43 | -10.20 | BELOW_50_AND_200 |
| TBT | rates | -1.58 | 2.89 | -1.90 | BELOW_50_ABOVE_200 |
| USO | energy | -1.14 | -4.70 | -7.08 | BELOW_50_ABOVE_200 |
| TBF | rates | -0.73 | 1.61 | -0.67 | BELOW_50_ABOVE_200 |
| XLU | defensives | -0.54 | 1.83 | 4.52 | ABOVE_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
