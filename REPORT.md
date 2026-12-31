# Paper Trading Account — Performance Report

**➜ [Interactive dashboard](https://jasper-bolante.github.io/paper-trader/)** — hover/click any term to learn what it means, toggle the chart lines, and browse full trade history.

_Updated 2026-12-31 20:39 UTC · inception 2026-07-08 · drawdown state: **no_buys**_

![equity curve](docs/equity_curve.svg)

## Account

| | |
|---|---:|
| **Equity (net of tax reserve)** | **$18,830.00** |
| Total return since inception | -5.85% |
| S&P 500 benchmark (same $ , dividends reinvested) | $19,679.71 (-1.60%) |
| Positions value | $4,492.20 |
| Settled cash | $14,344.28 |
| Unsettled cash (T+1) | $11.68 |
| Tax reserve | $18.16 |

## Risk-adjusted metrics

| Metric | Portfolio | Benchmark |
|---|---:|---:|
| Total return | -5.75% | -1.77% |
| Annualized volatility | 11.69% | 18.15% |
| Sharpe (rf 4%) | -1.40 | -0.35 |
| Max drawdown | 10.59% | 10.96% |
| EOD observations | 116 | 116 |

## Positions

| Symbol | Qty | Avg basis | Last | Value | Unrealized | Stop |
|---|---:|---:|---:|---:|---:|---:|
| SPY | 5 | $743.10 | $723.24 | $3,616.20 | $-99.30 | — |
| TECH | 12 | $72.32 | $73.00 | $876.00 | $8.16 | $65.70 |

## Realized gains & tax

| Year | ST net (allowed) | LT net (allowed) | Wash-disallowed | 
|---|---:|---:|---:|
| 2026 | $-1,181.81 | $0.00 | $1,512.22 |

Dividends received: $121.09. Assumed rates: 24% short-term, 15% long-term, 15% dividends, no state tax.

## Recent decisions

- `2026-12-31T20:39` no_trade — no signals crossed action thresholds this hour
- `2026-12-31T20:39` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-31T01:15` system — eod_complete
- `2026-12-30T20:24` no_trade — no signals crossed action thresholds this hour
- `2026-12-30T20:24` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-30T01:50` system — eod_complete
- `2026-12-29T20:55` no_trade — no signals crossed action thresholds this hour
- `2026-12-29T20:55` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-28T23:29` system — eod_complete
- `2026-12-24T19:38` system — eod_complete
- `2026-12-24T00:41` system — eod_complete
- `2026-12-23T19:40` no_trade — no signals crossed action thresholds this hour
- `2026-12-23T19:40` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-23T00:40` system — eod_complete
- `2026-12-22T19:59` no_trade — no signals crossed action thresholds this hour

_Full decision log: `state/decisions.jsonl` · full history: `state/trader.db`_
