The `bingx-go` SDK provides a set of custom error types to help you handle different types of errors that may occur when interacting with the BingX API.

### Error Types

The following are the main error types you may encounter:

- **`BingXException`**: The base exception for all errors.
- **`APIException`**: For API-level errors that include an error code from the BingX API.
- **`AuthenticationException`**: For authentication failures.
- **`RateLimitException`**: When the API rate limit is exceeded.
- **`InsufficientBalanceException`**: When there is not enough balance to perform an operation.

### Handling Errors

Here is an example of how to handle different error types:

```go
import "github.com/tigusigalpa/bingx-go/v2/errors"

// ...

order, err := client.Trade().CreateOrder(params)
if err != nil {
    switch e := err.(type) {
    case *errors.AuthenticationException:
        log.Printf("Authentication error: %v", e)
    case *errors.RateLimitException:
        log.Printf("Rate limit exceeded: %v", e)
    case *errors.InsufficientBalanceException:
        log.Printf("Insufficient balance: %v", e)
    case *errors.APIException:
        log.Printf("API error [%s]: %v", e.APICode, e)
    default:
        log.Printf("Error: %v", err)
    }
    return
}
```
