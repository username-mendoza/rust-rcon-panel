# Rust RCON Panel — Project Guide

## What This Is

A self-hosted web RCON panel for a Rust dedicated server. Single Python file (`app.py`) using `aiohttp` — serves HTTP, WebSocket, and proxies RCON to the game server. No framework, no build step. Also includes two custom Oxide/uMod C# plugins: `MapRenderer.cs` (renders the terrain map and underground tunnel network to PNG files) and `RconPanelItems.cs` (exports the server's live item definitions as JSON for the Give Item modal).

## Infrastructure

- **Host machine**: Debian 12 Proxmox VM
- **Panel runs on**: `/home/steam/rcon-panel/app.py` as systemd service `rust-rcon-panel`
- **Game server RCON**: `ws://192.168.55.20:28016/<rcon-password>` (password encrypted in `profiles.json`)
- **Panel listens**: `0.0.0.0:80`
- **HAProxy** fronts the panel (external traffic → panel on port 80)
- **Service user**: `steam`; must `su root` (`web.sudo_password` in config.json) to restart systemd units
- **Secret key**: `/home/steam/rcon-panel/.secret_key` (600) — used by Fernet to encrypt RCON passwords in `profiles.json` *and* `web.sudo_password` in `config.json`

## Files

```
/home/steam/rcon-panel/
  app.py          # Main app — all Python backend + full embedded HTML/CSS/JS
  config.json     # Web config + map settings (no rcon section — stored in profiles.json)
  profiles.json   # RCON connection profiles with Fernet-encrypted passwords
  install.sh      # Self-contained installer v1.20.69 (embeds app.py + MapRenderer.cs + RconPanelItems.cs as base64 blobs)
  setup.sh        # Installs aiohttp + systemd service (run once)
  README.md       # User-facing docs (feature list, install, usage)
  static/
    favicon.svg   # Skull icon served at /favicon.svg
  releases/       # Archived installer builds
  players.json    # Auto-created at runtime — player session history DB
  geoip_cache.json # Auto-created at runtime — ip -> country lookup cache
  chat_log.json   # Auto-created at runtime — persisted in-game chat history (cleared on wipe)
  wipe_history.log # Auto-created at runtime — persistent log of wipe/update background tasks
  .secret_key     # Fernet key (600) for encrypting RCON passwords + sudo_password

/home/steam/rustserver/oxide/plugins/
  MapRenderer.cs    # Oxide plugin v1.0.11 — renders surface + underground PNG maps
  RconPanelItems.cs # Oxide plugin v1.0.1 — exports item definitions to data/RconPanel/items.json
  disabled/         # Quarantine dir for plugins that won't compile (see Oxide Plugin Manager)

/home/steam/rustserver/oxide/data/MapRenderer/
  map.png           # Surface terrain map (1024×1024)
  underground.png   # Underground tunnel network map (1024×1024)
  monuments.json    # Monument positions exported alongside map.png

/home/steam/rustserver/oxide/data/RconPanel/
  items.json        # [{id, name, category}, ...] — written by RconPanelItems.cs on server init
```

## config.json

```json
{
  "web": { "host": "0.0.0.0", "port": 80, "password": "<pbkdf2hash>",
           "sudo_password": "...", "last_profile_id": "..." },
  "map": { "world_size": 4500, "seed": 473831323, "image_url": "",
           "image_path": "/home/steam/rustserver/oxide/data/MapRenderer/map.png" }
}
```

Note: `rcon` section is absent — RCON credentials live in `profiles.json` encrypted with Fernet.
`web.sudo_password` is also Fernet-encrypted (`enc:` prefix). Optional extras: `web.http_port`
and a `web.ssl` block (`_build_ssl_ctx()` modes: `none`, `self_signed`, `custom`, `letsencrypt`).

## Python Backend

`app.py` is ~6470 lines. Version: `_APP_VERSION = '1.20.69'` (line 24). Top section is pure Python; the HTML constant `HTML` contains all frontend code. Routes are registered in one block near the end (`app.router.add_*`, ~line 6385) — that block is the authoritative route list.

### API Routes

