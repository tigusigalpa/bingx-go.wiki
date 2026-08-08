# Error handling

`bingx-go` exposes custom errors for common BingX API failure classes. Always check the error returned by a service call before using its response.

## Error types

| Type | Meaning | Useful fields |
|---|---|---|
| `*errors.BingXException` | Base SDK exception. | `Message`, `Code`, `Response` |
| `*errors.APIException` | BingX API-level error. | `APICode`, embedded `BingXException` |
| `*errors.AuthenticationException` | Authentication or signing failure. | Embedded `BingXException` |
| `*errors.RateLimitException` | Request-rate limit reached. | Embedded `BingXException` |
| `*errors.InsufficientBalanceException` | Insufficient balance for the request. | Embedded `BingXException` |

## Classify and log failures

```go
import (
    "log"

    bingxerrors "github.com/tigusigalpa/bingx-go/v2/errors"
)

order, err := client.Trade().CreateOrder(params)
if err != nil {
    switch e := err.(type) {
    case *bingxerrors.AuthenticationException:
        log.Printf("authentication error: %v", e)
    case *bingxerrors.RateLimitException:
        log.Printf("rate limit: %v", e)
    case *bingxerrors.InsufficientBalanceException:
        log.Printf("insufficient balance: %v", e)
    case *bingxerrors.APIException:
        log.Printf("BingX API error code=%s message=%s", e.APICode, e.Message)
    case *bingxerrors.BingXException:
        log.Printf("BingX SDK error code=%d message=%s", e.Code, e.Message)
    default:
        log.Printf("unexpected error: %v", err)
    }
    return
}

_ = order
```

Log enough context to diagnose the operation—such as the symbol and a locally generated request identifier—but **never** log API secrets, authorization headers, or full credential-bearing configuration.

## Authentication and signature failures

As of `v2.3.3`, the SDK defaults to lowercase hexadecimal HMAC-SHA256 signatures. `v2.3.4` further separates the raw canonical signing string from the final encoded request and appends `signature` last. [1] [2]

When BingX reports an authentication or signature problem, verify the following in order:

1. The key and secret match the environment: production versus VST.
2. The API key has the required permission and the caller's IP is allowed, if an allowlist is configured.
3. Your code does not inject a manual `signature` or a pre-encoded batch parameter.
4. A normal BingX client is not explicitly configured with `WithSignatureEncoding("base64")`.
5. The host clock is reasonably accurate, because signed requests include a timestamp.

## Rate limits and safe retries

A rate-limit error should trigger backoff rather than an immediate retry loop. For read-only endpoints, use bounded retries with exponential backoff and jitter. Cache public data where suitable and use WebSocket streams for frequent live updates.

For state-changing operations, do not blindly retry after an uncertain network failure. First query the order, transfer, or withdrawal state using an idempotency key or client order ID where the BingX endpoint supports it. A retry can otherwise duplicate an action.

## Deprecated-method errors

Calling `client.SpotAccount().GetFundBalance()` in `v2.3.5` returns the local error `GetFundBalance is retired; use GetAccountOverview instead`. The method does not make an HTTP request. Migrate to `GetAccountOverview` as described in [Spot Accounts](Spot-Account-Service). [3]

## References

[1]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.3.3 "v2.3.3: hex signature default"
[2]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.3.4 "v2.3.4: signed request algorithm"
[3]: https://github.com/tigusigalpa/bingx-go/releases/tag/v2.3.5 "v2.3.5: retired GetFundBalance"
