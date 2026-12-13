# HTTP Security Headers, CSP & TLS Auditor (`security-headers-mcp`)

[![HTTP Security Headers, CSP & TLS Auditor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/security-headers-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/security-headers-mcp)

Scores HSTS, Content-Security-Policy, CORS wildcards, Set-Cookie flags, live TLS certificate expiration, SPF/DMARC DNS records, and security.txt with A+ to F grades.

- **Apify Store:** https://apify.com/drixxpik/security-headers-mcp
- **Live Example / Batch Task:** [HTTP Security Headers, CSP & TLS Audit](https://apify.com/drixxpik/security-headers-mcp/examples/security-headers-csp-tls-audit)
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.drix93/security-headers-mcp
- **Standby MCP Endpoint:** `https://drixxpik--security-headers-mcp.apify.actor/mcp`
- **Apify OAuth MCP Endpoint:** `https://mcp.apify.com/?tools=drixxpik/security-headers-mcp`

---

## Connect in Seconds

### Option A: Claude Code (OAuth — zero static tokens)
```bash
claude mcp add --transport http security-headers-mcp "https://mcp.apify.com/?tools=drixxpik/security-headers-mcp"
```

### Option B: Cursor / Windsurf (`mcp.json` via Standby `/mcp`)
```json
{
  "mcpServers": {
    "security-headers-mcp": {
      "url": "https://drixxpik--security-headers-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Option C: Direct HTTP / Streamable MCP Client
Send JSON-RPC `POST` requests to `https://drixxpik--security-headers-mcp.apify.actor/mcp` with:
- `Authorization: Bearer YOUR_APIFY_API_TOKEN`
- `Accept: application/json, text/event-stream`

---

## Exposed MCP Tools

- **`audit_security_headers`**: Audits a single URL for response security headers, CSP directives, cookies, CORS, TLS handshake, SPF/DMARC, and security.txt.
- **`audit_security_batch_summary`**: Audits up to 10 domains and ranks them lowest-score first so teams spot exposed hosts fast.
- **`audit_security_tls_and_dns`**: Inspects a domain's TLS certificate validity/expiry, DNS SPF & DMARC TXT records, and `/.well-known/security.txt` without fetching full HTTP headers.

---

## Batch Mode Input & Output Preview

### Example Input JSON
```json
{
  "urls": [
    "https://example.com"
  ],
  "includeTlsAndDns": true,
  "timeoutMs": 15000
}
```

### Example Output Item
```json
{
  "url": "https://example.com",
  "statusCode": 200,
  "score": 52,
  "grade": "D",
  "tls": {
    "checked": true,
    "authorized": true,
    "protocol": "TLSv1.3",
    "daysUntilExpiry": 82
  },
  "dnsEmailSecurity": {
    "checked": true,
    "hasSpf": true,
    "hasDmarc": false
  }
}
```

---

## Pay-Per-Event Pricing

Platform usage costs are absorbed by the Actor author (`apify-actor-start` is `$0.00005` on Batch runs).

| Event Key | Description | Price |
| :--- | :--- | :---: |
| `security-domain-audited` | Domain security headers & TLS audited | `$0.02` |
| `security-batch-summary` | Multi-domain security summary generated | `$0.01` |

---

## FAQ

- **Can TLS and DNS checks be disabled for faster header-only scans?** Yes. Pass includeTlsAndDns: false to audit HTTP headers only.
- **Does it flag unsafe CORS + credentials combinations?** Yes. Reflecting arbitrary origins or pairing Access-Control-Allow-Origin: * with Allow-Credentials is flagged.
