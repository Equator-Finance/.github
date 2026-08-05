# Equator Finance: Master System Architecture

> 📖 **Target Audience:** Software Engineers, Smart Contract Auditors, System Architects, and Financial Quant Developers.  
> **Repository:** `https://github.com/Equator-Finance/.github`

---

## 📑 Table of Contents
1. [System Overview & High-Level Architecture](#1-system-overview--high-level-architecture)
2. [Technology Stack Specification](#2-technology-stack-specification)
3. [Cross-Repository Interaction & Communication Protocols](#3-cross-repository-interaction--communication-protocols)
4. [Phase 1 Architecture: Core NDF Escrow & Settlement Engine](#4-phase-1-architecture-core-ndf-escrow--settlement-engine)
5. [Phase 2 Architecture: Yield Rehypothecation Engine (Capital Efficiency)](#5-phase-2-architecture-yield-rehypothecation-engine-capital-efficiency)
6. [Phase 3 Architecture: Multi-Corridor & Platform Automation](#6-phase-3-architecture-multi-corridor--platform-automation)
7. [Comprehensive Data Models & Schema Specifications](#7-comprehensive-data-models--schema-specifications)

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
    rect rgb(240, 248, 255)
        Note over Corporate, Desk: Flow 1: Off-Chain RFQ Negotiation (WebSockets)
        Corporate->>Backend: WS: Send RFQ (NGN/USD, $100k, 90 days)
        Backend->>Desk: WS Broadcast: New RFQ Available
        Desk->>Backend: WS: Submit Quote (Strike Rate = 1550 NGN/USD, Premium = 2%)
        Backend->>Corporate: WS: Present Quote
        Corporate->>Backend: WS: Accept Quote & Lock Terms
    end

    %% Flow 2: On-chain Escrow Lock
    rect rgb(245, 255, 250)
        Note over Corporate, Soroban: Flow 2: On-Chain Escrow Activation (Soroban RPC)
        Corporate->>Soroban: TX: Call create_and_fund_forward(USDC Margin)
        Desk->>Soroban: TX: Call match_and_fund_forward(USDC Margin)
        Note over Soroban: Lock both USDC deposits in Escrow Vault
    end

    %% Flow 3: Indexing & Notification
    rect rgb(255, 250, 245)
        Note over Soroban, Corporate: Flow 3: Event Indexing & Alerting (RPC Polling)
        Soroban-->>Indexer: Emits Event: ForwardActivated(ContractID)
        Indexer->>Backend: Write Contract State to Postgres DB
        Backend->>Corporate: Push Notification: "Forward Contract #104 Active"
        Backend->>Desk: Push Notification: "Forward Contract #104 Active"
    end
```

---

## 4. Phase 1 Architecture: Core NDF Escrow & Settlement Engine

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

### Phase 1 Execution Sequence
1. **Contract Locking:** Both Importer and OTC Desk deposit required Initial Margin (e.g., 20% of notional) in **USDC**.
2. **Time-Lock Window:** Funds remain securely locked in the Soroban contract until the pre-agreed maturity block timestamp.
3. **Maturity & Oracle Trigger:** Anyone (or the `equator-backend` relayer) calls `settle_at_maturity()`.
4. **P&L Calculation:** The contract queries the oracle feed for the real-world exchange rate $S_T$ at maturity:
   $$\text{P\&L}_{\text{Importer}} = \text{Notional USD} \times \left(1 - \frac{K}{S_T}\right)$$
   Where $K$ is the agreed strike rate.
5. **Payout:** Net P&L in USDC is transferred to the winning party, and remaining initial margins are unlocked.

---

## 5. Phase 2 Architecture: Yield Rehypothecation Engine (Capital Efficiency)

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

## 6. Phase 3 Architecture: Multi-Corridor & Platform Automation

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

### Phase 3 Capabilities:
1. **Automated Relayer Bot (`equator-backend/src/relayer`):** Monitors contract block timestamps and automatically executes `settle_at_maturity()` as soon as the maturity block is mined (zero-click execution for users).
2. **Dynamic Variation Margin (VM):** Daily mark-to-market checking against oracle price feeds. If local currency depreciates beyond safety thresholds, automated margin call alerts are dispatched to the affected party.
3. **Stellar Anchor Integration (SEP-24/31):** Embedded inside `equator-frontend`, allowing African and LATAM CFOs to fund their USDC margin directly using local bank transfers.

---

## 7. Comprehensive Data Models & Schema Specifications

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
