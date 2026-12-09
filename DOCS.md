# rsg-adminmenu 3.1.3 - Technical Documentation

## Summary
rsg-adminmenu is the staff panel for RSG servers: player management, punishments, finances, reports, whitelist, logs, statistics, world tools and server settings in one React NUI. It is used by staff ranks defined in rsg-core's permission list, from helper up to Owner. The main design point is that the UI only shows what a rank may do; every action is re-checked on the server, with a rank hierarchy so staff cannot act on equal or higher ranks.

| | |
|---|---|
| Version | 3.1.3 |
| Dependencies | `rsg-core`, `rsg-inventory`, `oxmysql` |
| Optional | `rsg-weather` (time/weather/wind go through its exports when started), `rsg-log` (failed `/adminmenu` attempts), a Discord bot token and webhooks |
| Database tables | `admin_roles`, `admin_logs`, `admin_player_history`, `admin_chat_messages`, `admin_reports`, `admin_report_messages`, `admin_report_nearby_players`, `admin_whitelist`, `player_playtime`, `admin_activity_log`, `adminmenu_teleports`, `adminmenu_blips`, `adminmenu_settings`, `adminmenu_custom_items` |
| Exports | None |
| Commands | `/adminmenu`, `/report` |
| Interface | React + Vite NUI (`web/dist`), opened with `/adminmenu` or Page Up |

