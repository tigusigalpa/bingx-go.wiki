# Copy Trading

`client.CopyTrading()` provides operations for tracked futures positions and spot copy-trading data. These endpoints are separate from the regular USDT-M and Spot order services.

> Copy-trading changes can affect live positions or configured commissions. Confirm your role, account permissions, position identifiers, and values before submitting a write operation.

## Futures copy trading

```go
orders, err := client.CopyTrading().GetCurrentTrackOrders("BTC-USDT")
detail, err := client.CopyTrading().GetTraderDetail()
summary, err := client.CopyTrading().GetProfitSummary()
profitDetail, err := client.CopyTrading().GetProfitDetail(1, 10)
pairs, err := client.CopyTrading().GetTradingPairs()
```

| Method | Purpose |
|---|---|
| `GetCurrentTrackOrders(symbol)` | Retrieves currently tracked orders for a futures symbol. |
| `CloseTrackOrder(orderNumber)` | Closes a tracked order. |
| `SetTPSL(positionID, stopLoss, takeProfit)` | Sets take-profit and stop-loss for a tracked position. |
| `GetTraderDetail()` | Retrieves trader details. |
| `GetProfitSummary()` / `GetProfitDetail(pageIndex, pageSize)` | Retrieves profit summaries and paginated detail. |
| `SetCommission(commission)` | Sets copy-trading commission. |
| `GetTradingPairs()` | Retrieves available copy-trading pairs. |

```go
stopLoss := 48000.0
takeProfit := 52000.0
result, err := client.CopyTrading().SetTPSL(
    "1252864099381234567",
    &stopLoss,
    &takeProfit,
)
```

## Spot copy trading

The service also exposes spot-specific reads and order lifecycle methods:

```go
result, err := client.CopyTrading().SellSpotOrder("BUY_ORDER_ID")
detail, err := client.CopyTrading().GetSpotTraderDetail()
summary, err := client.CopyTrading().GetSpotProfitSummary()
profitDetail, err := client.CopyTrading().GetSpotProfitDetail(1, 10)
history, err := client.CopyTrading().GetSpotHistoryOrders(1, 10)
```

The exact response fields and role-dependent eligibility come from BingX. Inspect the API response and check the official BingX documentation before building automation around a particular field or status.
