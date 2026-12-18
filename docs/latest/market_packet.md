# Market Packet — 2026-12-18T08:59:29.647970+08:00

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
| SPY | 2026-12-17 | 719.14 | 3.30 | 2.22 | -1.82 | -3.20 | -2.24 | 47.99 | 1.90 | 0.00 | -3.40 | BELOW_50_AND_200 |
| QQQ | 2026-12-17 | 667.39 | 4.45 | 5.50 | 1.59 | -1.79 | -2.83 | 53.30 | 2.70 | 3.40 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-17 | 703.80 | 3.82 | 8.39 | 13.72 | 8.30 | 12.11 | 63.36 | 3.78 | 15.54 | 12.13 | ABOVE_50_AND_200 |
| AMZN | 2026-12-17 | 259.43 | 3.65 | 3.82 | 0.60 | 1.19 | 3.99 | 53.32 | 3.26 | 2.41 | -0.99 | ABOVE_50_AND_200 |
| MU | 2026-12-17 | 859.81 | 7.24 | 21.14 | 20.69 | 7.96 | 7.43 | 60.25 | 7.16 | 22.50 | 19.10 | ABOVE_50_AND_200 |
| ORCL | 2026-12-17 | 120.01 | 6.75 | 24.03 | 4.36 | 1.13 | -19.41 | 58.99 | 6.10 | 6.17 | 2.77 | MIXED |
| SOFI | 2026-12-17 | 12.61 | 5.26 | -0.32 | -11.69 | -13.34 | -23.84 | 40.86 | 5.25 | -9.88 | -13.28 | BELOW_50_AND_200 |
| IAU | 2026-12-17 | 69.57 | 1.22 | 0.32 | -3.74 | -4.84 | -13.88 | 45.83 | 2.20 | -1.92 | -5.33 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-17 | 20.38 | -14.26 | -22.30 | -17.02 | -4.28 | BELOW_50_ABOVE_200 |
| ^TNX | 2026-12-17 | 4.97 | 1.55 | 0.85 | -2.59 | -0.76 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-17 | 80.63 | 2.92 | -1.56 | -6.26 | -9.86 | BELOW_50_AND_200 |
| GC=F | 2026-12-17 | 3709.60 | 1.95 | -0.97 | -4.00 | -4.95 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-17 | 106.05 | -0.54 | 0.36 | 2.47 | 2.66 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 2.67 | XLE, XOP, USO |
| semis_ai | 8.53 | SMH, SOXX |
| high_beta | 8.86 | IWM, ARKK, HIBL |
| rates | 0.89 | TLT, TBF, TBT |
| dollar | -0.52 | UUP |
| equity_hedges | -6.97 | SH, PSQ, SQQQ |
| housing_rates | 0.29 | XHB, ITB |
| defensives | 1.08 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | 18.57 | -1.22 | -17.38 | BELOW_50_AND_200 |
| SOXX | semis_ai | 8.73 | 5.17 | -0.98 | BELOW_50_AND_200 |
| SMH | semis_ai | 8.33 | 1.78 | -4.52 | BELOW_50_AND_200 |
| ARKK | high_beta | 5.53 | 5.83 | -2.28 | BELOW_50_AND_200 |
| USO | energy | 2.78 | -3.01 | -7.34 | BELOW_50_ABOVE_200 |
| TBT | rates | 2.68 | -2.85 | -0.10 | BELOW_50_ABOVE_200 |
| XLE | energy | 2.62 | -7.37 | -8.19 | BELOW_50_AND_200 |
| XOP | energy | 2.60 | -11.75 | -13.33 | BELOW_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | -13.24 | -11.93 | -3.24 | BELOW_50_AND_200 |
| PSQ | equity_hedges | -4.39 | -2.44 | 0.74 | ABOVE_50_AND_200 |
| SH | equity_hedges | -3.28 | 1.77 | 3.22 | ABOVE_50_AND_200 |
| TLT | rates | -1.30 | 1.29 | -0.14 | BELOW_50_AND_200 |
| UUP | dollar | -0.52 | 2.71 | 3.02 | ABOVE_50_AND_200 |
| ITB | housing_rates | 0.04 | -7.38 | -7.34 | BELOW_50_AND_200 |
| XLP | defensives | 0.34 | -3.76 | -1.63 | BELOW_50_ABOVE_200 |
| XHB | housing_rates | 0.54 | -3.10 | -3.79 | BELOW_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
