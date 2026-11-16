# SYNCDATE MCP tools

54 tools. 47 are Platform MCP tools on every plan. 7 are Calendar Hub tools on Plus, Pro and Team.

Server URL: `https://syncdate.app/api/mcp`. The live catalog is at https://syncdate.app/mcp#tools.

This file is generated from the server's tool registry. Do not edit it by hand.

## Annotations

- `readOnlyHint: true`: the tool reads data and changes nothing.
- `destructiveHint: true`: the tool can change or remove existing data. `false` means the tool only adds data or makes a reversible change.
- 24 tools are read-only. 11 tools carry `destructiveHint: true`.
- Every tool has a title, `readOnlyHint` and (for write tools) `destructiveHint`.

## Plan tiers

- **Every plan**: Platform MCP. Free, Plus, Pro and Team.
- **Plus, Pro, Team**: Calendar Hub MCP. These tools need the `calendar:read` or `calendar:write` scope. A Free account gets Platform MCP only, even if the client asks for calendar scopes.
- Team administration tools also need team admin access.

## Tools

| Tool | Title | Purpose | Scope | Plan | readOnlyHint | destructiveHint |
|---|---|---|---|---|---|---|
| `find_free_time` | Find free time | Find free (unbooked) time slots within a window across one or more calendars. | `calendar:read` | Plus, Pro, Team | true | n/a |
| `get_event` | Get event | Get a single calendar event by account, provider calendar id, and provider event id. | `calendar:read` | Plus, Pro, Team | true | n/a |
| `list_accounts` | List connected accounts | List all active calendar accounts connected to this SYNCDATE user. | `calendar:read` | Every plan | true | n/a |
| `list_available_calendars` | List available calendars | List all calendars across all connected accounts, including sync partner info and entitlement caps. | `calendar:read` | Every plan | true | n/a |
| `list_calendars` | List calendars | List all calendars across all connected accounts for this SYNCDATE user. | `calendar:read` | Plus, Pro, Team | true | n/a |
| `list_events` | List events | List events from a single calendar in a time range. | `calendar:read` | Plus, Pro, Team | true | n/a |
| `create_event` | Create event | Create a new calendar event. | `calendar:write` | Plus, Pro, Team | false | false |
| `delete_event` | Delete event | Permanently delete an event from a calendar. | `calendar:write` | Plus, Pro, Team | false | true |
| `update_event` | Update event | Update an existing event in place. | `calendar:write` | Plus, Pro, Team | false | true |
| `get_sync` | Get sync details | Get details of a single sync including last 5 run summaries and any recent error. | `sync:read` | Every plan | true | n/a |
| `get_sync_health` | Get sync health | Get a consolidated health snapshot for a sync process | `sync:read` | Every plan | true | n/a |
| `get_sync_run` | Get sync run | Get details of a single sync run including per-event-type counts (created, updated, deleted, skipped, reconciled) and error codes. | `sync:read` | Every plan | true | n/a |
| `list_activity` | List activity | Read your home activity feed. | `sync:read` | Every plan | true | false |
| `list_sync_runs` | List sync runs | List recent sync run summaries for a sync process. | `sync:read` | Every plan | true | n/a |
| `list_syncs` | List syncs | List all sync processes owned by this SYNCDATE user with their current status and participating calendars. | `sync:read` | Every plan | true | n/a |
| `preview_sync_edit` | Preview sync edit | Preview the impact of proposed sync settings before applying an edit. | `sync:read` | Every plan | true | false |
| `scan_mirrored_events` | Scan mirrored events | Check calendars for events that appear to mirror each other. | `sync:read` | Every plan | true | false |
| `create_sync` | Create sync | Create a new sync process spanning two or more calendars. | `sync:manage` | Every plan | false | false |
| `delete_sync` | Delete sync | Delete a sync process. | `sync:manage` | Every plan | false | true |
| `finish_sync_delete` | Finish sync deletion and keep copies | Finish a held sync deletion while keeping the remaining event copies. | `sync:manage` | Every plan | false | true |
| `pause_sync` | Pause sync | Pause a sync. | `sync:manage` | Every plan | false | false |
| `resume_sync` | Resume sync | Resume a previously paused sync. | `sync:manage` | Every plan | false | false |
| `trigger_sync` | Trigger sync run | Manually trigger a sync run. | `sync:manage` | Every plan | false | false |
| `update_sync` | Update sync | Update an existing sync in place | `sync:manage` | Every plan | false | true |
| `connect_account` | Connect Google or Outlook account | Start an OAuth connect flow for a new Google or Outlook account. | `account:manage` | Every plan | false | false |
| `connect_account_status` | Check connect status | Poll the status of an OAuth connect flow started by connect_account or reauth_account. | `account:manage` | Every plan | true | n/a |
| `connect_caldav_account` | Connect CalDAV account | Connect a CalDAV calendar account (iCloud, Fastmail, or Nextcloud) using username and password. | `account:manage` | Every plan | false | false |
| `connect_ical_feed` | Connect iCal feed | Connect a read-only iCal feed (.ics URL). | `account:manage` | Every plan | false | false |
| `disconnect_account` | Disconnect account | Permanently disconnect a calendar account. | `account:manage` | Every plan | false | true |
| `file_support_case` | File a support request | Create a support request for your SYNCDATE account. | `account:manage` | Every plan | false | false |
| `get_billing_link` | Get billing link | Get a same-origin link to the billing page or plan selection. | `account:manage` | Every plan | true | false |
| `get_email_preferences` | Get email preferences | Read your optional email preferences. | `account:manage` | Every plan | true | false |
| `get_plan_usage` | Get plan and usage | Read your plan limits and current usage. | `account:manage` | Every plan | true | false |
| `get_support_case` | Read a support request | Read one of your support requests and its messages. | `account:manage` | Every plan | true | n/a |
| `get_team` | Get team | Read the owner-only Team settings page, including members, invitations, billing summary and onboarding link. | `account:manage` | Every plan | true | false |
| `get_team_sync_policy` | Get team sync policy | Read the Team sync policy and its application status. | `account:manage` | Every plan | true | false |
| `invite_team_member` | Invite team members | Invite 1–20 email addresses to the Team per call. | `account:manage` | Every plan | false | false |
| `list_mcp_connections` | List MCP connections | List your active connected agents. | `account:manage` | Every plan | true | false |
| `list_support_cases` | List support requests | List your support requests and unread count. | `account:manage` | Every plan | true | n/a |
| `mark_support_case_read` | Mark support request read | Mark one of your support requests as read. | `account:manage` | Every plan | false | false |
| `preview_team_sync_policy` | Preview team sync policy | Preview the impact of a Team sync policy at its expected revision. | `account:manage` | Every plan | true | false |
| `publish_team_sync_policy` | Publish team sync policy | Publish a Team sync policy at its expected revision. | `account:manage` | Every plan | false | false |
| `reauth_account` | Re-authorize account | Re-authorize a stale account. | `account:manage` | Every plan | false | false |
| `remove_team_auto_join_domain` | Remove Team auto-join domain | Remove a verified auto-join domain from a Team. | `account:manage` | Every plan | false | true |
| `rename_account` | Rename account | Set or clear the nickname for a connected calendar account. | `account:manage` | Every plan | false | false |
| `reply_to_support_case` | Reply to a support request | Reply to one of your support requests using the version you last read. | `account:manage` | Every plan | false | false |
| `request_account_deletion` | Request account deletion | Emails the account owner a link that opens the account deletion dialog with your choices preselected. | `account:manage` | Every plan | false | true |
| `request_team_auto_join_domain` | Request Team auto-join domain | Request adding an auto-join domain by providing a work email address at that domain. | `account:manage` | Every plan | false | false |
| `revoke_mcp_connection` | Revoke MCP connection | Revoke one of your connected agents. | `account:manage` | Every plan | false | true |
| `set_calendar_visibility` | Set calendar visibility | Show or hide calendars in the calendar view. | `account:manage` | Every plan | false | false |
| `set_email_preferences` | Set email preferences | Update one or more optional email preferences. | `account:manage` | Every plan | false | false |
| `update_team` | Update team | Rename a Team. | `account:manage` | Every plan | false | false |
| `update_team_invite` | Update team invitation | Resend, revoke, or get the live acceptance link for a Team invitation. | `account:manage` | Every plan | false | true |
| `update_team_member` | Update team member | Make an active Team member an admin or remove a member from the Team. | `account:manage` | Every plan | false | true |

`n/a` means the tool is read-only, so the destructive hint does not apply.
