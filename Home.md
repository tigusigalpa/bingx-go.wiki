# bingx-go documentation

`bingx-go` is a Go client for the BingX API. It supports USDT-M perpetual futures, Coin-M perpetual futures, spot accounts and spot trading, TradFi instruments, copy trading, sub-accounts, wallet operations, and WebSocket streams.

> **Current documented release:** `v2.3.5` (August 8, 2026). The SDK uses lowercase hexadecimal HMAC-SHA256 signatures by default, and its signed-request builder appends `signature` last. [1] [2] [3]

## Start here

Install the module and use the standard client. Public market-data endpoints can be called without API credentials; authenticated calls require a BingX API key and secret.

```bash
go get github.com/tigusigalpa/bingx-go/v2@latest
```

```go
package main

import (
    "fmt"
    "log"

    bingx "github.com/tigusigalpa/bingx-go/v2"
)

func main() {
    client := bingx.NewClient("YOUR_API_KEY", "YOUR_API_SECRET")

    price, err := client.Market().GetLatestPrice("BTC-USDT")
    if err != nil {
        log.Fatal(err)
    }

    fmt.Printf("BTC-USDT: %#v\n", price)
}
```

The default production endpoint is `https://open-api.bingx.com`. You do **not** need to set a signature encoding for normal BingX use; `NewClient` and `NewDemoClient` default to `hex`. See [Getting Started](Getting-Started) for VST/demo configuration and authentication troubleshooting.

## Services and guides

| Domain | Client accessor | Guide |
|---|---|---|
| USDT-M market data | `client.Market()` | [Market Data](Market-Service) |
| USDT-M account and risk | `client.Account()` | [Account Service](Account-Service) |
| USDT-M perpetual trading | `client.Trade()` | [Trading](Trade-Service) |
| Spot account balances and transfers | `client.SpotAccount()` | [Spot Accounts](Spot-Account-Service) |
| Spot order management | `client.SpotTrade()` | [Spot Trading](Spot-Trading) |
| Coin-M perpetual futures | `client.CoinM()` | [Coin-M Futures](Coin-M-Futures) |
| TradFi perpetual instruments | `client.TradFi()` | [TradFi](TradFi) |
| Deposits and withdrawals | `client.Wallet()` | [Wallet Operations](Wallet-Service) |
| Sub-accounts | `client.SubAccount()` | [Sub-Accounts](Sub-Account-Service) |
| Copy trading | `client.CopyTrading()` | [Copy Trading](Copy-Trading-Service) |
| Real-time streams | `client.NewMarketDataStream()` / `client.NewAccountDataStream()` | [WebSocket Streams](WebSocket-Service) |

## What changed after the legacy v3 documentation

| Release | Documentation impact |
|---|---|
| `v2.3.5` | `SpotAccount().GetFundBalance()` is retired. Use `GetAccountOverview(nil)` for all wallet types, or pass an `AccountType*` constant for one wallet type. [1] |
| `v2.3.4` | Signed REST calls use a separate raw canonical signing string; `signature` is appended last to the final query or form body. Do not add a signature manually. [2] |
| `v2.3.3` | Hexadecimal HMAC-SHA256 is now the default signature representation. Base64 is only a legacy opt-in. [3] |
| `v2.2.3` | Added `SpotTradeService` with typed and raw order placement, cancellation, cancel-and-replace, and order/trade queries. [4] |
| `v2.1.5` | Added `client.TradFi()` for stock tokens, forex, commodities, and indices. [5] |
| `v2.1.4` | Added VST/demo clients through `NewDemoClient` and `WithDemoEnvironment`. [6] |

For an upgrade checklist and the previously introduced USDT-M v3 capabilities—TWAP, multi-assets mode, position-risk queries, and advanced order types—read [Release and migration notes](API-v3-Features).

## Recommended learning path

Begin with [Getting Started](Getting-Started), then select the service matching the market you use. For orders on the underlying asset, use [Spot Trading](Spot-Trading); for USDT-M futures, use [Trading](Trade-Service). Before using authenticated endpoints in production, review [Error Handling](Error-Handling) and the [official BingX API documentation](https://bingx-api.github.io/docs-v3/).

## References

[1]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.3.5 "v2.3.5 release notes"
[2]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.3.4 "v2.3.4 release notes"
[3]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.3.3 "v2.3.3 release notes"
[4]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.2.3 "v2.2.3 release notes"
[5]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.1.5 "v2.1.5 release notes"
[6]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.1.4 "v2.1.4 release notes"