## Contents
1. [Installation](#1-installation)
2. [Architecture](#2-architecture)
3. [How it works](#3-how-it-works)
4. [Configuration](#4-configuration)
5. [Items and commands](#5-items-and-commands)
6. [Exports](#6-exports)
7. [Events and callbacks](#7-events-and-callbacks)
8. [Data and database](#8-data-and-database)
9. [Security](#9-security)
10. [Integration examples](#10-integration-examples)
11. [Localisation](#11-localisation)
12. [Server owner how-tos](#12-server-owner-how-tos)
13. [Troubleshooting](#13-troubleshooting)
14. [Known limitations](#14-known-limitations)

## 1. Installation
1. Start order: `oxmysql`, `rsg-core`, `rsg-inventory`, then `rsg-adminmenu`.
2. No items or images need adding to rsg-core or rsg-inventory.
3. Database, automatic (default): with `Config.AutoDatabase = true` every table is created on start by `server/server_database.lua`. Columns added in later versions are added if missing, and tables created by older versions are converted to the same collation as rsg-core's `players` table (see section 8). Nothing is ever dropped.
4. Database, manual: set `Config.AutoDatabase = false` and import `install.sql` once. It is safe to run more than once (`CREATE TABLE IF NOT EXISTS`). The txAdmin recipe's `rsgcore.sql` contains the same tables.
5. Give yourself the Owner role: `add_principal identifier.license:YOUR_LICENSE group.god` in `server.cfg`, then manage other staff from the Admins page.
6. Optional: put a Discord bot token and webhook URLs in `server/sv_config.lua`.

## 2. Architecture
| File | Side | Purpose |
|---|---|---|
| `fxmanifest.lua` | shared | Loads `@rsg-core/shared/locale.lua`, config, client/server files and the NUI |
| `shared/config.lua` | shared | Client-safe options (downloaded by every player) |
| `server/sv_config.lua` | server | Server-only secrets: Discord bot token and webhook URLs |
| `server/server_database.lua` | server | Creates/upgrades every table and aligns collations when `Config.AutoDatabase` is on; exposes `OnDatabaseReady` |
| `server/server.lua` | server | `permissions` table, shared helpers, player actions, item catalog, self tools, `/adminmenu`, `/report` |
| `server/server_admins.lua` | server | Role labels/levels, rank hierarchy (`CanActOn`, `ChangeAdminRole`), Admins page |
| `server/server_history.lua` | server | Punishment history (`admin_player_history`), `GetPlayerRole`, `CanManageHistory` |
| `server/server_logs.lua` | server | `LogAdminAction`, Discord embeds, Logs page |
| `server/server_finances.lua` | server | Give/remove money, finance data |
| `server/server_reports.lua` | server | Report tickets, replies, staff status changes, report webhooks |
| `server/server_whitelist.lua` | server | Whitelist CRUD and optional enforcement |
| `server/server_stats.lua` | server | Playtime tracking, activity sampling, dashboard and statistics data |
| `server/server_world.lua` | server | Teleport locations, staff blips, spawner, clear area |
| `server/server_devtools.lua` | server | Close server, kick all, refresh, announcements, time/weather/wind/timescale, resource list |
| `server/server_masteradmin.lua` | server | Webhook settings, replay of custom items stored by older versions |
| `server/server_adminchat.lua` | server | Staff chat |
| `server/versionchecker.lua` | server | Version check against the Rexshack-RedM repo |
| `client/nui.lua` | client | NUI open/close, focus, notebook scenario, locale hand-off |
| `client/client.lua` | client | Open panel, player list/info, player action relays, self tools, spectate, Page Up keymap |
| `client/client_playeractions.lua` | client | Remaining action relays and the target-side effects (kill, ragdoll, drunk, ...) |
| `client/client_troll.lua` | client | Wild animal attack and set on fire (run on the target's client) |
| `client/client_world.lua` | client | Coords, teleports, blips, spawner, clear area |
| `client/client_devtools.lua` | client | Server settings relays and applying world settings |
| `client/client_doorid.lua` | client | Door ID overlay (`DoorIds` global) |
| `client/client_reports.lua`, `client_admins.lua`, `client_whitelist.lua`, `client_finances.lua` | client | NUI callback relays |
| `web/` | NUI | React + Vite source; `web/dist` is the built UI that ships |

## 3. How it works
- **Opening**: `/adminmenu` (or Page Up) runs on the server, checks `HasAdminPermission(src, 'adminmenu')`, then sends role flags to the client, which opens the NUI. Non-staff get a "Not Allowed" notification (and an `rsg-log` entry).
- **Roles**: role levels come from `RSGCore.Config.Server.Permissions`; the first entry is the highest, non-staff are level 0. Roles granted in the panel are saved in `admin_roles` and re-applied as ACE on connect.
- **Startup**: `server_database.lua` builds the tables, then releases everything queued with `OnDatabaseReady`, so no other file queries before the tables exist.
- **Playtime**: every 60 seconds one batched upsert adds a minute to `player_playtime` for every online character and sets `last_seen`.
- **Activity samples**: every 15 minutes the online count and total money are written to `admin_activity_log`; the dashboard reads the latest sample instead of rescanning every player.
- **World settings**: time, weather, wind and timescale set in the panel are held in memory and sent to clients. Frozen settings are re-applied every 5 seconds. When `rsg-weather` is started, time/weather/wind go through its exports instead (timescale is still applied by the admin menu).
- **Reports**: players use `/report`; staff claim, release, resolve, delete and reply. Report events can post to Discord webhooks.

## 4. Configuration
`shared/config.lua` (downloaded by every client):

| Option | Default | Description |
|---|---|---|
| `Config.AutoDatabase` | `true` | Create/upgrade the database tables on start; set false to import `install.sql` manually |
| `Config.EnablePlayerBlips` | `true` | Enables the "player blips" self tool for staff; `false` hides it and the server refuses it |
| `Config.Whitelist.Enforce` | `false` | `true` drops characters without an active Whitelist entry when they load in (staff are exempt) |
| `Config.Reports.Discord.EnableRoleMention` | `true` | Mention Discord roles in report webhooks |
| `Config.Reports.Discord.RolesToMention` | `{ "YOUR_DISCORD_ROLE_ID_HERE" }` | Placeholder: replace with your Discord role IDs |
| `Config.Reports.WebhookColors` | table | Embed colours for `bug`, `player`, `question`, `open`, `claimed`, `resolved`, `closed` |
| `Config.Reports.NearbyDistance` | `50.0` | Distance used to record players near the reporter |
| `Config.Reports.Cooldown` | `60` | Seconds before the same license can create another report |
| `Config.DoorHashes` | table | Door hash list for the Door ID overlay (from femga/rdr3_discoveries) |

`server/sv_config.lua` (server only, never sent to clients):

| Option | Default | Description |
|---|---|---|
| `Config.DiscordBot.Token` | `""` | Bot token used to look up staff Discord names/avatars and the bot logo; blank falls back to character names |
| `Config.Webhooks.AdminLogs` | `""` | Any admin action |
| `Config.Webhooks.PlayerManagement` | `""` | Player-targeted actions, including finances |
| `Config.Webhooks.WorldSettings` | `""` | Server actions and time/weather/wind/timescale/resource changes |
| `Config.Reports.Webhooks.Main` | `""` | Report webhook |
| `Config.Reports.Webhooks.Bug` / `Player` / `Question` | `""` | Per-type report webhooks; empty uses `Main` |

Webhook URLs can also be changed in game under Master Actions (saved to `adminmenu_settings` and written back into `server/sv_config.lua`).

Action permissions are the `permissions` table at the top of `server/server.lua`: action name to ACE group (`'helper'`, `'mod'`, `'admin'`, `'headadmin'`) or a list of groups. The `god` ACE always passes.

## 5. Items and commands
Items: none. Cash and bloodmoney cannot be given as items from the panel; use Finances.

| Command | Who | Description |
|---|---|---|
| `/adminmenu` | Anyone may type it; only staff with the `adminmenu` permission get the panel | Opens the admin panel |
| `/report` | Everyone | Opens the report form |

Key: Page Up (raw key `0x21`, registered with `RegisterRawKeymap` in `client/client.lua`) opens the panel, or stops spectating when active. It is not rebindable in the game's key settings.

## 6. Exports
None. This resource registers no `exports(...)`.

These globals are shared between its own server files only (not callable from other resources):

| Function | Returns | Purpose |
|---|---|---|
| `HasAdminPermission(src, action)` | boolean | Checks `permissions[action]` or the `god` ACE |
| `CanActOn(src, target)` | boolean | `true` for yourself, anyone of a lower rank, or anything for the Owner |
| `ChangeAdminRole(src, citizenid, targetSrc?, role?, name?)` | ok, message | Grants (`role`) or removes (`nil`) a staff role with hierarchy checks |
| `LogAdminAction(category, severity, src?, action, details?, targetName?, targetSrc?)` | none | Writes `admin_logs` and posts the category's webhook |
| `LogPlayerHistory(citizenid, action, reason, adminName, durationSeconds?, severity?)` | none | Writes `admin_player_history` |
| `GetPlayerRole(src)` | string | Highest configured ACE group the player holds, or `'user'` |
| `LabelForRole(role)` | string | Localised role name |
| `NotifyPlayer(src, title, description, type, duration?)` | none | rsg-core notification |
| `SanitizeText(value, maxLength)` | string or nil | Trim and cap free text, `nil` when empty |
| `OnDatabaseReady(fn)` | none | Runs `fn` once the tables exist |

Log categories: `admin_action`, `player_action`, `economy`, `security`, `server_event`, `system`. Severities: `low`, `medium`, `high`.

## 7. Events and callbacks
### Client events other resources may listen to
| Event | Payload |
|---|---|
| `rsg-adminmenu:client:newreportnotification` | `{ id, reporter_name, report_type }` (`report_type = 'response'` for a reply) |
| `rsg-adminmenu:client:reportreplynotification` | `{ reportId, adminName }` |
| `rsg-adminmenu:client:applyworldsettings` | world settings table (see section 8) |

### Internal client events (sent by this resource's server; other resources should not trigger them)
`openadminmenu`, `forceclose`, `spectateplayer`, `adminchatmessage`, `killplayer`, `ragdollplayer`, `lightningplayer`, `drainstaminaplayer`, `drunkplayer`, `clearweapons`, `jumpscareplayer`, `horsebuckplayer`, `hauntedplayer`, `everyoneattackplayer`, `openreportmenu`, `wildattack`, `playerfire`, `syncblips`, `spawnentity`, `cleararea` (all prefixed `rsg-adminmenu:client:`).

### Server net events (internal: fired by the NUI, all permission-checked)
`playerrevive`, `healplayer`, `openinventory`, `kickplayer`, `banplayer`, `gotoplayer`, `bringplayer`, `freezeplayer`, `spectateplayer`, `giveitem`, `killplayer`, `ragdollplayer`, `lightningplayer`, `toheavenplayer`, `drainstaminaplayer`, `drunkplayer`, `jumpscareplayer`, `horsebuckplayer`, `hauntedplayer`, `everyoneattackplayer`, `wildattack`, `playerfire`, `handcuffplayer`, `warnplayer`, `setpermission`, `setjob`, `setcharfield`, `adjustxp`, `clearweapons`, `clearitems`, `financeadd`, `financeremove`, `createreport`, `claimreport`, `releasereport`, `resolvereport`, `deletereport`, `replyreport` (all prefixed `rsg-adminmenu:server:`). An unauthorised sender is banned.

### Callbacks (rsg-core `CreateCallback`, internal, all permission-checked)
All prefixed `rsg-adminmenu:server:`: `getplayers`, `getplayerinfo`, `getallplayersmanaged`, `unbanplayer`, `getbotlogo`, `getallitems`, `removeplayeritem`, `selftool`, `selfrevive`, `getadmins`, `getroleconfig`, `addadmin`, `changeadminrole`, `removeadmin`, `getlogs`, `sendlogtodiscord`, `getplayerhistory`, `deletehistoryentry`, `getPlayerData`, `getdashboardstats`, `getstatistics`, `getwhitelist`, `addwhitelist`, `setwhiteliststatus`, `removewhitelist`, `getmyreports`, `getallreports`, `getreportdetails`, `getteleportlocations`, `addteleportlocation`, `deleteteleportlocation`, `getblips`, `addblip`, `updateblip`, `deleteblip`, `spawnentity`, `cleararea`, `getserverstate`, `togglecloseserver`, `kickallplayers`, `refreshresources`, `sendannouncement`, `getworldsettings`, `settimesettings`, `setweathersettings`, `settimescale`, `setwindsettings`, `getresources`, `getwebhooksettings`, `savewebhooksettings`, `createadminchatmessage`, `getadminchatmessages`. An unauthorised caller gets empty data.

## 8. Data and database
**`permissions` (server/server.lua)**: action name to ACE group (string) or list of groups. `'god'` ACE always passes.

**World settings** (sent in `rsg-adminmenu:client:applyworldsettings`): only sections an admin has set are present.
```lua
{
    time = { day = 'Monday' | nil, hour, minute, second, transition, freeze },
    weather = { type = 'SUNNY', transition, freeze, snow },
    timescale = 1.0,
    wind = { direction = 0-360, speed = 0-100, freeze },
}
```

**XP** is stored in `PlayerData.metadata.xp`.

| Data | Where |
|---|---|
| Staff roles | `admin_roles`, re-applied as ACE on connect |
| Bans | rsg-core's `bans` table (`expire = 2524608000` means permanent) |
| Kick/ban/warn history | `admin_player_history` |
| Admin action log | `admin_logs` |
| Reports, replies, nearby players | `admin_reports`, `admin_report_messages`, `admin_report_nearby_players` |
| Whitelist | `admin_whitelist` |
| Playtime / activity samples | `player_playtime` (every minute: `citizenid`, `minutes`, `last_seen`), `admin_activity_log` (every 15 minutes) |
| Teleports / blips | `adminmenu_teleports`, `adminmenu_blips` |
| Webhook overrides | `adminmenu_settings` (and written into `server/sv_config.lua`) |
| Custom items from older versions | `adminmenu_custom_items`, re-registered with rsg-core on start |
| Staff chat | `admin_chat_messages` |
| Closed-server flag, world settings, freeze state | memory only (reset on restart) |

The full schema is in `install.sql` and is identical to `server/server_database.lua`. Columns added after the first release (`admin_reports.severity`, `admin_reports.reporter_steam`, `admin_player_history.severity`, `admin_chat_messages.sender_discord_name`, `admin_chat_messages.sender_discord_avatar_url`, `admin_activity_log.total_money`) are added automatically if missing.

**Collation**: every table is created with `CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci`, the same as rsg-core's `players` table, because `player_playtime` is joined to `players` on `citizenid`. On start (automatic mode) the resource reads the collation of `players.citizenid` and converts any of its own tables whose text columns use a different collation (`ALTER TABLE ... CONVERT TO CHARACTER SET utf8mb4 COLLATE ...`), printing a yellow line for each. This fixes databases where older versions created the tables with the server default (often `utf8mb4_unicode_ci`). A failed conversion only prints a warning; the resource still starts.

## 9. Security
What the script checks on the server:
- Every net event and callback checks `HasAdminPermission`. An unauthorised **net event** bans the sender; an unauthorised **callback** just returns empty data.
- Targets must be online; punitive actions also require `CanActOn` (no acting on equal/higher staff, except the Owner).
- Role changes can't grant a role at or above your own, or change someone at or above your rank (yourself included). A demoted admin's panel is force-closed.
- All client input is validated: item exists and amount 1-1000, money type and positive amount, job/grade via rsg-core `SetJob`, text length caps, numeric ids, coord ranges, weather names, time/wind/timescale ranges, webhook URLs (Discord only).
- Cash and bloodmoney items can't be given as items (use Finances so rsg-core's money stays in sync); `CanAddItem` is checked before `AddItem`, and `RemoveMoney`'s result is checked.
- Reports: server-side cooldown per license, type/severity allow-lists, length caps, exact-host image allow-list, 3 s reply cooldown, no replies to closed reports, reporter notifications only go to the same license.
- Webhook URLs and the bot token are never sent to clients; webhook changes are logged with masked URLs.
- SQL uses `?` parameters; the collation migration only formats table names from its own fixed list and a collation name that matches `^utf8mb4_[%w_]+$`.

What other resources must check themselves: anything they trigger on behalf of a player. This resource exposes no exports that skip its checks.

## 10. Integration examples
Show a toast to staff when your own resource raises an alert, using the same notification the panel uses:
```lua
-- server, in another resource
local RSGCore = exports['rsg-core']:GetCoreObject()
for _, id in ipairs(RSGCore.Functions.GetPlayers()) do
    if RSGCore.Functions.HasPermission(id, 'helper') or IsPlayerAceAllowed(id, 'god') then
        TriggerClientEvent('RSGCore:Client:Notify', id, { title = 'Alert', description = 'Something happened', type = 'warning' })
    end
end
```

React to new reports in another client script:
```lua
-- client, in another resource
RegisterNetEvent('rsg-adminmenu:client:newreportnotification', function(report)
    print(('report #%s from %s (%s)'):format(report.id, report.reporter_name, report.report_type))
end)
```

Make a ban action require Head Admin instead of Admin (`server/server.lua`):
```lua
['ban'] = 'headadmin',
```

## 11. Localisation
Language files in `locales/`: `de`, `el`, `en`, `es`, `fr`, `ja`, `nl`, `pl`, `pt-br`, `ro`, `ru`, `zh-cn`, `zh-tw`. Set the language with `setr rsg:locale "en"` (falls back to `ox:locale`, then `en`). The NUI receives its strings from the client on open.

## 12. Server owner how-tos
- **Add the first owner**: `add_principal identifier.license:YOUR_LICENSE group.god` in `server.cfg`, restart, then manage everyone else from the Admins page.
- **Enable Discord names/avatars**: put a bot token in `server/sv_config.lua` (`Config.DiscordBot.Token`).
- **Route logs to Discord**: set the webhook URLs in `server/sv_config.lua` or in game under Master Actions.
- **Enforce the whitelist**: add characters on the Whitelist page, then set `Config.Whitelist.Enforce = true`.
- **Let Refresh Resources work**: `add_ace resource.rsg-adminmenu command.refresh allow`.
- **Change the Page Up key**: edit the `RegisterRawKeymap` call at the bottom of `client/client.lua` (`0x21` is the raw key code).
- **Replace the jump scare**: drop `jumpscare.png` / `jumpscare.mp3` into `web/public` and rebuild.
- **Fix the collation by hand** (manual install, or if the automatic conversion was skipped): `ALTER TABLE player_playtime CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;` (use the collation your `players` table has).

## 13. Troubleshooting
| Problem | Cause / fix |
|---|---|
| Panel says "Not Allowed" | Your ACE group isn't in `RSGConfig.Server.Permissions`, or you need `add_principal ... group.god` |
| Red "database setup failed" in console | Check oxmysql's connection string; or set `Config.AutoDatabase = false` and import `install.sql` |
| "Illegal mix of collations (utf8mb4_general_ci,IMPLICIT) and (utf8mb4_unicode_ci,IMPLICIT)" on the player list or dashboard | `player_playtime` was created with a different collation than `players`. Fixed automatically on start from 3.1.3; for manual installs run the ALTER in section 12 |
| Yellow "collation check skipped" in console | The database user may lack `ALTER` rights; run the ALTER in section 12 yourself |
| Refresh Resources fails | Add `add_ace resource.rsg-adminmenu command.refresh allow` to `server.cfg` |
| "You cannot do that to staff of the same or higher rank" | Working as intended; ask someone of a higher rank or the Owner |
| No Discord names or bot logo | Bot token missing/invalid in `server/sv_config.lua` |
| Webhooks don't post | URLs must start with `https://discord.com/api/webhooks/` (or discordapp.com) |
| Give item says the inventory is full | The target lacks weight or slots; `CanAddItem` refused it |
| Time/weather keeps resetting | A frozen setting is re-applied every 5 s; untick Freeze, or let rsg-weather manage it |
| Report image rejected | Only Imgur, Discord CDN, Gyazo and prnt.sc links are accepted |

## 14. Known limitations
- The Page Up key uses `RegisterRawKeymap`, not rsg-core `RegisterKey`, so players cannot rebind it in the game's key settings and there is no `Config.UseKeyMapping` toggle.
- The database code lives in `server/server_database.lua` rather than the standard `server/database.lua`.
- Our own Lua source files have no GPL header yet, and README.md is minimal (no feature list, install steps or config table).
- Converting a large existing `admin_logs` table to the new collation can take a moment on the first start after updating.

## License
GPL-3.0-or-later. See [LICENSE](LICENSE).

Support: https://rexshack.tebex.store
