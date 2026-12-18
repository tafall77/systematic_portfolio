# Rolling Momentum

A time-series momentum rule on the S&P 500: look back over a rolling calendar window, and if the index rose over that window, be long; otherwise be in cash (long only) or short (long/short).

| Notebook | What it does |
|---|---|
| [`01_rolling_momentum_in_sample.ipynb`](01_rolling_momentum_in_sample.ipynb) | Data download and quality checks; in-sample test of four lookbacks, long/short and long only, 2010–2023 |

## The rule

At each close $t$, for a calendar lookback of $L$ days (weekends and holidays count):

$$
m_t(L) = \frac{P_t}{P_{\tau(t-L)}} - 1, \qquad \tau(x) = \text{last trading day} \le x
$$

| Variant | Position held over day $t+1$ |
|---|---|
| Long / short | $+1$ if $m_t > 0$, $-1$ if $m_t < 0$ |
| Long only | $+1$ if $m_t > 0$, else $0$ (cash, earns 0%) |

Daily return: $r^{\text{strat}}_{t+1} = w_{t+1}\, r_{t+1} - c\,\lvert w_{t+1} - w_t \rvert$

Lookbacks tested: **365 days, quarterly (91 days), monthly (30 days), weekly (7 days).**

## Design

| Item | Choice |
|---|---|
| Signal | `^GSPC` (S&P 500 price index) |
| P&L | `^SP500TR` (S&P 500 total-return index, dividends reinvested) |
| Cash | 0% return |
| Execution | Signal at close $t$, position held over $t+1$ |
| Costs | 5 bp per unit of turnover (a long-to-short flip is 2 units) |
| In-sample | 2010-01-01 → 2023-12-31. Data after 2023 is cut off before any signal is computed |
| Data source | Yahoo Finance via `yfinance`, cached as CSV in `data/` |

**Data checks:** missing values, duplicate dates, date order, non-positive prices, stale prices, calendar gaps, daily moves over 7% (listed for review), date alignment between the two indices, and the dividend gap between price and total return.

**Lookahead check:** positions computed on data truncated at several dates must match the full-sample positions exactly.

## In-sample results (2010–2023)

![In-sample growth of $1](figures/in_sample_2010_2023.png)

| Lookback | Long / short Sharpe | Long only Sharpe | Long only CAGR | Long only max drawdown |
|---|---|---|---|---|
| 365 days | 0.18 | 0.62 | 7.8% | −25.0% |
| Quarterly (91 days) | −0.07 | 0.58 | 5.9% | −22.4% |
| Monthly (30 days) | 0.01 | 0.68 | 6.7% | −19.6% |
| Weekly (7 days) | −0.58 | 0.17 | 1.3% | −23.0% |
| Buy & hold | 0.79 | 0.79 | 13.1% | −33.8% |

These figures come from the run on 2026-12-18. The notebook is committed without outputs; run it to regenerate every table and chart.

## Run it

```bash
pip install yfinance pandas numpy matplotlib jupyter
cd rolling_momentum
jupyter lab 01_rolling_momentum_in_sample.ipynb
```

The first run downloads data into `data/`. Set `CONFIG["refresh_data"] = True` to download again. All settings (tickers, dates, lookbacks, cost) are in the `CONFIG` block at the top.

## Reading

- Moskowitz, Ooi & Pedersen (2012), *Time Series Momentum*, Journal of Financial Economics 104(2). [SSRN 2089463](https://papers.ssrn.com/abstract=2089463)
- Hurst, Ooi & Pedersen (2017), *A Century of Evidence on Trend-Following Investing*, Journal of Portfolio Management. [AQR](https://www.aqr.com/insights/research/journal-article/a-century-of-evidence-on-trend-following-investing)
- Lempérière, Deremble, Seager, Potters & Bouchaud (2014), *Two Centuries of Trend Following*. [arXiv:1404.3274](https://arxiv.org/abs/1404.3274)
- Huang, Li, Wang & Zhou (2020), *Time Series Momentum: Is It There?*, Journal of Financial Economics 135(3). The counter-argument.

## Next

Step 3 onward (selection, out-of-sample test, robustness) is not built yet.
