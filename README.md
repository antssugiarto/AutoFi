<div align="center">

# AutoFi

**Automated DeFi Strategy Engine**

[![Solana](https://img.shields.io/badge/Solana-Devnet-9945FF?logo=solana&logoColor=white)](https://solana.com)
[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)](https://nextjs.org)
[![Anchor](https://img.shields.io/badge/Anchor-Framework-blue)](https://www.anchor-lang.com)
[![License: ISC](https://img.shields.io/badge/License-ISC-green.svg)](https://opensource.org/licenses/ISC)

</div>

---

## Overview

AutoFi simplifies DeFi workflows by turning user intents (such as maximizing yield or growing safely) into multi-step on-chain strategies selected and monitored by an automated scoring engine.

What it includes:
- Intent-based strategy selection where users pick a financial goal instead of configuring individual protocols.
- Multi-window backtesting (7d, 30d, and 90d returns) with accuracy tracking and confidence scoring.
- Automated rebalance suggestions when an active vault underperforms compared to alternative strategies.
- On-chain vault deposits and withdrawals powered by Anchor smart contracts on Solana Devnet.
- Wallet-gated routes across the dashboard and execution flow requiring an active Solana wallet connection.

---

## Project Architecture

```text
AutoFi/
├── frontend/                  # Next.js 15 (App Router) UI & wallet integration
│   ├── app/
│   │   ├── components/        # Reusable UI components (Navbar, Sidebar, WalletGuard, etc.)
│   │   ├── lib/               # Core logic (storage, API client, DeFi integrations)
│   │   │   └── defi/          # Protocol adapters (Jupiter, Lending, Staking)
│   │   ├── dashboard/         # Protected dashboard pages (Overview, Strategy, History)
│   │   ├── strategy/          # Goal selection page
│   │   ├── amount/            # Investment amount input
│   │   ├── preview/           # Strategy preview before execution
│   │   ├── execute/           # On-chain transaction execution
│   │   └── withdraw/          # Vault withdrawal flow
│   └── idl/                   # Anchor IDL for smart contract interaction
├── backend/                   # Express.js AI strategy engine & performance API
│   └── src/
│       ├── controllers/       # Route handlers (intent, performance, rebalance)
│       ├── services/          # Business logic (strategy scoring, backtest, confidence)
│       ├── config/            # Strategy configurations and pool definitions
│       └── utils/             # Shared helpers
└── autofi-smart-contract/     # Anchor/Rust Solana program
    ├── programs/              # Smart contract source (vault deposit/withdraw)
    └── tests/                 # Integration tests
```

---

## How It Works

```text
User Intent (Pick a Goal)
  -> AI Scoring Engine (Multi-window backtesting)
  -> Strategy Preview (Expected APY, risk, & confidence)
  -> On-Chain Execution (Anchor vault on Solana Devnet)
  -> Performance Monitoring & Rebalance Suggestions
```

1. The user chooses a DeFi goal (such as Maximize Profit or Grow Safely) and enters an investment amount.
2. The backend evaluates available strategies against 7d, 30d, and 90d historical windows and picks the best fit.
3. Before signing, the user reviews the projected APY, risk profile, and confidence score.
4. Funds are deposited into an Anchor vault on Solana Devnet and routed through the selected DeFi steps (swap, lend, stake).
5. The backend compares actual returns against projections using a weighted moving average and suggests rebalancing if a stronger strategy emerges.

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [Solana CLI](https://docs.solana.com/cli/install-solana-cli-tools) and [Anchor](https://www.anchor-lang.com/docs/installation) *(only needed if modifying or redeploying the smart contract)*
- A Solana wallet (such as [Phantom](https://phantom.app/)) switched to Devnet

### 1. Clone the Repository

```bash
git clone https://github.com/antssugiarto/AutoFi.git
cd AutoFi
```

### 2. Start the Backend

```bash
cd backend
npm install
npm start
# Server runs at http://localhost:3001
```

### 3. Start the Frontend

```bash
cd frontend
npm install
npm run dev
# App runs at http://localhost:3000
```

### 4. Connect Wallet

1. Open `http://localhost:3000` in your browser.
2. Switch your Phantom wallet network to Devnet.
3. Click **Connect Wallet** to start using AutoFi.

### 5. Deploy Smart Contract *(Optional)*

The smart contract is already deployed on Devnet. To build and redeploy it yourself:

```bash
cd autofi-smart-contract
anchor build
anchor deploy
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15, TypeScript, Solana Wallet Adapter |
| Backend | Express.js, Node.js |
| Smart Contract | Anchor Framework, Rust |
| Blockchain | Solana (Devnet) |
| Styling | Custom CSS Design System (Material 3 inspired) |

---

## Key Files

| File | Purpose |
|---|---|
| `frontend/app/lib/storage.ts` | Client-side vault and transaction state management |
| `frontend/app/lib/performanceTracker.ts` | Frontend to backend performance reporting loop |
| `frontend/app/components/wallet-guard.tsx` | Route protection that redirects when no wallet is connected |
| `backend/src/services/strategyService.js` | Strategy scoring and multi-window backtesting |
| `backend/src/services/performanceService.js` | Accuracy tracking and confidence calculation |
| `backend/data/performance.json` | Persistent performance history storage |

---

## License

ISC © AutoFi Team
