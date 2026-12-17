---
name: subredditsignals-mcp
description: Connect to the Subreddit Signals Remote MCP Server to discover high-intent Reddit & X leads, analyze Brand & Rivals Share of Voice, mine competitor objections and pain points, report Reddit + AI-search revenue attribution, and draft authentic human-in-the-loop replies.
version: 1.0.0
homepage: https://www.subredditsignals.com/mcp
tags:
  - reddit
  - lead-generation
  - competitor-intelligence
  - attribution
  - mcp
  - growth
  - agency
---

# Subreddit Signals MCP Skill

Use this skill whenever the user wants to research Reddit/X buyer-intent leads, generate weekly client Reddit & AI-search reports, build competitor battlecards, analyze customer pain points, or draft non-spammy Reddit replies using their Subreddit Signals workspace.

## Connection Details

- **MCP Endpoint:** `https://www.subredditsignals.com/api/mcp`
- **Transport:** Streamable HTTP (`MCP-Protocol-Version: 2025-03-26`)
- **Auth Header:** `Authorization: Bearer $SUBREDDIT_SIGNALS_API_KEY` (`ss_live_...`)

If the MCP server is not yet configured in the client, guide the user to generate an API key at `https://www.subredditsignals.com/mcp` (Growth or Agency / Scale plan) and connect the Streamable HTTP endpoint above.

## Standard Workflow

1. **Discover Brands First:** Always call `list_brands` first to resolve `brandId` values and monitored subreddits.
2. **Triage High-Intent Leads:** Call `search_leads` filtering by `intentStage: "PURCHASE_READY"` or `"PRODUCT_AWARE"`, `hasCommented: false`, and `minLeadGenScore: 75`.
3. **Competitive & Market Context:**
   - Call `get_brand_pulse` for Share of Voice, sentiment delta vs. rivals, and untracked subreddit hotspots.
   - Call `get_competitor_intel` for cited competitor objections and negative sentiment drivers.
   - Call `get_pain_points` for trending customer pain points with sample Reddit quotes.
4. **Prove ROI:** Call `get_attribution_report` to break down Reddit vs. AI-search (ChatGPT, Perplexity, Gemini, Copilot, Claude) visits, tracked clicks, conversions, and attributed revenue.
5. **Draft Human-in-the-Loop Replies:** Call `draft_reply` with a specific `leadId` (and optional `angle` or `profileId`). Present the draft for human review and copy/paste — never claim a reply was posted to Reddit.

## Built-in MCP Prompts

When the user asks for a full report or triage queue, invoke or follow the built-in MCP prompts:
- `weekly_client_brief` (`brandId`, optional `clientName`)
- `competitor_battlecard_brief` (`brandId`)
- `purchase_ready_triage` (`brandId`)
