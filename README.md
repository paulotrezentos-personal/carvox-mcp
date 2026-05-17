# Carvox MCP Server

> Used car catalogue for Portugal via [Model Context Protocol](https://modelcontextprotocol.io/).

**Endpoint:** `https://www.carvox.pt/api/mcp`  
**Transport:** Streamable HTTP · No authentication required  
**Docs:** https://www.carvox.pt/mcp

## Quick setup

**Claude Code:**
```bash
claude mcp add carvox --transport http https://www.carvox.pt/api/mcp
```

**Claude Desktop** (`claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "carvox": {
      "type": "http",
      "url": "https://www.carvox.pt/api/mcp"
    }
  }
}
```

**Claude.ai (web):** Settings → Integrations → Add integration → `https://www.carvox.pt/api/mcp`

**Cursor:** Settings → MCP → Add server → type `http` → `https://www.carvox.pt/api/mcp`

## Tools

| Tool | Description |
|---|---|
| `search_cars` | Search listings by make, model, price, mileage, fuel, body type and district |
| `get_car_detail` | Full details for a listing: specs, features, photos, description |
| `get_price_stats` | Median / min / max price for any make+model in the catalogue |
| `search_articles` | Editorial guides, reviews and market analysis (Portuguese) |

## Example prompts

- *"Find diesel SUVs under €20,000 with less than 100k km in Porto"*
- *"What's the median price of a Toyota Corolla Hybrid from 2020 in Portugal?"*
- *"Compare BMW 3 Series prices currently available in Lisbon"*
- *"Read the Carvox guide on buying a used car in Portugal"*

## Registry

Listed on the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=pt.carvox) as `pt.carvox/cars`.
