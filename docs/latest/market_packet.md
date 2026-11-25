# Market Packet — 2026-11-25T12:35:24.370551+08:00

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
| SPY | 2026-11-24 | 718.78 | -0.49 | -1.86 | -6.09 | -5.25 | -1.95 | 40.47 | 2.08 | 0.00 | 4.32 | BELOW_50_AND_200 |
| QQQ | 2026-11-24 | 638.10 | -1.99 | -2.87 | -10.40 | -9.93 | -6.63 | 39.45 | 3.27 | -4.32 | 0.00 | BELOW_50_AND_200 |
| META | 2026-11-24 | 589.82 | -1.30 | -4.69 | -6.46 | -12.45 | -6.05 | 40.24 | 4.06 | -0.37 | 3.94 | BELOW_50_AND_200 |
| AMZN | 2026-11-24 | 252.29 | -1.21 | -2.17 | 1.28 | -1.12 | 2.73 | 46.51 | 3.96 | 7.37 | 11.69 | BELOW_50_ABOVE_200 |
| MU | 2026-11-24 | 629.79 | -11.01 | -11.60 | -30.31 | -30.18 | -18.77 | 37.37 | 10.76 | -24.22 | -19.91 | BELOW_50_AND_200 |
| ORCL | 2026-11-24 | 109.50 | -3.68 | -4.78 | -13.14 | -16.35 | -28.30 | 40.89 | 7.66 | -7.05 | -2.73 | BELOW_50_AND_200 |
| SOFI | 2026-11-24 | 12.86 | -1.76 | -9.94 | -11.06 | -17.68 | -24.59 | 32.78 | 6.40 | -4.98 | -0.66 | BELOW_50_AND_200 |
| IAU | 2026-11-24 | 66.73 | -2.31 | -7.67 | -11.52 | -12.59 | -19.50 | 29.94 | 2.44 | -5.43 | -1.12 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-11-24 | 26.36 | -0.98 | 3.54 | 43.34 | 40.15 | ABOVE_50_AND_200 |
| ^TNX | 2026-11-24 | 4.90 | -0.28 | -3.90 | -1.64 | -3.35 | BELOW_50_ABOVE_200 |
| CL=F | 2026-11-24 | 80.72 | 0.69 | -6.15 | -20.68 | -13.41 | BELOW_50_AND_200 |
| GC=F | 2026-11-24 | 3551.30 | -2.74 | -8.10 | -12.06 | -12.98 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-11-24 | 103.97 | -0.33 | 0.46 | 1.97 | 1.86 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 1.04 | XLE, XOP, USO |
| semis_ai | -7.77 | SMH, SOXX |
| high_beta | -5.25 | IWM, ARKK, HIBL |
| rates | 0.11 | TLT, TBF, TBT |
| dollar | -0.50 | UUP |
| equity_hedges | 2.79 | SH, PSQ, SQQQ |
| housing_rates | 1.99 | XHB, ITB |
| defensives | 0.92 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | 5.92 | 26.78 | 24.25 | ABOVE_50_AND_200 |
| ITB | housing_rates | 2.42 | 6.33 | 5.96 | ABOVE_50_AND_200 |
| PSQ | equity_hedges | 1.93 | 10.21 | 9.56 | ABOVE_50_AND_200 |
| XLP | defensives | 1.66 | 4.46 | 6.00 | ABOVE_50_AND_200 |
| XHB | housing_rates | 1.56 | 3.40 | 2.78 | MIXED |
| USO | energy | 1.55 | -18.53 | -10.12 | BELOW_50_ABOVE_200 |
| XLE | energy | 0.97 | -13.20 | -6.27 | BELOW_50_ABOVE_200 |
| XOP | energy | 0.60 | -18.84 | -11.07 | BELOW_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | -13.54 | -39.83 | -45.11 | BELOW_50_AND_200 |
| SOXX | semis_ai | -8.27 | -21.55 | -22.91 | BELOW_50_AND_200 |
| SMH | semis_ai | -7.26 | -21.21 | -21.49 | BELOW_50_AND_200 |
| ARKK | high_beta | -2.74 | -17.57 | -18.27 | BELOW_50_AND_200 |
| UUP | dollar | -0.50 | 2.14 | 2.11 | ABOVE_50_AND_200 |
| TLT | rates | -0.24 | -0.23 | 1.73 | MIXED |
| TBF | rates | 0.16 | 0.08 | -1.90 | BELOW_50_ABOVE_200 |
| XLU | defensives | 0.18 | 2.00 | 3.30 | MIXED |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
