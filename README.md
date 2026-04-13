<div align="center">

# OyaShip

**Social commerce with trustless escrow for cross-border trade.**

*Built on Stellar.*

[![Swift](https://img.shields.io/badge/Swift-5.9-F05138?logo=swift)](https://swift.org/)
[![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=node.js)](https://nodejs.org/)
[![Soroban](https://img.shields.io/badge/Soroban-Stellar-7C68EE)](https://soroban.stellar.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>

---

## What is OyaShip?

OyaShip is a mobile social commerce platform where importers discover products from global suppliers, negotiate in real-time chat, and pay safely through smart contract escrow on Stellar. The buyer's money is locked onchain until they confirm goods arrived.

**Alibaba with onchain escrow — built for traders who currently fly abroad because they can't trust a wire transfer.**

---

## Monorepo Structure

```
OyaShip/
├── mobile/              SwiftUI iOS app
│   └── OyaShip/
│       ├── OyaShipApp.swift
│       ├── RootView.swift
│       ├── Models/           Data models
│       ├── Services/         Auth + API clients
│       ├── Theme/            Design system
│       ├── Components/       Reusable UI
│       └── Views/
│           ├── Auth/         Landing, role selection
│           ├── Feed/         Social feed
│           ├── Discover/     Marketplace
│           ├── Chat/         Inbox + messaging
│           ├── Listing/      Product detail
│           ├── Sell/         Seller dashboard
│           ├── Escrow/       Deal management
│           └── Profile/      Wallet + settings
│
├── backend/             Node.js + Express API
│   ├── src/
│   │   ├── index.js          Entry point
│   │   ├── config/           Supabase + Stellar clients
│   │   ├── routes/           users, posts, listings, chat, deals
│   │   ├── services/         Stellar escrow logic
│   │   └── middleware/       Auth
│   └── package.json
│
└── smartcontract/       Soroban (Rust) on Stellar
    ├── Cargo.toml             Workspace config
    ├── contracts/
    │   └── oyaship-escrow/
    │       ├── Cargo.toml
    │       └── src/lib.rs     Escrow contract
    └── scripts/
        └── deploy.sh          Testnet deployment
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Mobile** | Swift 5.9, SwiftUI 5 (iOS 17.5+) |
| **Backend** | Node.js 20, Express, Supabase |
| **Smart contract** | Rust, Soroban SDK (Stellar) |
| **Blockchain** | Stellar Testnet (Horizon + Soroban) |
| **Auth** | Ed25519 keypair via CryptoKit, iOS Keychain |
| **Database** | Supabase (Postgres + Realtime) |

---

## Getting Started

### Mobile

```bash
cd mobile
open OyaShip.xcodeproj    # or create via Xcode → New Project
# Select iPhone simulator → Cmd+R
```

No external dependencies. Pure SwiftUI + Apple frameworks.

### Backend

```bash
cd backend
cp .env.example .env       # fill in Supabase + Stellar keys
npm install
npm run dev                # http://localhost:3000
```

### Smart Contract

```bash
# Install Soroban CLI: https://soroban.stellar.org/docs/getting-started/setup
cd smartcontract
soroban contract build
chmod +x scripts/deploy.sh
./scripts/deploy.sh
```

---

## Escrow Flow

```mermaid
flowchart LR
    B(["Buyer"]) -->|1 createDeal + lock XLM| SC["Soroban<br/>Escrow Contract"]
    S(["Seller"]) -->|2 markShipped| SC
    B -->|3 confirmReceived| SC
    SC -->|4 release XLM| S
    SC -->|reputation +1| S

    B -.->|dispute| SC
    SC -.->|resolve| A(["Arbiter"])
```

---

## API Routes

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `POST` | `/api/users` | Create or find user |
| `PATCH` | `/api/users/:id/role` | Set buyer/seller role |
| `GET` | `/api/posts` | Fetch social feed |
| `POST` | `/api/posts` | Create post |
| `GET` | `/api/listings` | Fetch marketplace |
| `POST` | `/api/listings` | Create listing |
| `GET` | `/api/chat/conversations` | Fetch conversations |
| `POST` | `/api/chat/messages` | Send message |
| `POST` | `/api/deals` | Create escrow deal |
| `POST` | `/api/deals/:id/ship` | Mark shipped |
| `POST` | `/api/deals/:id/confirm` | Confirm + release |
| `POST` | `/api/deals/:id/dispute` | Raise dispute |
| `POST` | `/api/deals/:id/cancel` | Cancel + refund |

---

## Smart Contract Functions

| Function | Caller | Effect |
|---|---|---|
| `initialize(arbiter)` | Deployer | Set arbiter address |
| `create_deal(buyer, seller, amount, description, deadline)` | Buyer | Lock tokens, status → Created |
| `mark_shipped(seller, deal_id)` | Seller | Created → Shipped |
| `confirm_received(buyer, deal_id)` | Buyer | Shipped → Confirmed, release funds |
| `cancel_deal(buyer, deal_id)` | Buyer | Created → Cancelled, refund |
| `raise_dispute(caller, deal_id)` | Either | → Disputed |
| `resolve_dispute(arbiter, deal_id, refund_buyer)` | Arbiter | Disputed → Resolved |
| `get_deal(deal_id)` | Anyone | View deal |
| `get_reputation(user)` | Anyone | View completed deals count |

---

## License

MIT

