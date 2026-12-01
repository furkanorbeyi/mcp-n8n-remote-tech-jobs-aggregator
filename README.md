# All-in-One Remote Tech Jobs Aggregator (4 Sources) — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://remotive.com/api/remote-jobs` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.003` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/remote-tech-jobs-aggregator
- **Apify Actor ID:** `furkan_orbeyi/remote-tech-jobs-aggregator`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-remote-tech-jobs-aggregator": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/remote-tech-jobs-aggregator"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "Sample extracted item",
  "link": "https://remotive.com/api/remote-jobs",
  "_extractedAt": "2026-12-01T12:51:16.289Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~remote-tech-jobs-aggregator/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
