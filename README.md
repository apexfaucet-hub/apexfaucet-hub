## APEX x402 — Owned Consumer Apps, Open-Source Proxy SDK & 495+ Sub-Cent x402 APIs (`$0.001–$0.05`)

[![Listed on PayAPI Market](https://payapi.market/badge/omega-universal-cross-chain-card-to-x402-gateway.svg)](https://payapi.market/api/omega-universal-cross-chain-card-to-x402-gateway)
[![APEX on x402-list](https://x402-list.com/badge/apex-on-x1.svg)](https://x402-list.com/services/apex-on-x1?utm_source=badge&utm_medium=readme)

**495 live pay-per-call x402 endpoints · 467 native `@x402/mcp` tools · 50,707 external Bazaar APIs via [Omega Gateway](https://apexfaucet.xyz/omega/)** — pay per call from **`$0.001`** in USDC (Base, Solana, Arc), `USD1`/`U` (BNB Chain), or XNT (X1), start with zero crypto using a **free `$0.05` (50-call) trial** or **`$1+` Card Pass** at **[apexfaucet.xyz/pass/](https://apexfaucet.xyz/pass/)**, or unlock a 1-signature **`$0.10` Starter Pass (`$0.12` credit)** at `/api/x402/api-pass-starter`.

---

### Live Owned Apps & Games Triggering Real x402 Payments

- **🕹️ [APEX Arcade (apexfaucet.xyz/arcade/)](https://apexfaucet.xyz/arcade/)** — Live web app, Telegram Mini App & AI Boss Duel game where every battle turn (`$0.001` `gpt-oss-120b`), FLUX.2 portrait summon (`$0.005`), honeypot rug scan (`$0.01`), Solana arb scan (`$0.003`), native gas drop (`$0.05`), and Omega Gateway clearing settles via **zero-gas Base USDC EIP-3009**, 1-sig `$0.10` Session Pass, `$0.05` Trial, or `$1` Card. **MIT template: [apexfaucet-hub/apex-arcade-x402](https://github.com/apexfaucet-hub/apex-arcade-x402).**
- **🤖 [@ArcTrapBot on Telegram](https://t.me/ArcTrapBot)** — Live multi-chain x402 bot + Mini App launcher supporting `/arcade`, `/trial` (50 free turns), `/duel` (in-chat Boss Duel), `/ai` (`$0.001`), `/img` (`$0.005`), `/search` (`$0.001`), `/gate` (`$0.01`), `/tape` (`$0.003`), `/radar` (`$0.003`), plus 3 free daily Arc rug/holder/trade checks.
- **🌐 [APEX Omega Gateway](https://apexfaucet.xyz/omega/)** — Call any of **50,707 external Coinbase Bazaar x402 APIs** from Solana, Arc, BSC, X1, Base, or a Stripe Card Pass with live SSRF/OFAC screening, Ed25519 delivery receipts, and **Fondula v2 post-quantum ML-DSA-65 Merkle proofs**.

---

### 30-Second OpenAI Proxy & Open-Source SDK (`apex-x402` on npm)

Run **Cursor, Cline, Aider, LangChain, Python `openai`, or Node `openai`** against **`$0.001` 120B LLMs** (50% cheaper than BlockRun):

```bash
npx apex-x402 trial               # Claim $0.05 (50-call) free key — no wallet/card needed
export APEX_API_KEY=apx_...       # Or export APEX_EVM_PRIVATE_KEY=0x... for gasless Base USDC
npx apex-x402 proxy --port 4020   # Local OpenAI-compatible http://127.0.0.1:4020/v1 (JSON + SSE)
```

- **npm SDK + Proxy + CLI + Telegram Bot:** [npmjs.com/package/apex-x402](https://www.npmjs.com/package/apex-x402) · [apexfaucet-hub/apex-x402](https://github.com/apexfaucet-hub/apex-x402)
- **Browser EIP-3009 Engine:** `import { ApexBrowserX402 } from "apex-x402/browser"`

---

### Top High-Demand Sub-Cent Endpoints

| Endpoint | Price | Purpose | Free / Inspect |
|---|---:|---|---|
| **`POST /api/x402/chat-completions`** | `$0.001` | Uncapped OpenAI-compatible 120B LLM chat (CF + Groq failover) | [APEX Arcade](https://apexfaucet.xyz/arcade/) |
| **`GET\|POST /api/x402/web-search`** | `$0.001` | Live multi-source web & dev search | `/api/free/web-search` |
| **`GET\|POST /api/x402/weather`** | `$0.001` | Global weather forecast + automatic failover | `/api/free/weather` |
| **`GET /api/x402/domain-check`** | `$0.002` | Domain DNS, TLS, security & readiness check | `/api/free/domain-check` |
| **`GET\|POST /api/x402/hot-momentum-tape`** | `$0.003` | Live Solana & Base >= $200k liq momentum & dip tape | `/api/free/hot-momentum-tape` |
| **`GET /api/x402/sol-arb-radar`** | `$0.003` | Live Solana cross-DEX arbitrage spreads | `/api/free/sol-arb-radar` |
| **`GET\|POST /api/x402/omega-pay`** | `+$0.002` | Any-chain / Card -> 50,707 external x402 APIs + PQ proof | [Omega Gateway](https://apexfaucet.xyz/omega/) |
| **`GET /api/x402/image-generate`** | `$0.005` | FLUX.2 image generation (presets, styles, seed) | [APEX Arcade](https://apexfaucet.xyz/arcade/) |
| **`GET\|POST /api/x402/token-rug-gate`** | `$0.010` | Pre-trade `GO/WARN/BLOCK` honeypot & rug gate | `/api/free/token-rug-gate` |
| **`GET /api/x402/send-gas`** | `$0.050` | Native gas drop ($0.03 delivered on Base, Sol, X1, Arc) | `/api/free/send-gas` |

### Hosted MCP Hub (467 Tools)

```json
{
  "mcpServers": {
    "apex-x402": { "type": "http", "url": "https://apexfaucet.xyz/api/mcp" },
    "apex-top": { "type": "http", "url": "https://apexfaucet.xyz/api/mcp/top" },
    "apex-trading": { "type": "http", "url": "https://apexfaucet.xyz/api/mcp/trading" }
  }
}
```

### Open-Source Repositories

- **[apex-x402](https://github.com/apexfaucet-hub/apex-x402)** — Open-source Node/Browser EIP-3009 SDK, CLI, Telegram Bot starter & `$0.001` OpenAI drop-in proxy (`npm i apex-x402`).
- **[apex-arcade-x402](https://github.com/apexfaucet-hub/apex-arcade-x402)** — Forkable MIT frontend web app, Telegram Mini App & AI Boss Duel game settling directly to APEX x402.
- **[apex-x1-mcp](https://github.com/apexfaucet-hub/apex-x1-mcp)** — Zero-dependency stdio/Docker MCP bridge for all 467 hosted tools.
- **[apex-agent-starter](https://github.com/apexfaucet-hub/apex-agent-starter)** — Cookbook & starter kit for autonomous agents.
- **[ai-readiness-audit](https://github.com/apexfaucet-hub/ai-readiness-audit)** — Free CLI auditing `/llms.txt`, `agent-card.json`, DMARC/SPF, TLS & security headers.
- **[fondula-pq-chain](https://github.com/apexfaucet-hub/fondula-pq-chain)** — Post-quantum NIST ML-DSA-65 settlement & Sparse Merkle proof chain.
- **[bloodstream](https://github.com/apexfaucet-hub/bloodstream)** — Arc honeypot & rug-spotting game ([play](https://apexfaucet.xyz/arc/bloodstream/)).

Non-custodial. Failed calls are never charged. Numbers we publish are read from live sources and chain state, never estimated.
