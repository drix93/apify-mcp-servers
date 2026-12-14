# Domain Tech Stack, WHOIS/RDAP & DNS Enricher (`domain-intel-mcp`)

[![Domain Tech Stack, WHOIS/RDAP & DNS Enricher MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/domain-intel-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/domain-intel-mcp)

Enrich any company domain or lead list with **45+ detected web technologies**, **business email provider classification (Google Workspace, Microsoft 365, Proton Mail, Fastmail)**, **SPF transactional email senders (SendGrid, Amazon SES, Mailgun, Postmark, Resend)**, **CDN & DNS providers**, **RFC 7483 RDAP WHOIS registrar & exact domain age**, and **public metadata** — exposed as both a **Standby Streamable HTTP MCP Server (`/mcp`)** and a fast concurrent **Apify Batch Actor**.

- **Apify Store:** https://apify.com/drixxpik/domain-intel-mcp
- **Live Example / Batch Task:** [Domain Tech Stack, WHOIS & DNS Enricher](https://apify.com/drixxpik/domain-intel-mcp/examples/domain-tech-stack-whois-dns-enricher)
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.drix93/domain-intel-mcp
- **Standby MCP Endpoint:** `https://drixxpik--domain-intel-mcp.apify.actor/mcp`
- **Apify OAuth MCP Endpoint:** `https://mcp.apify.com/?tools=drixxpik/domain-intel-mcp`

---

## Connect in Seconds

### Option A: Claude Code (OAuth — zero static tokens)
```bash
claude mcp add --transport http domain-intel-mcp "https://mcp.apify.com/?tools=drixxpik/domain-intel-mcp"
```

### Option B: Cursor / Windsurf (`mcp.json` via Standby `/mcp`)
```json
{
  "mcpServers": {
    "domain-intel-mcp": {
      "url": "https://drixxpik--domain-intel-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Option C: Direct HTTP / Streamable MCP Client
Send JSON-RPC `POST` requests to `https://drixxpik--domain-intel-mcp.apify.actor/mcp` with:
- `Authorization: Bearer YOUR_APIFY_API_TOKEN`
- `Accept: application/json, text/event-stream`

---

## Exposed MCP Tools

- **`enrich_domain_profile`**: Enriches a single public domain or URL with its detected tech stack, CDN/hosting, MX email provider, SPF transactional senders, DNS records, RDAP WHOIS registrar/age, social links, and public metadata.
- **`inspect_domain_dns_and_rdap`**: Fast infrastructure-only DNS (`A`, `AAAA`, `MX`, `NS`, `SPF`, `DMARC`), provider classification, and RDAP WHOIS lookup without fetching webpage HTML.
- **`compare_domain_batch`**: Enriches 1 to 10 public domains concurrently and returns all profiles plus an aggregated summary (`emailProviderBreakdown`, `cdnBreakdown`, `topTechnologies`, `oldestDomain`).

---

## Batch Mode Input & Output Preview

### Example Input JSON
```json
{
  "mode": "full",
  "domains": ["apify.com", "shopify.com"],
  "includeRdap": true,
  "concurrency": 5,
  "timeoutMs": 15000
}
```

### Example Output Item
```json
{
  "domain": "shopify.com",
  "finalUrl": "https://www.shopify.com/",
  "statusCode": 200,
  "siteTitle": "Shopify",
  "technologies": ["Cloudflare", "Shopify", "Google Tag Manager"],
  "cdnOrHost": "Cloudflare",
  "emailProvider": "Google Workspace",
  "transactionalEmail": ["SendGrid"],
  "dnsProvider": "Cloudflare",
  "registrar": "MarkMonitor, Inc.",
  "domainAgeDays": 8000,
  "enrichedAt": "2026-12-13T18:00:00.000Z",
  "error": null
}
```

Batch summary statistics (`actor`, `mode`, `totalTargets`, `succeeded`, `failed`, `finishedAt`) are saved in the Key-Value Store under `SUMMARY`.

---

## Pay-Per-Event Pricing

Platform usage costs are absorbed by the Actor author.

| Event Key | Description | Price |
| :--- | :--- | :---: |
| `domain-enriched` | Domain enriched with tech stack, DNS & RDAP | `$0.015` |
| `dns-rdap-inspected` | Infrastructure-only DNS & RDAP WHOIS inspected | `$0.01` |
| `domain-batch-ranked` | Multi-domain batch comparison summary generated | `$0.01` |

---

## FAQ

- **Are third-party API keys needed for RDAP or DNS?** No — it uses native DNS resolution and public RFC 7483 RDAP registries (`rdap.org` + Verisign `.com`/`.net` fallbacks) without external API tokens.
- **Does it protect against SSRF?** Yes. Per-hop `redirect: 'manual'` validation, `dns.lookup(..., { all: true })` checks against loopback, RFC 1918 private networks, CGNAT, cloud metadata endpoints (`169.254.169.254`), IPv4-mapped IPv6, IPv6 ULA/link-local ranges, and `.local`/`.internal` hosts, plus `undici` socket-level IP pinning prevent DNS rebinding across initial URLs and redirect hops.
- **How fast is Batch enrichment?** Direct HTTP + native DNS/RDAP lookups run at 1–15 concurrency without headless browser overhead.
