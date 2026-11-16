# SYNCDATE MCP

Hosted MCP server for [SYNCDATE](https://syncdate.app), a two-way calendar sync for Google Calendar, Outlook and Microsoft 365, iCloud, Fastmail, Nextcloud and other CalDAV calendars.

This repository holds public listing material only: install steps, the registry manifest and notes. The server runs at `https://syncdate.app/api/mcp`. You do not host it yourself. The source code is not public.

## Connect

| Item | Value |
|---|---|
| Server URL | `https://syncdate.app/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.0 with PKCE (S256) in the browser. Dynamic client registration. No API key. |
| OAuth discovery | `https://syncdate.app/.well-known/oauth-authorization-server` |
| Setup steps per client | https://syncdate.app/mcp |

Minimal client configuration:

```json
{
  "mcpServers": {
    "syncdate": {
      "transport": "http",
      "url": "https://syncdate.app/api/mcp"
    }
  }
}
```

Cline needs `"type": "streamableHttp"`. See [llms-install.md](llms-install.md).

## What you get

- **Platform MCP**, every plan, 47 tools: syncs, connected accounts, activity, preferences, support requests, Team administration and assistant connections.
- **Calendar Hub MCP**, Plus, Pro and Team, 7 tools: `list_calendars`, `list_events`, `get_event`, `find_free_time`, `create_event`, `update_event`, `delete_event`.
- A Free account gets Platform MCP only, even if the client asks for calendar permissions.

The full list of 54 tools, with scope, plan and the `readOnlyHint` and `destructiveHint` of each tool, is in [TOOLS.md](TOOLS.md). It was generated from the server's tool registry on 2026-11-16. The live catalog is at https://syncdate.app/mcp#tools.

## Security and privacy

- Scopes: `calendar:read`, `calendar:write`, `sync:read`, `sync:manage`, `account:manage`.
- Each connection is revocable from the SYNCDATE dashboard. Each connection has a daily request limit.
- Team admins never see members' events.
- A direct event read returns the authorized event. Privacy settings for sync-created copies do not mask it.
- Billing changes and final account deletion finish in the browser.

Privacy policy: https://syncdate.app/privacy
Terms: https://syncdate.app/terms
Support: support@syncdate.app

## Registry

Official MCP Registry name: `app.syncdate/mcp`. The manifest is [server.json](server.json).

## Files

| File | Use |
|---|---|
| [TOOLS.md](TOOLS.md) | All 54 tools with scope, plan and annotations |
| [llms-install.md](llms-install.md) | Install steps for Cline and other agents |
| [server.json](server.json) | Official MCP Registry manifest |
| [glama.json](glama.json) | Maintainer claim for the Glama directory |
| [assets/](assets) | Logo, 400x400 and 1024x1024 PNG |

## License

The files in this repository use the [MIT license](LICENSE). The license does not cover the hosted service. The [Terms](https://syncdate.app/terms) govern the service.

Publisher: Duma Digital Solutions.
