# Getting started

This guide uses `v2.3.5` or later of `bingx-go`. It assumes Go 1.21+ and a BingX API key and secret for authenticated endpoints.

## Install

```bash
go get github.com/tigusigalpa/bingx-go/v2@latest
```

For reproducible builds, pin a released version in `go.mod`:

```bash
go get github.com/tigusigalpa/bingx-go/v2@v2.3.5
```

## Create a production client

`NewClient` targets `https://open-api.bingx.com` and uses **lowercase hexadecimal HMAC-SHA256** signatures by default. Do not set `WithSignatureEncoding("base64")` for normal BingX API requests. [1]

```go
package main

import (
    "fmt"
    "log"
    "os"

    bingx "github.com/tigusigalpa/bingx-go/v2"
)

func main() {
    client := bingx.NewClient(
        os.Getenv("BINGX_API_KEY"),
        os.Getenv("BINGX_API_SECRET"),
    )

    price, err := client.Market().GetLatestPrice("BTC-USDT")
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("BTC-USDT: %#v\n", price)
}
```

> Keep API secrets out of source control. Load them from environment variables, a secret manager, or another protected configuration mechanism.

## Use the VST/demo environment

For strategy development, create a demo client with `NewDemoClient`. It selects BingX's VST base URL, `https://open-api-vst.bingx.com`, while exposing the same service accessors as the standard client. [2]

```go
client := bingx.NewDemoClient(
    os.Getenv("BINGX_VST_API_KEY"),
    os.Getenv("BINGX_VST_API_SECRET"),
)

vst, err := client.Trade().GetVst(nil)
if err != nil {
    log.Fatal(err)
}
fmt.Printf("VST status: %#v\n", vst)
```

Alternatively, pass `bingx.WithDemoEnvironment()` to `NewClient`. Use VST credentials created for the demo environment; production and demo credentials should be kept separate.

## Verify connectivity safely

Start with a public endpoint. It validates network connectivity without exposing credentials or creating orders.

```go
_, err := client.Market().GetServerTime()
if err != nil {
    log.Fatal(err)
}
```

Then validate an authenticated read request:

```go
balance, err := client.Account().GetBalance()
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Balance: %#v\n", balance)
```

For USDT-M futures only, `client.Trade().CreateTestOrder(...)` validates an order without execution. The Spot API has **no** equivalent test-order endpoint; use `SpotTrade().CreateOrderRequest` for client-side validation, and do not assume it is a dry run. [3]

## Request signing and common authentication issues

The SDK creates the canonical payload, adds the timestamp, calculates HMAC-SHA256, and appends `signature` as the last parameter. Do **not** add `signature` to a parameter map or pre-URL-encode batch-order JSON. [4]

| Symptom | Likely cause | Action |
|---|---|---|
| `Signature verification failed` | A legacy base64 setting, a manually supplied signature, an invalid secret, or local clock skew | Remove manual signing and `WithSignatureEncoding("base64")`; verify the secret and system time. |
| Authentication or permission error | Key lacks the required BingX permission, IP restriction blocks the request, or the key belongs to another environment | Review the key permissions, IP allowlist, and whether VST or production was intended. |
| Rate-limit response | Excessive request frequency | Cache public data, use WebSocket streams where appropriate, and back off before retrying. |
| `GetFundBalance is retired` | Code calls a retired wallet endpoint | Move to `SpotAccount().GetAccountOverview`; see [Spot Accounts](Spot-Account-Service). |

`WithSignatureEncoding("base64")` remains available only for explicitly supported legacy integrations. It is not the correct default for BingX production calls. [1]

## Choose the correct service

| Goal | Accessor | Guide |
|---|---|---|
| Futures market data | `client.Market()` | [Market Data](Market-Service) |
| USDT-M futures orders | `client.Trade()` | [Trading](Trade-Service) |
| Spot balances and transfers | `client.SpotAccount()` | [Spot Accounts](Spot-Account-Service) |
| Spot orders | `client.SpotTrade()` | [Spot Trading](Spot-Trading) |
| Coin-M futures | `client.CoinM()` | [Coin-M Futures](Coin-M-Futures) |
| TradFi instruments | `client.TradFi()` | [TradFi](TradFi) |

## References

[1]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.3.3 "v2.3.3: default signature encoding is hex"
[2]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.1.4 "v2.1.4: VST/demo client support"
[3]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.2.3 "v2.2.3: Spot Trading support"
[4]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.3.4 "v2.3.4: signed REST request algorithm"
