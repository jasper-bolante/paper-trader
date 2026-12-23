# Paper Trading Account — Performance Report

**➜ [Interactive dashboard](https://jasper-bolante.github.io/paper-trader/)** — hover/click any term to learn what it means, toggle the chart lines, and browse full trade history.

_Updated 2026-12-23 19:40 UTC · inception 2026-07-08 · drawdown state: **no_buys**_

![equity curve](docs/equity_curve.svg)

## Account

| | |
|---|---:|
| **Equity (net of tax reserve)** | **$18,877.90** |
| Total return since inception | -5.61% |
| S&P 500 benchmark (same $ , dividends reinvested) | $19,651.93 (-1.74%) |
| Positions value | $4,540.10 |
| Settled cash | $14,344.28 |
| Unsettled cash (T+1) | $11.68 |
| Tax reserve | $18.16 |

## Risk-adjusted metrics

| Metric | Portfolio | Benchmark |
|---|---:|---:|
| Total return | -5.78% | -1.91% |
| Annualized volatility | 11.94% | 18.42% |
| Sharpe (rf 4%) | -1.42 | -0.37 |
| Max drawdown | 10.59% | 10.96% |
| EOD observations | 111 | 111 |

## Positions

| Symbol | Qty | Avg basis | Last | Value | Unrealized | Stop |
|---|---:|---:|---:|---:|---:|---:|
| SPY | 5 | $743.10 | $732.82 | $3,664.10 | $-51.40 | — |
| TECH | 12 | $72.32 | $73.00 | $876.00 | $8.16 | $65.70 |

## Realized gains & tax

| Year | ST net (allowed) | LT net (allowed) | Wash-disallowed | 
|---|---:|---:|---:|
| 2026 | $-1,181.81 | $0.00 | $1,512.22 |

Dividends received: $121.09. Assumed rates: 24% short-term, 15% long-term, 15% dividends, no state tax.

## Recent decisions

- `2026-12-23T19:40` no_trade — no signals crossed action thresholds this hour
- `2026-12-23T19:40` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-23T00:40` system — eod_complete
- `2026-12-22T19:59` no_trade — no signals crossed action thresholds this hour
- `2026-12-22T19:59` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-21T21:48` system — eod_complete
- `2026-12-18T22:21` system — eod_complete
- `2026-12-18T18:19` no_trade — no signals crossed action thresholds this hour
- `2026-12-18T18:19` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-18T18:19` system **SPY** — cash settles on pay date; 15% dividend tax reserved
- `2026-12-17T22:59` system — eod_complete
- `2026-12-17T22:59` system — corporate_actions_synced
- `2026-12-17T18:35` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-17T18:35` exit sell **EL** — trailing stop 10%
- `2026-12-16T21:53` system — eod_complete

_Full decision log: `state/decisions.jsonl` · full history: `state/trader.db`_
