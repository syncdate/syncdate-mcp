# Install SYNCDATE MCP in Cline

SYNCDATE MCP is a hosted server. Nothing to download, build or run.

1. Open Cline, then the MCP Servers panel, then Remote Servers.
2. Add this server:

```json
{
  "mcpServers": {
    "syncdate": {
      "url": "https://syncdate.app/api/mcp",
      "type": "streamableHttp"
    }
  }
}
```

3. Cline opens a browser window. Sign in to SYNCDATE and approve the permissions.
4. Ask Cline to list your SYNCDATE syncs. A Free account gets platform tools only. Calendar event tools need Plus, Pro or Team.

No API key. Setup steps for other clients: https://syncdate.app/mcp
