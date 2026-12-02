# Market Packet — 2026-12-03T01:01:01.480665+08:00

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
| SPY | 2026-12-02 | 738.93 | -0.02 | 2.80 | -1.75 | -2.16 | 0.65 | 49.53 | 1.84 | 0.00 | 0.48 | BELOW_50_ABOVE_200 |
| QQQ | 2026-12-02 | 665.87 | -0.62 | 4.35 | -2.23 | -5.07 | -2.74 | 48.45 | 2.87 | -0.48 | 0.00 | BELOW_50_AND_200 |
| META | 2026-12-02 | 644.04 | -0.61 | 9.19 | 6.15 | -3.44 | 2.67 | 53.66 | 3.77 | 7.90 | 8.38 | BELOW_50_ABOVE_200 |
| AMZN | 2026-12-02 | 262.93 | 0.17 | 4.22 | 7.04 | 2.90 | 6.47 | 54.03 | 3.81 | 8.79 | 9.28 | ABOVE_50_AND_200 |
| MU | 2026-12-02 | 729.55 | -0.28 | 15.84 | -12.48 | -16.03 | -6.74 | 47.91 | 8.83 | -10.73 | -10.25 | BELOW_50_AND_200 |
| ORCL | 2026-12-02 | 106.71 | -2.31 | -2.55 | -10.49 | -15.89 | -29.55 | 40.94 | 7.01 | -8.74 | -8.26 | BELOW_50_AND_200 |
| SOFI | 2026-12-02 | 13.86 | 0.09 | 7.80 | -16.49 | -9.28 | -17.93 | 43.05 | 5.46 | -14.74 | -14.25 | BELOW_50_AND_200 |
| IAU | 2026-12-02 | 68.47 | 0.98 | 2.60 | -7.67 | -8.69 | -16.76 | 38.48 | 2.29 | -5.92 | -5.43 | BELOW_50_AND_200 |


## Macro Proxy Evidence

| Proxy | As Of | Close | 1D % | 5D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^VIX | 2026-12-02 | 18.81 | -2.34 | -33.51 | -9.70 | -4.73 | BELOW_50_AND_200 |
| ^TNX | 2026-12-02 | 5.07 | 0.36 | 3.43 | 3.64 | -0.02 | BELOW_50_ABOVE_200 |
| CL=F | 2026-12-02 | 86.59 | 0.21 | 5.53 | -10.23 | -5.67 | BELOW_50_AND_200 |
| GC=F | 2026-12-02 | 3672.50 | 1.23 | 3.11 | -7.48 | -8.30 | BELOW_50_AND_200 |
| DX-Y.NYB | 2026-12-02 | 104.85 | 0.13 | 1.01 | 3.05 | 2.33 | ABOVE_50_AND_200 |


## Factor Group Evidence

| Group | Avg 1D % | Members |
| --- | --- | --- |
| energy | 0.92 | XLE, XOP, USO |
| semis_ai | -2.39 | SMH, SOXX |
| high_beta | -0.30 | IWM, ARKK, HIBL |
| rates | 0.09 | TLT, TBF, TBT |
| dollar | 0.23 | UUP |
| equity_hedges | 0.80 | SH, PSQ, SQQQ |
| housing_rates | 0.22 | XHB, ITB |
| defensives | 1.40 | XLP, XLU |


## Top Adjacent Daily Winners

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SQQQ | equity_hedges | 1.78 | -2.15 | 6.71 | MIXED |
| XLU | defensives | 1.57 | 2.08 | 5.41 | ABOVE_50_AND_200 |
| XLE | energy | 1.28 | -4.98 | -0.76 | BELOW_50_ABOVE_200 |
| XLP | defensives | 1.22 | 0.88 | 4.64 | ABOVE_50_AND_200 |
| XOP | energy | 1.13 | -8.47 | -4.42 | BELOW_50_ABOVE_200 |
| ARKK | high_beta | 0.70 | -5.86 | -8.07 | BELOW_50_AND_200 |
| PSQ | equity_hedges | 0.63 | 1.19 | 4.14 | ABOVE_50_AND_200 |
| IWM | high_beta | 0.47 | -0.83 | 0.18 | MIXED |


## Top Adjacent Daily Losers

| Ticker | Group | 1D % | 21D % | vs SMA50 % | Regime |
| --- | --- | --- | --- | --- | --- |
| SOXX | semis_ai | -2.42 | -6.52 | -13.10 | BELOW_50_AND_200 |
| SMH | semis_ai | -2.36 | -10.27 | -14.04 | BELOW_50_AND_200 |
| HIBL | high_beta | -2.08 | -12.64 | -22.75 | BELOW_50_AND_200 |
| SH | equity_hedges | -0.00 | 1.54 | 2.15 | MIXED |
| TLT | rates | 0.04 | -2.23 | -0.18 | BELOW_50_AND_200 |
| ITB | housing_rates | 0.05 | -2.19 | 4.26 | ABOVE_50_AND_200 |
| TBF | rates | 0.06 | 2.34 | -0.05 | BELOW_50_ABOVE_200 |
| TBT | rates | 0.18 | 4.30 | -0.42 | BELOW_50_ABOVE_200 |


## Downstream Manager Prompt

Use this packet as evidence only. Run ENUM, factor decomposition, current-universe analysis, adjacency scan, cross-impact map, asymmetry engine, red-team, supervisor QC, close loops, and final decision matrix. Mark stale/missing data as UNK. Do not infer portfolio sizes or holdings.
