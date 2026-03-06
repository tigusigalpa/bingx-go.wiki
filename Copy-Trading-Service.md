The `CopyTradingService` provides methods for managing copy trading operations.

### GetCurrentTrackOrders

Retrieves the current tracked orders for a specific symbol.

```go
orders, err := client.CopyTrading().GetCurrentTrackOrders("BTC-USDT")
```

### CloseTrackOrder

Closes a tracked order.

```go
result, err := client.CopyTrading().CloseTrackOrder("1252864099381234567")
```

### SetTPSL

Sets the take-profit and stop-loss for a position.

```go
stopLoss := 48000.0
takeProfit := 52000.0
err = client.CopyTrading().SetTPSL("1252864099381234567", &stopLoss, &takeProfit)
```

### GetTraderDetail

Retrieves the details of a trader.

```go
detail, err := client.CopyTrading().GetTraderDetail()
```

### GetProfitSummary

Retrieves the profit summary.

```go
summary, err := client.CopyTrading().GetProfitSummary()
```

### GetProfitDetail

Retrieves the profit details.

```go
detail, err := client.CopyTrading().GetProfitDetail(1, 10)
```

### SetCommission

Sets the commission rate.

```go
err := client.CopyTrading().SetCommission(5.0) // 5% commission
```

### GetTradingPairs

Retrieves the available trading pairs for copy trading.

```go
pairs, err := client.CopyTrading().GetTradingPairs()
```

### SellSpotOrder

Sells a spot order.

```go
result, err := client.CopyTrading().SellSpotOrder("buyOrderId")
```
