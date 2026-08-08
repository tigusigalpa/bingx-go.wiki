# Coin-M perpetual futures

Use `client.CoinM()` for Coin-M perpetual futures. The Coin-M client exposes dedicated market and trade services:

```go
coinM := client.CoinM()
```

Coin-M endpoint paths were corrected in `v2.1.3` to use the `cswap` API family. Upgrade to a current v2 release rather than reproducing endpoint paths manually. [1]

## Market data

```go
contracts, err := coinM.Market().GetContracts()
ticker, err := coinM.Market().GetTicker("BTC-USD")
depth, err := coinM.Market().GetDepth("BTC-USD", 20)
klines, err := coinM.Market().GetKlines("BTC-USD", "1h", 100, nil, nil)
```

| Data | Method |
|---|---|
| Contracts | `Market().GetContracts()` |
| Ticker and depth | `GetTicker`, `GetDepth` |
| Candles | `GetKlines` |
| Open interest | `GetOpenInterest` |
| Funding data | `GetFundingRate`, `GetFundingRateHistory` |
| Mark and index price | `GetMarkPrice`, `GetIndexPrice` |
| Recent trades | `GetRecentTrades` |

## Orders, positions, and risk

```go
order, err := coinM.Trade().CreateOrder(map[string]interface{}{
    "symbol":       "BTC-USD",
    "side":         "BUY",
    "type":         "LIMIT",
    "positionSide": "LONG",
    "price":        60000.0,
    "quantity":     1.0,
})

positions, err := coinM.Trade().GetPositions(nil)
risk, err := coinM.Trade().GetPositionRisk(nil, nil)
```

| Goal | Method |
|---|---|
| Create or cancel orders | `CreateOrder`, `CancelOrder`, `CancelAllOrders` |
| Query orders and fills | `GetOrder`, `GetOpenOrders`, `GetOrderHistory`, `GetUserTrades` |
| Check positions and balance | `GetPositions`, `GetBalance` |
| Configure leverage or margin | `GetLeverage`, `SetLeverage`, `GetMarginType`, `SetMarginType`, `SetPositionMargin` |
| Analyse position risk and income | `GetPositionRisk`, `GetIncomeHistory` |

The SDK passes exchange parameters to BingX; it does not determine order eligibility, margin sufficiency, or liquidation risk. Validate contract rules and account state before creating real orders.

## References

[1]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.1.3 "v2.1.3: Coin-M endpoint corrections"
