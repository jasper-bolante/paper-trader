# Paper Trading Account — Performance Report

**➜ [Interactive dashboard](https://jasper-bolante.github.io/paper-trader/)** — hover/click any term to learn what it means, toggle the chart lines, and browse full trade history.

_Updated 2026-12-03 16:01 UTC · inception 2026-07-08 · drawdown state: **no_buys**_

![equity curve](docs/equity_curve.svg)

## Account

| | |
|---|---:|
| **Equity (net of tax reserve)** | **$19,026.99** |
| Total return since inception | -4.87% |
| S&P 500 benchmark (same $ , dividends reinvested) | $19,768.71 (-1.16%) |
| Positions value | $5,732.75 |
| Settled cash | $13,307.15 |
| Unsettled cash (T+1) | $3.50 |
| Tax reserve | $16.41 |

## Risk-adjusted metrics

| Metric | Portfolio | Benchmark |
|---|---:|---:|
| Total return | -5.44% | -1.33% |
| Annualized volatility | 12.29% | 17.03% |
| Sharpe (rf 4%) | -1.40 | -0.35 |
| Max drawdown | 10.59% | 10.96% |
| EOD observations | 102 | 102 |

## Positions

| Symbol | Qty | Avg basis | Last | Value | Unrealized | Stop |
|---|---:|---:|---:|---:|---:|---:|
| EL | 10 | $105.95 | $116.77 | $1,167.70 | $108.22 | $103.42 |
| SPY | 5 | $743.10 | $737.81 | $3,689.05 | $-26.45 | — |
| TECH | 12 | $72.32 | $73.00 | $876.00 | $8.16 | $65.58 |

## Realized gains & tax

| Year | ST net (allowed) | LT net (allowed) | Wash-disallowed | 
|---|---:|---:|---:|
| 2026 | $-1,155.96 | $0.00 | $1,512.22 |

Dividends received: $109.41. Assumed rates: 24% short-term, 15% long-term, 15% dividends, no state tax.

## Recent decisions

- `2026-12-03T16:01` no_trade — no signals crossed action thresholds this hour
- `2026-12-03T16:01` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-02T16:44` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-12-02T16:44` exit sell **RVTY** — momentum rank decayed (None > 150 or ineligible: below 50DMA (trend filter))
- `2026-12-02T16:44` exit sell **VEEV** — trailing stop 10%
- `2026-12-02T16:44` exit sell **WST** — trailing stop 10%
- `2026-12-01T04:07` system — eod_complete
- `2026-12-01T04:07` system **EL** — cash settles on pay date; 15% dividend tax reserved
- `2026-11-27T22:16` system — eod_complete
- `2026-11-25T22:40` system — eod_complete
- `2026-11-24T23:13` system — eod_complete
- `2026-11-24T01:09` system — eod_complete
- `2026-11-20T21:27` system — eod_complete
- `2026-11-19T21:43` system — eod_complete
- `2026-11-18T21:31` system — eod_complete

_Full decision log: `state/decisions.jsonl` · full history: `state/trader.db`_
