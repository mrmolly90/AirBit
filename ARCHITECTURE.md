# Airbit Wallet — Production System Architecture

## Overview

Airbit Wallet is a mobile-first React SPA that streams real-time cryptocurrency market data via WebSocket, persists user preferences and wallet state locally, and is designed to scale horizontally with a lightweight backend.

---

## System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                          │
│                                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────┐   │
│  │ HomeView │  │ TradeView│  │AssetsView│  │ SettingsView  │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └───────┬───────┘   │
│       │              │              │                │           │
│       └──────────────┴──────────────┴────────────────┘           │
│                              │                                   │
│                    ┌─────────┴──────────┐                        │
│                    │   React State Mgmt  │                        │
│                    │  (useState, hooks)  │                        │
│                    └─────────┬──────────┘                        │
│                              │                                   │
│              ┌───────────────┼───────────────┐                   │
│              │               │               │                   │
│     ┌────────┴───┐  ┌───────┴──────┐  ┌─────┴──────┐            │
│     │  localStorage │  useBybit    │  │  IndexedDB  │            │
│     │  (prefs,      │  Tickers    │  │  (future)   │            │
│     │   wallet)     │  (WebSocket) │  │             │            │
│     └──────────────┘  └─────┬──────┘  └────────────┘            │
│                             │                                    │
└─────────────────────────────┼────────────────────────────────────┘
                              │
                              │ WebSocket (wss://stream.bybit.com)
                              │
                    ┌─────────┴──────────┐
                    │   Bybit V5 Public   │
                    │   WebSocket API     │
                    │   (no auth needed)  │
                    └────────────────────┘
```

### Future Backend (when scaling)

```
┌──────────┐     ┌────────────┐     ┌─────────────┐     ┌──────────┐
│  Client  │────▶│  API GW    │────▶│  Auth Svc   │────▶│  User DB │
└──────────┘     │  (Kong/    │     └─────────────┘     └──────────┘
                 │   Envoy)   │     ┌─────────────┐     ┌──────────┐
                 └─────┬──────┘────▶│  Order Svc  │────▶│  TX DB   │
                       │           └─────────────┘     └──────────┘
                       │           ┌─────────────┐     ┌──────────┐
                       └──────────▶│  Market Svc  │────▶│  Redis   │
                                   │  (WebSocket  │     │  (cache) │
                                   │   aggregator)│     └──────────┘
                                   └─────────────┘
```

---

## Component Tree

```
<AirbitWallet>
  ├── <StatusBar />              # Top bar: version + connection indicator
  ├── <main>
  │   ├── <HomeView />           # Wallet balance, quick actions, promo
  │   │   └── <ActionButton />   # Reusable quick-action button
  │   ├── <TradeView />          # Live market tickers via WebSocket
  │   │   ├── <ConnectionBadge /># WS live/connecting indicator
  │   │   ├── <MarketRow />      # Individual pair row
  │   │   └── <EarnCard />       # Yield engine promotional card
  │   ├── <AssetsView />         # Portfolio breakdown
  │   │   └── <PortfolioRow />   # Wallet sub-account row
  │   └── <SettingsView />       # Security toggles, theme switch
  │       └── <ToggleRow />      # Reusable toggle switch
  └── <BottomNav />              # 4-tab persistent navigation
```

---

## Data Flow

### WebSocket → TradeView

```
Bybit WS ──▶ useBybitTickers hook ──▶ tickers state (useState)
                                         │
                                         ▼
                                   TradeView reads tickers[symbol]
                                         │
                                         ▼
                                   formatMarketData(symbol) →
                                   { pair, price, change, isPositive }
```

### State Management Strategy

| Concern | Approach | Why |
|---|---|---|
| **UI state** (active tab, theme) | `useState` in root component | Simple, no global store needed |
| **WebSocket data** | Custom hook with `useRef` + `useState` | Encapsulated connection lifecycle |
| **User preferences** | `localStorage` | Persists across sessions |
| **Wallet balance** | `localStorage` | Client-side only (demo) |
| **Future: Auth tokens** | `sessionStorage` | Cleared on tab close |

---

## API Design (Future Backend)

### REST Endpoints

```
POST   /api/v1/auth/register     # Create account
POST   /api/v1/auth/login        # Authenticate → JWT
POST   /api/v1/auth/2fa/verify   # Verify 2FA code
GET    /api/v1/wallet/balance    # Get wallet balances
POST   /api/v1/wallet/deposit    # Generate deposit address
POST   /api/v1/wallet/withdraw   # Submit withdrawal
POST   /api/v1/orders/swap       # Create swap order
GET    /api/v1/orders/history    # Get order history
GET    /api/v1/user/preferences  # Get user settings
PUT    /api/v1/user/preferences  # Update settings
```

### WebSocket Topics (Bybit V5)

```
Ticker:     tickers.{symbol}      # 24h ticker data
OrderBook:  orderbook.200.{symbol} # Top 200 bids/asks
Trade:      publicTrade.{symbol}   # Recent trades
Kline:      kline.{interval}.{symbol} # Candlestick data
```

---

## Database Schema (Future PostgreSQL)

```sql
-- Users
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    is_2fa_enabled BOOLEAN DEFAULT false,
    is_biometric_enabled BOOLEAN DEFAULT false,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Wallets
CREATE TABLE wallets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    asset VARCHAR(10) NOT NULL,
    balance DECIMAL(30,8) DEFAULT 0,
    locked DECIMAL(30,8) DEFAULT 0,
    UNIQUE(user_id, asset)
);