| Route | Handler | Purpose |
|-------|---------|---------|
| `GET /` | `_handle_index` | Serve HTML |
| `GET /favicon.svg` | `_handle_favicon` | Read from `static/favicon.svg` |
| `GET /ws` | `_handle_ws` | WebSocket — panel↔browser bridge |
| `GET /api/cfg` | `_handle_api_cfg` | Map config (world_size, seed) from `config.json` |
| `GET /api/worldcfg` | `_handle_api_worldcfg` | Live world config (seed, size) from RCON |
| `GET /api/about` | `_handle_about` | Panel version, python, aiohttp info |
| `GET /api/monuments` | `_handle_monuments` | Monument list from local file, or upstream panel |
| `GET /monuments` | `_handle_monuments_public` | Same list, **no auth** — for remote panels using this one as `image_url` source |
| `GET /api/items` | `_handle_items` | **No auth** — `data/RconPanel/items.json` from `RconPanelItems.cs` |
| `GET /api/players` | `_handle_players_api` | Full player history from `players.json` |
| `GET /api/chat` | `_handle_chat_api` | Persisted chat ring buffer |
| `GET /mapimg` | `_handle_mapimg` | **No auth** — surface map PNG from disk or URL |
| `GET /mapimg/underground` | `_handle_mapimg_underground` | **No auth** — underground PNG from disk |
| `GET /api/mapimg/meta` | `_handle_mapimg_meta` | `{surface_mtime, underground_mtime}` — post-wipe map watch |
| `GET /api/mapimg/refresh` | `_handle_mapimg_refresh` | Force re-fetch map image from URL |
| `GET/POST /api/profiles` | `_handle_profiles_get` / `_post` | List / create RCON connection profiles |
| `DELETE /api/profiles/{id}` | `_handle_profiles_delete` | Delete a profile |
| `POST /api/connect` | `_handle_connect` | Switch the active RCON connection |
| `GET /api/ping` | `_handle_ping` | Heartbeat / auth check |
| `GET /api/bans` | `_handle_bans` | Ban list from RCON |
| `POST /api/unban` | `_handle_unban` | Unban a player |
| `GET /api/oxide` | `_handle_oxide` | Oxide version + plugin list (incl. `disabled/` entries) |
| `POST /api/oxide/action` | `_handle_oxide_action` | reload / unload / load a plugin via RCON |
| `POST /api/oxide/enable` | `_handle_oxide_enable` | Move a plugin out of `disabled/` and load it |
| `GET /api/oxide/updates` | `_handle_oxide_updates` | Batch update check (ServerArmour aggregator API) |
| `POST /api/oxide/update` | `_handle_oxide_update` | Download + install a uMod plugin update |
| `POST /api/oxide/inspect` | `_handle_oxide_inspect` | Inspect a `.cs` / `.zip` upload before writing |
| `POST /api/oxide/upload` | `_handle_oxide_upload` | Install an inspected upload |
| `GET/POST /login` | `_handle_login_get` / `_post` | **No auth** — login page; 10 attempts / IP / 10 min |
| `GET /logout` | `_handle_logout` | Clear session |
| `POST /api/settings/password` | `_handle_settings_password` | Change panel password |
| `GET /api/server/info` | `_handle_server_info` | `serverinfo` JSON + `_GameVersion` + `_OxideVersion` |
| `GET /api/server/versions` | `_handle_server_versions` | Latest Oxide release from GitHub (cached 1h) |
| `GET /api/server/convars` | `_handle_server_convars` | `_CONVAR_DEFS` queried concurrently |
| `POST /api/server/convar` | `_handle_server_convar_set` | Set one convar (must be in `_CONVAR_WRITABLE`) |
| `GET/POST /api/server/cfg` | `_handle_server_cfg_get` / `_post` | Read / atomically write `server.cfg` |
| `POST /api/server/action` | `_handle_server_action` | `save` / `gc` / `stop` / `restart` |
| `POST /api/server/wipe` | `_handle_wipe` | Start map or full wipe as a background task |
| `GET /api/server/wipe/status` | `_handle_wipe_status` | Poll wipe **or** update progress (shared `_wipe_state`) |
| `POST /api/server/update` | `_handle_update` | Start the Update Server background task |
| `GET /api/server/deepsea` | `_handle_deepsea` | Query `deepsea.status` via RCON |

Auth-exempt paths (the `_auth` middleware allowlist, app.py:4217):
`/login`, `/favicon.svg`, `/mapimg`, `/mapimg/underground`, `/monuments`, `/api/items`.

`_auth` also does CSRF checks: non-GET/HEAD/OPTIONS requests whose `Origin`/`Referer` host
doesn't match `Host` get 403 (a request with neither header — curl, mobile — is allowed).
Unauthenticated WebSocket, `/api/*`, and non-GET requests get 401; other GETs redirect to
`/login`. Sessions are 32-byte random tokens in the `rcon_session` cookie, 24h expiry.

