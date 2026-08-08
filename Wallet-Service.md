# Wallet Operations

`client.Wallet()` provides deposit-address, deposit-history, withdrawal-history, withdrawal, coin-information, and main-account transfer-history operations.

> Deposit addresses, networks, withdrawals, and transfers are operationally sensitive. Verify the asset, network, address, tag/memo, amount, and destination before submitting a write request.

## Deposits and supported assets

```go
coins, err := client.Wallet().GetAllCoinInfo()
address, err := client.Wallet().GetDepositAddress("USDT", "TRC20")
deposits, err := client.Wallet().GetDepositHistory(
    "USDT", nil, nil, nil, 100,
)
```

| Method | Purpose |
|---|---|
| `GetAllCoinInfo()` | Retrieves asset and network information. |
| `GetDepositAddress(coin, network)` | Retrieves a deposit address for a selected network. |
| `GetDepositHistory(coin, status, startTime, endTime, limit)` | Retrieves deposit history. |

Always retrieve supported coin and network information before using a network identifier in a production workflow.

## Withdrawals

```go
withdrawal, err := client.Wallet().Withdraw(
    "USDT",
    "TXxx...xxx",
    100.0,
    "TRC20",
    nil, // addressTag / memo when applicable
)
```

Query withdrawals with the same time and status filtering pattern:

```go
withdrawals, err := client.Wallet().GetWithdrawalHistory(
    "USDT", nil, nil, nil, 100,
)
```

A successful SDK call only reflects the exchange response; it does not guarantee final blockchain settlement. Track the withdrawal state through the exchange history and relevant transaction details.

## Main-account transfer history

```go
history, err := client.Wallet().GetMainAccountTransferHistory(
    "USDT",
    nil,
    nil,
    nil,
    100,
)
```

`GetMainAccountTransferHistory` is useful for auditing transfer activity. For spot-account and internal-transfer operations, see [Spot Accounts](Spot-Account-Service). For sub-account transfers, see [Sub-Accounts](Sub-Account-Service).
