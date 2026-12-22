# Apify Remote MCP Servers (`drixxpik`)

[![Hosted on Apify](https://img.shields.io/badge/Hosted%20on-Apify%20Store-00A88F)](https://apify.com/drixxpik)
[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP-2563EB)](https://modelcontextprotocol.io/)
[![Showcase Site](https://img.shields.io/badge/Docs-GitHub%20Pages-0F172A)](https://drix93.github.io/apify-mcp-servers/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Fast, deterministic **Remote Streamable HTTP MCP Servers** and **Apify Batch Actors** built for AI coding agents, AppSec checks, API schema extraction, technical SEO diagnostics, changelog/release monitoring, B2B domain tech-stack & WHOIS/DNS enrichment, and PDF-to-Markdown RAG pipelines — zero headless-browser bloat, strict SSRF IP filtering, and transparent Pay-Per-Event pricing.

**[Browse the Live Showcase Website](https://drix93.github.io/apify-mcp-servers/)** · **[Apify Store Profile](https://apify.com/drixxpik)** · **[Glama Connectors](https://glama.ai/mcp/connectors)**

[![Website Speed, SEO & WCAG/AODA Auditor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/web-audit-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/web-audit-mcp) [![Developer Docs & llms.txt Context Fetcher MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/docs-to-llm-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/docs-to-llm-mcp) [![OpenAPI, Swagger & API Contract Extractor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/api-schema-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/api-schema-mcp) [![HTTP Security Headers, CSP & TLS Auditor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/security-headers-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/security-headers-mcp) [![Robots.txt, Sitemap & Redirect SEO Auditor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/robots-sitemap-seo-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/robots-sitemap-seo-mcp) [![RSS, Atom, JSON Feed & Release Notes Extractor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/changelog-rss-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/changelog-rss-mcp) [![Domain Tech Stack, WHOIS/RDAP & DNS Enricher MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/domain-intel-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/domain-intel-mcp) [![PDF to Clean Markdown, Outline & Search MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/pdf-markdown-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/pdf-markdown-mcp)

---

## Available Remote MCP Servers

| Server | Focus | MCP Tools | Store & Live Task | Pay-Per-Event Pricing |
| :--- | :--- | :--- | :--- | :--- |
| [**Website Speed, SEO & WCAG/AODA Auditor**](servers/web-audit-mcp/README.md) | Performance, SEO & Accessibility | `audit_webpage`, `audit_batch_summary` | [Apify Store](https://apify.com/drixxpik/web-audit-mcp) · [Live Example](https://apify.com/drixxpik/web-audit-mcp/examples/wcag-aoda-seo-website-audit) | `page-audited` ($0.02), `batch-audit-summary` ($0.01) |
| [**Developer Docs & llms.txt Context Fetcher**](servers/docs-to-llm-mcp/README.md) | Docs & RAG Context | `fetch_docs_markdown`, `discover_llms_txt`, `search_docs_sitemap` | [Apify Store](https://apify.com/drixxpik/docs-to-llm-mcp) · [Live Example](https://apify.com/drixxpik/docs-to-llm-mcp/examples/docs-llms-txt-markdown-extractor) | `docs-page-fetched` ($0.01), `docs-sitemap-searched` ($0.03) |
| [**OpenAPI, Swagger & API Contract Extractor**](servers/api-schema-mcp/README.md) | API Discovery & Contracts | `discover_api_specs`, `search_api_endpoints`, `get_endpoint_contract` | [Apify Store](https://apify.com/drixxpik/api-schema-mcp) · [Live Example](https://apify.com/drixxpik/api-schema-mcp/examples/openapi-swagger-endpoint-contract-extractor) | `schema-discovered` ($0.02), `endpoints-searched` ($0.01), `endpoint-contract-extracted` ($0.02) |
| [**HTTP Security Headers, CSP & TLS Auditor**](servers/security-headers-mcp/README.md) | AppSec, TLS & DNS Posture | `audit_security_headers`, `audit_security_batch_summary`, `audit_security_tls_and_dns` | [Apify Store](https://apify.com/drixxpik/security-headers-mcp) · [Live Example](https://apify.com/drixxpik/security-headers-mcp/examples/security-headers-csp-tls-audit) | `security-domain-audited` ($0.02), `security-batch-summary` ($0.01) |
| [**Robots.txt, Sitemap & Redirect SEO Auditor**](servers/robots-sitemap-seo-mcp/README.md) | Crawlability & Technical SEO | `inspect_robots_txt`, `trace_redirect_chain`, `audit_sitemap_health` | [Apify Store](https://apify.com/drixxpik/robots-sitemap-seo-mcp) · [Live Example](https://apify.com/drixxpik/robots-sitemap-seo-mcp/examples/robots-sitemap-redirect-seo-inspector) | `redirect-chain-traced` ($0.02), `robots-inspected` ($0.01), `sitemap-audited` ($0.02) |
| [**RSS, Atom, JSON Feed & Release Notes Extractor**](servers/changelog-rss-mcp/README.md) | Changelogs, Feeds & Release Monitoring | `fetch_feed_entries`, `discover_site_feeds`, `fetch_github_releases` | [Apify Store](https://apify.com/drixxpik/changelog-rss-mcp) · [Live Example](https://apify.com/drixxpik/changelog-rss-mcp/examples/rss-atom-changelog-feed-extractor) | `feed-fetched` ($0.01), `feeds-discovered` ($0.02) |
| [**Domain Tech Stack, WHOIS/RDAP & DNS Enricher**](servers/domain-intel-mcp/README.md) | B2B Enrichment, Tech Stack & DNS | `enrich_domain_profile`, `inspect_domain_dns_and_rdap`, `compare_domain_batch` | [Apify Store](https://apify.com/drixxpik/domain-intel-mcp) · [Live Example](https://apify.com/drixxpik/domain-intel-mcp/examples/domain-tech-stack-whois-dns-enricher) | `domain-enriched` ($0.015), `dns-rdap-inspected` ($0.01), `domain-batch-ranked` ($0.01) |
| [**PDF to Clean Markdown, Outline & Search**](servers/pdf-markdown-mcp/README.md) | PDF Extraction, RAG & Search | `extract_pdf_markdown`, `inspect_pdf_metadata_and_outline`, `search_pdf_sections` | [Apify Store](https://apify.com/drixxpik/pdf-markdown-mcp) · [Live Example](https://apify.com/drixxpik/pdf-markdown-mcp/examples/pdf-to-llm-markdown-outline-search) | `pdf-extracted` ($0.02), `pdf-inspected` ($0.01), `pdf-searched` ($0.015) |

---

## Quick Start (Connect All 8 Servers at Once)

### 1. Claude Code (Single Command via Apify OAuth)
```bash
claude mcp add --transport http drixxpik-web-ops-suite "https://mcp.apify.com/?tools=drixxpik/web-audit-mcp,drixxpik/docs-to-llm-mcp,drixxpik/api-schema-mcp,drixxpik/security-headers-mcp,drixxpik/robots-sitemap-seo-mcp,drixxpik/changelog-rss-mcp,drixxpik/domain-intel-mcp,drixxpik/pdf-markdown-mcp"
```

### 2. Cursor / Windsurf (`mcp.json`)
Copy [`configs/cursor-standby-all.json`](configs/cursor-standby-all.json) for direct Standby `/mcp` access with your Apify token, or [`configs/apify-oauth-bundle.json`](configs/apify-oauth-bundle.json) for OAuth login:

```json
{
  "mcpServers": {
    "drixxpik-web-ops-suite": {
      "url": "https://mcp.apify.com/?tools=drixxpik/web-audit-mcp,drixxpik/docs-to-llm-mcp,drixxpik/api-schema-mcp,drixxpik/security-headers-mcp,drixxpik/robots-sitemap-seo-mcp,drixxpik/changelog-rss-mcp,drixxpik/domain-intel-mcp,drixxpik/pdf-markdown-mcp"
    }
  }
}
```

### 3. VS Code (`.vscode/mcp.json`)
Use [`configs/vscode-mcp.json`](configs/vscode-mcp.json), which prompts securely for your Apify token at launch (`${input:apify_token}`).

### 4. Claude Desktop (`claude_desktop_config.json`)
Use [`configs/claude-desktop-remote.json`](configs/claude-desktop-remote.json) (`npx -y mcp-remote`) or add the OAuth bundle URL in **Claude.ai / ChatGPT Connectors**.

---

## Per-Server Documentation & Official Registry Manifests

> **Auth note:** Direct Standby `/mcp` URLs below require `Authorization: Bearer <APIFY_API_TOKEN>` (or `?token=...`). For browser OAuth login with no static token, use the [Quick Start bundle above](#quick-start-connect-all-8-servers-at-once).

- [Website Speed, SEO & WCAG/AODA Auditor](servers/web-audit-mcp/README.md) — `https://drixxpik--web-audit-mcp.apify.actor/mcp` · [![Website Speed, SEO & WCAG/AODA Auditor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/web-audit-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/web-audit-mcp) ([Registry JSON](servers/web-audit-mcp/server.json))
- [Developer Docs & llms.txt Context Fetcher](servers/docs-to-llm-mcp/README.md) — `https://drixxpik--docs-to-llm-mcp.apify.actor/mcp` · [![Developer Docs & llms.txt Context Fetcher MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/docs-to-llm-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/docs-to-llm-mcp) ([Registry JSON](servers/docs-to-llm-mcp/server.json))
- [OpenAPI, Swagger & API Contract Extractor](servers/api-schema-mcp/README.md) — `https://drixxpik--api-schema-mcp.apify.actor/mcp` · [![OpenAPI, Swagger & API Contract Extractor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/api-schema-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/api-schema-mcp) ([Registry JSON](servers/api-schema-mcp/server.json))
- [HTTP Security Headers, CSP & TLS Auditor](servers/security-headers-mcp/README.md) — `https://drixxpik--security-headers-mcp.apify.actor/mcp` · [![HTTP Security Headers, CSP & TLS Auditor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/security-headers-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/security-headers-mcp) ([Registry JSON](servers/security-headers-mcp/server.json))
- [Robots.txt, Sitemap & Redirect SEO Auditor](servers/robots-sitemap-seo-mcp/README.md) — `https://drixxpik--robots-sitemap-seo-mcp.apify.actor/mcp` · [![Robots.txt, Sitemap & Redirect SEO Auditor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/robots-sitemap-seo-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/robots-sitemap-seo-mcp) ([Registry JSON](servers/robots-sitemap-seo-mcp/server.json))
- [RSS, Atom, JSON Feed & Release Notes Extractor](servers/changelog-rss-mcp/README.md) — `https://drixxpik--changelog-rss-mcp.apify.actor/mcp` · [![RSS, Atom, JSON Feed & Release Notes Extractor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/changelog-rss-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/changelog-rss-mcp) ([Registry JSON](servers/changelog-rss-mcp/server.json))
- [Domain Tech Stack, WHOIS/RDAP & DNS Enricher](servers/domain-intel-mcp/README.md) — `https://drixxpik--domain-intel-mcp.apify.actor/mcp` · [![Domain Tech Stack, WHOIS/RDAP & DNS Enricher MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/domain-intel-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/domain-intel-mcp) ([Registry JSON](servers/domain-intel-mcp/server.json))
- [PDF to Clean Markdown, Outline & Search](servers/pdf-markdown-mcp/README.md) — `https://drixxpik--pdf-markdown-mcp.apify.actor/mcp` · [![PDF to Clean Markdown, Outline & Search MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/pdf-markdown-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/pdf-markdown-mcp) ([Registry JSON](servers/pdf-markdown-mcp/server.json))

- Machine-readable catalog: [`catalog.json`](catalog.json)
- Ready-to-paste client configs: [`configs/`](configs/)

---

## Free n8n Workflow Templates & Pro Agency Pack

Ready-to-import `.json` automation workflows using built-in n8n core nodes (`HTTP Request` + `HTTP Header Auth` with your Apify token):

- [**Pro 6-Workflow Agency & AI Ops Pack ($24 on Gumroad)**](https://drixxpik.gumroad.com/l/n8n-agency-ai-ops-pack) — Includes all 4 free templates plus 2 private multi-Actor pipelines (`05-agency-client-full-audit-pipeline.json` and `06-ai-docs-openapi-rag-ingestor.json`) with step-by-step setup docs.
- [**B2B Lead Domain Tech Stack, Email Provider & WHOIS Enricher**](templates/n8n/01-b2b-lead-domain-enrichment.json) (`drixxpik/domain-intel-mcp`) — Enriches company domains, scores ICP fit (`0–100`), and routes Hot/Warm leads.
- [**Public PDF URL to Clean Token-Budgeted Markdown & RAG Chunks**](templates/n8n/02-pdf-url-to-rag-markdown-chunks.json) (`drixxpik/pdf-markdown-mcp`) — Extracts Markdown, filters scanned PDFs, and splits into ~800-token RAG chunks.
- [**Weekly Competitor & Dependency Release Notes Monitor**](templates/n8n/03-weekly-competitor-changelog-radar.json) (`drixxpik/changelog-rss-mcp`) — Summarizes weekly GitHub Releases or RSS/Atom changelogs and flags breaking changes.
- [**Automated Website Speed, WCAG/AODA & Security Headers Auditor**](templates/n8n/04-website-wcag-seo-security-audit.json) (`drixxpik/web-audit-mcp` + `drixxpik/security-headers-mcp`) — Combines accessibility, SEO, speed, CSP/HSTS, and TLS expiry into an executive alert summary.

---

## RapidAPI Edge REST APIs

Prefer standard REST/JSON over MCP? Three lightweight edge APIs run on Cloudflare Workers (`BASIC` $0/mo · 150 req/mo, `PRO` $9/mo · 5,000 req/mo, `ULTRA` $29/mo · 25,000 req/mo, `MEGA` $79/mo · 100,000 req/mo):

- [**Domain Tech Stack, DNS Email & RDAP Intel**](https://rapidapi.com/drix93/api/domain-tech-stack-dns-email-rdap-intel) (`/v1/domain/enrich`, `/v1/domain/dns-rdap`)
- [**OpenAPI, Swagger & API Contract Extractor**](https://rapidapi.com/drix93/api/openapi-swagger-api-contract-extractor) (`/v1/schema/discover`, `/v1/schema/search`, `/v1/schema/endpoint`)
- [**RSS, Atom & GitHub Releases Radar**](https://rapidapi.com/drix93/api/rss-atom-github-releases-radar) (`/v1/feeds/discover`, `/v1/feeds/parse`, `/v1/feeds/github-releases`)

---

## SiteScope Chrome Extension (WCAG, SEO & Security Auditor)

1-click client-side Chrome extension (Manifest V3) for WCAG 2.1/2.2 & AODA accessibility, technical SEO, navigation performance timings, A+..F HTTP security headers, and tech-stack fingerprinting — with 100% local in-browser execution:

- [**Install SiteScope Free on Chrome Web Store**](https://chromewebstore.google.com/detail/lfdojnpiahjpjkmdiidndmebkmjkgcmj)
- [**SiteScope Pro — White-Label Agency License ($19 Lifetime on Gumroad)**](https://drixxpik.gumroad.com/l/sitescope-pro) — Unlocks unbranded HTML/PDF agency reports, CSV/JSON exports, and 50-run history deltas (up to 5 installs).
- [**SiteScope Privacy Policy**](https://drix93.github.io/apify-mcp-servers/sitescope-privacy.html)

---

## Architecture & Security Guarantees

- **Stateless Streamable HTTP (`/mcp`):** Every server runs in Apify Standby mode with deterministic JSON-RPC responses and zero local runtime setup.
- **Zero-TOCTOU SSRF Protection:** Every server uses `redirect: "manual"` with per-hop validation, resolves all A/AAAA records via `dns.lookup(..., { all: true })` (blocking loopback, RFC 1918, CGNAT `100.64.0.0/10`, link-local/metadata `169.254.169.254`, IPv4-mapped IPv6, and decimal/octal/hex obfuscated hosts), and pins the verified IP at the `undici` socket / `tls.connect` layer to prevent DNS rebinding.
- **Trust Boundary (Public URLs Only):** All 8 MCP servers are stateless remote endpoints on Apify — only the URL/domain and query parameters you pass (plus the fetched public response) transit Apify's runtime, and nothing is persisted between calls. Use them for public websites, docs, OpenAPI specs, feeds, and public PDFs; keep internal/unreleased specs or private files on local stdio tooling (or use [SiteScope](#sitescope-chrome-extension-wcag-seo--security-auditor) for 100% local in-browser webpage audits).
- **LLM Token Budgeting:** Docs and schema tools strip UI chrome and bound output payload size with `estimatedTokens` counters and cycle-safe `$ref` expansion.
