`client.SpotTrade()` manages **spot** orders, where the underlying asset is bought or sold directly. It is distinct from `client.Trade()`, which manages USDT-M perpetual futures orders and accepts futures-specific fields such as `positionSide`.

> Spot order methods are authenticated and can create or cancel real orders. Prefer VST/demo credentials during development and treat every production call as state-changing.

## Place orders

### Typed LIMIT and MARKET orders

`CreateOrderRequest` accepts `services.SpotOrderRequest` and validates common request rules before sending the order. Use decimal **strings** for `Quantity`, `Price`, and `QuoteOrderQty` to avoid floating-point rounding on trading amounts. [1]

```go
import "github.com/tigusigalpa/bingx-go/v2/services"

price := "60000"
order, err := client.SpotTrade().CreateOrderRequest(services.SpotOrderRequest{
    Symbol:   "BTC-USDT",
    Side:     services.SpotSideBuy,
    Type:     services.SpotOrderTypeLimit,
    Quantity: "0.001",
    Price:    &price,
})
```

A market buy can use the quote amount instead of base-asset quantity:

```go
quoteOrderQty := "100"
order, err := client.SpotTrade().CreateOrderRequest(services.SpotOrderRequest{
    Symbol:        "BTC-USDT",
    Side:          services.SpotSideBuy,
    Type:          services.SpotOrderTypeMarket,
    QuoteOrderQty: &quoteOrderQty,
})
```

The typed method enforces the following rules before making a request.

| Order type | Required fields |
|---|---|
| `LIMIT` | `Symbol`, `Side`, a positive `Quantity`, and a positive `Price` |
| `MARKET` | `Symbol`, `Side`, plus a positive `Quantity` or positive `QuoteOrderQty` |

### Raw advanced orders

The typed request intentionally exposes only `LIMIT` and `MARKET`. For exchange-specific fields or advanced spot types such as `TAKE_STOP_LIMIT`, `TAKE_STOP_MARKET`, `TRIGGER_LIMIT`, and `TRIGGER_MARKET`, use `CreateOrder` with the raw parameters expected by BingX.

```go
order, err := client.SpotTrade().CreateOrder(map[string]interface{}{
    "symbol":   "BTC-USDT",
    "side":     "BUY",
    "type":     "TRIGGER_LIMIT",
    "quantity": "0.001",
    "price":    "60000",
    // Supply any additional fields required by the BingX endpoint.
})
```

Consult the [official BingX Spot API documentation](https://bingx-api.github.io/docs-v3/spot/) for the required fields of advanced order types.

## Cancel and amend orders

Cancel a single order by exchange order ID or client order ID.

```go
orderID := "123456789"
_, err := client.SpotTrade().CancelOrder("BTC-USDT", &orderID, nil)
```

Cancel all open orders for a symbol, or pass `nil` to cancel open orders across symbols.

```go
symbol := "BTC-USDT"
_, err := client.SpotTrade().CancelAllOrders(&symbol)
```

Use `CancelBatchOrders` for multiple identifiers:

```go
_, err := client.SpotTrade().CancelBatchOrders(
    "BTC-USDT",
    []string{"123", "456"},
    nil,
)
```

Spot does not expose the same in-place modification mechanism as futures. `AmendOrder` uses BingX's atomic cancel-and-replace endpoint instead.

```go
oldOrderID := "123456789"
newPrice := "61000"
_, err := client.SpotTrade().AmendOrder(
    "BTC-USDT",
    &oldOrderID,
    nil,
    services.SpotCancelReplaceStopOnFailure,
    services.SpotOrderRequest{
        Side:     services.SpotSideBuy,
        Type:     services.SpotOrderTypeLimit,
        Quantity: "0.001",
        Price:    &newPrice,
    },
)
```

| Cancel-and-replace mode | Behaviour |
|---|---|
| `SpotCancelReplaceStopOnFailure` | Aborts without placing the new order when cancellation fails. |
| `SpotCancelReplaceAllowFailure` | Attempts to place the new order even when cancellation fails. |

## Query orders and fills

```go
symbol := "BTC-USDT"
orderID := "123456789"

order, err := client.SpotTrade().GetOrder(symbol, &orderID, nil)
openOrders, err := client.SpotTrade().GetOpenOrders(&symbol)
history, err := client.SpotTrade().GetOrderHistory(&symbol, 100, nil, nil)
trades, err := client.SpotTrade().GetTrades(&symbol, 100, nil, nil)
```

`GetTrades` requires a non-empty symbol. `GetOpenOrders` and `GetOrderHistory` can receive `nil` to query across symbols. The `limit` passed to `GetOrderHistory` maps to BingX's `pageSize` parameter; use a value no greater than 100. [1]

## No Spot test-order endpoint

Unlike USDT-M futures, the BingX Spot API has no dry-run order-validation endpoint. `SpotTradeService` therefore intentionally does not provide `CreateTestOrder`. `CreateOrderRequest` validates the typed request locally, but a successfully validated request is still a real order when sent to BingX. [1]

## References

[1]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.2.3 "v2.2.3: Spot Trading support"
