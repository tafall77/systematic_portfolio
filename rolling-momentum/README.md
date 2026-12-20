# Rolling Momentum (SPY)

Hold SPY while its recent return is positive. Move to cash when it turns negative.

## The idea

Markets trend: an asset that has gone up over the recent past tends to keep going up, and one that has gone down tends to keep going down. This is called time-series momentum. Most of the large losses in stocks happen inside extended downtrends. A simple trend filter can step aside for much of a fall while staying invested most of the time.

The goal is not to beat SPY's return. It is to earn a similar return per unit of risk, with smaller drawdowns.

## The math

Each day, after the close, compute SPY's return over the last $N$ calendar days:

$$r_t = \frac{P_t}{P_{t-N}} - 1$$

where $P_t$ is SPY's adjusted close (adjusted for dividends and splits). The position for the next day is:

$$w_{t+1} = \begin{cases} 1 & \text{if } r_t > 0 \quad \text{(long SPY)} \\ 0 & \text{if } r_t \le 0 \quad \text{(cash)} \end{cases}$$

- **No lookahead:** the signal uses today's close, and the trade fills at the next day's open.
- **Compounding:** every new position uses the full account equity.
- **Lookbacks tested:** $N$ = 365 (yearly), 91 (quarterly), 30 (monthly) and 7 (weekly) days.
- **Long/short variant:** a second version (Strategy B) goes short ($w = -1$) instead of holding cash.

## Choosing the strategy

Each version is ranked by its Sharpe ratio, the return earned per unit of volatility:

$$\text{Sharpe} = \frac{\bar{r}_{daily}}{\sigma_{daily}} \times \sqrt{252}$$

On the 2010–2023 in-sample period, after costs, the **30-day (monthly) lookback, long/cash** had the highest Sharpe of all versions, 0.71. It was then tested on 2024 to July 2026, data it had never seen.

| SPY | Sharpe | CAGR | Max Drawdown |
|---|---|---|---|
| Buy & Hold, in-sample (2010–2023) | 0.82 | 12.99% | -32.05% |
| Monthly momentum, in-sample (2010–2023) | 0.71 | 7.28% | -18.60% |
| Buy & Hold, out-of-sample (2024–Jul 2026) | 1.25 | 20.73% | -19.77% |
| Monthly momentum, out-of-sample (2024–Jul 2026) | 1.27 | 12.32% | -8.73% |

## Why it works, and what it costs

- **Lower drawdowns:** the strategy is in cash during sustained declines, so it avoids much of the loss. Out-of-sample, its max drawdown was less than half of buy and hold's.
- **Lower return:** the strategy re-enters only after prices have already recovered, so it misses part of every rebound. It also pays trading costs that buy and hold doesn't.
- **Why cash beats shorting:** SPY rises over time, so on average the short side loses money and gets caught in sharp rallies. Every long/short version had a lower Sharpe than its long/cash counterpart.

## Costs

Every trade is charged IBKR Pro Fixed commissions ($0.005 per share, $1 minimum), $0.005 per share of slippage, and SEC and FINRA fees on sales. Shorts pay a 0.25% annual borrow fee. Cash earns nothing.

## Run it

Open `rolling_momentum.ipynb` and run all cells. The first cell installs the libraries and downloads SPY's daily prices from Yahoo Finance.
