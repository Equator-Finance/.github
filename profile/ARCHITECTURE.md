# Equator Finance: Master System Architecture

> 📖 **Target Audience:** Software Engineers, Smart Contract Auditors, System Architects, and Financial Quant Developers.  
> **Repository:** `https://github.com/Equator-Finance/.github`

---

## 📑 Table of Contents
1. [System Overview & High-Level Architecture](#1-system-overview--high-level-architecture)
2. [Technology Stack Specification](#2-technology-stack-specification)
3. [Cross-Repository Interaction & Communication Protocols](#3-cross-repository-interaction--communication-protocols)
4. [Master Lifecycle Walkthrough: Detailed Step-by-Step Breakdown](#4-master-lifecycle-walkthrough-detailed-step-by-step-breakdown)
5. [Phase 1 Architecture: Core NDF Escrow & Settlement Engine](#5-phase-1-architecture-core-ndf-escrow--settlement-engine)
6. [Phase 2 Architecture: Yield Rehypothecation Engine (Capital Efficiency)](#6-phase-2-architecture-yield-rehypothecation-engine-capital-efficiency)
7. [Phase 3 Architecture: Multi-Corridor & Platform Automation](#7-phase-3-architecture-multi-corridor--platform-automation)
8. [Comprehensive Data Models & Schema Specifications](#8-comprehensive-data-models--schema-specifications)

---

## 1. System Overview & High-Level Architecture

Equator Finance is a decentralized B2B Non-Deliverable Forward (NDF) protocol. The system is split across **3 primary repositories** under the `Equator-Finance` GitHub Organization to guarantee strict separation of concerns, independent scaling, and tight security boundaries.

```mermaid
graph TD
    subgraph Client Tier ["1. Frontend Tier (equator-frontend)"]
        ImporterUI["Corporate Importer Portal\n(CFO Dashboard)"]
        DeskUI["OTC Market Maker Terminal\n(Trading Desk)"]
        WalletSDK["Stellar SDK & Freighter Wallet"]
    end

    subgraph Middleware Tier ["2. Off-Chain Middleware Tier (equator-backend)"]
        WSGateway["WebSocket RFQ Server"]
        Indexer["Soroban Event Indexer"]
        DB[(PostgreSQL Database)]
        Cache[(Redis Pub/Sub & Cache)]
        Relayer["Auto-Settlement Bot / Relayer"]
    end

    subgraph Blockchain Tier ["3. On-Chain Smart Contract Tier (equator-contracts)"]
        EscrowVault["Soroban NDF Escrow Vault"]
        OracleAdapter["Pyth / Reflector Oracle Adapter"]
        YieldAdapter["Yield Strategy Module"]
        YieldVenue["On-Chain Money Market / Yield Protocol"]
    end

    %% Client to Backend
    ImporterUI <-->|WebSocket RFQ / REST| WSGateway
    DeskUI <-->|WebSocket RFQ / REST| WSGateway

    %% Client to Blockchain
    ImporterUI -->|Sign & Submit TX| WalletSDK
    DeskUI -->|Sign & Submit TX| WalletSDK
    WalletSDK -->|Soroban RPC Calls| EscrowVault

    %% Backend to Blockchain
    Indexer <-->|Soroban RPC Event Logs| EscrowVault
    Relayer -->|Trigger Settlement TX| EscrowVault
    Indexer --> DB
    WSGateway <--> Cache

    %% Blockchain internal
    EscrowVault <-->|Fetch Maturity Rate| OracleAdapter
    EscrowVault <-->|Deposit / Withdraw Margin| YieldAdapter
    YieldAdapter <-->|Supply / Redeem USDC| YieldVenue
```

---

## 2. Technology Stack Specification

| Component Layer | Repository | Primary Technologies | Key Libraries & Frameworks |
| :--- | :--- | :--- | :--- |
| **Smart Contracts** | `equator-contracts` | **Rust**, **Soroban SDK** | `soroban-sdk` v20+, `wasm32-unknown-unknown`, Cargo |
| **Off-Chain Engine** | `equator-backend` | **Node.js (TypeScript)**, **Express** (or **NestJS**) | Express/NestJS, **Prisma ORM**, **WebSockets (`ws`)**, `@stellar/stellar-sdk` |
| **Database & Cache** | `equator-backend` | **PostgreSQL 15**, **Redis 7** | Docker Compose, Prisma Client |
| **Web Frontend** | `equator-frontend` | **Next.js (React)**, **TypeScript** | **Tailwind CSS**, **Shadcn UI**, `@stellar/freighter-api`, Lucide Icons |
| **Blockchain Infrastructure** | Stellar Network | **Soroban RPC**, **Horizon API** | Stellar Futurenet / Testnet / Mainnet |

---

## 3. Cross-Repository Interaction & Communication Protocols

System operations are split into **3 distinct communication flows** between `equator-frontend`, `equator-backend`, and `equator-contracts`.

```mermaid
sequenceDiagram
    autonumber
    actor Corporate as Importer CFO (equator-frontend)
    participant Backend as RFQ Engine (equator-backend)
    actor Desk as OTC Desk (equator-frontend)
    participant Soroban as NDF Escrow Vault (equator-contracts)
    participant Indexer as Event Indexer (equator-backend)

    %% Flow 1: Off-chain Negotiation
    Note over Corporate, Desk: Flow 1: Off-Chain RFQ Negotiation (WebSockets)
    Corporate->>Backend: WS: Send RFQ (NGN/USD, $100k, 90 days)
    Backend->>Desk: WS Broadcast: New RFQ Available
    Desk->>Backend: WS: Submit Quote (Strike Rate = 1550 NGN/USD, Premium = 2%)
    Backend->>Corporate: WS: Present Quote
    Corporate->>Backend: WS: Accept Quote & Lock Terms

    %% Flow 2: On-chain Escrow Lock
    Note over Corporate, Soroban: Flow 2: On-Chain Escrow Activation (Soroban RPC)
    Corporate->>Soroban: TX: Call create_and_fund_forward(USDC Margin)
    Desk->>Soroban: TX: Call match_and_fund_forward(USDC Margin)
    Note over Soroban: Lock both USDC deposits in Escrow Vault

    %% Flow 3: Indexing & Notification
    Note over Soroban, Corporate: Flow 3: Event Indexing & Alerting (RPC Polling)
    Soroban-->>Indexer: Emits Event: ForwardActivated(ContractID)
    Indexer->>Backend: Write Contract State to Postgres DB
    Backend->>Corporate: Push Notification: "Forward Contract #104 Active"
    Backend->>Desk: Push Notification: "Forward Contract #104 Active"
```

---

## 4. Master Lifecycle Walkthrough: Detailed Step-by-Step Breakdown

This section details every moving part across all 14 steps of the master protocol sequence diagram:

### Negotiation Phase (Steps 1–4)
* **Step 1: RFQ Submission (`equator-frontend` → `equator-backend`)**  
  The Corporate Importer CFO selects the currency pair (e.g. NGN/USD), requested notional ($100,000 USDC), and contract duration (90 days). The frontend dispatches a JSON payload over WebSockets (`RFQ_SUBMIT`) to `equator-backend`.
* **Step 2: RFQ Broadcast (`equator-backend` → Market Makers)**  
  `equator-backend` receives the request, stores an `OPEN` RFQ record in PostgreSQL, and broadcasts the event via Redis Pub/Sub to all authenticated OTC Market Maker WebSocket connections.
* **Step 3: OTC Desk Quote Submission (`equator-frontend` → `equator-backend`)**  
  An OTC Market Maker reviews the order on their trading terminal and submits a binding quote (`QUOTE_SUBMIT`) containing their proposed strike rate (e.g. 1,550 NGN/USD) and forward premium.
* **Step 4: Quote Acceptance (`equator-frontend` → `equator-backend`)**  
  The Importer reviews incoming quotes on the CFO dashboard and accepts one (`QUOTE_ACCEPT`). `equator-backend` locks the quote state to `MATCHED` and generates a deterministic on-chain parameter hash for smart contract initialization.

### Escrow & Funding Phase (Steps 5–7)
* **Step 5: Importer Margin Locking (`equator-frontend` → `equator-contracts`)**  
  The Importer approves a USDC allowance and signs a Soroban transaction (`create_and_fund_forward`) via their Freighter wallet. The contract locks the Importer's Initial Margin (e.g., $20,000 USDC) in the Soroban Escrow Vault.
* **Step 6: OTC Desk Margin Locking (`equator-frontend` → `equator-contracts`)**  
  The OTC Desk signs a matching Soroban transaction (`match_and_fund_forward`) via wallet or automated market-making script, locking their matching Initial Margin ($20,000 USDC) in the vault.
* **Step 7: Contract Activation (`equator-contracts`)**  
  Once both deposits are confirmed on Stellar, the Soroban contract transitions status to `Active`, locks the maturity block timestamp (Timestamp $T$), and emits a `ForwardActivated` on-chain event.

### Rehypothecation Yield Phase (Step 8)
* **Step 8: Yield Strategy Routing (`equator-contracts` → Yield Venue)**  
  If `rehypothecation_enabled` is set to `true`, the Escrow Vault retains a liquid reserve buffer (e.g. 20% = $8,000 USDC) and invokes `YieldAdapter::deposit()` to supply the remaining 80% ($32,000 USDC) into an approved decentralized money market to accumulate interest APY during the 90-day window.

### Settlement & Payout Phase (Steps 9–14)
* **Step 9: Maturity Reached**  
  The Stellar network reaches the contract's pre-agreed maturity block height ($T$).
* **Step 10: Pre-Settlement Margin Recall (`equator-contracts` ← Yield Venue)**  
  The contract calls `YieldAdapter::withdraw()` to recall the 80% USDC principal plus accrued interest yield back into the Escrow Vault prior to calculating settlement payouts.
* **Step 11: Oracle Rate Fetching (`equator-contracts` ← Oracle Adapter)**  
  The contract calls `OracleAdapter::get_spot_rate("NGN/USD")` to query Pyth/Reflector for the tamper-resistant exchange rate $S_T$ at maturity.
* **Step 12: NDF P&L Calculation (`equator-contracts`)**  
  The contract calculates the exact dollar settlement amount:

```math
\text{PnL}_{\text{Importer}} = \text{Notional}_{\text{USD}} \times \left(1 - \frac{\text{StrikeRate}}{S_T}\right)
```

* **Step 13: Importer Disbursal (`equator-contracts` → Corporate Importer)**  
  If the Naira depreciated ($S_T > \text{StrikeRate}$), the Importer receives their Initial Margin back plus their positive NDF P&L in USDC.
* **Step 14: OTC Desk Disbursal (`equator-contracts` → OTC Desk)**  
  The OTC Desk receives their remaining margin balance, plus their earned forward premium and their configured share of the rehypothecated yield. The contract emits a `ForwardSettled` event, which is indexed by `equator-backend` to update database state.

---

## 5. Phase 1 Architecture: Core NDF Escrow & Settlement Engine

Phase 1 focuses on a **pure, trust-minimized USDC settlement engine**. It eliminates all third-party protocol dependencies, delivering a rock-solid bilateral contract.

### Contract State Machine (`equator-contracts`)

```mermaid
stateDiagram-v2
    [*] --> Created : Importer creates RFQ on-chain
    Created --> Funded : OTC Desk matches & both deposit Initial Margin (USDC)
    Created --> Cancelled : Importer cancels before Desk funding
    
    Funded --> Active : Both collateral deposits confirmed
    Active --> Settling : Maturity block height reached
    
    Settling --> Settled : Oracle rate fetched & P&L distributed
    Active --> Defaulted : Variation margin breached (Phase 3)
    
    Settled --> [*]
    Defaulted --> [*]
    Cancelled --> [*]
```

---

## 6. Phase 2 Architecture: Yield Rehypothecation Engine (Capital Efficiency)

Phase 2 introduces the **Yield Strategy Module** (`equator-contracts/contracts/yield_adapter`). Instead of collateral sitting idle in escrow for 30–90 days, Equator routes up to a configured percentage into decentralized money market yield venues.

### Capital Allocation & Priority Waterfall

```mermaid
graph TD
    subgraph Escrow Vault ["Soroban Escrow Vault (100% USDC Collateral)"]
        Reserve["Liquid Reserve Buffer (20% USDC)\nStored directly in Escrow Contract"]
        Rehypothecated["Rehypothecated Sleeve (80% USDC)\nRouted to Yield Venues"]
    end

    subgraph Yield Venue ["Decentralized Money Market / Yield Pool"]
        Pool["USDC Lending Pool"]
        YieldAccrual["Accumulates Interest APY"]
    end

    Rehypothecated -->|Supply USDC| Pool
    Pool --> YieldAccrual

    subgraph Priority Waterfall ["Pre-Maturity Settlement Waterfall"]
        Step1["1. Maturity Triggered"] --> Step2["2. Recall 80% USDC from Yield Pool"]
        Step2 --> Step3["3. Combine Recalled USDC + 20% Reserve Buffer"]
        Step3 --> Step4["4. Pay NDF Settlement Claims FIRST"]
        Step4 --> Step5["5. Disburse Net Yield Rebate to Reduce Hedge Cost"]
    end
```

### Security Guardrails:
* **Max Rehypothecation Cap:** Hardcoded maximum limit (e.g. 80%), guaranteeing a 20% liquid USDC buffer inside the Soroban vault at all times.
* **Settlement-First Priority Waterfall:** In the event of a liquidity withdrawal delay from the yield venue, settlement claims take absolute priority over yield payouts.

---

## 7. Phase 3 Architecture: Multi-Corridor & Platform Automation

Phase 3 transitions Equator from a manual bilateral tool into a fully automated multi-currency derivatives platform.

```mermaid
graph LR
    subgraph Corridors ["Supported Currency Corridors"]
        NGN["NGN / USD (Nigeria)"]
        ARS["ARS / USD (Argentina)"]
        BRL["BRL / USD (Brazil)"]
        COP["COP / USD (Colombia)"]
    end

    subgraph Fiat Ramps ["Stellar SEP-24 / SEP-31 Anchors"]
        Anchor["Yellow Card / MoneyGram Access / Local Anchors"]
        LocalBank["Local Bank Account (Local Fiat)"]
    end

    subgraph Automation ["Automated Relayer (equator-backend)"]
        VMMonitor["Variation Margin Monitor"]
        AutoSettle["Maturity Auto-Settler"]
    end

    LocalBank <-->|SEP-24/31 Deposit/Withdraw| Anchor
    Anchor <-->|Mint/Burn USDC| Corridors
    Corridors --> VMMonitor
    VMMonitor -->|Margin Call Warning| AutoSettle
```

---

## 8. Comprehensive Data Models & Schema Specifications

### A. Soroban Smart Contract Structs (`equator-contracts/contracts/escrow/src/types.rs`)

```rust
use soroban_sdk::{contracttype, Address, String};

#[contracttype]
#[derive(Clone, Debug, Eq, PartialEq)]
pub enum ContractStatus {
    Created,
    Funded,
    Active,
    Settled,
    Defaulted,
    Cancelled,
}

#[contracttype]
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct ForwardContract {
    pub contract_id: u64,
    pub importer: Address,
    pub market_maker: Address,
    pub currency_pair: String,      // e.g., "NGN/USD"
    pub notional_usd: i128,         // USDC notional amount (7 decimals)
    pub strike_rate: u128,          // Agreed rate (e.g., 15500000 = 1550.0000)
    pub importer_margin: i128,      // Locked USDC margin
    pub market_maker_margin: i128,  // Locked USDC margin
    pub creation_timestamp: u64,
    pub maturity_timestamp: u64,
    pub status: ContractStatus,
    pub rehypothecation_enabled: bool,
}
```

### B. Off-Chain Database Schema (`equator-backend/prisma/schema.prisma`)

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

enum ContractStatus {
  CREATED
  FUNDED
  ACTIVE
  SETTLED
  DEFAULTED
  CANCELLED
}

model User {
  id            String    @id @default(uuid())
  walletAddress String    @unique
  role          String    // "IMPORTER" | "MARKET_MAKER"
  companyName   String?
  createdAt     DateTime  @default(now())
  rfqs          Rfq[]     @relation("UserRfqs")
  quotes        Quote[]   @relation("UserQuotes")
}

model Rfq {
  id             String    @id @default(uuid())
  importerId     String
  importer       User      @relation("UserRfqs", fields: [importerId], references: [id])
  currencyPair   String    // "NGN/USD", "ARS/USD"
  notionalUsd    Decimal
  maturityDays   Int       // 30, 60, 90
  status         String    // "OPEN", "MATCHED", "EXPIRED"
  createdAt      DateTime  @default(now())
  quotes         Quote[]
}

model Quote {
  id             String    @id @default(uuid())
  rfqId          String
  rfq            Rfq       @relation(fields: [rfqId], references: [id])
  deskId         String
  desk           User      @relation("UserQuotes", fields: [deskId], references: [id])
  strikeRate     Decimal
  premiumPercent Decimal
  status         String    // "PENDING", "ACCEPTED", "REJECTED"
  createdAt      DateTime  @default(now())
}

model OnChainContract {
  contractId         BigInt         @id
  stellarTxHash      String         @unique
  currencyPair       String
  notionalUsd        Decimal
  strikeRate         Decimal
  maturityTimestamp  DateTime
  status             ContractStatus
  lastIndexedBlock   BigInt
  createdAt          DateTime       @default(now())
}
```

### C. WebSocket RFQ Payload Specification (`equator-backend/src/rfq/types.ts`)

```typescript
// WS Message: Importer submits RFQ
export interface ClientSubmitRFQPayload {
  event: 'RFQ_SUBMIT';
  data: {
    importerAddress: string;
    currencyPair: 'NGN/USD' | 'ARS/USD' | 'COP/USD' | 'BRL/USD';
    notionalUsd: number;
    maturityDays: 30 | 60 | 90;
  };
}

// WS Message: Market Maker submits quote
export interface DeskSubmitQuotePayload {
  event: 'QUOTE_SUBMIT';
  data: {
    rfqId: string;
    deskAddress: string;
    strikeRate: number;
    premiumBps: number; // basis points
  };
}
```

---

## 🔗 Architecture References & Links
* 📦 Smart Contracts Core: [`equator-contracts`](https://github.com/Equator-Finance/equator-contracts)
* 📦 Off-Chain Engine & Indexer: [`equator-backend`](https://github.com/Equator-Finance/equator-backend)
* 📦 Frontend Web Application: [`equator-frontend`](https://github.com/Equator-Finance/equator-frontend)
