## APEX Faucet — x402 APIs, Card-Payable Storefronts & MCP Tools for AI Agents

**376 pay-per-call x402 APIs · 419 hosted MCP tools · 351 card-payable API storefronts** (`$0.001–$0.05` via USDC on Base, Arc, or Solana, or XNT on X1) — **or start in 30 seconds with no crypto** using a prepaid **$5–$50 Card API Key (+30%)** at **[apexfaucet.xyz/pass/](https://apexfaucet.xyz/pass/)** or any storefront at **[apexfaucet.xyz/api-tools/](https://apexfaucet.xyz/api-tools/)**.

> **New here?** Grab runnable Node, Python, cURL & MCP templates in **[apexfaucet-hub/apex-agent-starter](https://github.com/apexfaucet-hub/apex-agent-starter)**.

### Flagship Production Tools (Card from $5 or x402 USDC)

| Tool | What it does | Price & Free Tier | Link |
|---|---|---|---|
| **`page-extract`** | Headless Chrome SPA & docs extractor (renders JS, returns clean text/markdown, headings & links) | `$0.009` / call · 1 free/day at `/api/free/page-extract` | [apexfaucet.xyz/api-tools/page-extract/](https://apexfaucet.xyz/api-tools/page-extract/) |
| **`workflow-run`** | Atomic 1–6 step parallel multi-tool DAG workflows with signed Ed25519 receipts | `$0.015` / call · 3 free previews/day | [apexfaucet.xyz/studio/](https://apexfaucet.xyz/studio/) |
| **`ai-readiness-pack`** | Live audit + ready-to-deploy `/llms.txt`, `agent-card.json`, DMARC/SPF & HTTP security headers | `$0.05` API · `$29` full domain kit | [apexfaucet.xyz/b2b/](https://apexfaucet.xyz/b2b/) · [API storefront](https://apexfaucet.xyz/api-tools/ai-readiness-pack/) |

### Focused MCP Endpoints (Official MCP Registry `xyz.apexfaucet/*`)

- AI, LLMs, Embeddings, OCR, Whisper, TTS, FLUX/SVG & Guardrails: `https://apexfaucet.xyz/api/mcp/dev`, `/api/mcp/ai`
- Headless Chrome Render, Scraping, Markdown, HTML-to-PDF & Research: `https://apexfaucet.xyz/api/mcp/web`
- DefiLlama TVL/Yields/DEX Volumes, Perp Funding, EVM Log Decode & Audits: `https://apexfaucet.xyz/api/mcp/defi`
- Prompt Injection, PII Redaction, CVE Lookup & Tx Safety: `https://apexfaucet.xyz/api/mcp/safety`
- Full Catalogue (**419 tools**): `https://apexfaucet.xyz/api/mcp` · Bridge repo: **[apexfaucet-hub/apex-x1-mcp](https://github.com/apexfaucet-hub/apex-x1-mcp)**

```json
{
  "mcpServers": {
    "apex": {
      "url": "https://apexfaucet.xyz/api/mcp",
      "headers": {
        "Authorization": "Bearer apx_optional_key_from_pass"
      }
    }
  }
}
```

- **Agent Docs & Discovery:** [API Storefronts (351)](https://apexfaucet.xyz/api-tools/) · [Workflow Studio](https://apexfaucet.xyz/studio/) · [B2B AI-Readiness](https://apexfaucet.xyz/b2b/) · [For Agents](https://apexfaucet.xyz/for-agents/) · [Pricing](https://apexfaucet.xyz/pricing/) · [`/openapi.json`](https://apexfaucet.xyz/openapi.json) · [`/.well-known/x402`](https://apexfaucet.xyz/.well-known/x402) · [`/llms.txt`](https://apexfaucet.xyz/llms.txt)
- **Prepaid Passes:** [$5 Card API Key](https://apexfaucet.xyz/pass/) · USDC Passes `+30%` (`/api/x402/api-pass`) & `+40%` (`/api/x402/api-pass-pro`)

### Ecosystem & Open-Source Projects

- **[APEX Agent Starter](https://github.com/apexfaucet-hub/apex-agent-starter)**: 30-second zero-crypto starter kit & MCP cookbook (Node, Python, cURL, Cursor/Claude Code).
- **[APEX MCP Bridge](https://github.com/apexfaucet-hub/apex-x1-mcp)**: zero-dependency stdio bridge & Docker image for all 419 hosted MCP tools.
- **[AI-Readiness Audit CLI](https://github.com/apexfaucet-hub/ai-readiness-audit)**: free zero-dependency CLI to audit any domain for `/llms.txt`, `agent-card.json`, DMARC/SPF, TLS & headers.
- **[Shuteye](https://github.com/apexfaucet-hub/shuteye)**: talk to Claude Code with your eyes shut (zero dependencies, read-only by default).
- **[Free USDC on Arc](https://apexfaucet.xyz/arc/)**: paste an address, no wallet connect, nothing to sign.
- **[Agent Watchtower](https://apexfaucet.xyz/arc/agents/)**: live liveness & x402 monitor for Arc ERC-8004 agents.
- **[Arc Agent Passport](https://github.com/apexfaucet-hub/arc-agent-passport)**: ERC-8004 identity on Arc for any AI agent.
- **[Bloodstream](https://github.com/apexfaucet-hub/bloodstream)**: live Arc honeypot & rug-spotting game ([play](https://apexfaucet.xyz/arc/bloodstream/)).

Numbers we publish are read from live sources and chain state, never estimated.
