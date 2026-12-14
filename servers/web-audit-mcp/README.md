# Website Speed, SEO & WCAG/AODA Auditor (`web-audit-mcp`)

[![Website Speed, SEO & WCAG/AODA Auditor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/web-audit-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/web-audit-mcp)

Sub-second HTTP performance, technical SEO, and WCAG 2.1/2.2 & AODA accessibility auditing with 0-100 category scores, SSRF protection, and top-3 plain-English fixes.

- **Apify Store:** https://apify.com/drixxpik/web-audit-mcp
- **Live Example / Batch Task:** [WCAG/AODA & Technical SEO Website Audit](https://apify.com/drixxpik/web-audit-mcp/examples/wcag-aoda-seo-website-audit)
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.drix93/web-audit-mcp
- **Standby MCP Endpoint:** `https://drixxpik--web-audit-mcp.apify.actor/mcp`
- **Apify OAuth MCP Endpoint:** `https://mcp.apify.com/?tools=drixxpik/web-audit-mcp`

---

## Connect in Seconds

### Option A: Claude Code (OAuth — zero static tokens)
```bash
claude mcp add --transport http web-audit-mcp "https://mcp.apify.com/?tools=drixxpik/web-audit-mcp"
```

### Option B: Cursor / Windsurf (`mcp.json` via Standby `/mcp`)
```json
{
  "mcpServers": {
    "web-audit-mcp": {
      "url": "https://drixxpik--web-audit-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Option C: Direct HTTP / Streamable MCP Client
Send JSON-RPC `POST` requests to `https://drixxpik--web-audit-mcp.apify.actor/mcp` with:
- `Authorization: Bearer YOUR_APIFY_API_TOKEN`
- `Accept: application/json, text/event-stream`

---

## Exposed MCP Tools

- **`audit_webpage`**: Audits a single public URL and returns timing metrics, accessibility/performance/SEO scores, critical issues with WCAG criteria, and top 3 fixes.
- **`audit_batch_summary`**: Audits up to 10 public URLs concurrently and ranks results worst-first for QA pipelines and agencies.

---

## Batch Mode Input & Output Preview

### Example Input JSON
```json
{
  "urls": [
    "https://example.com"
  ],
  "timeoutMs": 15000
}
```

### Example Output Item
```json
{
  "url": "https://example.com",
  "statusCode": 200,
  "metrics": {
    "ttfbMs": 42,
    "totalMs": 68,
    "htmlBytes": 1256,
    "blockingScriptCount": 0
  },
  "scores": {
    "overall": 92,
    "accessibility": 95,
    "performance": 100,
    "seo": 80
  },
  "plainEnglishTop3": [
    "Add a concise 120-160 character meta description to improve search click-through rate."
  ]
}
```

---

## Pay-Per-Event Pricing

Platform usage costs are absorbed by the Actor author (`apify-actor-start` is `$0.00005` on Batch runs).

| Event Key | Description | Price |
| :--- | :--- | :---: |
| `page-audited` | Webpage audited | `$0.02` |
| `batch-audit-summary` | Batch audit summary generated | `$0.01` |

---

## FAQ

- **Does it protect against SSRF?** Yes. Strict SSRF protection enforces per-hop `redirect: 'manual'` validation, `dns.lookup(..., { all: true })` checks against loopback, RFC 1918 private subnets, CGNAT, cloud metadata IPs (`169.254.169.254`), IPv4-mapped IPv6, IPv6 ULA/link-local ranges, and `.local`/`.internal` domains, plus `undici` socket-level IP pinning to prevent DNS rebinding.
- **Does it require a headless browser?** No. Fast HTTP + HTML DOM inspection completes in milliseconds without browser overhead.
