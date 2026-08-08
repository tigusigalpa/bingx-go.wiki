# USDT-M Trading

`client.Trade()` manages **USDT-M perpetual futures** orders and positions. It is not the spot-order service; use [Spot Trading](Spot-Trading) to buy or sell spot assets directly.

> Futures orders may open, amend, or close real positions. Confirm the symbol, direction, position mode, leverage, and amount before using production credentials.

## Create and validate orders

`CreateOrder` accepts the exchange parameters as a `map[string]interface{}`.

```go
order, err := client.Trade().CreateOrder(map[string]interface{}{
    "symbol":       "BTC-USDT",
    "side":         "BUY",
    "type":         "LIMIT",
    "positionSide": "LONG",
    "price":        60000.0,
    "quantity":     0.001,
    "timeInForce":  "GTC",
})
```

Use `CreateTestOrder` for the futures test-order endpoint when you need to validate a futures order without execution:

```go
result, err := client.Trade().CreateTestOrder(map[string]interface{}{
    "symbol":       "BTC-USDT",
    "side":         "BUY",
    "type":         "LIMIT",
    "positionSide": "LONG",
    "price":        60000.0,
    "quantity":     0.001,
})
```

Do not apply this test-order pattern to `SpotTrade`; BingX provides no equivalent Spot API endpoint. [1]

## Manage orders

```go
orderID := "123456789"

order, err := client.Trade().GetOrder("BTC-USDT", orderID)
openOrders, err := client.Trade().GetOpenOrders(nil, 100)
history, err := client.Trade().GetOrderHistory(nil, 100, nil, nil)
fills, err := client.Trade().GetUserTrades(nil, 100, nil, nil)

result, err := client.Trade().CancelOrder(
    "BTC-USDT", &orderID, nil, nil, nil,
)
```

| Operation | Method |
|---|---|
| Single cancellation | `CancelOrder(symbol, orderID, clientOrderID, timestamp, recvWindow)` |
| Cancel all | `CancelAllOrders(timestamp, symbol, orderType, recvWindow)` |
| Batch cancellation | `CancelBatchOrders(symbol, orderIDs, clientOrderIDs, timestamp, recvWindow)` |
| Quantity amendment | `ModifyOrder(symbol, quantity, orderID, clientOrderID, timestamp, recvWindow)` |
| Close positions | `CloseAllPositions(symbol, timestamp, recvWindow)` |
| Batch placement | `CreateBatchOrders(orders)` |

## Leverage and margin

```go
leverage, err := client.Trade().GetLeverage("BTC-USDT", nil, nil)
result, err := client.Trade().SetLeverage("BTC-USDT", 20, nil, nil)

margin, err := client.Trade().GetMarginType("BTC-USDT", nil, nil)
result, err = client.Trade().ChangeMarginType("BTC-USDT", "ISOLATED", nil, nil)
```

Use the Account Service for account-level balance and position reads. See [USDT-M Account Service](Account-Service).

## v3 advanced futures capabilities

The following APIs were added with the v3 capability expansion and are available from `client.Trade()`. [2]

| Capability | Methods |
|---|---|
| TWAP execution | `PlaceTWAPOrder`, `GetTWAPOrder`, `GetTWAPOrders`, `CancelTWAPOrder` |
| Multi-assets mode | `SwitchMultiAssetsMode`, `GetMultiAssetsMode`, `GetMultiAssetsRules`, `GetMultiAssetsMargin` |
| Position reversal | `OneClickReversePosition` |
| Hedge-mode auto margin | `SetAutoAddMargin` |

Example: query and enable multi-assets mode.

```go
mode, err := client.Trade().GetMultiAssetsMode(nil)
result, err := client.Trade().SwitchMultiAssetsMode(true, nil)
```

Example: submit a TWAP request. Supply the exchange-required parameters for your instrument and order type.

```go
result, err := client.Trade().PlaceTWAPOrder(map[string]interface{}{
    "symbol":   "BTC-USDT",
    "side":     "BUY",
    "quantity": 1.0,
    "duration": 3600,
    "interval": 60,
})
```

For exact accepted fields, accepted order types, and exchange constraints, consult the [BingX API reference](https://bingx-api.github.io/docs-v3/). The SDK signs and transmits the request; BingX remains the source of truth for matching, margin, and risk rules.

## References

[1]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.2.3 "v2.2.3: Spot Trading does not implement test orders"
[2]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.0.5 "v2.0.5: API v3 trading features"
