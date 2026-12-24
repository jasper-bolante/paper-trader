# Paper Trading Account — Performance Report

**➜ [Interactive dashboard](https://jasper-bolante.github.io/paper-trader/)** — hover/click any term to learn what it means, toggle the chart lines, and browse full trade history.

_Updated 2026-12-24 19:38 UTC · inception 2026-07-08 · drawdown state: **no_buys**_

![equity curve](docs/equity_curve.svg)

## Account

| | |
|---|---:|
| **Equity (net of tax reserve)** | **$18,914.20** |
| Total return since inception | -5.43% |
| S&P 500 benchmark (same $ , dividends reinvested) | $19,961.02 (-0.19%) |
| Positions value | $4,576.40 |
| Settled cash | $14,344.28 |
| Unsettled cash (T+1) | $11.68 |
| Tax reserve | $18.16 |

## Risk-adjusted metrics

| Metric | Portfolio | Benchmark |
|---|---:|---:|
| Total return | -5.49% | -0.37% |
| Annualized volatility | 11.84% | 18.33% |
| Sharpe (rf 4%) | -1.35 | -0.17 |
| Max drawdown | 10.59% | 10.96% |
| EOD observations | 113 | 113 |

## Positions

| Symbol | Qty | Avg basis | Last | Value | Unrealized | Stop |
|---|---:|---:|---:|---:|---:|---:|
| SPY | 5 | $743.10 | $740.08 | $3,700.40 | $-15.10 | — |
| TECH | 12 | $72.32 | $73.00 | $876.00 | $8.16 | $65.70 |

## Realized gains & tax

| Year | ST net (allowed) | LT net (allowed) | Wash-disallowed | 
|---|---:|---:|---:|
| 2026 | $-1,181.81 | $0.00 | $1,512.22 |

Dividends received: $121.09. Assumed rates: 24% short-term, 15% long-term, 15% dividends, no state tax.

## Recent decisions

- `2026-12-24T00:41` system — eod_complete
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

_Full decision log: `state/decisions.jsonl` · full history: `state/trader.db`_
