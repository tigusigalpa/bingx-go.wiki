# Spot Accounts

`client.SpotAccount()` manages account balances and transfers that are separate from spot **order** management. For buy and sell orders, use [Spot Trading](Spot-Trading).

## Wallet overview

In `v2.3.5`, BingX retired the endpoint behind `GetFundBalance()`. The method is deprecated, performs no HTTP request, and returns the local error `GetFundBalance is retired; use GetAccountOverview instead`. Use `GetAccountOverview` for the supported cross-wallet overview endpoint. [1]

```go
// All wallet types returned by the endpoint.
overview, err := client.SpotAccount().GetAccountOverview(nil)
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Overview: %#v\n", overview)
```

To request a single wallet type, pass a pointer to one of the SDK constants.

```go
import "github.com/tigusigalpa/bingx-go/v2/services"

usdtM := services.AccountTypeUSDTMPerp
overview, err := client.SpotAccount().GetAccountOverview(&usdtM)
```

| Constant | Value sent as `accountType` |
|---|---|
| `AccountTypeSpotFund` | `sopt` |
| `AccountTypeStdFutures` | `stdFutures` |
| `AccountTypeCoinMPerp` | `coinMPerp` |
| `AccountTypeUSDTMPerp` | `USDTMPerp` |
| `AccountTypeCopyTrading` | `copyTrading` |
| `AccountTypeGrid` | `grid` |
| `AccountTypeWealth` | `eran` |
| `AccountTypeC2C` | `c2c` |

## Migration from `GetFundBalance`

```go
// Before: retired in v2.3.5.
balance, err := client.SpotAccount().GetFundBalance()

// After: retrieve every wallet type.
overview, err := client.SpotAccount().GetAccountOverview(nil)

// After: retrieve only the USDT-M perpetual wallet.
usdtM := services.AccountTypeUSDTMPerp
overview, err := client.SpotAccount().GetAccountOverview(&usdtM)
```

The old `balance` value must be replaced in downstream code because the new endpoint returns a wallet overview, not the old endpoint's response shape. Check the BingX endpoint response before assuming field names or types.

## Other account operations

| Method | Purpose |
|---|---|
| `GetBalance()` | Retrieves the spot account balance. |
| `GetAllAccountBalances()` | Retrieves balances across the Spot Account API. |
| `GetAccountType()` | Retrieves account type information. |
| `UniversalTransfer(transferType, asset, amount)` | Transfers assets with the universal transfer API. |
| `GetAssetTransferRecords(transferType, startTime, endTime, limit)` | Retrieves universal transfer records. |
| `InternalTransfer(coin, walletType, amount, userAccountType, userAccount, callingCode, transferClientID, recvWindow)` | Makes a main-account internal transfer. |
| `GetInternalTransferRecords(coin, transferType, startTime, endTime, limit)` | Retrieves internal-transfer records. |

For `InternalTransfer`, use the named wallet-type constants rather than magic numbers:

```go
result, err := client.SpotAccount().InternalTransfer(
    "USDT",
    services.WalletTypeSpot,
    25.0,
    1,              // userAccountType: UID
    "TARGET_UID",
    nil,
    nil,
    nil,
)
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Transfer: %#v\n", result)
```

> Transfers and withdrawals can move real funds. Validate the destination, account type, amount, and permissions before calling state-changing endpoints.

## References

[1]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.3.5 "v2.3.5: Spot Account Wallet Overview"
