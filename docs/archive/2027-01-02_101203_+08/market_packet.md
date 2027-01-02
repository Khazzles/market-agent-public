# Market Packet — 2027-01-02T10:12:03.125804+08:00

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
| SPY | 2026-12-31 | 723.41 | -0.85 | -1.50 | -2.12 | -1.68 | -2.02 | 47.52 | 1.50 | 0.00 | -1.00 | BELOW_50_AND_200 |
| QQQ | 2026-12-31 | 662.52 | -1.06 | -2.18 | -1.12 | -0.98 | -3.98 | 48.94 | 2.17 | 1.00 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-31 | 703.13 | -0.29 | -3.71 | 8.51 | 8.31 | 11.35 | 56.26 | 3.00 | 10.63 | 9.63 | ABOVE_50_AND_200 |
| AMZN | 2026-12-31 | 270.02 | -0.67 | -1.18 | 2.87 | 4.30 | 7.10 | 57.92 | 2.35 | 4.99 | 3.99 | ABOVE_50_AND_200 |
| MU | 2026-12-31 | 680.03 | -2.61 | -11.80 | -7.05 | -10.61 | -16.62 | 41.47 | 7.34 | -4.93 | -5.93 | BELOW_50_AND_200 |
| ORCL | 2026-12-31 | 111.04 | -2.10 | -5.75 | 1.66 | -3.89 | -24.56 | 47.35 | 5.22 | 3.77 | 2.77 | BELOW_50_AND_200 |
| SOFI | 2026-12-31 | 12.65 | -0.39 | -4.92 | -8.66 | -10.91 | -22.50 | 41.85 | 4.23 | -6.55 | -7.55 | BELOW_50_AND_200 |
| IAU | 2026-12-31 | 67.07 | 1.47 | -1.28 | -1.08 | -5.82 | -15.63 | 40.85 | 1.86 | 1.04 | 0.04 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-31 | 17.69 | 5.17 | 12.82 | -8.15 | -16.66 | BELOW_50_AND_200 |
| ^TNX | 2026-12-31 | 5.20 | 2.85 | 3.42 | 2.89 | 4.29 | ABOVE_50_AND_200 |
| CL=F | 2026-12-31 | 80.87 | 5.91 | -0.52 | -6.41 | -6.57 | BELOW_50_AND_200 |
| GC=F | 2026-12-31 | 3596.70 | 1.79 | -0.61 | -0.85 | -5.42 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-31 | 107.44 | 0.41 | 1.01 | 2.60 | 3.22 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 1.78 | XLE, XOP, USO |
| semis_ai | -1.48 | SMH, SOXX |
| high_beta | -1.96 | IWM, ARKK, HIBL |
| rates | 1.08 | TLT, TBF, TBT |
| dollar | 0.53 | UUP |
| equity_hedges | 1.82 | SH, PSQ, SQQQ |
| housing_rates | -1.51 | XHB, ITB |
| defensives | -0.57 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| USO | energy | 4.56 | -5.09 | -5.01 | BELOW_50_ABOVE_200 |
| TBT | rates | 3.35 | 4.11 | 6.08 | ABOVE_50_AND_200 |
| SQQQ | equity_hedges | 3.32 | -1.17 | -4.73 | BELOW_50_AND_200 |
| TBF | rates | 1.62 | 1.35 | 2.41 | ABOVE_50_AND_200 |
| PSQ | equity_hedges | 1.16 | -0.26 | -0.76 | BELOW_50_ABOVE_200 |
| SH | equity_hedges | 0.98 | 1.31 | 0.83 | ABOVE_50_AND_200 |
| XOP | energy | 0.67 | -5.27 | -5.12 | BELOW_50_AND_200 |
| UUP | dollar | 0.53 | 0.70 | 1.72 | ABOVE_50_AND_200 |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| HIBL | high_beta | -4.12 | -21.32 | -17.55 | BELOW_50_AND_200 |
| TLT | rates | -1.74 | -2.62 | -3.72 | BELOW_50_AND_200 |
| XHB | housing_rates | -1.60 | -9.86 | -7.80 | BELOW_50_AND_200 |
| SOXX | semis_ai | -1.56 | -6.34 | -5.92 | BELOW_50_AND_200 |
| ITB | housing_rates | -1.41 | -14.65 | -11.44 | BELOW_50_AND_200 |
| SMH | semis_ai | -1.40 | -7.73 | -7.98 | BELOW_50_AND_200 |
| IWM | high_beta | -0.96 | -5.65 | -4.30 | BELOW_50_AND_200 |
| XLU | defensives | -0.88 | -2.89 | -1.52 | BELOW_50_AND_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
