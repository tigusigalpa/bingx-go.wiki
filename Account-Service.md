The `AccountService` provides methods for managing your BingX account.

### GetBalance

Retrieves your account balance.

```go
balance, err := client.Account().GetBalance()
```

### GetPositions

Retrieves your open positions.

```go
// For all positions
positions, err := client.Account().GetPositions(nil)

// For a specific symbol
positions, err := client.Account().GetPositions("BTC-USDT")
```

### GetAccountInfo

Retrieves your account information.

```go
accountInfo, err := client.Account().GetAccountInfo()
```

### GetTradingFees

Retrieves the trading fees for a specific symbol.

```go
fees, err := client.Account().GetTradingFees("BTC-USDT")
```

### GetMarginMode

Retrieves the margin mode for a specific symbol.

```go
marginMode, err := client.Account().GetMarginMode("BTC-USDT")
```

### SetMarginMode

Sets the margin mode for a specific symbol.

```go
err := client.Account().SetMarginMode("BTC-USDT", "ISOLATED")
```

### GetLeverage

Retrieves the leverage for a specific symbol.

```go
leverage, err := client.Account().GetLeverage("BTC-USDT", nil)
```

### SetLeverage

Sets the leverage for a specific symbol.

```go
err := client.Account().SetLeverage("BTC-USDT", "BOTH", 20, nil)
```
