# CEX / Self-Custodial Integration Guide

This guide is for custodial platforms integrating Polymarket through a **segregated self-custodial environment**. If you're building a direct wallet provider integration, see the [main README](../README.md) instead.

## Overview

In this model, users hold funds in a centralized environment and withdraws to a separate self-custodial wallet to trade on Polymarket. All Polymarket API calls originate from the self-custodial environment — the centralized platform never interacts with Polymarket directly.

This is similar to the Coinbase / Base Wallet pattern: the exchange and the self-custodial wallet are distinct products, and the user bridges funds between them.

## Architecture

![CEX / Self-Custodial Architecture](../assets/cex-dex.png)

### The Three Layers

**Centralized Environment** — A CEX or any entity that custodies user funds. Users withdraw from here to trade prediction markets. This layer has no interaction with Polymarket APIs.

**Self-Custodial Environment** — A segregated wallet where the EOA private key lives and all Polymarket integration happens. This is entirely your domain to architect:

- Client-side signing (browser wallet, mobile enclave)
- Server-side signing (raw private key, HSM, KMS)
- Managed signers (Embedded Wallets, AWS KMS)
- Hybrid approaches (server generates key, client signs)

Polymarket does not prescribe the architecture. What matters is that this environment has access to an EOA signer and can call the Polymarket APIs.

**Polygon** — Where the proxy wallet (Safe) is deployed via CREATE2 with the EOA signer, exchange contracts settle matched trades, and CTF tokens are held. The CLOB API matches orders off-chain and submits them to the exchange contracts for onchain settlement.

## Funding Flows

### Deposits: CEX → Polymarket

Three options — choose based on your CEX's withdrawal capabilities:

**Option 1: Direct Polygon Transfer** (simplest)

If your CEX supports Polygon USDC.e withdrawals, send directly to the user's Safe address:

```
CEX ──(Polygon USDC.e withdrawal)──> User's Safe Address (on Polygon)
```

The Safe address is known before deployment (deterministic via CREATE2), so funds can be sent even before the Safe is deployed. They'll be available once the Safe exists.

**Option 2: Bridge API**

If your CEX withdraws on a different chain (Ethereum, Base, Arbitrum, Solana, Bitcoin), use the Bridge API to get a deposit address:

```
CEX ──(withdraw on any chain)──> Bridge Deposit Address ──(auto-bridged)──> User's Safe (Polygon)
```

```bash
# Get deposit addresses for the user's Safe
curl -X POST 'https://gamma-api.polymarket.com/deposit' \
  -H 'Content-Type: application/json' \
  -d '{"address": "0xUSER_SAFE_ADDRESS"}'
```

This returns deposit addresses on all supported chains. The Bridge automatically converts and bridges funds to USDC.e on Polygon.

**Option 3: Via Self-Custodial Wallet**

If the self-custodial environment manages an intermediate wallet:

```
CEX ──(withdraw)──> Self-Custodial Wallet ──(transfer or Bridge)──> User's Safe
```

### Withdrawals: Polymarket → CEX

Reverse the deposit flow:

1. Transfer USDC.e from Safe to a destination address (see [Phase 6.3](../README.md#63-transfer-usdc-from-safe) in the main guide)
2. Deposit into the CEX — either directly on Polygon, or use `POST /withdraw` to bridge to the CEX's deposit address on another chain

## Mapping to the Integration Guide

The [main guide](../README.md) documents 9 phases. From Polymarket's perspective, the CEX / self-custodial pattern changes almost nothing — the same APIs are called in the same order. The only difference is the **source of the EOA signer**, which is entirely your domain.

### Phase 1: What Polymarket Needs From You

Regardless of how your self-custodial environment is architected, Phase 1 requires you to provide:

1. **An EOA signer** — any object that can produce EIP-712 signatures. How you create or manage it (browser wallet, server-side key, managed signer, HSM) is your choice.
2. **Builder credentials** — your platform-level HMAC credentials from the Builder Program. These can be configured as `localBuilderCreds` (if your backend signs directly) or via `remoteBuilderConfig` (if you delegate signing to a separate service).
3. **The standard lifecycle calls** — `RelayClient` for Safe deployment and approvals, `ClobClient` for API credential derivation and trading. The constructor signatures and parameters are documented in [Phase 1](../README.md#phase-1-wallet-infrastructure) of the main guide and are the same for all integration architectures.

The `signatureType` is `POLY_GNOSIS_SAFE` (value `2`) and `funderAddress` is the user's Safe address.

### Phase 9: Funding Differences

See [Funding Flows](#funding-flows) above. The Bridge API endpoints are identical — the only difference is where funds originate (CEX withdrawal vs. user's external wallet).

### Phases 2–8: No Differences

Phases 2 through 8 are **identical** regardless of integration architecture. Once a signer exists and the Safe is set up, follow the [main guide](../README.md) directly.
