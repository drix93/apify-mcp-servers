# OpenAPI, Swagger & API Contract Extractor (`api-schema-mcp`)

[![OpenAPI, Swagger & API Contract Extractor MCP connector](https://glama.ai/mcp/connectors/io.github.drix93/api-schema-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.drix93/api-schema-mcp)

Discovers OpenAPI 3.x & Swagger 2.0 specs (JSON/YAML), keyword-searches endpoints, resolves nested/circular $refs safely, and emits ready-to-run curl & fetch snippets.

- **Apify Store:** https://apify.com/drixxpik/api-schema-mcp
- **Live Example / Batch Task:** [OpenAPI & Swagger Endpoint Contract Extractor](https://apify.com/drixxpik/api-schema-mcp/examples/openapi-swagger-endpoint-contract-extractor)
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.drix93/api-schema-mcp
- **Standby MCP Endpoint:** `https://drixxpik--api-schema-mcp.apify.actor/mcp`
- **Apify OAuth MCP Endpoint:** `https://mcp.apify.com/?tools=drixxpik/api-schema-mcp`

---

## Connect in Seconds

### Option A: Claude Code (OAuth — zero static tokens)
```bash
claude mcp add --transport http api-schema-mcp "https://mcp.apify.com/?tools=drixxpik/api-schema-mcp"
```

### Option B: Cursor / Windsurf (`mcp.json` via Standby `/mcp`)
```json
{
  "mcpServers": {
    "api-schema-mcp": {
      "url": "https://drixxpik--api-schema-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Option C: Direct HTTP / Streamable MCP Client
Send JSON-RPC `POST` requests to `https://drixxpik--api-schema-mcp.apify.actor/mcp` with:
- `Authorization: Bearer YOUR_APIFY_API_TOKEN`
- `Accept: application/json, text/event-stream`

---

## Exposed MCP Tools

- **`discover_api_specs`**: Probes standard OpenAPI/Swagger paths and docs HTML (SwaggerUI, Redoc, Scalar) on any domain.
- **`search_api_endpoints`**: Searches endpoints inside a spec URL by keyword query across paths, operationId, tags, and summaries.
- **`get_endpoint_contract`**: Extracts the $ref-resolved request/response contract, auth schemes, and curl + fetch code snippets for one operation.

---

## Batch Mode Input & Output Preview

### Example Input JSON
```json
{
  "mode": "contract",
  "urls": [
    "https://petstore3.swagger.io/api/v3/openapi.json"
  ],
  "method": "POST",
  "path": "/pet"
}
```

### Example Output Item
```json
{
  "title": "Swagger Petstore - OpenAPI 3.0",
  "method": "POST",
  "path": "/pet",
  "operationId": "addPet",
  "snippets": {
    "curl": "curl -X POST \"https://petstore3.swagger.io/api/v3/pet\" -H \"Content-Type: application/json\" ..."
  }
}
```

---

## Pay-Per-Event Pricing

Platform usage costs are absorbed by the Actor author (`apify-actor-start` is `$0.00005` on Batch runs).

| Event Key | Description | Price |
| :--- | :--- | :---: |
| `schema-discovered` | API schema discovered and parsed | `$0.02` |
| `endpoints-searched` | API endpoints keyword-searched | `$0.01` |
| `endpoint-contract-extracted` | Endpoint contract extracted with snippets | `$0.02` |

---

## FAQ

- **Does it handle circular $ref schemas?** Yes. Cycle tracking stops safely at self-referencing branches and emits explicit $circularRef markers.
- **Are both JSON and YAML specs supported?** Yes. Both OpenAPI 3.0/3.1 and Swagger 2.0 in JSON or YAML format are supported up to 5 MiB.
