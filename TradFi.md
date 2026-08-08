# TradFi instruments

`client.TradFi()` provides the SDK surface for BingX perpetual markets covering stock tokens, forex pairs, commodities, and indices. It was added in `v2.1.5` and uses the same authenticated HTTP client as the rest of the SDK. [1]

```go
tradfi := client.TradFi()
```

## Market data

The market service provides symbol discovery and price data for each supported TradFi category.

```go
stocks, err := tradfi.Market().GetStockSymbols()
forex, err := tradfi.Market().GetForexSymbols()
commodities, err := tradfi.Market().GetCommoditySymbols()
indices, err := tradfi.Market().GetIndexSymbols()

price, err := tradfi.Market().GetLatestPrice("TSLA-USDT")
```

| Goal | Method |
|---|---|
| All TradFi symbols | `Market().GetSymbols()` |
| Stock tokens | `Market().GetStockSymbols()` |
| Forex pairs | `Market().GetForexSymbols()` |
| Commodities | `Market().GetCommoditySymbols()` |
| Indices | `Market().GetIndexSymbols()` |
| Ticker, depth, candles | `GetTicker`, `GetDepth`, `GetKlines` |
| Market metrics | `GetMarkPrice`, `GetFundingRate`, `GetOpenInterest`, `GetBookTicker` |

Obtain available symbols before hard-coding a market name. Product availability, trading rules, and maintenance windows are governed by BingX and can change independently of the SDK.

## Trading and accounts

The TradFi trade and account services have dedicated accessors:

```go
// Create an order using the exchange parameters for the selected market.
order, err := tradfi.Trade().CreateOrder(map[string]interface{}{
    "symbol":       "TSLA-USDT",
    "side":         "BUY",
    "type":         "LIMIT",
    "positionSide": "LONG",
    "price":        250.0,
    "quantity":     10.0,
    "timeInForce":  "GTC",
})

positions, err := tradfi.Account().GetPositions(nil)
risk, err := tradfi.Account().GetPositionRisk(nil)
```

| Service | Examples of available operations |
|---|---|
| `tradfi.Trade()` | Create or test orders, cancel orders, query orders and fills, configure leverage or margin, use TWAP, reverse a position, amend an order. |
| `tradfi.Account()` | Query balances, account information, positions, position risk, income, commissions, position mode, margin mode, fees, API permissions, and balance history. |

The operation names are familiar from the USDT-M services, but their signatures are not always identical. For example, `tradfi.Trade().SetLeverage` accepts `(symbol string, leverage int, side *string)`. Use the generated Go API reference for exact signatures.

## Operational cautions

TradFi instruments in BingX are perpetual products, not direct custody of the underlying shares, currencies, or commodities. Order eligibility, leverage, trading hours, funding, and available symbols come from BingX. Retrieve trading rules with `tradfi.Market().GetTradingRules(symbol)` before sending orders, and review the [official API documentation](https://bingx-api.github.io/docs-v3/) for exchange-level constraints.

## References

[1]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.1.5 "v2.1.5: TradFi support"
