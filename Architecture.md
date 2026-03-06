The `bingx-go` SDK is designed with a modular and extensible architecture. The core of the SDK is the `Client`, which provides access to all the different services. Each service is responsible for a specific set of functionalities, such as market data, account management, or trading.

### Project Structure

The project is organized into the following main directories:

- **`client.go`**: The main client that orchestrates all the services.
- **`coinm_client.go`**: The client for Coin-M futures.
- **`http/`**: The HTTP client with HMAC signing.
- **`errors/`**: Custom error types.
- **`services/`**: All the different services, such as `market`, `account`, `trade`, etc.
- **`websocket/`**: The WebSocket client and stream implementations.
- **`examples/`**: Usage examples for different features of the SDK.

### Design Principles

The SDK is built upon the following design principles:

- **Single Responsibility**: Each service has a single responsibility and handles a specific domain.
- **Dependency Injection**: The HTTP client is injected into the services for better testability.
- **Functional Options**: The client can be configured using functional options for more flexibility.
- **Error Transparency**: The SDK provides rich error types for easier debugging.
- **Immutability**: The client is thread-safe by design.
