# Market Packet — 2026-12-01T18:10:14.209108+08:00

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
| SPY | 2026-11-30 | 732.92 | 0.63 | 6.25 | -4.74 | -3.13 | -0.09 | 47.00 | 2.02 | 0.00 | 3.26 | BELOW_50_AND_200 |
| QQQ | 2026-11-30 | 658.15 | 1.10 | 8.17 | -7.99 | -6.57 | -3.78 | 46.16 | 3.11 | -3.26 | 0.00 | BELOW_50_AND_200 |
| META | 2026-11-30 | 633.47 | 0.72 | 12.95 | 1.43 | -5.55 | 0.99 | 51.40 | 3.96 | 6.17 | 9.43 | BELOW_50_ABOVE_200 |
| AMZN | 2026-11-30 | 258.74 | 1.82 | 4.83 | 6.13 | 1.36 | 5.04 | 51.50 | 3.95 | 10.87 | 14.13 | ABOVE_50_AND_200 |
| MU | 2026-11-30 | 690.46 | 6.73 | 16.14 | -26.10 | -21.75 | -11.37 | 44.44 | 9.69 | -21.36 | -18.10 | BELOW_50_AND_200 |
| ORCL | 2026-11-30 | 110.44 | 3.09 | 9.14 | -20.87 | -14.06 | -27.32 | 43.43 | 7.17 | -16.13 | -12.87 | BELOW_50_AND_200 |
| SOFI | 2026-11-30 | 13.48 | 0.82 | 8.01 | -23.45 | -12.52 | -20.47 | 39.14 | 5.91 | -18.72 | -15.46 | BELOW_50_AND_200 |
| IAU | 2026-11-30 | 68.12 | -0.61 | 2.85 | -9.86 | -9.81 | -17.43 | 36.35 | 2.42 | -5.12 | -1.86 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-01 | 21.37 | -2.69 | -18.93 | 1.04 | 8.41 | ABOVE_50_AND_200 |
| ^TNX | 2026-11-30 | 4.92 | -0.26 | 0.22 | -1.32 | -2.88 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-01 | 83.40 | 1.21 | 4.03 | -19.90 | -9.24 | BELOW_50_AND_200 |
| GC=F | 2026-12-01 | 3674.00 | 0.22 | 0.62 | -5.77 | -8.60 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-01 | 104.18 | -0.20 | -0.14 | 2.25 | 1.77 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 0.64 | XLE, XOP, USO |
| semis_ai | 2.47 | SMH, SOXX |
| high_beta | 3.46 | IWM, ARKK, HIBL |
| rates | -0.08 | TLT, TBF, TBT |
| dollar | 0.37 | UUP |
| equity_hedges | -1.65 | SH, PSQ, SQQQ |
| housing_rates | -2.09 | XHB, ITB |
| defensives | -0.99 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | 7.62 | -36.20 | -31.55 | BELOW_50_AND_200 |
| SOXX | semis_ai | 2.86 | -19.49 | -16.16 | BELOW_50_AND_200 |
| ARKK | high_beta | 2.83 | -16.87 | -12.35 | BELOW_50_AND_200 |
| SMH | semis_ai | 2.08 | -20.02 | -16.23 | BELOW_50_AND_200 |
| XOP | energy | 1.24 | -13.80 | -7.36 | BELOW_50_AND_200 |
| XLE | energy | 0.89 | -9.45 | -3.28 | BELOW_50_ABOVE_200 |
| UUP | dollar | 0.37 | 2.72 | 2.52 | ABOVE_50_AND_200 |
| TLT | rates | 0.30 | 0.02 | 1.73 | MIXED |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | -3.34 | 16.92 | 11.65 | MIXED |
| ITB | housing_rates | -2.48 | 4.52 | 6.05 | ABOVE_50_AND_200 |
| XHB | housing_rates | -1.69 | 1.46 | 3.84 | MIXED |
| XLP | defensives | -1.59 | 3.44 | 4.59 | ABOVE_50_AND_200 |
| PSQ | equity_hedges | -1.14 | 7.43 | 5.74 | ABOVE_50_AND_200 |
| SH | equity_hedges | -0.47 | 4.93 | 3.27 | MIXED |
| XLU | defensives | -0.39 | 0.97 | 3.35 | MIXED |
| TBF | rates | -0.35 | 0.08 | -1.59 | BELOW_50_ABOVE_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
