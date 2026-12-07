# Equator Finance

**A Decentralized B2B FX Forward Protocol Built on Stellar**

Equator Finance is a trust-minimized, institutional-grade marketplace for Non-Deliverable Forwards (NDFs). Built on Stellar's Soroban smart contract platform, Equator connects Emerging Market (EM) businesses with OTC liquidity desks to efficiently hedge against currency volatility.

---

## 🟢 Live Testnet Demo

The Phase 1 flow runs end to end on Stellar testnet.

| | |
| --- | --- |
| **Web app** | [equatorfinance.vercel.app](https://equatorfinance.vercel.app): [importer portal](https://equatorfinance.vercel.app/importer) and [desk terminal](https://equatorfinance.vercel.app/desk) |
| **RFQ backend** | [equator-backend-uwdv.onrender.com](https://equator-backend-uwdv.onrender.com) (NestJS, Socket.IO namespace `/rfq`) |
| **Escrow contract** | [`CASEFKAL7EM4KTACG65TYCSGTZ3X3J7YDZR5J4236DW3BWWGTTSHSFHY`](https://stellar.expert/explorer/testnet/contract/CASEFKAL7EM4KTACG65TYCSGTZ3X3J7YDZR5J4236DW3BWWGTTSHSFHY) |
| **Corridors** | NGN/USD, ARS/USD, COP/USD, BRL/USD |

**What works today:** an importer requests a quote, desks quote live, and the importer accepts and deposits 10% USDC margin by calling `create_forward`. The desk then funds its side with `fund_desk_margin`, the backend indexer tracks the forward on-chain, and the oracle relayer settles it at maturity with `settle_forward`.

**Trying it:** install [Freighter](https://www.freighter.app) and switch it to Testnet. The demo uses a testnet USDC that we issue, so the wallet needs a trustline and a balance first. Use `scripts/demo-wallet.sh` in [`equator-backend`](https://github.com/Equator-Finance/equator-backend#-testnet-demo-deployment). The web app is on Vercel. The backend runs on Render's free tier, so the first live-quote connection after an idle period can take 30–60 seconds.

---

## 🛑 The Problem: Emerging Market FX Frictions

Corporate importers and fintechs in emerging markets (e.g., Nigeria, LATAM) earn revenue in local fiat but hold massive USD liabilities to international suppliers. 

Traditional hedging tools (like bank-issued FX forwards) face major roadblocks:
* **Gatekept & Slow:** Only large conglomerates get access; mid-market businesses are left completely unhedged.
* **Dollar Illiquidity:** Central bank capital controls and dollar shortages make physical currency settlement extremely difficult.
* **Exorbitant Costs:** Banks charge steep premiums (20–40% annualized forward points) while escrowed collateral sits idle in zero-yield accounts for 30–90 days.

---

## 💡 The Solution: Equator Finance

Equator Finance acts as a **USDC-Settled NDF Marketplace**, bypassing the friction of moving illiquid local currencies on-chain.

Instead of swapping physical local fiat for dollars:
1. Both the **Importer** and the **OTC Desk** lock **USDC** collateral in a Soroban smart contract.
2. At maturity, the contract checks a decentralized oracle feed for the real-world exchange rate.
3. The contract automatically calculates profit/loss and transfers the net settlement in USDC to the winning party.

### ✨ The Edge: Rehypothecation (Yield Offset)

Equator transforms dead collateral into a yield-generating asset. The smart contract includes an **optional yield sleeve** that securely deposits locked USDC into vetted decentralized lending markets and yield venues. The yield accumulated over the 30–90 day term directly offsets the effective cost of the FX hedge.

---

## 🎯 Core Usecases

### 1. Corporate Importers (Risk Hedging)
* **Scenario:** A Nigerian electronics importer owes $100,000 to a supplier in 90 days. They fear the Naira (NGN) will depreciate before the payment is due.
* **Action:** They request a quote (RFQ) on Equator. An OTC desk quotes a rate. Both parties post USDC collateral to the Equator contract.
* **Outcome:** The importer achieves budget certainty. If NGN depreciates, the contract pays out the difference in USDC at maturity.

### 2. OTC Liquidity Desks (Market Making)
* **Scenario:** A professional trading desk wants to earn yield and premiums on its capital reserves by market-making FX risk.
* **Action:** The desk accepts RFQs from importers, quoting competitive forward rates and locking matching USDC margin in escrow.
* **Outcome:** The desk earns forward premiums plus a share of the rehypothecated DeFi yield, with zero counterparty settlement risk.

---

## 🏗 System Architecture & Flow

Equator Finance combines a Request-For-Quote (RFQ) front-end with an automated Soroban escrow and yield engine.

```mermaid
sequenceDiagram
    autonumber
    actor Corporate as Corporate Importer
    participant Equator as Equator Soroban Contract
    actor Desk as OTC Desk (MM)
    participant Oracle as FX Price Oracle
    participant Yield as Yield Protocol

    %% 1. Negotiation Phase
    Corporate->>Equator: 1. Submit RFQ (Pair, Notional, Term)
    Equator-->>Desk: 2. Broadcast RFQ
    Desk->>Equator: 3. Quote Strike Rate & Premium
    Corporate->>Equator: 4. Accept Quote

    %% 2. Escrow & Funding Phase
    Corporate->>Equator: 5. Lock USDC Margin
    Desk->>Equator: 6. Lock USDC Margin
    Equator->>Equator: 7. Forward Contract Activated

    %% 3. Optional Rehypothecation
    opt Rehypothecation Enabled
        Equator->>Yield: 8. Deposit Approved % of Margin
        Note over Yield: Accumulate Yield during 30-90 day term
    end

    %% 4. Maturity & Settlement
    Note over Equator: 9. Maturity Date Reached
    opt Rehypothecation Enabled
        Equator->>Yield: 10. Withdraw Margin + Yield
    end
    Oracle->>Equator: 11. Feed Final Exchange Rate (e.g. NGN/USD)
    Equator->>Equator: 12. Calculate NDF P&L Settlement
    Equator->>Corporate: 13. Disburse Net P&L + Margin
    Equator->>Desk: 14. Disburse Net P&L + Margin + Yield Share
```

> 📖 **Master Architecture Specification:** For the deep-dive multi-repo technical architecture, sequence diagrams, state machines, and data schemas across all phases, see the [Master Architecture Specification](ARCHITECTURE.md).

---

## 🚀 Development Phases

Equator Finance is built in modular, de-risked technical phases.

### Phase 1: Core NDF Escrow & Settlement Engine
* **Goal:** Deliver a rock-solid bilateral NDF engine settling strictly in USDC, without third-party composability risk.
* **Deliverables:**
  * **Soroban Escrow Contract:** Rust-based contract managing RFQs, dual-sided USDC collateral locking, time-locked maturities, and automated settlement.
  * **Oracle Adapter:** Integration with price feeds (e.g., Pyth, Reflector, or RedStone) for tamper-resistant maturity rate calculation.
  * **RFQ Web App:** CFO-friendly dashboard for submitting RFQs, reviewing desk quotes, and tracking active contract lifecycles.
  * **Security Suite:** Comprehensive integration tests and primary smart contract audits.

### Phase 2: Yield Rehypothecation Engine (The "Edge")
* **Goal:** Integrate yield venues to turn idle escrow collateral into an active cost-reduction mechanism.
* **Deliverables:**
  * **Yield Strategy Module:** Non-custodial adapter routing locked USDC into approved money market lending pools.
  * **Risk & Reserve Buffer:** Configurable cap (e.g., max 50–80% rehypothecated) keeping a liquid reserve for immediate settlement needs.
  * **Default & Recall Waterfall:** Prioritized withdrawal logic ensuring settlement claims always take precedence over yield generation.
  * **Yield Analytics UI:** Dashboard widgets showing real-time yield accumulation and net hedge cost savings.

### Phase 3: Platform Scale & Automation
* **Goal:** Expand into a multi-currency, multi-region derivatives hub on Stellar.
* **Deliverables:**
  * **Multi-Corridor Expansion:** Support for additional currency pairs across LATAM and Africa (e.g., ARS/USD, COP/USD, BRL/USD).
  * **Automated Margin Calls:** Dynamic Variation Margin (VM) tracking to trigger top-up requests or liquidation defaults if volatility breaches threshold parameters.
  * **Fiat Anchor Integration:** Seamless SEP-24/SEP-31 Stellar anchor flows allowing businesses to move between local bank accounts and USDC margin in one click.
  * **Protocol Fee Module:** Sustainable revenue capture mechanism (basis points on notional volume and shared yield split).

---

## 📁 Repository Architecture (GitHub Organization)

To ensure strict **Separation of Concerns**, security, and independent deployment cycles, Equator Finance is structured as a multi-repository ecosystem managed under a single GitHub Organization (`github.com/equator-finance`).

```
equator-finance (GitHub Organization)
├── 📦 equator-contracts  (Rust / Soroban Smart Contracts)
├── 📦 equator-frontend   (Next.js / TypeScript / Tailwind CSS Frontend UI)
└── 📦 equator-backend    (NestJS / TypeScript Off-Chain Engine & Indexer)
```

### 1. [`equator-contracts`](https://github.com/Equator-Finance/equator-contracts) (Smart Contract Core)
* **Responsibility:** Contains all on-chain logic, WASM artifacts, and protocol security rules.
* **Key Components:**
  * `escrow`: RFQ matching, dual-margin locks, NDF P&L calculations, and settlement logic.
  * `adapters/oracle`: Interface for price feeds (Pyth/Reflector/RedStone).
  * `adapters/yield`: Modular yield strategy interfaces for rehypothecating USDC margin.
  * `tests`: Unit tests, integration tests, and Soroban environment simulations.
* **Tech Stack:** Rust, Soroban SDK, Cargo, Makefile.

### 2. [`equator-backend`](https://github.com/Equator-Finance/equator-backend) (Off-Chain Engine & Indexer)
* **Responsibility:** Manages off-chain communication, order book / RFQ matching, and transaction monitoring.
* **Key Components:**
  * `rfq`: WebSocket gateway for real-time RFQ broadcasting between CFOs and OTC desks.
  * `indexer`: Event listener monitoring Soroban RPC for contract state changes, maturity dates, and margin calls.
  * `notifications`: Alerting service (email/Telegram/push) for CFOs regarding margin calls and settlement events.
  * `kyc`: Compliance middleware hooks (Sumsub/Persona) for institutional onboarding.
* **Tech Stack:** NestJS, TypeScript, PostgreSQL (Prisma), Redis, Soroban RPC Client.

### 3. [`equator-frontend`](https://github.com/Equator-Finance/equator-frontend) (Web Frontend Application)
* **Responsibility:** User interfaces tailored for both Corporate Importers and OTC Market Makers.
* **Key Components:**
  * `importer-portal`: Dashboard for CFOs to post RFQs, manage active hedges, and monitor margin health.
  * `desk-terminal`: Professional interface for OTC desks to view RFQ order flows, quote rates, and manage collateral.
  * `stellar-wallet`: Wallet connection layer supporting Freighter, Albedo, and WalletConnect.
  * `anchor-widget`: Integration with Stellar SEP-24/31 anchors for local fiat on/off-ramping.
* **Tech Stack:** Next.js 14 (App Router), TypeScript, Tailwind CSS, Socket.IO client, `@stellar/stellar-sdk`, `@stellar/freighter-api`.

---

## 🤖 AI-Native Development Workflow

Equator Finance is configured for an AI-native development workflow leveraging Stellar's official AI tooling suite:
* **Raven MCP Server:** Remote context server (`https://raven.stellar.buzz`) configured in `.mcp.json`.
* **Stellar Agent Skills:** Embedded skills in `.github/skills/` (`smart-contracts`, `dapp`, `data`, `standards`, `assets`).
* **Documentation Context:** Structured developer documentation index at `https://developers.stellar.org/llms.txt`.

For full setup instructions and IDE configuration, read the [AI Development Workflow Guide](AI_WORKFLOW.md).
