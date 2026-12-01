# Paper Trading Account — Performance Report

**➜ [Interactive dashboard](https://jasper-bolante.github.io/paper-trader/)** — hover/click any term to learn what it means, toggle the chart lines, and browse full trade history.

_Updated 2026-12-01 04:07 UTC · inception 2026-07-08 · drawdown state: **no_buys**_

![equity curve](docs/equity_curve.svg)

## Account

| | |
|---|---:|
| **Equity (net of tax reserve)** | **$18,925.63** |
| Total return since inception | -5.37% |
| S&P 500 benchmark (same $ , dividends reinvested) | $19,768.71 (-1.16%) |
| Positions value | $8,873.57 |
| Settled cash | $10,064.98 |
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
| EL | 10 | $105.95 | $114.91 | $1,149.10 | $89.62 | $103.42 |
| RVTY | 9 | $122.75 | $153.87 | $1,384.79 | $280.07 | $149.17 |
| SPY | 5 | $743.10 | $732.95 | $3,664.75 | $-50.75 | — |
| TECH | 12 | $72.32 | $72.87 | $874.44 | $6.60 | $65.58 |
| VEEV | 4 | $305.03 | $264.75 | $1,059.00 | $-161.12 | $279.52 |
| WST | 2 | $370.69 | $370.75 | $741.49 | $0.11 | $375.81 |

## Realized gains & tax

| Year | ST net (allowed) | LT net (allowed) | Wash-disallowed | 
|---|---:|---:|---:|
| 2026 | $-1,331.91 | $0.00 | $1,512.22 |

Dividends received: $109.41. Assumed rates: 24% short-term, 15% long-term, 15% dividends, no state tax.

## Recent decisions

- `2026-12-01T04:07` system **EL** — cash settles on pay date; 15% dividend tax reserved
- `2026-11-27T22:16` system — eod_complete
- `2026-11-25T22:40` system — eod_complete
- `2026-11-24T23:13` system — eod_complete
- `2026-11-24T01:09` system — eod_complete
- `2026-11-20T21:27` system — eod_complete
- `2026-11-19T21:43` system — eod_complete
- `2026-11-18T21:31` system — eod_complete
- `2026-11-17T21:52` system — eod_complete
- `2026-11-16T22:59` system — eod_complete
- `2026-11-14T01:24` system — eod_complete
- `2026-11-13T20:37` no_trade — no signals crossed action thresholds this hour
- `2026-11-13T20:37` no_trade skip_entry — no entries: drawdown state 'no_buys'
- `2026-11-13T20:37` system **TECH** — cash settles on pay date; 15% dividend tax reserved
- `2026-11-12T21:01` system — eod_complete

_Full decision log: `state/decisions.jsonl` · full history: `state/trader.db`_
