# Omnibus Account Model Guide

This guide is for projects that operate **one or a few proxy wallets on behalf of all users** rather than deploying a separate wallet per user. The project manages all Polymarket interactions through an omnibus wallet and tracks per-user balances and positions in an internal ledger.

If your integration deploys a separate Safe per user, see the [non-custodial dapp](non-custodial-dapp.md), [CEX / self-custodial](cex-dex-integration.md), or [direct CEX](direct-cex-integration.md) guides instead.

## Overview

In this model, the project operates like a broker. Users deposit fiat or crypto into the project — they may not have an EOA wallet at all. The project aggregates user funds into one or a small pool of omnibus wallets, which hold all on-chain positions. When a user wants to trade, they submit an order intent to the project, and the project signs and submits the order to the CLOB from the omnibus wallet.

Per-user accounting (balances, positions, P&L) lives entirely in the project's internal DB/Ledger. On-chain, everything flows through the omnibus wallet(s).

## Architecture

![Omnibus Account Model](../assets/omnibus-account.png)

### Four Layers

**Project Client** — The user-facing interface. Users browse markets, submit order intents, and view their positions and P&L. There is no wallet connection and no blockchain interaction from the user's perspective.

**Project Server** — Two components:
- **DB / Ledger** — Internal per-user accounting. Tracks user balances, positions, trades, and P&L. Receives market data from Gamma API and WebSocket, and reconciles against on-chain state via the Data API.
- **Omnibus Wallet** — The EOA (or small pool of EOAs) and their corresponding Safe(s). All Polymarket API calls that require signing originate here: CLOB orders, Relay operations (Safe deploy, approvals, transfers), and Bridge deposits/withdrawals.

**Polymarket Infra** — The same APIs as every other integration:
- **Gamma API** → market data, events, metadata → feeds into DB/Ledger
- **Data API** → positions, trades, leaderboards → used for reconciliation against on-chain state
- **WebSocket** → real-time book updates, fills, events, resolutions → feeds into DB/Ledger
- **CLOB API** → receives EIP-712 signed orders from the Omnibus Wallet
- **Relayer** → deploys the omnibus Safe, executes token approvals, transfers
- **Bridge API** → deposits into and withdrawals from the omnibus Safe

**Polygon** — The omnibus proxy wallet (Safe) deployed via CREATE2. All positions (CTF tokens) are held here. The exchange contracts settle matched trades into this wallet.

### How This Differs from Per-User Models

| | Per-User Models (A, B, C) | Omnibus (D) |
|---|---|---|
| **Proxy wallets** | One Safe per user | One or a few Safes for all users |
| **On-chain positions** | Each user's Safe holds their own positions | Omnibus Safe holds all positions |
| **User accounting** | On-chain state is the source of truth | Project's internal DB/Ledger is the source of truth |
| **API credentials** | One set of CLOB API credentials per user | One set per omnibus wallet |
| **Data API** | Used directly for user queries (positions, P&L) | Used for reconciliation against on-chain state |
| **User wallet** | User has an EOA (or one is managed for them) | User may not have a wallet at all |
| **Order flow** | User's wallet signs orders | Omnibus wallet signs orders on behalf of users |

## Funding Flows

### Deposits: User → Omnibus Safe

Users deposit fiat or crypto into the project through whatever onramp the project provides. The project is responsible for getting those funds into the omnibus Safe:

| Path | How It Works |
|------|-------------|
| **Direct Polygon transfer** | Project sends USDC.e on Polygon from its own wallet to the omnibus Safe address |
| **Bridge API** | Call `POST /deposit` with the omnibus Safe address to get deposit addresses on other chains, then send from the project's wallet on that chain |

The user never interacts with the Safe or blockchain. From their perspective, they deposit into the project and have a balance to trade with.

### Withdrawals: Omnibus Safe → User

When a user withdraws:

1. Project transfers USDC.e from the omnibus Safe to a project-controlled address (see [Phase 6.3](../README.md#63-transfer-usdc-from-safe) in the main guide)
2. Project credits the user through its own withdrawal pipeline (fiat, crypto, etc.)

Alternatively, use `POST /withdraw` to bridge from the omnibus Safe to a destination address on another chain.

## Mapping to the Integration Guide

The omnibus model uses the same Polymarket APIs but differs from the per-user model in several phases.

### Phase 1: Wallet Infrastructure

The setup is simpler — only one (or a few) wallets to configure, not one per user:

- **One EOA** (or a small pool) managed by the project
- **One Safe** derived and deployed via Relay for each EOA
- **One set of token approvals** per Safe
- **One set of CLOB API credentials** derived per omnibus wallet

The standard lifecycle (Relay init → derive Safe → deploy → approvals → derive API creds) runs once per omnibus wallet, not per user. See [Phase 1](../README.md#phase-1-wallet-infrastructure) in the main guide.

### Phase 2: Market Discovery

Same as all architectures — Gamma API for events, markets, and metadata. In the omnibus model, this data typically feeds into the project's DB/Ledger to serve users.

### Phase 3: Trading

The project translates user order intents into CLOB orders signed by the omnibus wallet. All orders on the CLOB appear as the omnibus wallet. The project's internal ledger attributes each trade to the originating user.

The CLOB API endpoints and order construction are the same as documented in [Phase 3](../README.md#phase-3-trading-via-clob) of the main guide.

### Phase 4: Position Management

The project's internal DB/Ledger is the source of truth for per-user positions, not the Data API. The Data API shows positions for the omnibus wallet as a whole — useful for reconciliation against on-chain state, but not for serving per-user data directly.

### Phase 5 & 6: Resolution and Redemption

Resolution works the same mechanically. The difference is that the omnibus wallet redeems winning positions in bulk, and the project credits individual users via its internal ledger.

### Phase 7: Geoblocking

Still applies — the project must enforce geographic restrictions on its users.

### Phase 8: Real-Time Data

WebSocket feeds (CLOB order book updates, fills, events) feed into the project's DB/Ledger for real-time user-facing data.

### Phase 9: Deposits & Withdrawals

See [Funding Flows](#funding-flows) above. The key difference is that deposits and withdrawals are project-to-Safe, not user-to-Safe.
