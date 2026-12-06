# Smart Portfolio Lab

Traditional portfolio optimization (Project 1): build equal-weight, minimum-variance, and maximum-Sharpe portfolios from historical US equities, then test them **out of sample** against each other and SPY.

## Status

Project 1 core work is complete:

- Data pipeline + exploration
- Equal-weight baseline vs SPY
- Long-only min-variance and max-Sharpe (SciPy SLSQP) + efficient frontier
- Walk-forward backtest (no look-ahead)
- Simple transaction costs (10 bps × one-way turnover)
- Experiments on estimation window and rebalance frequency

## Universe

`AAPL`, `MSFT`, `NVDA`, `AMZN`, `KO`, `WMT`, `JPM`, `XOM`, `JNJ`  
Benchmark: `SPY`  
Sample in cache: ~2020-01 → 2026-10 (adjusted closes)

## Methods (short)

| Piece | What we do |
|---|---|
| Returns | Simple daily returns from adjusted closes |
| Equal-weight | \(w_i = 1/n\) |
| Min-variance | Minimize \(w^\top \Sigma w\), \(w \ge 0\), \(\sum w = 1\) |
| Max-Sharpe | Maximize \((\mu_p - r_f)/\sigma_p\) with \(r_f = 0\) (simplification) |
| Backtest | Estimate on past \(N\) days → hold → rebalance every \(R\) days |
| Costs | One-way turnover \(\frac12\sum\|w_{new}-w_{old}\|\); cost = turnover × 0.001 |

Default backtest settings: \(N=252\), \(R=21\).

## Notebooks

| Notebook | Purpose |
|---|---|
| `01_data_exploration.ipynb` | Load prices, returns, correlation |
| `02_baseline_portfolio.ipynb` | Equal-weight vs SPY metrics |
| `03_optimization.ipynb` | Min-var, max-Sharpe, frontier (in-sample) |
| `04_backtesting.ipynb` | Walk-forward OOS test + transaction costs |
| `05_experiments.ipynb` | Windows 60/126/252; rebalance 5/21/63 |

## Setup

```powershell
cd smart-portfolio-lab
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

In Cursor / VS Code, open a notebook and select the `.venv` kernel (`Python (smart-portfolio-lab)`).

Data loads from `data/cache/prices_close.csv` by default (no Yahoo call). Set `refresh=True` in `load_or_download` to re-download; Yahoo can time out.

## Key findings (this sample)

Honest takeaways from the out-of-sample tests (net of 10 bps where noted):

- **In-sample** optimizers can look strong; **out-of-sample**, equal-weight often had the **best Sharpe**.
- **Min-variance** delivered lower volatility and milder drawdowns, but weaker risk-adjusted returns than equal-weight here.
- **Max-Sharpe** tended to grow more but with higher vol and **much higher turnover**, so costs hurt it more.
- Shorter estimation windows increased optimizer turnover.
- Among 5 / 21 / 63-day rebalances (252-day window), **monthly (~21)** was a reasonable default for max-Sharpe; equal-weight was almost insensitive to rebalance speed.

These results are **sample-specific**. They are not a claim that equal-weight always wins.

## Assumptions and limitations

- Long-only, fully invested portfolios (no leverage, no shorts)
- Risk-free rate set to 0 when computing Sharpe
- Linear 10 bps cost model (educational, not a full market-impact model)
- Small, liquid mega-cap-heavy universe (survivorship / selection bias)
- No dividends modeled beyond adjusted prices from Yahoo
- Yahoo Finance data quality / availability limits
- No guarantee of future performance

## Layout

```
smart-portfolio-lab/
  README.md
  requirements.txt
  src/data_loader.py
  notebooks/01_...05_...
  data/cache/prices_close.csv
  results/
```

## Disclaimer

Learning / research only. Not investment advice.
