# PDF to Clean Markdown, Outline & Search (`pdf-markdown-mcp`)

[![PDF to Clean Markdown, Outline & Search MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/pdf-markdown-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/pdf-markdown-mcp)

Convert any public PDF URL into **clean, layout-aware, token-counted Markdown**, inspect **document metadata & Table of Contents outlines**, or run **ranked keyword/phrase searches across pages** — exposed as both a **Standby Streamable HTTP MCP Server (`/mcp`)** and a concurrent **Apify Batch Actor**.

- **Apify Store:** https://apify.com/drixxpik/pdf-markdown-mcp
- **Live Example / Batch Task:** [PDF to Clean Markdown, Outline & Search](https://apify.com/drixxpik/pdf-markdown-mcp/examples/pdf-to-llm-markdown-outline-search)
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.drix93/pdf-markdown-mcp
- **Standby MCP Endpoint:** `https://drixxpik--pdf-markdown-mcp.apify.actor/mcp`
- **Apify OAuth MCP Endpoint:** `https://mcp.apify.com/?tools=drixxpik/pdf-markdown-mcp`

---

## Connect in Seconds

### Option A: Claude Code (OAuth — zero static tokens)
```bash
claude mcp add --transport http pdf-markdown-mcp "https://mcp.apify.com/?tools=drixxpik/pdf-markdown-mcp"
```

### Option B: Cursor / Windsurf (`mcp.json` via Standby `/mcp`)
```json
{
  "mcpServers": {
    "pdf-markdown-mcp": {
      "url": "https://drixxpik--pdf-markdown-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Option C: Direct HTTP / Streamable MCP Client
Send JSON-RPC `POST` requests to `https://drixxpik--pdf-markdown-mcp.apify.actor/mcp` with:
- `Authorization: Bearer YOUR_APIFY_API_TOKEN`
- `Accept: application/json, text/event-stream`

---

## Exposed MCP Tools

- **`extract_pdf_markdown`**: Fetches a public PDF URL safely and converts selected pages (`startPage`/`endPage`/`maxPages`) into layout-aware Markdown with heading inference (`#`/`##`/`###`), bullet normalization, de-hyphenation, optional header/footer stripping, token budgeting (`maxTokens`), and scanned-PDF detection.
- **`inspect_pdf_metadata_and_outline`**: Reads `/Info` metadata, total `pageCount`, hierarchical Table of Contents `outline`, `estimatedTotalTokens`, and `isLikelyScanned` status without extracting every page.
- **`search_pdf_sections`**: Searches pages for keywords or an exact phrase and returns top ranked page excerpts with inferred section headings, match counts, and surrounding context snippets.

---

## Batch Mode Input & Output Preview

### Example Input JSON
```json
{
  "mode": "extract",
  "urls": ["https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf"],
  "startPage": 1,
  "maxPages": 30,
  "maxTokens": 16000,
  "includePageMarkers": true,
  "stripHeadersFooters": true,
  "concurrency": 3
}
```

### Example Output Item
```json
{
  "url": "https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf",
  "finalUrl": "https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf",
  "mode": "extract",
  "pageCount": 1,
  "extractedPages": 1,
  "fileSizeBytes": 13264,
  "isLikelyScanned": false,
  "estimatedTokens": 7,
  "truncated": false,
  "markdown": "## Page 1\n\nDummy PDF file",
  "error": null
}
```

Batch summary statistics (`actor`, `mode`, `totalTargets`, `succeeded`, `failed`, `finishedAt`) are saved in the Key-Value Store under `SUMMARY`.

---

## Pay-Per-Event Pricing

Platform usage costs are absorbed by the Actor author.

| Event Key | Description | Price |
| :--- | :--- | :---: |
| `pdf-extracted` | PDF converted to clean Markdown | `$0.02` |
| `pdf-inspected` | PDF metadata & TOC outline inspected | `$0.01` |
| `pdf-searched` | PDF sections keyword-searched | `$0.015` |

---

## FAQ

- **Does this protect against SSRF and oversized PDFs?** Yes. Per-hop `redirect: 'manual'` validation (up to 5 hops), `dns.lookup(..., { all: true })` checks against loopback, RFC 1918 private subnets, CGNAT, cloud metadata IPs (`169.254.169.254`), IPv4-mapped IPv6, IPv6 ULA/link-local ranges, and `.local`/`.internal` hosts, plus `undici` socket-level IP pinning prevent DNS rebinding alongside streaming size limits (default `20 MB`, hard cap `35 MB`) and `%PDF-` header checks.
- **Does it perform OCR on scanned PDFs?** No — it flags image-only PDFs (`< 10` non-whitespace chars/page) with `isLikelyScanned: true` so agents know OCR is required.
