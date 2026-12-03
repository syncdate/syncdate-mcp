# SYNCDATE MCP tools

64 tools. Server URL: `https://syncdate.app/api/mcp`. The live catalog is at https://syncdate.app/mcp#tools.

This file is generated from the server's tool catalog on 2026-12-03. Do not edit it by hand.

Each tool declares `title`, `readOnlyHint`, `destructiveHint` and `openWorldHint`. Some tools are available only when your SYNCDATE account includes them; a tool that is not available says so when called.

## Accounts

| Tool | What it does | Permission | Behavior |
|---|---|---|---|
| `connect_account` | Start a Google or Outlook connection | `account:manage` | Changes data |
| `connect_account_status` | Check whether a connection finished | `account:manage` | Read-only |
| `connect_caldav_account` | Get a link to connect iCloud, Fastmail or Nextcloud in your browser | `account:manage` | Read-only |
| `connect_ical_feed` | Add a read-only .ics feed as a source; a feed with a login opens in your browser | `account:manage` | Changes data |
| `disconnect_account` | Disconnect an account after resolving dependent syncs; excludes your sign-in account | `account:manage` | Changes data, and can remove things |
| `get_billing_link` | Get a link to manage, cancel or resume your subscription | `account:manage` | Read-only |
| `get_email_preferences` | Read optional email preferences | `account:manage` | Read-only |
| `get_plan_usage` | Read plan limits and current usage | `account:manage` | Read-only |
| `list_account_activity` | Read what was done in your own account | `account:manage` | Read-only |
| `list_mcp_connections` | List connected AI assistants | `account:manage` | Read-only |
| `reauth_account` | Re-authorize an account that needs attention | `account:manage` | Changes data |
| `rename_account` | Rename a connected account | `account:manage` | Changes data |
| `request_account_deletion` | Email a link to review account deletion choices | `account:manage` | Changes data, and can remove things |
| `revoke_mcp_connection` | Revoke a connected AI assistant | `account:manage` | Changes data, and can remove things |
| `set_email_preferences` | Update optional email preferences | `account:manage` | Changes data |

## Calendars

| Tool | What it does | Permission | Behavior |
|---|---|---|---|
| `end_booking_link` | End a booking link | `calendar:write` | Changes data, and can remove things |
| `find_free_time` | Free time across every calendar in one call | `calendar:read` | Read-only |
| `get_booking_availability` | Find available times on a booking link | `calendar:read` | Read-only |
| `get_booking_status` | Check a booking attempt | `calendar:read` | Read-only |
| `get_event` | One event by ID | `calendar:read` | Read-only |
| `list_accounts` | Connected accounts and their providers | `calendar:read` | Read-only |
| `list_available_calendars` | Calendars available for syncs, with partner information and plan limits | `calendar:read` | Read-only |
| `list_booking_links` | List your booking links and allowance | `calendar:read` | Read-only |
| `list_calendars` | Every calendar across every connected account | `calendar:read` | Read-only |
| `list_events` | Events from a calendar in a time range | `calendar:read` | Read-only |
| `publish_booking_link` | Publish a booking link | `calendar:write` | Changes data |
| `scan_mirrored_events` | Find events that appear on multiple calendars | `sync:read` | Read-only |
| `set_calendar_visibility` | Show or hide calendars in the calendar view | `account:manage` | Changes data |
| `update_booking_link` | Change a booking link's settings | `calendar:write` | Changes data, and can remove things |

## Events

| Tool | What it does | Permission | Behavior |
|---|---|---|---|
| `book_scheduling_link` | Book a time and receive a calendar invitation | `calendar:write` | Changes data |
| `create_event` | Create an event on a writable calendar | `calendar:write` | Changes data |
| `delete_event` | Delete an event by ID | `calendar:write` | Changes data, and can remove things |
| `update_event` | Change an event's time, title or description | `calendar:write` | Changes data, and can remove things |

## Syncs

| Tool | What it does | Permission | Behavior |
|---|---|---|---|
| `create_sync` | Build a new sync between calendars, including a Linked sync | `sync:manage` | Changes data, and can remove things |
| `delete_sync` | Remove a sync, optionally cleaning up what it created | `sync:manage` | Changes data, and can remove things |
| `finish_sync_delete` | Finish a held deletion while keeping remaining copies | `sync:manage` | Changes data, and can remove things |
| `get_event_history` | What happened to an event: changes, copies, removals | `sync:read` | Read-only |
| `get_sync` | Core sync detail and recent run summaries | `sync:read` | Read-only |
| `get_sync_health` | Whether a sync is healthy, and why not | `sync:read` | Read-only |
| `get_sync_run` | Counts and error codes from one run | `sync:read` | Read-only |
| `list_activity` | Read recent sync and calendar activity | `sync:read` | Read-only |
| `list_sync_runs` | Recent runs for a sync | `sync:read` | Read-only |
| `list_syncs` | List sync processes with status | `sync:read` | Read-only |
| `pause_sync` | Stop a sync without deleting it | `sync:manage` | Changes data |
| `preview_sync_edit` | Preview the impact of proposed sync changes | `sync:read` | Read-only |
| `put_back_copy` | Put back one copy that was removed from a calendar | `sync:manage` | Changes data |
| `resume_sync` | Start a paused sync again | `sync:manage` | Changes data |
| `trigger_sync` | Request a sync run, subject to backoff and rate limits | `sync:manage` | Changes data, and can remove things |
| `update_sync` | Change direction, calendars or settings | `sync:manage` | Changes data, and can remove things |

## Support

| Tool | What it does | Permission | Behavior |
|---|---|---|---|
| `file_support_case` | Create a support request | `account:manage` | Changes data |
| `get_support_case` | Read a support request and its messages | `account:manage` | Read-only |
| `list_support_cases` | List support requests and unread count | `account:manage` | Read-only |
| `mark_support_case_read` | Mark a support request as read | `account:manage` | Changes data |
| `reply_to_support_case` | Reply to a support request | `account:manage` | Changes data |

## Teams

| Tool | What it does | Permission | Behavior |
|---|---|---|---|
| `get_team` | Read Team settings, members and billing summary | `account:manage` | Read-only |
| `get_team_sync_policy` | Read the Team sync policy | `account:manage` | Read-only |
| `invite_team_member` | Invite someone to a Team | `account:manage` | Changes data |
| `preview_team_sync_policy` | Preview a proposed Team sync policy | `account:manage` | Read-only |
| `publish_team_sync_policy` | Publish a Team sync policy | `account:manage` | Changes data, and can remove things |
| `remove_team_auto_join_domain` | Remove a verified Team email domain | `account:manage` | Changes data, and can remove things |
| `request_team_auto_join_domain` | Request verification of a Team email domain | `account:manage` | Changes data |
| `update_team` | Rename a Team | `account:manage` | Changes data |
| `update_team_invite` | Update or revoke a Team invitation | `account:manage` | Changes data, and can remove things |
| `update_team_member` | Change a Team member's role or access | `account:manage` | Changes data, and can remove things |
