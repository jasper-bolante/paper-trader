# Paper Trading Account — Performance Report

**➜ [Interactive dashboard](https://jasper-bolante.github.io/paper-trader/)** — hover/click any term to learn what it means, toggle the chart lines, and browse full trade history.

_Updated 2026-12-17 22:59 UTC · inception 2026-07-08 · drawdown state: **no_buys**_

![equity curve](docs/equity_curve.svg)

## Account

| | |
|---|---:|
| **Equity (net of tax reserve)** | **$18,799.22** |
| Total return since inception | -6.00% |
| S&P 500 benchmark (same $ , dividends reinvested) | $19,394.35 (-3.03%) |
| Positions value | $4,471.35 |
| Settled cash | $13,310.65 |
| Unsettled cash (T+1) | $1,033.63 |
| Tax reserve | $16.41 |

## Risk-adjusted metrics

| Metric | Portfolio | Benchmark |
|---|---:|---:|
| Total return | -6.07% | -3.20% |
| Annualized volatility | 12.10% | 18.56% |
| Sharpe (rf 4%) | -1.49 | -0.54 |
| Max drawdown | 10.59% | 10.96% |
| EOD observations | 108 | 108 |

## Positions

| Symbol | Qty | Avg basis | Last | Value | Unrealized | Stop |
|---|---:|---:|---:|---:|---:|---:|
| SPY | 5 | $743.10 | $719.07 | $3,595.35 | $-120.15 | — |
| TECH | 12 | $72.32 | $73.00 | $876.00 | $8.16 | $65.70 |

## Realized gains & tax

| Year | ST net (allowed) | LT net (allowed) | Wash-disallowed | 
|---|---:|---:|---:|
| 2026 | $-1,181.81 | $0.00 | $1,512.22 |

Dividends received: $109.41. Assumed rates: 24% short-term, 15% long-term, 15% dividends, no state tax.

## Recent decisions

- `2026-12-17T22:59` system — corporate_actions_synced
- `2026-12-17T18:35` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-17T18:35` exit sell **EL** — trailing stop 10%
- `2026-12-16T21:53` system — eod_complete
- `2026-12-15T15:21` no_trade — no signals crossed action thresholds this hour
- `2026-12-15T15:21` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-10T04:28` system — eod_complete
- `2026-12-09T00:16` system — eod_complete
- `2026-12-08T03:07` system — eod_complete
- `2026-12-04T21:35` system — eod_complete
- `2026-12-03T20:57` no_trade — no signals crossed action thresholds this hour
- `2026-12-03T20:57` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-03T16:01` no_trade — no signals crossed action thresholds this hour
- `2026-12-03T16:01` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-02T16:44` no_trade skip_entry — no entries: drawdown state 'no_buys'

_Full decision log: `state/decisions.jsonl` · full history: `state/trader.db`_