### Naming gotchas (easy to get wrong)

- RCON connection state is **`_rcon_ok`** (bool), not `_rcon_ws` — handlers guard with `if not _rcon_ok`
- One-shot RCON query helper: **`_rcon_query(cmd, timeout=8.0)`** (app.py:4730)
- The config dict is **`CONFIG`** (app.py:26), not `_cfg` / `_config` — e.g.
  `CONFIG.get('web', {}).get('sudo_password', '')`

### Key Backend Helpers (service / wipe / update)

| Helper | Notes |
|--------|-------|
| `_find_steamcmd()` | Checks `_STEAMCMD_CANDIDATES` then `shutil.which('steamcmd')`. On this host it resolves to `/home/steam/.local/share/Steam/steamcmd/steamcmd.sh` — **not** `/home/steam/steamcmd/` |
| `_run_steamcmd_update(log, retries=3)` | Retries transient failures; logs output on error |
| `_server_is_running()` | `pgrep -x RustDedicated`. Do **not** use `systemctl is-active` — the unit's `Restart=` policy makes it report active when the process is down |
| `_systemctl_run(cmd, log, timeout=60)` | Wraps any command in `su root` using `CONFIG.web.sudo_password` |
| `_systemctl_stop_server(log)` | `systemctl stop rust-server` via the above |
| `_run_wipe_task(wipe_type, seed, opts)` | Background wipe; progress in `_wipe_state`, also appended to `wipe_history.log` (`_WIPE_LOG_FILE`) |
| `_run_update_task(opts)` | Background update; reuses `_wipe_state` and the same progress UI |

**Update task order** (and why): `server.stop` via RCON → `systemctl stop rust-server` via
`su root` → poll `pgrep -x RustDedicated` every 2s up to 120s (abort if still alive) → steamcmd
with a `+quit` warmup run first (establishes the Steam connection) and `HOME=/home/steam` passed
explicitly (systemd doesn't always set it), then `+app_update 258550` → update Oxide → update
plugins → `systemctl start rust-server`. If steamcmd fails, the server is started back up with
the existing files rather than left offline.

`systemctl start rust-server` requires root; `stop` can appear to succeed without it. Both go
through `_systemctl_run()` so they always have it.

### Map Image Caching

```python
_mapimg_path_cache: bytes          # surface map bytes
_mapimg_path_mtime: float          # surface map mtime
_mapimg_underground_cache: bytes   # underground map bytes
_mapimg_underground_mtime: float   # underground map mtime
```

Cache invalidated by mtime check on every request.

### Player Session Tracking

- `_player_db` dict loaded from `players.json` at startup
- Format: `{ "steamid": { "name": "...", "sessions": [{"j": ts, "l": ts}, ...], "ip": "...", "cc": "US", "country": "United States" } }`
- `_process_join_leave(msg)` called on every RCON message, regex-parses join/leave events
- `_handle_players_api` returns sorted list with online status, total playtime, session count, etc.

### Steam ID Cell (fixed v1.20.64)

`.pl-sid` (Players tab + Banned tab) looked like a link (blue/underline on hover) but only
copied the ID to clipboard on click — clicking never navigated anywhere, which read as broken.
`steamIdCell(id)` now renders a real `<a href="https://steamcommunity.com/profiles/<id>"
target="_blank">` for the ID itself, plus a separate small 📋 icon for copy-to-clipboard (with a
1s ✓ confirmation). Both stop propagation so they don't trigger the row's own click handler
(`showPlayerMenu` for online rows, `togglePlayerSessions` for offline rows).

### Oxide Plugin Manager — disabled quarantine, sort, safer ZIP installs (v1.20.65)

**Disabled-plugin quarantine.** When a plugin can't compile/load (e.g. a Rust update breaks its
API usage), the fix is to move its `.cs` out of `oxide/plugins/` into `oxide/plugins/disabled/`
so Oxide stops retrying compilation every ~30-90s and spamming the log. `_handle_oxide` now scans
`_PLUGINS_DISABLED_DIR` (`oxide/plugins/disabled/`) alongside the normal `_PLUGINS_DIR` scan and
returns those entries with `'disabled': True`. The frontend renders them with a red `.ox-dot`,
a "Disabled — quarantined..." description, and an **Enable** button (`oxideEnable()` →
`POST /api/oxide/enable`, `_handle_oxide_enable`) that moves the file back and does
`oxide.load <name>`. Dedup matters here: a slug already present anywhere directly in
`_PLUGINS_DIR` (loaded *or* itself sitting there broken/unloaded) suppresses the `disabled/` copy
of the same name — otherwise a plugin re-uploaded directly to `plugins/` (bypassing Enable) shows
up twice. Track via `present_slugs = set(loaded_slugs)`, extended with every slug seen in the
`_PLUGINS_DIR` scan, checked before adding a `disabled/` entry.

