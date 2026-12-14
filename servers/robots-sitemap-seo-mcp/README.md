# Robots.txt, Sitemap & Redirect SEO Auditor (`robots-sitemap-seo-mcp`)

[![Robots.txt, Sitemap & Redirect SEO Auditor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/robots-sitemap-seo-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/robots-sitemap-seo-mcp)

Evaluates robots.txt permissions across GPTBot, ClaudeBot & Googlebot, traces full 3xx redirect chains with canonical/noindex checks, and audits XML sitemaps.

- **Apify Store:** https://apify.com/drixxpik/robots-sitemap-seo-mcp
- **Live Example / Batch Task:** [Robots.txt, Sitemap & Redirect SEO Check](https://apify.com/drixxpik/robots-sitemap-seo-mcp/examples/robots-sitemap-redirect-seo-inspector)
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.drix93/robots-sitemap-seo-mcp
- **Standby MCP Endpoint:** `https://drixxpik--robots-sitemap-seo-mcp.apify.actor/mcp`
- **Apify OAuth MCP Endpoint:** `https://mcp.apify.com/?tools=drixxpik/robots-sitemap-seo-mcp`

---

## Connect in Seconds

### Option A: Claude Code (OAuth — zero static tokens)
```bash
claude mcp add --transport http robots-sitemap-seo-mcp "https://mcp.apify.com/?tools=drixxpik/robots-sitemap-seo-mcp"
```

### Option B: Cursor / Windsurf (`mcp.json` via Standby `/mcp`)
```json
{
  "mcpServers": {
    "robots-sitemap-seo-mcp": {
      "url": "https://drixxpik--robots-sitemap-seo-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Option C: Direct HTTP / Streamable MCP Client
Send JSON-RPC `POST` requests to `https://drixxpik--robots-sitemap-seo-mcp.apify.actor/mcp` with:
- `Authorization: Bearer YOUR_APIFY_API_TOKEN`
- `Accept: application/json, text/event-stream`

---

## Exposed MCP Tools

- **`inspect_robots_txt`**: Parses /robots.txt, extracts sitemaps, and builds an allow/disallow matrix for search and AI crawlers.
- **`trace_redirect_chain`**: Traces each 3xx hop manually, catching loops, HTTPS-to-HTTP downgrades, X-Robots-Tag, and canonical links.
- **`audit_sitemap_health`**: Parses /sitemap.xml and child sitemaps for duplicate URLs, HTTP links, missing lastmod dates, and stale entries.

---

## Batch Mode Input & Output Preview

### Example Input JSON
```json
{
  "mode": "redirect-chain",
  "urls": [
    "https://example.com"
  ],
  "maxHops": 10
}
```

### Example Output Item
```json
{
  "url": "https://example.com",
  "finalUrl": "https://example.com",
  "finalStatus": 200,
  "hopCount": 0,
  "hasLoop": false,
  "indexable": true
}
```

---

## Pay-Per-Event Pricing

Platform usage costs are absorbed by the Actor author (`apify-actor-start` is `$0.00005` on Batch runs).

| Event Key | Description | Price |
| :--- | :--- | :---: |
| `redirect-chain-traced` | HTTP redirect chain & indexability traced | `$0.02` |
| `robots-inspected` | robots.txt & AI crawler rules inspected | `$0.01` |
| `sitemap-audited` | XML sitemap health audited | `$0.02` |

---

## FAQ

- **Which AI crawlers are checked in robots-txt mode?** It tests Googlebot, Bingbot, GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, CCBot, and wildcard * rules.
- **Does redirect tracing validate intermediate Location targets?** Yes. Every initial request and intermediate redirect hop enforces per-hop `redirect: 'manual'` validation, `dns.lookup(..., { all: true })` checks against loopback/RFC 1918/CGNAT/link-local/IPv6 ranges, and `undici` socket-level IP pinning to prevent DNS rebinding.
