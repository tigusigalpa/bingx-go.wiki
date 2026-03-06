# Welcome to the bingx-go Wiki!

This wiki provides detailed documentation for the `bingx-go` SDK, a comprehensive Golang client for the BingX cryptocurrency exchange API.

## Introduction

`bingx-go` is a full-featured Golang SDK for the BingX cryptocurrency exchange API. It supports USDT-M & Coin-M perpetual futures, spot trading, market data, WebSocket streams, account management, and copy trading. The SDK is type-safe, production-ready, and secured with HMAC-SHA256. It offers complete API coverage with idiomatic Go interfaces.

## Installation

To install the SDK, you need Go 1.21+ and a BingX account with API keys for authenticated endpoints.

```bash
go get github.com/tigusigalpa/bingx-go
```

The only external dependency is `github.com/gorilla/websocket` for WebSocket features.

## Quick Start

Here's a quick example of how to use the `bingx-go` client to get the latest price of BTC-USDT, retrieve your account balance, and create a new order.

```go
package main

import (
	"fmt"
	"log"

	bingx "github.com/tigusigalpa/bingx-go"
)

func main() {
	// Create client
	client := bingx.NewClient(
		"YOUR_API_KEY",
		"YOUR_API_SECRET",
		bingx.WithBaseURI("https://open-api.bingx.com"),
		bingx.WithSignatureEncoding("base64"),
	)

	// Get current price
	price, err := client.Market().GetLatestPrice("BTC-USDT")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("BTC price: %v\n", price)

	// Get account balance
	balance, err := client.Account().GetBalance()
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("Balance: %v\n", balance)

	// Create an order
	order, err := client.Trade().CreateOrder(map[string]interface{}{
		"symbol":       "BTC-USDT",
		"side":         "BUY",
		"type":         "LIMIT",
		"positionSide": "LONG",
		"price":        50000.0,
		"quantity":     0.001,
	})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("Order created: %v\n", order)
}
```