**Alphabetical sort.** The "Plugin" column header in the Installed subtab is clickable
(`oxSortToggle()`), toggling `oxSortAsc` (`null` = server/load order, `true`/`false` = A→Z/Z→A).
Same `sort-asc`/`sort-desc` CSS class + `::after` arrow convention as the Players table's
`#pl-table`, mirrored under `#oxide-table`.

**ZIP install — duplicate plugin files.** A ZIP can bundle more than one `.cs` (e.g. separate
English/Russian builds of the same plugin) — installing all of them loads them as separate,
conflicting plugins. When `_inspect_upload` finds >1 `type: 'plugin'` file, the confirmation
modal shows a checkbox per file (`multiPlugin`/`.ox-plugin-select`) instead of installing
unconditionally; at least one must stay checked. `_handle_oxide_upload`'s reload loop was
changed to reload only `written_slugs` (files actually written, i.e. not in `skip_set`) instead
of blindly reloading every `plugin_slugs` the inspect step found — otherwise a deselected
variant would still get a pointless `oxide.reload` call for a file that was never written.

**ZIP install — loose `.json` at the root.** A ZIP with no `oxide/` folder structure (just a
loose `.cs` + `.json` side by side) previously had its `.json` silently discarded into a vague
"skipped N .json files" aggregate warning — no confirmation-screen visibility at all. Now treated
as the plugin's **data** file (`oxide/data/<slug>.json`) using the accompanying flat `.cs`'s slug
(pre-scanned into `primary_slug`) rather than the json's own filename — a zip shipped as
`Sputnik.cs` + `Sputnik_RU.json` must still produce `data/Sputnik.json`, the path the plugin
actually reads, not `data/Sputnik_RU.json`. Flagged with a `warning` field since it's an inferred
mapping, not a confirmed one. If more than one loose `.json` resolves to the same destination
(e.g. an EN/RU pair), they're marked with a shared `group` id; the frontend renders those as a
required mutually-exclusive radio choice (`groupRows`/`.ox-group-radio`) instead of writing (or
silently conflict-prompting on) more than one. `existing`-conflict keep/overwrite prompting
(previously config-only) now also applies to `type: 'data'` files for the same reason — an
existing data file is just as easy to destructively overwrite as a config.

**Root cause note for future compile breaks:** a Sep 2026 Rust update removed
`BaseEntity.SetFlag(Flags, bool, bool, bool)` in favor of a networking-free
`SetFlagLocal(Flags f, bool b, bool recursive = false)`; several third-party plugins
(BetterScarecrows, Convoy, DesertCrateEvent, SkinBox, Sputnik, TrainHeist) broke simultaneously
because of it. Confirmed via a throwaway Oxide plugin using `System.Reflection` against the live
`Assembly-CSharp.dll` rather than guessing — `typeof(Chainsaw).GetMethods(...)` listed the actual
current method set. Same technique is the reliable way to diagnose the next Facepunch-side API
break instead of guessing at replacement signatures.

### Code-review hardening (v1.20.69)

- **Wipe target**: `_find_server_identity_dir()` reads `+server.identity` from the systemd unit
  (then `start.sh`); falls back only if exactly one identity dir exists, otherwise raises. It is
  resolved *before* the server is stopped — never "first dir alphabetically".
- **Confirmed stop**: wipe and update both use `_stop_server_confirmed(log)`. It aborts if the
  active RCON profile isn't this machine (`_rcon_target_is_local()`: resolve host, loopback or
  bindable = local), if `systemctl stop` fails, or unless `_server_process_state()` (tri-state:
  True/False/None) returns a *confirmed* `False`. A pgrep error is `None`, never "stopped".
  Wipe re-checks right before deleting files. `_server_is_running()` is unchanged for other callers.
- **Failures are failures**: file deletion error aborts the wipe and leaves the server stopped;
  a failed `systemctl start` leaves `_wipe_state['ok']` False for both wipe and update.
