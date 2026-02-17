# Direct CEX Integration Guide

This guide is for exchanges that integrate Polymarket **directly into their platform** — the CEX manages user private keys and makes all Polymarket API calls from its own infrastructure. There is no separate self-custodial environment. Users trade prediction markets without ever leaving the exchange.

If your exchange uses a segregated self-custodial wallet separate from the CEX, see [`cex-dex-integration.md`](cex-dex-integration.md) instead. For direct wallet provider integrations, see the [main README](../README.md).

## Overview

In this model, the CEX adds prediction markets as another product alongside spot trading, futures, etc. The exchange manages EOA private keys for each user, calls Polymarket APIs from its own servers, and handles all signing internally. Users see prediction markets in the same interface as the rest of the exchange — they never interact with wallets, gas, or blockchain directly.

## Architecture

![Direct CEX Architecture](../assets/cex.png)

### Two Layers

**CEX Environment** — The exchange's own infrastructure. This is where:
- User EOA private keys are generated and managed
- All Polymarket API calls originate (Gamma, CLOB, Data, Relay, Bridge, WebSocket)
- Order signing happens (EIP-712 signatures produced server-side)
- User balances and positions are tracked

How you architect this internally — which services call which APIs, how keys are stored, how signing is distributed — is entirely your domain. Polymarket does not prescribe any of it.

**Polygon** — Where each user's proxy wallet (Safe) is deployed via CREATE2, exchange contracts settle matched trades, and CTF tokens are held. The CLOB API matches orders off-chain and submits them to the exchange contracts for on-chain settlement.

### How This Differs from CEX / Self-Custodial

| | Direct CEX | CEX / Self-Custodial |
|---|---|---|
| **Who manages the PK** | The CEX directly | A separate self-custodial environment |
| **Where API calls originate** | CEX servers | Self-custodial wallet (client or server) |
| **User fund flow** | CEX allocates from its own wallets → Safe | User withdraws from CEX → self-custodial wallet → Safe |
| **User experience** | Prediction markets are a native CEX product | User switches between CEX and a separate wallet product |
| **Polymarket requirements** | Identical | Identical |

## Funding Flows

### Deposits: Funding User Safes

The CEX funds each user's Safe directly from its own wallets. There is no user-initiated withdrawal step.

| Path | How It Works | When to Use |
|------|-------------|-------------|
| **Direct Polygon transfer** | CEX sends USDC.e on Polygon from a hot wallet to the user's Safe address | Simplest. Use when your CEX operates on Polygon. |
| **Bridge API** | Call `POST /deposit` with the user's Safe address to get deposit addresses on other chains, then send from your hot wallet on that chain | Use when funding from a non-Polygon chain (Ethereum, Base, Arbitrum, Solana, Bitcoin). |

The Safe address is deterministic (derived from the EOA via CREATE2) and known before deployment, so funds can be sent before the Safe is even deployed.

### Withdrawals: Returning Funds to the CEX

When a user wants to withdraw from prediction markets back into their CEX balance:

1. Transfer USDC.e from the user's Safe to a CEX-controlled address on Polygon (see [Phase 6.3](../README.md#63-transfer-usdc-from-safe) in the main guide)
2. Or use `POST /withdraw` to bridge from the Safe to a CEX deposit address on another chain

## Mapping to the Integration Guide

The [main guide](../README.md) documents 9 phases. From Polymarket's perspective, the direct CEX pattern is identical to every other integration — the same APIs are called in the same order.

### Phase 1: What Polymarket Needs From You

1. **An EOA signer per user** — any object that can produce EIP-712 signatures. How you generate or manage keys internally is your choice.
2. **Builder credentials** — your platform-level HMAC credentials from the Builder Program.
3. **The standard lifecycle calls** — `RelayClient` for Safe deployment and approvals, `ClobClient` for API credential derivation and trading. The constructor signatures and parameters are documented in [Phase 1](../README.md#phase-1-wallet-infrastructure) of the main guide and are the same for all integration architectures.

The `signatureType` is `POLY_GNOSIS_SAFE` (value `2`) and `funderAddress` is the user's Safe address.

### Phase 9: Funding Differences

See [Funding Flows](#funding-flows) above. The difference is that the CEX funds Safes from its own wallets rather than users sending funds from external sources.

### Phases 2–8: No Differences

Phases 2 through 8 are **identical** regardless of integration architecture. Once a signer exists and the Safe is set up, follow the [main guide](../README.md) directly.
