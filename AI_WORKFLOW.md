# Equator Finance: AI-Native Development Workflow Guide

> 🤖 **Target Audience:** Developers using AI Coding Assistants (Antigravity, Cursor, Claude Code, OpenCode, Windsurf, Aider) to build Equator Finance.

Equator Finance leverages the official **Stellar AI Ecosystem Resources** to ensure all AI assistants operate with accurate, up-to-date documentation and live network context.

---

## 🛠️ 1. Raven MCP Server Integration

**Raven** is the official remote Model Context Protocol (MCP) server for Stellar, hosted at [`raven.stellar.buzz`](https://raven.stellar.buzz).

Every repository in the Equator Finance organization contains a pre-configured `.mcp.json` file:

```json
{
  "mcpServers": {
    "stellar-raven": {
      "url": "https://raven.stellar.buzz/sse",
      "type": "sse"
    }
  }
}
```

### Available MCP Tools:
* `search`: Queries Stellar docs, Soroban SDK guides, and ecosystem standards.
* `execute`: Queries live Stellar ecosystem data and network accounts.

---

## 🧠 2. Repository-Level Stellar Agent Skills

Each repository includes specialized Stellar development skills stored in `.github/skills/`:

| Repository | Configured Stellar Skills | Primary Focus |
| :--- | :--- | :--- |
| **`equator-contracts`** | `smart-contracts`, `assets` | Soroban WASM logic, `#![no_std]`, SAC, storage lifetimes, unit testing |
| **`equator-backend`** | `data`, `standards` | Soroban RPC indexing, NestJS WebSockets, SEPs (SEP-24/31), Horizon API |
| **`equator-frontend`** | `dapp`, `data`, `standards` | Next.js, `@stellar/freighter-api`, `@stellar/stellar-sdk`, Tailwind CSS, SEP anchors |

---

## 📄 3. Stellar Documentation Context (`llms.txt`)

All AI assistants working on Equator Finance are configured to reference Stellar's structured documentation context:
* 🌐 **`https://developers.stellar.org/llms.txt`**

---

## 🚀 4. How to Use in Your IDE

### For Cursor / Windsurf:
Open project root; `.mcp.json` will automatically prompt you to connect to `stellar-raven`. Reference `.github/skills/` or `@AGENTS.md` when prompting.

### For Claude Code / OpenCode / Antigravity:
Run or invoke skills directly from `.github/skills/` inside each repository workspace.

### For `stellar-build` (One-Command Installer):
If you wish to install all 46 Stellar skills and AI personas globally across your machine:
```bash
curl -fsSL https://raw.githubusercontent.com/kaankacar/stellar-build/main/install.sh | bash
```
