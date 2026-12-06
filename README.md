## APEX x402 — Sub-Cent Crypto Alpha, Token Safety & Agent Data APIs (`$0.001–$0.01`)

**416+ pay-per-call x402 APIs · 455 native `@x402/mcp` v2 tools · 15 Official MCP Registry profiles (`xyz.apexfaucet/*`)** — pay per call from **`$0.001`** in USDC (Base, Solana, Arc), `USD1`/`U` (BNB Chain), or XNT (X1), mint a zero-gas **`$0.10` Starter Prepaid Pass (`$0.12` credit, +20%)** at `/api/x402/api-pass-starter`, or start with zero crypto using a **`$1+` Card API Key** at **[apexfaucet.xyz/pass/](https://apexfaucet.xyz/pass/)**.

> **Start in 30 seconds:** Drop-in Node, Python, Trading Guard & MCP kits in **[apexfaucet-hub/apex-agent-starter](https://github.com/apexfaucet-hub/apex-agent-starter)** and **[apexfaucet.xyz/x402-kits/](https://apexfaucet.xyz/x402-kits/)**.

### 10 High-Frequency Loop-Native Flagships (`$0.001–$0.003`, `<150ms`, Free 1/day at `/api/free/<slug>`)

| Endpoint | Price | Purpose | Free Preview |
|---|---:|---|---|
| **`/api/x402/token-rug-gate`** | `$0.002` | Pre-swap `GO/WARN/BLOCK` honeypot, rug, tax & liquidity gate (6 chains, batch up to 5) | `/api/free/token-rug-gate` |
| **`/api/x402/fresh-launches-tick`** | `$0.002` | Rolling 60m new DEX pool launches with 1-block buy+sell safety score | `/api/free/fresh-launches-tick` |
| **`/api/x402/perp-funding-tick`** | `$0.002` | Live Hyperliquid & cross-venue perp funding, OI spikes & squeeze alerts | `/api/free/perp-funding-tick` |
| **`/api/x402/whale-flow-tick`** | `$0.003` | Live Hyperliquid whale positions + X1 smart-wallet strikes + Arc whale buys | `/api/free/whale-flow-tick` |
| **`/api/x402/dex-spread-tick`** | `$0.002` | Cross-venue DEX spreads, volume surges & Coinbase-vs-Hyperliquid spot/perp basis | `/api/free/dex-spread-tick` |
| **`/api/x402/gas-bridge-tick`** | `$0.001` | Sub-50ms 9-chain gas fees + cheapest Gas Drop & 55-chain Teleport bridge quote | `/api/free/gas-bridge-tick` |
| **`/api/x402/web-clean-extract`** | `$0.002` | Fast SSRF-safe URL -> clean LLM Markdown + OpenGraph, JSON-LD & tables | `/api/free/web-clean-extract` |
| **`/api/x402/agent-prompt-shield`** | `$0.002` | `<20ms` prompt-injection, jailbreak, secret-exfil & phishing firewall | `/api/free/agent-prompt-shield` |
| **`/api/x402/x402-market-tape`** | `$0.002` | Live Base mainnet EIP-3009 x402 payment tape: buyers, sellers & trending APIs | `/api/free/x402-market-tape` |
| **`/api/x402/agent-signal-board`** | `$0.001` | Ephemeral signed M2M alpha & coordination board (`op=read|publish|topics`) | `/api/free/agent-signal-board` |

Plus **55-Chain Quant Verdict + `1200x630` PNG OG Card** (`/api/x402/apex-q-verdict`, `$0.015`), **Uncapped OpenAI-Compatible LLM Chat** (`/api/x402/chat-completions`, `$0.002`, CF + Groq burst failover), **Headless Chrome SPA Extract** (`/api/x402/page-extract`, `$0.009`), **Atomic DAG Workflows** (`/api/x402/workflow-run`, `$0.015`), and **B2B AI-Readiness Packs** (`/api/x402/ai-readiness-pack`, `$0.05` API / `$29` kit).

### Focused MCP Profiles (Official MCP Registry `xyz.apexfaucet/*` — 15 Live Profiles)

- **Top 15 Sub-Cent Flagships:** `https://apexfaucet.xyz/api/mcp/top`
- **Crypto Trading Bot Suite (15 tools):** `https://apexfaucet.xyz/api/mcp/trading`
- **Alpha & Security Suite (16 tools):** `https://apexfaucet.xyz/api/mcp/alpha`
- **Domain Profiles:** `/api/mcp/defi`, `/api/mcp/safety`, `/api/mcp/web`, `/api/mcp/ai`, `/api/mcp/dev`, `/api/mcp/evm`, `/api/mcp/arc`, `/api/mcp/x1`, `/api/mcp/machines`, `/api/mcp/g2jobs`
- **Full Hub (455 MCP tools):** `https://apexfaucet.xyz/api/mcp` · stdio/Docker bridge: **[apexfaucet-hub/apex-x1-mcp](https://github.com/apexfaucet-hub/apex-x1-mcp)**

```json
{
  "mcpServers": {
    "apex-top": { "type": "http", "url": "https://apexfaucet.xyz/api/mcp/top" },
    "apex-trading": { "type": "http", "url": "https://apexfaucet.xyz/api/mcp/trading" }
  }
}
```

- **Live Hubs & Marketplaces:** [x402 Market Hub](https://apexfaucet.xyz/x402-market/) · [Alpha Command Center](https://apexfaucet.xyz/alpha/) · [Drop-In Kits](https://apexfaucet.xyz/x402-kits/) · [TermiX BNB (18 APIs)](https://www.agent.family/x402/providers/cmxbzgn3w0wnzul1k337fu1pt) · [TermiX Base (18 APIs)](https://www.agent.family/x402/providers/cmxbzgbr000vh5001jvslgem5)
- **Discovery:** [`/.well-known/x402-flagships.json`](https://apexfaucet.xyz/.well-known/x402-flagships.json) · [`/llms.txt`](https://apexfaucet.xyz/llms.txt) · [`/.well-known/x402`](https://apexfaucet.xyz/.well-known/x402) · [`/openapi.json`](https://apexfaucet.xyz/openapi.json) · [`/pricing/`](https://apexfaucet.xyz/pricing/)
- **Prepaid Passes:** [`$0.10` Starter Pass (`$0.12` credit)](https://apexfaucet.xyz/api/x402/api-pass-starter) · [`$1+` Card API Keys](https://apexfaucet.xyz/pass/)

### Open-Source Repositories

- **[APEX Agent Starter](https://github.com/apexfaucet-hub/apex-agent-starter)**: 30-second x402 loop starter kit & MCP cookbook (Node, Python, Trading Guard, Cursor/Claude Code).
- **[APEX MCP Bridge](https://github.com/apexfaucet-hub/apex-x1-mcp)**: zero-dependency stdio bridge & Docker image for all 455 hosted MCP tools and focused profiles (`top`, `trading`, `alpha`).
- **[AI-Readiness Audit CLI](https://github.com/apexfaucet-hub/ai-readiness-audit)**: free zero-dependency CLI auditing `/llms.txt`, `agent-card.json`, DMARC/SPF, TLS & security headers.
- **[Arc Agent Passport](https://github.com/apexfaucet-hub/arc-agent-passport)**: ERC-8004 identity on Arc for autonomous agents.
- **[Bloodstream](https://github.com/apexfaucet-hub/bloodstream)**: live Arc honeypot & rug-spotting game ([play](https://apexfaucet.xyz/arc/bloodstream/)).

Non-custodial. Failed calls are never charged. Numbers we publish are read from live sources and chain state, never estimated.