- **WebSocket CSRF**: `_auth` applies the Origin/Referer check to WebSocket upgrades too (they're GETs).
- **RCON queue**: entries are `(cfg_ref, payload)` via `_rcon_enqueue()`; `_send()` drops entries
  queued for a different `_rcon_cfg` object (every profile switch assigns a new dict) and fails their
  pending futures, so a command can't reach the server you just switched to.
- **ConVars UI**: handlers bound with `addEventListener` — never put `JSON.stringify(...)` inside a
  double-quoted inline `on*=""` attribute.
- **Login throttle**: `X-Forwarded-For` only honoured when the peer passes `_is_trusted_proxy()`
  (`web.trusted_proxies` list of IPs/CIDRs in config.json; default loopback + RFC1918/ULA).

### Stale Map After Wipe (fixed v1.20.63)

The Map tab never automatically reloaded `/mapimg` after the first load (`loadMapImg()` was
only called once per tab-open, on layer toggle, or on load error). Since a wiped `map.png` is
deleted then re-rendered by MapRenderer — observed taking **up to ~18 minutes** in practice,
well past the plugin's nominal 30s/40s scheduling delays — the panel kept showing the pre-wipe
map (and stale player dots on top of it) for the entire gap, with no user-visible signal that a
new map was even coming.

Fix: `GET /api/mapimg/meta` returns `{surface_mtime, underground_mtime}` from `os.path.getmtime`.
`captureWipeMapBaseline()` snapshots this right when a wipe is kicked off (`startWipe()`). Once
`pollWipeStatus()` sees `d.done && d.ok` for a wipe (guarded by `_wipeMapBaseline` being set, so
plain server *updates* don't trigger this), `beginPostWipeMapWatch()`:
- Immediately nulls `mapImg` and clears `mapPlayers` so the canvas falls back to the existing
  "Waiting for MapRenderer to generate the map…" placeholder instead of showing the stale image
- Polls `/api/mapimg/meta` every 20s (~30 min ceiling) until `surface_mtime` advances past the
  baseline, then reloads the map image, re-checks underground availability, and re-fetches
  `/api/monuments` (monument positions regenerate with the new map)

Player position dots need no separate fix — `mapPlayers` is repopulated continuously from live
`location` RCON polling once cleared; the stale entries were only a symptom of the stale map
image being drawn underneath them.

### Chat History

- Previously chat was purely client-side (DOM only) — reset on every browser refresh/login. Now persisted server-side.
- `_recv()` inspects every RCON message envelope; when `d['Type'] == 'Chat'`, `_parse_chat_msg()` (Python port of the frontend's `parseChat()`) extracts who/class/text and appends to `_chat_log` (ring buffer, `_CHAT_LOG_MAX = 500`), persisted to `chat_log.json`
- `GET /api/chat` returns the buffer (auth-gated, same as `/api/players`)
- Frontend calls `loadChatHistory()` once on page load (before `connect()`) to backfill `#chat-log` with `silent=true` (no unread-badge spam), using each message's real timestamp via `ts(epoch)`
- Cleared on wipe: `_run_wipe_task()` clears `_chat_log` right after save files are deleted (same spot stale map images are cleared) — chat is scoped to a wipe cycle, not kept forever

### GeoIP (player origin country)

- `playerlist` RCON response includes an `Address` field (`"ip:port"`), not documented by Rust but confirmed live — parsed in `_sync_online_players`
- On new/changed IP, `_lookup_geoip(sid, ip)` fires as a background task (`asyncio.create_task`, non-blocking)
- Private/loopback/link-local/reserved IPs (LAN testing) are skipped and cached as `None` — never geolocated
- Public IPs are resolved via `http://ip-api.com/json/<ip>` (free tier, no key, 45 req/min limit, plain HTTP not HTTPS)
- Results cached forever in `_geoip_cache` (ip → `{cc, country}`), persisted to `geoip_cache.json`, so each IP is looked up once
- Country code + name land on the player record (`cc`, `country`) and are returned by `/api/players`
- Frontend: Players tab has a sortable Country column; `ccFlag(cc)` renders a flag emoji client-side from the 2-letter code (no image assets)

### RCON Polling (silent background)

Every 60 seconds:
- `sendBg('playerlist')` → parsed as JSON array, updates live player list silently
- `sendBg('serverinfo')` → parsed as JSON, updates FPS + Memory in sidebar

On connect:
- `send('status')` at 300ms → updates hostname, players, map name
- `sendBg('serverinfo')` at 600ms → updates FPS + memory
- `sendBg('playerlist')` at 900ms → populates player list

Key RCON commands and their response formats:
- `fps` → `"95 FPS"` (number first — NOT "fps: 95")
- `status` → multi-line text with hostname/version/map/players. NO fps/memory
- `serverinfo` → JSON: `{"Framerate": 54.0, "Memory": 4968, "Hostname": "...", ...}`
- `playerlist` → JSON array: `[{"SteamID":"...","Username":"...","Ping":45}, ...]`
- `location` → player positions for map overlay

## Frontend (JS inside HTML constant)

### Tabs

`TABS = ['console', 'chat', 'map', 'players', 'oxide', 'server']` (app.py:1584)

`switchTab(name)` toggles `.active` on panel divs. Map tab triggers `initMapIfNeeded()`;
Players tab calls `loadPlayersTab()`; Oxide tab calls `loadOxideTab()`; Server tab calls
`loadServerTab()`. The active tab is persisted and restored on reload.

Two tabs have subtabs, both sharing the `.pl-stab` CSS class:
- Players → Online / History / Banned (`switchPlSubtab`)
- Oxide → Installed / Install New (`switchOxideSubtab`)

### Map

- Canvas-based, pan/zoom via `ctx.setTransform(scale, 0, 0, scale, ox, oy)`
- `MAP_BORDER = 500` — ocean border in pixels (must match `BORDER = 500f` in MapRenderer.cs)
- `mapRect()` — returns largest centered square within canvas to enforce 1:1 aspect ratio
- `worldToCanvas(x, z)` — converts world coords to canvas coords
- Monument tier filters: `safe`, `3`, `2`, `1`, `water`, `cave`, `other`
- Double-click to reset zoom; wheel to zoom; drag to pan
- `sendBg('location')` polled every 30s when map tab is active → draws player dots

#### Surface/Underground Layer Toggle

- `mapLayer` JS variable: `'surface'` or `'underground'`
- `setMapLayer(layer)` — switches active button, reloads map image
- `checkUndergroundAvailable()` — HEAD `/mapimg/underground`; shows `#map-layer-toggle` if 200, polls every 30s up to 6× if 404
- `loadMapImg()` — uses `/mapimg/underground` when layer is underground; only retries on surface 404 (underground 404 = not yet rendered, no retry)
- Toggle is hidden by default (`display:none`), shown automatically when `underground.png` exists
- After `maprender.generate`, `rerenderMap()` rechecks underground availability after 5s delay

### Players Tab

- `loadPlayersTab(force)` — fetches `/api/players`, caches 30s
- `renderPlayersTable()` — filters by search, sorts (online-first always), renders rows
- Click row → expands session history inline
- `livePlayers` dict updated by `renderPlayers()` (from playerlist poll) — provides real-time ping for Players tab
- Auto-refresh every 60s when players tab is active

### Oxide Tab

- `loadOxideTab(force)` → `GET /api/oxide`; `oxideAutoRefresh()` re-checks updates periodically
- `renderOxideTab()` draws `#oxide-table` — loaded plugins, unloaded `.cs` in `plugins/`, and
  quarantined ones from `plugins/disabled/` (see Oxide Plugin Manager below)
- Per-row actions: `oxideReload` / `oxideUnload` / `oxideLoad` / `oxideEnable` / `oxideUpdate`
- Toolbar: `oxideReloadAll()`, `loadOxideTab(true)`, `oxideCheckUpdates()`
- Install New subtab: drag-drop or file picker (`.cs` / `.zip`) → `oxideHandleFileSelect()` →
  `POST /api/oxide/inspect` → confirmation modal → `POST /api/oxide/upload`
- Update count uses `versionGt(u.latest, p.version)`, **not** `!==` — plain inequality caused
  false positives (e.g. Convoy: installed 2.9.6, the aggregator returns 2.8.1 for convoy-reforged)

### Server Tab

`loadServerTab()` populates four sections, in this order:

1. **Stats** — `GET /api/server/info` + `/api/server/versions` (Oxide update badge; no badge for
   the game version — Oxide tags track staging, not the public branch)
2. **Quick Actions** — Save / GC / Stop / Restart via `POST /api/server/action`, Update Server
   (`POST /api/server/update`), and `showWipeDialog('map'|'full')` → `startWipe()`
3. **ConVars** — `loadConVars()` → `GET /api/server/convars`; editable ones post to
   `/api/server/convar`
4. **server.cfg** — textarea `#srv-cfg-area`, `saveServerCfg()` → `POST /api/server/cfg`

Wipe and update share one progress UI: `pollWipeStatus()` polls `/api/server/wipe/status`
(backed by the single `_wipe_state`), and a completed wipe also kicks off
`beginPostWipeMapWatch()` (see Stale Map After Wipe).

### Give Item Modal

Right-click a player → "Give Item..." → modal with:
- Items fetched from `GET /api/items` (live `ItemManager` definitions exported by
  `RconPanelItems.cs`), sorted by category then name. The hardcoded `RUST_ITEMS` array
  (~130 items, app.py:1891) is only a fallback for when that fetch fails or returns `[]`.
- Search input filtering by display name or shortname
- Scrollable `<select>` grouped by category (optgroups)
- Amount input
- Executes: `inventory.giveto "<display_name>" <shortname> <amount>` — **display name, not
  steamid**; `inventory.give <steamid>` silently does nothing

### Suppression Logic (onMsg)

Silent poll responses are parsed and swallowed before reaching the console log:
- `"No players found."` → suppressed
- JSON array starting with `[` → parsed as playerlist, suppressed
- JSON object starting with `{` containing `Framerate` key → parsed as serverinfo, suppressed
- `parseLocations(msg)` returning true → location data, suppressed

## MapRenderer.cs (Oxide Plugin v1.0.11)

Renders Rust terrain to PNG on:
- Server init (surface: 30s delay, underground: 40s delay)
- New wipe (`OnNewSave`, same delays)
- RCON command `maprender.generate` (resets `_rendered`/`_undergndRendered` flags first, always re-renders)

### Output files

| File | Description |
|------|-------------|
| `map.png` | 1024×1024 surface terrain map with hillshading, roads, rails |
| `underground.png` | 1024×1024 tunnel network: dark bg, amber rails, station dots |
| `monuments.json` | Monument positions (written alongside `map.png`) |

### Key constants (must stay in sync with JS)

- `const float BORDER = 500f` — ocean border added around terrain (matches `MAP_BORDER = 500` in JS)
- `const int RES = 1024` — output image resolution

### Underground rendering

Data source: `FindObjectsOfType<TrainTrackSpline>()` filtered by `transform.position.y < -5f`.

**Critical**: `TrainTrackSpline.points` is `Vector3[]` in **local space**. Must call `spline.transform.TransformPoint(points[i])` to get world-space coordinates before mapping to pixels. Using raw `points[i].x/z` directly produces wrong results (lines cluster near image origin).

Station detection: `TrainTrackSpline.isStation` (bool field, accessible via reflection).

`TerrainMeta.Path.Rails` contains surface-only rails — zero underground segments even on servers with the underground train network. Don't use it for underground.

### Oxide C# constraints

- **No `dynamic` keyword** — Oxide's compiler lacks `Microsoft.CSharp.RuntimeBinder`. Use `object` + explicit reflection.
- **`DungeonGrid` not in scope** — not accessible from Oxide plugins.
- **All `System.Drawing` types must be fully qualified** to avoid ambiguity with UnityEngine types.

### RCON Commands

| Command | Purpose |
|---------|---------|
| `maprender.generate` | Force re-render both surface + underground maps |
| `maprender.debug` | Diagnostic: rail point counts by Y threshold, TrainTrackSpline count/fields, sample positions |
| `maprender.monumentdebug` | Diagnostic: monument list as detected, for checking tier/label classification |

### Hooks

- `OnServerInitialized()` — reads config, schedules renders if files don't exist
- `OnNewSave(filename)` — resets flags, schedules both renders
- Skip scheduling if file already exists (avoids stacking timers during rapid Oxide reloads)
- `DoRender()` / `DoRenderUnderground()` guard with `_rendered` / `_undergndRendered` flags

All `System.Drawing` types fully qualified. PNG writing done off main thread via `ThreadPool.QueueUserWorkItem`.

## RconPanelItems.cs (Oxide Plugin v1.0.1)

38 lines. Walks `ItemManager.GetItemDefinitions()` and writes
`oxide/data/RconPanel/items.json` as `[{id: shortname, name: displayName.translated,
category: def.category}, ...]`, falling back to the shortname when there's no translated name.

- `OnServerInitialized()` → `ExportItems()` (runs once per server start)
- `itempanel.refresh` console/RCON command → re-export (guarded by `arg.IsRcon || arg.IsAdmin`)

The panel serves this file verbatim at `/api/items`, which `openGiveModal()` consumes — so the
Give Item list always matches the actual installed game/plugin items instead of a stale
hardcoded array. `_handle_items` derives the path from `map.image_path` (`../../data/RconPanel/
items.json`), so a changed `image_path` moves where items are read from too.

## Release Process

After editing `app.py`, `MapRenderer.cs`, and/or `RconPanelItems.cs`, update `install.sh` blobs:

```python
python3 - << 'PYEOF'
import base64
with open('/home/steam/rcon-panel/app.py','rb') as f: app_b64 = base64.b64encode(f.read()).decode()
with open('/home/steam/rustserver/oxide/plugins/MapRenderer.cs','rb') as f: cs_b64 = base64.b64encode(f.read()).decode()
with open('/home/steam/rustserver/oxide/plugins/RconPanelItems.cs','rb') as f: items_b64 = base64.b64encode(f.read()).decode()
with open('/home/steam/rcon-panel/install.sh','r') as f: lines = f.readlines()
replaced = 0
blobs = [app_b64, cs_b64, items_b64]
for i, line in enumerate(lines):
    s = line.strip()
    if s.startswith("data = b'''") and s.endswith("'''"):
        if replaced < len(blobs): lines[i] = f"data = b'''{blobs[replaced]}'''\n"
        replaced += 1
print(f"Replaced {replaced} blobs")
with open('/home/steam/rcon-panel/install.sh','w') as f: f.writelines(lines)
PYEOF
```

Also bump `VERSION="x.y.z"` on line 9 and the comment on line 3 of `install.sh`.

Current version: **v1.20.69** (install.sh) / **v1.20.69** (app.py) / **v1.0.11** (MapRenderer.cs) / **v1.0.1** (RconPanelItems.cs)

**Panel runs as `steam`, not root** (systemd unit has `User=steam`, `Group=steam`, `AmbientCapabilities=CAP_NET_BIND_SERVICE` to bind :80 unprivileged). `su root` (via `web.sudo_password`, Fernet-encrypted in `config.json` like RCON passwords) is used only for the handful of things that genuinely need root: `systemctl` start/stop/restart of both services, and editing `/etc/systemd/system/rust-server.service` for seed changes.

## Service Management

```bash
# Restart (requires root password from config.json web.sudo_password)
echo "<sudo_password>" | su -c "systemctl restart rust-rcon-panel" root

# Logs (must run as root)
echo "<sudo_password>" | su -c "journalctl -u rust-rcon-panel -n 50 --no-pager" root

# Syntax check before restart
python3 -m py_compile app.py

# Decrypt RCON password (run as root)
python3 -c "
from cryptography.fernet import Fernet; import json
key = open('/home/steam/rcon-panel/.secret_key','rb').read().strip()
profiles = json.load(open('/home/steam/rcon-panel/profiles.json'))
for p in profiles:
    pwd = p['password']; dec = Fernet(key).decrypt(pwd[4:].encode()).decode() if pwd.startswith('enc:') else pwd
    print(p['host'], p['port'], dec)
"
```

## Rules & Constraints

- **Never embed base64 images inline** in HTML or Python. Use external file paths (`/static/...`).
- **Never print base64/binary data to stdout** in bash — it breaks the Claude Code API session.
- **Never read binary files** (.ico, .png, .jpg, .gif) into context with the Read tool.
- Favicon lives at `static/favicon.svg` (served by `_handle_favicon` reading from disk).
- `install.sh` embeds **three** base64 blobs, in order: `app.py`, `MapRenderer.cs`, `RconPanelItems.cs`.
- The static/ directory is NOT currently copied by install.sh — if redeploying, copy manually or add to installer.

## Known RCON Command Formats

| Command | Response format |
|---------|----------------|
| `fps` | `"95 FPS"` — number first, no colon |
| `status` | Multi-line text, no fps/memory |
| `serverinfo` | JSON with `Framerate`, `Memory`, `Hostname`, `Players`, etc. |
| `playerlist` | JSON array with `SteamID`, `Username`/`DisplayName`, `Ping`, `Address` (`"ip:port"`), `ConnectedSeconds`, `Health`, etc. |
| `location` | Text lines: `steamid "Name" pos(x,y,z) ...` |
| `inventory.giveto "<display_name>" <item> <amt>` | Give item to player (requires display name, not steamid — `inventory.give <steamid>` silently does nothing) |
| `maprender.generate` | Re-renders surface + underground maps (resets render flags) |
| `maprender.debug` | Diagnostic output: rail Y-counts, TrainTrackSpline count + field list |
| `maprender.monumentdebug` | Diagnostic output: detected monuments + classification |
| `itempanel.refresh` | Re-export `data/RconPanel/items.json` (backs `/api/items`) |
| `deepsea.status` | Deep Sea plugin status, surfaced by `/api/server/deepsea` |
