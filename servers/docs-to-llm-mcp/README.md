# Developer Docs & llms.txt Context Fetcher (`docs-to-llm-mcp`)

[![Developer Docs & llms.txt Context Fetcher MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/docs-to-llm-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/docs-to-llm-mcp)

Strips navbars, sidebars, and cookie banners from docs HTML into token-counted Markdown with preserved code fences, /llms.txt discovery, and /sitemap.xml keyword ranking.

- **Apify Store:** https://apify.com/drixxpik/docs-to-llm-mcp
- **Live Example / Batch Task:** [Developer Docs & llms.txt to Markdown for LLMs](https://apify.com/drixxpik/docs-to-llm-mcp/examples/docs-llms-txt-markdown-extractor)
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.drix93/docs-to-llm-mcp
- **Standby MCP Endpoint:** `https://drixxpik--docs-to-llm-mcp.apify.actor/mcp`
- **Apify OAuth MCP Endpoint:** `https://mcp.apify.com/?tools=drixxpik/docs-to-llm-mcp`

---

## Connect in Seconds

### Option A: Claude Code (OAuth — zero static tokens)
```bash
claude mcp add --transport http docs-to-llm-mcp "https://mcp.apify.com/?tools=drixxpik/docs-to-llm-mcp"
```

### Option B: Cursor / Windsurf (`mcp.json` via Standby `/mcp`)
```json
{
  "mcpServers": {
    "docs-to-llm-mcp": {
      "url": "https://drixxpik--docs-to-llm-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Option C: Direct HTTP / Streamable MCP Client
Send JSON-RPC `POST` requests to `https://drixxpik--docs-to-llm-mcp.apify.actor/mcp` with:
- `Authorization: Bearer YOUR_APIFY_API_TOKEN`
- `Accept: application/json, text/event-stream`

---

## Exposed MCP Tools

- **`fetch_docs_markdown`**: Extracts clean Markdown from any HTML, .md, or .txt docs page with charCount, estimatedTokens, and maxChars budgeting.
- **`discover_llms_txt`**: Probes /llms.txt and /llms-full.txt on an origin URL and parses structured reference links.
- **`search_docs_sitemap`**: Parses /sitemap.xml and nested child sitemaps to keyword-rank matching documentation URLs.

---

## Batch Mode Input & Output Preview

### Example Input JSON
```json
{
  "mode": "sitemap-search",
  "urls": [
    "https://docs.apify.com"
  ],
  "query": "standby mcp",
  "maxChars": 24000
}
```

### Example Output Item
```json
{
  "url": "https://docs.apify.com/platform/actors/running/standby",
  "title": "Actor Standby mode",
  "charCount": 4820,
  "estimatedTokens": 1205,
  "truncated": false
}
```

---

## Pay-Per-Event Pricing

Platform usage costs are absorbed by the Actor author (`apify-actor-start` is `$0.00005` on Batch runs).

| Event Key | Description | Price |
| :--- | :--- | :---: |
| `docs-page-fetched` | Documentation page converted to clean Markdown | `$0.01` |
| `docs-sitemap-searched` | Documentation sitemap searched & ranked | `$0.03` |

---

## FAQ

- **Are fenced code blocks preserved?** Yes. Language-tagged code fences, inline code spans, tables, and resolved documentation links remain intact.
- **Does it read raw /llms.txt files?** Yes. Both /llms.txt and /llms-full.txt are discovered and returned with parsed links.
