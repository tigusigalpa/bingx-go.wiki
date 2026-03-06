The `SubAccountService` provides methods for managing sub-accounts.

### CreateSubAccount

Creates a new sub-account.

```go
result, err := client.SubAccount().CreateSubAccount("sub_account_001")
```

### GetSubAccountUID

Retrieves the UID of a sub-account.

```go
uid, err := client.SubAccount().GetSubAccountUID()
```

### GetSubAccountList

Retrieves a list of all sub-accounts.

```go
subAccounts, err := client.SubAccount().GetSubAccountList(nil, 1, 10)
```

### GetSubAccountAssets

Retrieves the assets of a sub-account.

```go
assets, err := client.SubAccount().GetSubAccountAssets("12345678")
```

### UpdateSubAccountStatus

Updates the status of a sub-account.

```go
err := client.SubAccount().UpdateSubAccountStatus("sub_account_001", 1)
```

### GetAllSubAccountBalances

Retrieves the balances of all sub-accounts.

```go
balances, err := client.SubAccount().GetAllSubAccountBalances()
```

### CreateSubAccountAPIKey

Creates an API key for a sub-account.

```go
apiKey, err := client.SubAccount().CreateSubAccountAPIKey(
    "sub_account_001",
    "Trading Bot",
    map[string]bool{"spot": true, "futures": true},
    nil, // IP whitelist (optional)
)
```

### QueryAPIKey

Queries the details of an API key.

```go
apiKey, err := client.SubAccount().QueryAPIKey("sub_account_001")
```

### DeleteAPIKey

Deletes an API key.

```go
err := client.SubAccount().DeleteAPIKey("sub_account_001", "apiKey")
```

### UpdateAPIKey

Updates the permissions of an API key.

```go
err := client.SubAccount().UpdateAPIKey("sub_account_001", "apiKey", map[string]bool{"spot": false, "futures": true})
```

### SubAccountInternalTransfer

Performs an internal transfer between the main account and a sub-account.

```go
transfer, err := client.SubAccount().SubAccountInternalTransfer(
    "USDT",
    "SPOT",
    100.0,
    "FROM_MAIN_TO_SUB",
    nil,
    &subUID,
    nil,
)
```

### GetSubAccountTransferHistory

Retrieves the transfer history of a sub-account.

```go
history, err := client.SubAccount().GetSubAccountTransferHistory(nil, nil, nil, nil, nil, nil, nil, nil)
```

### GetUniversalTransferHistory

Retrieves the universal transfer history.

```go
history, err := client.SubAccount().GetUniversalTransferHistory(nil, nil, nil, nil, nil)
```