-- Transactions
CREATE TABLE transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    type VARCHAR(20) NOT NULL,  -- deposit, withdrawal, swap, trade
    asset VARCHAR(10) NOT NULL,
    amount DECIMAL(30,8) NOT NULL,
    fee DECIMAL(30,8) DEFAULT 0,
    status VARCHAR(20) DEFAULT 'pending',
    tx_hash VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    confirmed_at TIMESTAMPTZ
);

-- Orders (Swaps/Trades)
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    from_asset VARCHAR(10) NOT NULL,
    to_asset VARCHAR(10) NOT NULL,
    from_amount DECIMAL(30,8) NOT NULL,
    to_amount DECIMAL(30,8) NOT NULL,
    rate DECIMAL(30,8) NOT NULL,
    fee DECIMAL(30,8) DEFAULT 0,
    status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_wallets_user_id ON wallets(user_id);
CREATE INDEX idx_transactions_user_id ON transactions(user_id);
CREATE INDEX idx_transactions_created_at ON transactions(created_at DESC);
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);
```

---

## Caching Strategy

| Layer | Cache | TTL | Strategy |
|---|---|---|---|
| **WebSocket data** | In-memory `tickers` state | Real-time (delta) | Merge snapshots + deltas |
| **Market prices** | `localStorage` | 30s | API fallback if WS down |
| **User preferences** | `localStorage` | Permanent | Direct read/write |
| **Future: API responses** | Redis | 60s | Cache-aside pattern |
| **Future: JWT tokens** | Redis | Token expiry | Blacklist on logout |

---

## Production Deployment

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Cloudflare│───▶│  Nginx   │───▶│  Vite    │───▶│  Browser │
│  (CDN +   │     │  (reverse│     │  (static │     │          │
│   DNS)    │     │   proxy) │     │   assets)│     │          │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
```

### Build Pipeline

```bash
npm run build          # → dist/ folder with minified assets
npx serve dist -s      # Serve static SPA
# Or deploy to: Vercel, Netlify, Cloudflare Pages, S3 + CloudFront
```

---

## Scalability Considerations

1. **WebSocket reconnection** — Exponential backoff with jitter prevents thundering herd on reconnect
2. **Delta reconciliation** — Only merge changed fields, not full state replacement
3. **Component isolation** — Each view is lazy-loadable; code-split by route
4. **localStorage batching** — Debounce writes to avoid layout thrashing
5. **Future: Service Worker** — Cache API responses, enable offline mode
6. **Future: Web Worker** — Offload WebSocket parsing to a worker thread