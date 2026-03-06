The `WalletService` provides methods for managing your wallet, including deposits and withdrawals.

### GetDepositHistory

Retrieves the deposit history for a specific coin.

```go
deposits, err := client.Wallet().GetDepositHistory("USDT", nil, nil, nil, 100)
```

### GetDepositAddress

Retrieves the deposit address for a specific coin and network.

```go
address, err := client.Wallet().GetDepositAddress("USDT", "TRC20")
```

### GetWithdrawalHistory

Retrieves the withdrawal history for a specific coin.

```go
withdrawals, err := client.Wallet().GetWithdrawalHistory("USDT", nil, nil, nil, 100)
```

### Withdraw

Submits a withdrawal request.

```go
withdrawal, err := client.Wallet().Withdraw("USDT", "TXxx...xxx", 100.0, "TRC20", nil)
```

### GetAllCoinInfo

Retrieves information about all supported coins.

```go
coins, err := client.Wallet().GetAllCoinInfo()
```
