# RSS, Atom, JSON Feed & Release Notes Extractor (`changelog-rss-mcp`)

[![RSS, Atom, JSON Feed & Release Notes Extractor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/changelog-rss-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/changelog-rss-mcp)

Monitor blogs, product changelogs, status pages, and public GitHub repository releases in one clean, token-counted JSON structure — with ISO-8601 date normalization, semver version tags, breaking-change detection, date/keyword filters, and strict SSRF protection.

- **Apify Store:** https://apify.com/drixxpik/changelog-rss-mcp
- **Live Example / Batch Task:** [RSS, Atom & GitHub Release Notes Monitor](https://apify.com/drixxpik/changelog-rss-mcp/examples/rss-atom-changelog-feed-extractor)
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.drix93/changelog-rss-mcp
- **Standby MCP Endpoint:** `https://drixxpik--changelog-rss-mcp.apify.actor/mcp`
- **Apify OAuth MCP Endpoint:** `https://mcp.apify.com/?tools=drixxpik/changelog-rss-mcp`

---

## Connect in Seconds

### Option A: Claude Code (OAuth — zero static tokens)
```bash
claude mcp add --transport http changelog-rss-mcp "https://mcp.apify.com/?tools=drixxpik/changelog-rss-mcp"
```

### Option B: Cursor / Windsurf (`mcp.json` via Standby `/mcp`)
```json
{
  "mcpServers": {
    "changelog-rss-mcp": {
      "url": "https://drixxpik--changelog-rss-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Option C: Direct HTTP / Streamable MCP Client
Send JSON-RPC `POST` requests to `https://drixxpik--changelog-rss-mcp.apify.actor/mcp` with:
- `Authorization: Bearer YOUR_APIFY_API_TOKEN`
- `Accept: application/json, text/event-stream`

---

## Exposed MCP Tools

- **`fetch_feed_entries`**: Fetches and normalizes an RSS 2.0, Atom 1.0, or JSON Feed URL with optional `sinceIso` date, keyword `query`, and `limit` filters — returning uniform plain-text entries, ISO-8601 `publishedAt` timestamps, semver `versionTag`s, `hasBreakingChange` flags, and `estimatedTokens` counters.
- **`discover_site_feeds`**: Scans `<link rel="alternate">` tags and common feed paths (`/feed`, `/rss.xml`, `/atom.xml`, `/feed.json`) on any domain to discover available RSS/Atom/JSON Feed URLs.
- **`fetch_github_releases`**: Fetches normalized release notes from any public GitHub `owner/repo` or URL without API authentication by reading the public `.atom` releases feed directly.

---

## Batch Mode Input & Output Preview

### Example Input JSON
```json
{
  "mode": "github-releases",
  "urls": ["apify/apify-sdk-js"],
  "query": "",
  "limit": 5
}
```

### Example Output Item
```json
{
  "feedUrl": "https://github.com/apify/apify-sdk-js/releases.atom",
  "format": "atom",
  "title": "Release notes from apify-sdk-js",
  "entryCount": 1,
  "entries": [
    {
      "title": "v4.0.0",
      "url": "https://github.com/apify/apify-sdk-js/releases/tag/v4.0.0",
      "publishedAt": "2026-10-15T12:00:00.000Z",
      "versionTag": "4.0.0",
      "hasBreakingChange": true,
      "summaryText": "Major release introducing...",
      "estimatedTokens": 120
    }
  ]
}
```

Batch summary statistics (`totalTargets`, `succeeded`, `failed`, `finishedAt`) are saved in the Key-Value Store under `SUMMARY`.

---

## Pay-Per-Event Pricing

Platform usage costs are absorbed by the Actor author.

| Event Key | Description | Price |
| :--- | :--- | :---: |
| `feed-fetched` | Feed or GitHub releases fetched | `$0.01` |
| `feeds-discovered` | Website feeds discovered | `$0.02` |

---

## FAQ

- **Does `fetch_github_releases` require a GitHub PAT token?** No — it reads public GitHub `.atom` release feeds directly without API rate-limit tokens.
- **Does it protect against SSRF?** Yes. Strict SSRF protection enforces per-hop `redirect: 'manual'` validation, `dns.lookup(..., { all: true })` checks against loopback, RFC 1918 private networks, CGNAT, link-local cloud metadata IPs (`169.254.169.254`), IPv4-mapped IPv6, IPv6 ULA/link-local ranges, and `.local`/`.internal` hosts, plus `undici` socket-level IP pinning to prevent DNS rebinding.
- **Which feed formats are supported?** RSS 2.0, Atom 1.0, and JSON Feed 1.0/1.1, all normalized to the same entry schema with XML namespace handling (`rss`, `atom`, `dc:creator`, `content:encoded`).