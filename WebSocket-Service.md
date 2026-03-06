The `bingx-go` SDK provides a comprehensive WebSocket API for real-time data streaming.

### Market Data Stream

The `MarketDataStream` allows you to subscribe to public market data, such as trades, k-lines, and order book depth.

```go
// Create market data stream
stream := client.NewMarketDataStream()

// Connect to WebSocket
if err := stream.Connect(); err != nil {
    log.Fatal(err)
}
defer stream.Disconnect()

// Register message handler
stream.OnMessage(func(data map[string]interface{}) {
    fmt.Printf("Received: %+v\n", data)
})

// Subscribe to various data types
stream.SubscribeTrade("BTC-USDT")
stream.SubscribeKline("BTC-USDT", "1m")
stream.SubscribeDepth("BTC-USDT", 20)
stream.SubscribeTicker("BTC-USDT")
stream.SubscribeBookTicker("BTC-USDT")

// Start listening (blocking)
stream.Listen()
```

### Account Data Stream

The `AccountDataStream` allows you to subscribe to private account data, such as account updates, balance changes, and order updates.

```go
// Generate listen key
resp, err := client.ListenKey().Generate()
if err != nil {
    log.Fatal(err)
}
listenKey := resp["listenKey"].(string)

// Create account data stream
stream := client.NewAccountDataStream(listenKey)

if err := stream.Connect(); err != nil {
    log.Fatal(err)
}
defer stream.Disconnect()

// Listen for account updates
stream.OnAccountUpdate(func(eventType string, data map[string]interface{}) {
    fmt.Printf("Event [%s]: %+v\n", eventType, data)
})

// Listen for specific update types
stream.OnBalanceUpdate(func(balances interface{}) {
    fmt.Printf("Balance: %+v\n", balances)
})

stream.OnPositionUpdate(func(positions interface{}) {
    fmt.Printf("Positions: %+v\n", positions)
})

stream.OnOrderUpdate(func(order interface{}) {
    fmt.Printf("Order: %+v\n", order)
})

// Start listening
stream.Listen()
```
