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

64 tools in six groups:

- **Accounts:** connect Google, Outlook, iCloud, Fastmail, Nextcloud and iCal feeds, re-connect, rename, disconnect. iCloud and other CalDAV logins happen on a SYNCDATE page in your browser, never in chat.
- **Calendars and events:** list calendars and events, find free time, create, move and delete events, and manage booking links.
- **Syncs:** create, change, pause, resume, run and delete syncs; check health, runs and event history; explain why an event was or was not copied.
- **Support:** open and answer support requests.
- **Teams:** team settings, members, invites and sync policies for team admins.

Some tools are available only when your SYNCDATE account includes them. A tool that is not available says so when it is called.

The full list, with the permission and behavior of each tool, is in [TOOLS.md](TOOLS.md). It was generated from the server's tool catalog on 2026-12-03. The live catalog is at https://syncdate.app/mcp#tools.

Agent skills for Claude Code, Codex, Cursor and Gemini CLI are in [syncdate/syncdate-plugins](https://github.com/syncdate/syncdate-plugins).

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
| [TOOLS.md](TOOLS.md) | All 64 tools with permission and behavior |
| [llms-install.md](llms-install.md) | Install steps for Cline and other agents |
| [server.json](server.json) | Official MCP Registry manifest |
| [glama.json](glama.json) | Maintainer claim for the Glama directory |
| [assets/](assets) | Logo, 400x400 and 1024x1024 PNG |

## License

The files in this repository use the [MIT license](LICENSE). The license does not cover the hosted service. The [Terms](https://syncdate.app/terms) govern the service.

Publisher: Duma Digital Solutions.
