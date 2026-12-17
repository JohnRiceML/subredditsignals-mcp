# Subreddit Signals Remote MCP Server

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=subredditsignals&config=eyJ1cmwiOiJodHRwczovL3d3dy5zdWJyZWRkaXRzaWduYWxzLmNvbS9hcGkvbWNwIiwiaGVhZGVycyI6eyJBdXRob3JpemF0aW9uIjoiQmVhcmVyIHNzX2xpdmVfWU9VUl9BUElfS0VZIn19)
[![MCP Protocol](https://img.shields.io/badge/MCP-2025--03--26-blue)](https://modelcontextprotocol.io)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP-green)](https://www.subredditsignals.com/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

Connect **Claude Desktop, Claude Code, Cursor, Windsurf, n8n, OpenClaw, or any MCP-compatible AI client** directly to your [Subreddit Signals](https://www.subredditsignals.com) workspace.

Discover high-intent Reddit & X buyers, track Brand & Rivals Share of Voice, mine competitor objections and customer pain points, attribute Reddit + AI-search (ChatGPT, Perplexity, Gemini, Claude) revenue, and draft authentic human-in-the-loop replies — without leaving your AI assistant.

---

## Endpoint & Authentication

- **Remote Endpoint (Streamable HTTP):** `https://www.subredditsignals.com/api/mcp`
- **Protocol Version:** `2025-03-26`
- **Authentication:** `Authorization: Bearer ss_live_...`
- **Discovery Metadata:** `GET https://www.subredditsignals.com/api/mcp`
- **Docs & API Keys:** [subredditsignals.com/mcp](https://www.subredditsignals.com/mcp) (available on **Growth $79/mo** — 500 calls/mo, and **Agency / Scale $199/mo** — 10,000 calls/mo)

---

## Quick Setup

### 1-Click Install in Cursor

Click the badge below (then replace `ss_live_YOUR_API_KEY` with your API key from [subredditsignals.com/mcp](https://www.subredditsignals.com/mcp)):

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=subredditsignals&config=eyJ1cmwiOiJodHRwczovL3d3dy5zdWJyZWRkaXRzaWduYWxzLmNvbS9hcGkvbWNwIiwiaGVhZGVycyI6eyJBdXRob3JpemF0aW9uIjoiQmVhcmVyIHNzX2xpdmVfWU9VUl9BUElfS0VZIn19)

### Claude Code

```bash
claude mcp add --transport http subredditsignals \
  https://www.subredditsignals.com/api/mcp \
  --header "Authorization: Bearer ss_live_YOUR_API_KEY"
```

### Claude Desktop / Cursor / Windsurf (`mcp.json`)

```json
{
  "mcpServers": {
    "subredditsignals": {
      "url": "https://www.subredditsignals.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ss_live_YOUR_API_KEY"
      }
    }
  }
}
```

### n8n (MCP Client Tool Node)

In n8n, add an **MCP Client Tool** node to your AI Agent workflow with:

- **Endpoint (Streamable HTTP):** `https://www.subredditsignals.com/api/mcp`
- **Server Transport:** `HTTP Streamable`
- **Authentication:** `Bearer Auth` (or Custom Header `Authorization: Bearer ss_live_YOUR_API_KEY`)

---

## Available Tools (7)

Every tool exposes spec-compliant MCP `2025-03-26` `annotations`.

| Tool | Description | Annotations |
| --- | --- | --- |
| `list_brands` | List all client brands configured in your workspace with IDs, URLs, and monitored subreddits. | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |
| `search_leads` | Search and filter AI-scored Reddit & X buyer-intent leads (`PURCHASE_READY`, `PRODUCT_AWARE`, etc.). | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |
| `get_brand_pulse` | Fetch Brand & Rivals Share of Voice, sentiment delta, untracked subreddit hotspots, and rival battlecards. | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |
| `get_competitor_intel` | Fetch aggregated competitor mentions, negative share, market objections, and recommended solutions. | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |
| `get_pain_points` | Fetch rising customer pain points, severity, week-over-week growth trends, and sample Reddit quotes. | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |
| `get_attribution_report` | Fetch Reddit and AI-search (ChatGPT, Perplexity, Gemini, Copilot, Claude) visits, clicks, conversions, and revenue. | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |
| `draft_reply` | Draft an authentic, non-spammy, human-in-the-loop Reddit reply using a brand's comment voice profile. Never auto-posts to Reddit. | `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false` |

## Built-in Agency Prompts (3)

| Prompt | Description |
| --- | --- |
| `weekly_client_brief` | Client-ready weekly Reddit & AI-search growth brief combining top leads, Share of Voice, and attribution ROI. |
| `competitor_battlecard_brief` | Synthesize rival objections, Share of Voice gaps, and non-salesy positioning angles into an agency battlecard. |
| `purchase_ready_triage` | Pull top uncommented `PURCHASE_READY` / `PRODUCT_AWARE` threads and draft 3 authentic replies for human review. |

---

## Security & Human-in-the-Loop Guarantee

- **No Auto-Posting:** `draft_reply` only generates text drafts for human review; it never posts to Reddit on your behalf.
- **Scoped Tenant Isolation:** Every Bearer token is strictly scoped to your authenticated Subreddit Signals workspace.
- **Rate Limits & Quotas:** Standard `X-RateLimit-*` and `X-Quota-*` headers are returned on every response.

## Links

- **MCP Documentation & API Keys:** [https://www.subredditsignals.com/mcp](https://www.subredditsignals.com/mcp)
- **Website:** [https://www.subredditsignals.com](https://www.subredditsignals.com)

## License

MIT — see [LICENSE](./LICENSE).
