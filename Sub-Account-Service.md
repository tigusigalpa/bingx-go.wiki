# Sub-Accounts

`client.SubAccount()` manages BingX sub-account administration, API keys, balances, deposit addresses, and asset transfers.

> Sub-account operations can change account access or move funds. Confirm master-account permissions, target IDs, account types, and amounts before invoking write operations.

## Core administration

```go
sub, err := client.SubAccount().CreateSubAccount("strategy-alpha")
uid, err := client.SubAccount().GetAccountUID()
list, err := client.SubAccount().GetSubAccountList(nil, 1, 20)
assets, err := client.SubAccount().GetSubAccountAssets("SUB_ACCOUNT_UID")
```

| Goal | Methods |
|---|---|
| Create, list, or disable a sub-account | `CreateSubAccount`, `GetSubAccountList`, `UpdateSubAccountStatus` |
| Read balances and assets | `GetSubAccountAssets`, `GetAllSubAccountBalances` |
| Manage a sub-account API key | `CreateSubAccountAPIKey`, `QueryAPIKey`, `EditSubAccountAPIKey`, `DeleteSubAccountAPIKey` |
| Manage transfer permission | `AuthorizeSubAccountInternalTransfer` |

## Wallet types and internal transfers

Use the named constants from `services` for wallet type fields instead of hard-coded numeric values.

| Constant | Value | Meaning |
|---|---:|---|
| `SubAccountWalletTypeFund` | `1` | Fund account |
| `SubAccountWalletTypeStandardFutures` | `2` | Standard futures account |
| `SubAccountWalletTypePerpetualFutures` | `3` | Perpetual futures account |
| `SubAccountWalletTypeSpot` | `15` | Spot account |

```go
import "github.com/tigusigalpa/bingx-go/v2/services"

result, err := client.SubAccount().SubAccountInternalTransfer(
    "USDT",
    services.SubAccountWalletTypeSpot,
    25.0,
    1,              // userAccountType: UID
    "TARGET_UID",
    nil,
    nil,
    nil,
)
```

## Asset transfer operations

The current service includes both conventional sub-account asset transfer APIs and the newer sub-mother-account transfer interfaces. [1]

```go
// Transfer supported by the standard sub-account asset API.
result, err := client.SubAccount().SubAccountAssetTransfer(
    "SUB_ACCOUNT_UID",
    "FUND_SFUTURES",
    "USDT",
    25.0,
)

// Query the transferable amount for the requested source and target account types.
amounts, err := client.SubAccount().GetSubMotherAccountTransferableAmount(
    10001,
    1,
    10002,
    15,
    nil,
)
```

| Method | Purpose |
|---|---|
| `GetSubAccountInternalTransferRecords` | Retrieves sub-account internal-transfer records. |
| `SubAccountAssetTransfer` | Makes a standard transfer involving a sub-account. |
| `GetSubAccountTransferSupportedCoins` | Lists transfer-supported coins for a sub-account. |
| `GetSubAccountAssetTransferHistory` | Retrieves standard transfer history. |
| `SubMotherAccountAssetTransfer` | Transfers assets through the sub-mother-account interface. |
| `GetSubMotherAccountTransferableAmount` | Queries transferable amounts for account-type combinations. |
| `GetSubMotherAccountTransferHistory` | Retrieves sub-mother-account transfer history. |

## Deposit addresses and history

```go
address, err := client.SubAccount().CreateSubAccountDepositAddress(
    "USDT", "TRC20", "SUB_ACCOUNT_UID",
)

history, err := client.SubAccount().GetSubAccountDepositHistory(
    "SUB_ACCOUNT_UID", "USDT", nil, nil, nil, 100,
)
```

Use the [Go API reference](https://pkg.go.dev/github.com/tigusigalpa/bingx-go/v2) and the official BingX documentation for exact transfer-type values and account-ID requirements.

## References

[1]: https://github.com/tigusigalpa/bingx-go/blob/main/CHANGELOG.md "Changelog: sub-account updates"
