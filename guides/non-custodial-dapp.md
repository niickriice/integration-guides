# Non-Custodial Dapp Integration Guide

This guide is for dapps, wallets, and frontends integrating Polymarket where **the user controls their own keys**. The app connects to the user's wallet and calls Polymarket APIs from its frontend or backend. This is the most common integration pattern and the one the [main README](../README.md) is written for.

If your platform custodies user keys, see [`direct-cex-integration.md`](direct-cex-integration.md) or [`cex-dex-integration.md`](cex-dex-integration.md) instead.

## Overview

In this model, your application connects to the user's existing wallet. The user signs transactions with their own private key — your app never has access to it. The app calls Polymarket APIs on behalf of the user, using signatures produced by their wallet.

This covers prediction market dapps, wallet-native integrations, portfolio apps that add trading, and any application where the user brings their own signer or utilizes a non-custodial wallet provider.

## Architecture

```
User Wallet (EOA) ─── Your Dapp (FE / BE) ─── Polymarket APIs ─── Polygon (Safe)
```

**Two layers:**

| Layer | Description |
|-------|-------------|
| **Your Dapp + User Wallet** | The user connects their wallet (via Privy, Turnkey, Magic, wagmi, or any web3 provider). Your app calls Polymarket APIs using signatures from the user's wallet. |
| **Polygon** | Where each user's proxy wallet (Safe) is deployed, exchange contracts settle trades, and CTF tokens are held. |

### Wallet Provider

Any web3 provider that produces an ethers `Wallet` or `JsonRpcSigner` works. The `RelayClient` and `ClobClient` constructors accept the same signer interface regardless of provider:

- **Embedded wallets** (Privy, Magic, Turnkey) — seamless UX, user doesn't manage seed phrases
- **Browser wallets** (MetaMask, Coinbase Wallet, Phantom) — user connects an existing wallet
- **wagmi/viem** — framework-level wallet abstraction, works with any connector

Polymarket does not prescribe a wallet provider. The signer just needs to produce EIP-712 signatures.

## Implementation

The [main README](../README.md) is the complete implementation guide for this architecture. All 9 phases apply directly with no modifications:

| Phase | What to Do |
|-------|-----------|
| **1. Wallet Infrastructure** | Connect user wallet, deploy Safe, set approvals, derive API creds |
| **2. Market Discovery** | Fetch events and markets from Gamma API |
| **3. Trading** | Place/cancel orders via CLOB with builder attribution |
| **4. Position Management** | Show positions, P&L, activity via Data API |
| **5. Market Resolution** | Display resolution status from Gamma |
| **6. Redemption & Transfers** | Redeem winnings, transfer USDC via Relay |
| **7. Geoblocking** | Enforce geographic restrictions |
| **8. Real-Time Data** | Live order books and sports scores via WebSocket |
| **9. Deposits & Withdrawals** | Multi-chain funding via Bridge API |
