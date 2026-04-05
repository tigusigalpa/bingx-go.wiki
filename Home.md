# Welcome to the bingx-go Wiki!

**Full-featured Golang SDK for BingX cryptocurrency exchange API v3**

[![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat-square&logo=go)](https://golang.org/)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![API v3](https://img.shields.io/badge/API-v3-blue?style=flat-square)](https://bingx-api.github.io/docs-v3/)

## 🚀 What's New in v3

**Version 1.4.0** brings full BingX API v3 support with 26+ new methods and powerful trading features:

- ✅ **TWAP Orders** - Execute large orders with minimal market impact
- ✅ **Multi-Assets Margin** - Portfolio margin across multiple positions
- ✅ **One-Click Position Reversal** - Instantly reverse LONG↔SHORT
- ✅ **Advanced Order Types** - TRIGGER_LIMIT, TRAILING_STOP_MARKET, TRAILING_TP_SL
- ✅ **Enhanced Risk Management** - Position risk, income tracking, commission history
- ✅ **Extended Market Data** - Open interest history, funding rate info, book tickers

**[📖 Read the full v3 Migration Guide](https://github.com/tigusigalpa/bingx-go/blob/main/API_V3_MIGRATION.md)**

---

## 📚 Documentation

### Getting Started
- **[Installation & Setup](Getting-Started)** - Install the SDK and configure your first client
- **[Quick Start Guide](Getting-Started#quick-start)** - Create your first trading bot in 5 minutes
- **[API v3 Features](API-v3-Features)** - Comprehensive guide to new v3 capabilities

### Core Services
- **[Market Service](Market-Service)** - Real-time prices, depth, klines, tickers, funding rates
- **[Account Service](Account-Service)** - Balance, positions, leverage, margin, risk metrics
- **[Trade Service](Trade-Service)** - Order management, TWAP orders, position control
- **[Wallet Service](Wallet-Service)** - Deposits, withdrawals, transfers

### Advanced Features
- **[WebSocket Streaming](WebSocket-Service)** - Real-time market data and account updates
- **[Error Handling](Error-Handling)** - Exception types, error codes, best practices
- **[Sub-Account Service](Sub-Account-Service)** - Sub-account management and transfers
- **[Copy Trading Service](Copy-Trading-Service)** - Copy trading operations
- **[Coin-M Futures](Coin-M-Futures)** - Coin-margined perpetual futures
- **[Advanced Features](Advanced-Features)** - Rate limiting, batch operations, testing

---

## 🎯 Quick Navigation

### By Use Case

**I want to...**

- **Get market data** → [Market Service](Market-Service)
- **Place orders** → [Trade Service](Trade-Service)
- **Check my balance** → [Account Service](Account-Service)
- **Execute large orders** → [TWAP Orders](API-v3-Features#twap-orders)
- **Manage risk** → [Position Risk](API-v3-Features#position-risk-management)
- **Stream real-time data** → [WebSocket Service](WebSocket-Service)
- **Handle errors** → [Error Handling](Error-Handling)

### By Experience Level

**Beginner**
1. [Installation & Setup](Getting-Started)
2. [Quick Start Guide](Getting-Started#quick-start)
3. [Market Service Basics](Market-Service#basic-usage)
4. [Simple Trading](Trade-Service#basic-orders)

**Intermediate**
1. [Account Management](Account-Service)
2. [Advanced Order Types](Trade-Service#advanced-order-types)
3. [WebSocket Streaming](WebSocket-Service)
4. [Error Handling](Error-Handling)

**Advanced**
1. [TWAP Orders](API-v3-Features#twap-orders)
2. [Multi-Assets Mode](API-v3-Features#multi-assets-margin)
3. [Position Risk Management](API-v3-Features#position-risk-management)
4. [Batch Operations](Advanced-Features#batch-operations)

---

## 📊 Feature Coverage

| Feature | USDT-M | Coin-M | Spot | Status |
|---------|--------|--------|------|--------|
| Market Data | ✅ | ✅ | ✅ | Complete |
| Trading | ✅ | ✅ | ⚠️ | Complete |
| Account Management | ✅ | ✅ | ✅ | Complete |
| WebSocket Streams | ✅ | ✅ | ✅ | Complete |
| TWAP Orders | ✅ | ❌ | ❌ | v3 New |
| Multi-Assets Mode | ✅ | ❌ | ❌ | v3 New |
| Position Risk | ✅ | ✅ | N/A | v3 New |

---

## 💡 Code Examples

### Basic Usage

```go
import bingx "github.com/tigusigalpa/bingx-go"

client := bingx.NewClient("API_KEY", "API_SECRET")

// Get BTC price
price, _ := client.Market().GetLatestPrice("BTC-USDT")

// Get account balance
balance, _ := client.Account().GetBalance()

// Place order
order, _ := client.Trade().CreateOrder(map[string]interface{}{
    "symbol": "BTC-USDT",
    "side": "BUY",
    "type": "LIMIT",
    "price": 50000.0,
    "quantity": 0.001,
})
```

### v3 Advanced Features

```go
import "github.com/tigusigalpa/bingx-go/services"

// TWAP Order - Execute 10 BTC over 1 hour
client.Trade().PlaceTWAPOrder(map[string]interface{}{
    "symbol": "BTC-USDT",
    "quantity": 10.0,
    "duration": 3600,
    "interval": 60,
})

// One-Click Position Reversal
client.Trade().OneClickReversePosition("BTC-USDT", nil)

// Position Risk Metrics
risk, _ := client.Account().GetPositionRisk(&symbol, nil)

// Multi-Assets Mode
client.Trade().SwitchMultiAssetsMode(true, nil)
```

---

## 🔗 External Resources

- **[GitHub Repository](https://github.com/tigusigalpa/bingx-go)**
- **[BingX API v3 Documentation](https://bingx-api.github.io/docs-v3/)**
- **[GoDoc Reference](https://pkg.go.dev/github.com/tigusigalpa/bingx-go)**
- **[Issue Tracker](https://github.com/tigusigalpa/bingx-go/issues)**
- **[Changelog](https://github.com/tigusigalpa/bingx-go/blob/main/CHANGELOG.md)**

---

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/tigusigalpa/bingx-go/blob/main/CONTRIBUTING.md) for details.

---

## 📄 License

MIT License - see [LICENSE](https://github.com/tigusigalpa/bingx-go/blob/main/LICENSE) for details.

---

**Last Updated**: April 2026 (v1.4.0 - API v3 Support)