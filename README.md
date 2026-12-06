# Zukunft Trading

[Zukunft Trading](https://www.zukunfttrading.com/) is an automated crypto trading tool for Binance Futures. A client connects a trade-only Binance API key, sets how much capital the tool may use, and it trades on their behalf.

Built by [Vivek Gupta](https://github.com/cavivekgupta23-art) (Chartered Accountant, CFA Level III cleared) in November 2026. This page describes the product and its design. The source code is private.

<a href="https://www.zukunfttrading.com/"><img src="docs/home.png" width="720" alt="Zukunft Trading home page"></a>

## What makes it different: a live backtest before every trade

The trading bots I have seen run a preset strategy. It was tested once, switched on, and is then applied all the time, whether or not the market still suits it.

Zukunft Trading does not trust a strategy on its past approval. **Every time the tool is about to take a trade, it backtests its strategies live, at that moment, on current market data.** The strategies are then ranked, and only the one with the best tested results and the best chance of a profitable outcome is used. This check runs for each and every client, on every trade.

```mermaid
flowchart LR
  A[A market sets up] --> B[Backtest the strategy library<br>live, on current data]
  B --> C[Rank the strategies<br>by tested results]
  C --> D{Does the best one<br>pass the rules?}
  D -- no --> E[No trade]
  D -- yes --> F[Risk and capital rules<br>set size and stop]
  F --> G[Order placed on the<br>client's Binance account]
```

## How a trade is chosen

1. **A library of about 23 strategies.** Each one is a written rule set, not a judgment call.
2. **Backtested live before every trade.** The choice reflects the market as it is now, not as it was when a strategy was first approved.
3. **Ranked.** The strategies are ordered by their tested results, and the best one is used.
4. **Rules sit above the ranking.** A top-ranked strategy still has to pass the capital and trade rules below, so "no trade" is an allowed answer.
5. **Executed for the client.** The order goes to the client's own Binance account.

## Capital preservation and trade rules

The rules come from my own study of how these markets move:

- **Strict capital-preservation rules** that limit what any trade, and any run of trades, can cost.
- **Trade rules for specific market movements**, so the tool behaves differently in the conditions where strategies usually fail.
- **Enough risk to let capital grow.** The aim is to safeguard capital first and still take the risk that growth needs, not to avoid risk altogether.

The exact rules are not published.

## How client money is protected by design

- Funds stay in the client's own Binance account. The tool holds nothing.
- The API key is trade-only, with withdrawals disabled.
- The client sets the amount the tool may use and can stop it at any time.
- A demo account with simulated funds lets a client watch it before using real money.

## Related work

The same thinking runs through my own [Survivor Bot](https://github.com/cavivekgupta23-art/survivor-trading-bot): risk is decided before the trade, rules are written down before results are looked at, and a strategy gets real money only after it has been tested.

## No promise of profit or loss

Nothing here promises a profit or a limit on loss. Backtested results do not guarantee future results. This page is not investment advice or an invitation to invest. Crypto futures trading is high risk and can lose all the money put into it.

© 2026 Vivek Gupta.
