The `MarketService` provides methods for accessing market data from the BingX API.

### GetFuturesSymbols

Retrieves all perpetual futures symbols.

```go
symbols, err := client.Market().GetFuturesSymbols()
```

### GetSpotSymbols

Retrieves all spot symbols.

```go
symbols, err := client.Market().GetSpotSymbols()
```

### GetAllSymbols

Retrieves all symbols (both spot and perpetual futures).

```go
symbols, err := client.Market().GetAllSymbols()
```

### GetLatestPrice

Retrieves the latest price for a specific symbol.

```go
price, err := client.Market().GetLatestPrice("BTC-USDT")
```

### GetSpotLatestPrice

Retrieves the latest spot price for a specific symbol.

```go
price, err := client.Market().GetSpotLatestPrice("BTC-USDT")
```

### GetDepth

Retrieves the order book depth for a specific symbol.

```go
depth, err := client.Market().GetDepth("BTC-USDT", 20)
```

### GetSpotDepth

Retrieves the spot order book depth for a specific symbol.

```go
depth, err := client.Market().GetSpotDepth("BTC-USDT", 20)
```

### GetKlines

Retrieves k-line (candlestick) data for a specific symbol.

```go
klines, err := client.Market().GetKlines("BTC-USDT", "1h", 100, nil, nil)
```

### Get24hrTicker

Retrieves the 24-hour ticker statistics for a specific symbol or all symbols.

```go
// For a specific symbol
ticker, err := client.Market().Get24hrTicker("BTC-USDT")

// For all symbols
tickers, err := client.Market().Get24hrTicker(nil)
```

### GetFundingRateHistory

Retrieves the funding rate history for a specific symbol.

```go
fundingRate, err := client.Market().GetFundingRateHistory("BTC-USDT", 100)
```

