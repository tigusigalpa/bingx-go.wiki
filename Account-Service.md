# USDT-M Account Service

`client.Account()` manages USDT-M perpetual account information, positions, leverage, margin configuration, and risk-related history. For cross-wallet and spot-account balances, use [Spot Accounts](Spot-Account-Service) instead.

## Balance and positions

```go
// USDT-M account balance.
balance, err := client.Account().GetBalance()

// All open or closed positions returned by the endpoint.
positions, err := client.Account().GetPositions(nil)

// Positions for one futures symbol.
symbol := "BTC-USDT"
positions, err = client.Account().GetPositions(&symbol)

// Account-level information and trading fees.
info, err := client.Account().GetAccountInfo()
fees, err := client.Account().GetTradingFees("BTC-USDT")
```

Responses are decoded into `map[string]interface{}`. Validate the exchange response and use safe type assertions; fields can be absent or represented as strings depending on the BingX endpoint.

## Leverage and margin

```go
// AccountService uses recvWindow *int for these two methods.
leverage, err := client.Account().GetLeverage("BTC-USDT", nil)

result, err := client.Account().SetLeverage(
    "BTC-USDT",
    "BOTH",
    20,
    nil,
)

mode, err := client.Account().GetMarginMode("BTC-USDT")
result, err = client.Account().SetMarginMode("BTC-USDT", "ISOLATED")
```

| Method | Purpose |
|---|---|
| `GetLeverage(symbol, recvWindow)` | Retrieves leverage for a symbol. |
| `SetLeverage(symbol, side, leverage, recvWindow)` | Sets USDT-M leverage. |
| `GetMarginMode(symbol)` | Retrieves the configured margin mode. |
| `SetMarginMode(symbol, marginMode)` | Sets the margin mode. |
| `GetPositionMargin(symbol)` | Retrieves position-margin information. |
| `SetPositionMargin(symbol, positionSide, amount, marginType)` | Adds or reduces position margin. |

## Risk, income, and position mode

The v3 additions expose position-risk, income, commission, force-order, and position-mode calls. [1]

```go
symbol := "BTC-USDT"

risk, err := client.Account().GetPositionRisk(&symbol, nil)
income, err := client.Account().GetIncomeHistory(&symbol, nil, nil, nil, 100, nil)
commissions, err := client.Account().GetCommissionHistory(symbol, nil, nil, 100, nil)
forceOrders, err := client.Account().GetForceOrders(nil, nil, nil, nil, 100, nil)

mode, err := client.Account().GetPositionMode(nil)
result, err := client.Account().SetPositionMode(true, nil) // true enables hedge mode
```

| Method | Purpose |
|---|---|
| `GetPositionRisk` | Retrieves detailed position-risk metrics. |
| `GetIncomeHistory` | Retrieves filtered PnL and income records. |
| `GetCommissionHistory` | Retrieves commission history. |
| `GetForceOrders` | Retrieves liquidation or force-close orders. |
| `GetPositionMode` / `SetPositionMode` | Reads or changes one-way versus hedge position mode. |

## Other account operations

`AccountService` also provides `GetBalanceHistory`, `GetAccountPermissions`, `GetAPIKey`, `GetUserCommissionRates`, `GetAPIRateLimits`, `GetDepositHistory`, `GetWithdrawHistory`, `GetAssetDetails`, `GetAllAssets`, `GetFundingWallet`, and `DustTransfer`.

Use the [Go API reference](https://pkg.go.dev/github.com/tigusigalpa/bingx-go/v2) for the exact parameter and response shape of any method not shown above.

> Changing leverage, margin mode, position mode, or position margin affects real-risk exposure. Confirm the current account state and exchange rules before making these calls.

## References

[1]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.0.5 "v2.0.5: API v3 capabilities"
