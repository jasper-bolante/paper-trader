# Paper Trading Account — Performance Report

**➜ [Interactive dashboard](https://jasper-bolante.github.io/paper-trader/)** — hover/click any term to learn what it means, toggle the chart lines, and browse full trade history.

_Updated 2026-12-16 21:53 UTC · inception 2026-07-08 · drawdown state: **no_buys**_

![equity curve](docs/equity_curve.svg)

## Account

| | |
|---|---:|
| **Equity (net of tax reserve)** | **$18,707.04** |
| Total return since inception | -6.46% |
| S&P 500 benchmark (same $ , dividends reinvested) | $18,776.97 (-6.12%) |
| Positions value | $5,412.80 |
| Settled cash | $13,310.65 |
| Unsettled cash (T+1) | $0.00 |
| Tax reserve | $16.41 |

## Risk-adjusted metrics

| Metric | Portfolio | Benchmark |
|---|---:|---:|
| Total return | -6.53% | -6.28% |
| Annualized volatility | 12.12% | 17.92% |
| Sharpe (rf 4%) | -1.59 | -0.99 |
| Max drawdown | 10.59% | 10.96% |
| EOD observations | 107 | 107 |

## Positions

| Symbol | Qty | Avg basis | Last | Value | Unrealized | Stop |
|---|---:|---:|---:|---:|---:|---:|
| EL | 10 | $105.95 | $105.59 | $1,055.90 | $-3.58 | $103.42 |
| SPY | 5 | $743.10 | $696.18 | $3,480.90 | $-234.60 | — |
| TECH | 12 | $72.32 | $73.00 | $876.00 | $8.16 | $65.70 |

## Realized gains & tax

| Year | ST net (allowed) | LT net (allowed) | Wash-disallowed | 
|---|---:|---:|---:|
| 2026 | $-1,155.96 | $0.00 | $1,512.22 |

Dividends received: $109.41. Assumed rates: 24% short-term, 15% long-term, 15% dividends, no state tax.

## Recent decisions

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
- `2026-12-02T16:44` exit sell **RVTY** — momentum rank decayed (None > 150 or ineligible: below 50DMA (trend filter))
- `2026-12-02T16:44` exit sell **VEEV** — trailing stop 10%
- `2026-12-02T16:44` exit sell **WST** — trailing stop 10%
- `2026-12-01T04:07` system — eod_complete

_Full decision log: `state/decisions.jsonl` · full history: `state/trader.db`_
