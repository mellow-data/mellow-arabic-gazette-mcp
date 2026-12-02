<p align="center">
  <img src="assets/logo.png" alt="Mellow Data logo" width="84" height="84">
</p>

<h1 align="center">Mellow Arabic Official Gazette MCP</h1>

<p align="center">
  Bilingual Arabic and English official gazette search, regulatory alerts, and UTF-8 BOM CSV exports across Qatar and Egypt. Available over REST and Streamable HTTP MCP.
</p>

<p align="center">
  <a href="https://mellowdata.net/arabic-official-gazette-api">Product Page</a> &middot;
  <a href="https://gazette.mellowdata.net/openapi.json">OpenAPI 3.1</a> &middot;
  <a href="https://gazette.mellowdata.net/.well-known/mcp/server-card.json">MCP Server Card</a> &middot;
  <a href="https://gazette.mellowdata.net/llms.txt">llms.txt</a>
</p>

---

## What Is Indexed

Tracking Arabic official gazettes normally means downloading scattered government portals and fixing broken RTL encoding in spreadsheets. This API indexes bilingual metadata in SQLite FTS5 on Cloudflare D1 and exports UTF-8 BOM CSV files.

- `240+` enriched bilingual decrees (`200` from Qatar Al Meezan at `almeezan.qa` and `40` from Egypt Manshurat at `manshurat.org`; query `GET https://gazette.mellowdata.net/v1/health` for exact live counts).
- 8 tagged sectors: `labor`, `corporate`, `tax`, `real_estate`, `customs`, `finance`, `tech`, and `general`.
- UTF-8 BOM CSV export: `GET /v1/decrees/export.csv` includes a UTF-8 BOM header so Arabic text opens cleanly in Microsoft Excel without garbled characters.
- Source attribution policy: serves structured bilingual metadata, summaries, and official primary portal deep links. Raw government PDFs are never mirrored.

---

## MCP Tools

All six tools run over Streamable HTTP (`POST` JSON-RPC 2.0) at `https://gazette.mellowdata.net/mcp`. MCP discovery (`initialize`, `tools/list`) is public; tool execution (`tools/call`) requires an API key in `X-API-Key` or `Authorization: Bearer <key>`.

| Tool | Scope | What It Does |
| --- | --- | --- |
| `search_arabic_decrees` | API key | Search decrees in Arabic or English by keyword, jurisdiction (`QA`, `EG`), sector, year, or publication date. |
| `get_decree_detail` | API key | Fetch the full bilingual metadata record and official primary portal link by `decree_id`. |
| `export_decrees_csv` | API key | Export matching decrees as a UTF-8 CSV table for spreadsheet or compliance tracking. |
| `get_gazette_health` | API key | Check live decree counts by jurisdiction, sector, and source plus latest publication dates. |
| `list_alert_rules` | API key | List saved regulatory alert rules configured under your API key. |
| `create_alert_rule` | API key | Create a saved watch rule matching jurisdictions, sectors, or bilingual keywords. |

---

## Remote MCP Setup

### Claude Desktop & Cursor

Add this entry to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mellow-arabic-gazette": {
      "type": "http",
      "url": "https://gazette.mellowdata.net/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

### VS Code

Add this entry to `.vscode/mcp.json`:

```json
{
  "servers": {
    "mellow-arabic-gazette": {
      "type": "http",
      "url": "https://gazette.mellowdata.net/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## REST Quickstart

Check live counts by jurisdiction and sector (public, no key required):

```bash
curl -s "https://gazette.mellowdata.net/v1/health"
```

Search Qatar tax decrees:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://gazette.mellowdata.net/v1/decrees?jurisdiction=QA&sector=tax&limit=10"
```

Search recent Egypt decrees from Manshurat:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://gazette.mellowdata.net/v1/decrees?jurisdiction=EG&limit=10"
```

Download a UTF-8 BOM CSV export:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://gazette.mellowdata.net/v1/decrees/export.csv?jurisdiction=QA&limit=25" -o qatar_decrees.csv
```

---

## Links & Related Mellow Data Servers

- Product Page: [mellowdata.net/arabic-official-gazette-api](https://mellowdata.net/arabic-official-gazette-api)
- Portal: [mellowdata.net](https://mellowdata.net)
- Public Datasets MCP: [mellow-data/mellow-data-mcp](https://github.com/mellow-data/mellow-data-mcp)
- Support: `hello@mellowdata.net`

## License

MIT. See [LICENSE](LICENSE).
