The `TradeService` provides methods for creating and managing orders on the BingX exchange.

### CreateOrder

Creates a new order.

```go
order, err := client.Trade().CreateOrder(map[string]interface{}{
    "symbol":       "BTC-USDT",
    "side":         "BUY",
    "type":         "LIMIT",
    "positionSide": "LONG",
    "price":        50000.0,
    "quantity":     0.001,
})
```

### ModifyOrder

Modifies an existing order.

```go
order, err := client.Trade().ModifyOrder("BTC-USDT", "orderId", "clientOrderId", 51000.0, 0.001, nil, nil)
```

### CancelOrder

Cancels an existing order.

```go
err := client.Trade().CancelOrder("BTC-USDT", &orderID, nil, nil, nil)
```

### CancelAllOrders

Cancels all open orders for a specific symbol.

```go
err := client.Trade().CancelAllOrders(nil, &symbol, nil, nil)
```

### GetOrder

Retrieves the details of a specific order.

```go
order, err := client.Trade().GetOrder("BTC-USDT", "123456789")
```

### GetOpenOrders

Retrieves all open orders for a specific symbol.

```go
openOrders, err := client.Trade().GetOpenOrders(nil, 100)
```

### GetOrderHistory

Retrieves the order history for a specific symbol.

```go
history, err := client.Trade().GetOrderHistory(&symbol, 100, nil, nil)
```

### GetUserTrades

Retrieves the user's trade history for a specific symbol.

```go
trades, err := client.Trade().GetUserTrades(&symbol, 100, nil, nil)
```

### CalculateFuturesCommission

Calculates the commission for a futures order.

```go
commission := client.Trade().CalculateFuturesCommission(100.0, 10, nil)
```

### GetCommissionAmount

Calculates the commission amount for a futures order.

```go
amount := client.Trade().GetCommissionAmount(100.0, 10)
```

### CreateBatchOrders

Creates multiple orders at once.

```go
orders := []map[string]interface{}{
    {
        "symbol":       "BTC-USDT",
        "side":         "BUY",
        "type":         "LIMIT",
        "positionSide": "LONG",
        "price":        50000.0,
        "quantity":     0.001,
    },
    {
        "symbol":       "ETH-USDT",
        "side":         "BUY",
        "type":         "LIMIT",
        "positionSide": "LONG",
        "price":        3000.0,
        "quantity":     0.01,
    },
}

result, err := client.Trade().CreateBatchOrders(orders)
```

### CancelBatchOrders

Cancels multiple orders at once.

```go
orderIDs := []string{"123456789", "987654321"}
err = client.Trade().CancelBatchOrders("BTC-USDT", orderIDs, nil, nil, nil)
```
