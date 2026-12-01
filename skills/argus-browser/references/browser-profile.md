# Browser profile endpoints

Base URL `http://127.0.0.1:50325`. All bodies JSON. Success = `code === 0` in the response envelope.
Wherever `profile_id` is accepted, `profile_no` (the short serial number shown in the UI) works too.

## POST /api/v2/browser-profile/start

Launch the browser for a profile. If it is already running, returns the existing endpoints (idempotent).

| field | type | notes |
|---|---|---|
| `profile_id` \| `profile_no` | string | one required |
| `headless` | `"1"`/`"0"` or bool | default `0` |
| `launch_args` | string | extra Chromium switches |
| `device_scale` | number | display scale override |
| `last_opened_tabs` | `"1"`/`"0"` | restore last session tabs |
| `proxy_detection` | `"1"`/`"0"` | show the proxy-check page on startup |
| `password_filling` / `password_saving` | `"1"`/`"0"` | credential autofill / save prompts |
| `cdp_mask` | `"1"`/`"0"` | mask CDP from detection scripts |
| `delete_cache` | `"1"`/`"0"` | wipe cache when the browser closes |

Absent flags fall through to the profile's saved settings; nothing is persisted.

**Response `data`**: `{ ws: { puppeteer: "ws://…", selenium: "127.0.0.1:<port>" }, debug_port: "<port>", webdriver: "<chromedriver path>" }`

- Playwright: `chromium.connectOverCDP('http://127.0.0.1:' + debug_port)` — recommended.
- Selenium: use `ws.selenium` as the debugger address with the returned `webdriver` binary.
- macOS 148/149 builds are regression-tested with `Network.enable` and cookie-bearing responses.
  Run `verify:cdp-network` before relying on Network events from an older or unverified kernel.

## POST /api/v2/browser-profile/stop

`{ profile_id | profile_no }` — stops that profile's browser.

## POST /api/v2/browser-profile/stop-all

No params. Stops every running browser.

## GET /api/v2/browser-profile/active

Query `?profile_id=` or `?profile_no=`. → `{ status: "Active" | "Inactive", ... }`

## GET /api/v1/browser/local-active

No params. → `{ list: [{ profile_id, ws: {puppeteer, selenium}, debug_port, webdriver }] }` for every running browser.

## POST /api/v2/browser-profile/open-url

`{ profile_id | profile_no, url }` — opens a new tab in an **already running** profile (uses CDP
`/json/new` internally, safe). Errors if the profile is not running; it deliberately does NOT
auto-launch (launching burns daily-open quota and must be an explicit `start`).

## POST (or GET) /api/v2/browser-profile/list

| field | type | notes |
|---|---|---|
| `group_id` | string | filter by group |
| `profile_id` / `profile_no` | string[] | filter by explicit ids / serials |
| `name` (alias `search`) | string | case-insensitive substring on name or id |
| `page` | number | default 1 |
| `limit` (alias `page_size`) | number | default 200, max 1000 |

**Response `data`**: `{ list: [...], page, limit, total }`. Items use AdsPower field names:
`profile_id`, `profile_no`, `name`, `group_id`, `group_name`, `remark`, `platform`, `username`,
`user_proxy_config`, `ip`, `ip_country`, `created_time`, `last_open_time`.
Page until `page * limit >= total`.

## POST /api/v2/browser-profile/create

All fields optional; sensible defaults apply.

| field | type | notes |
|---|---|---|
| `group_id` | string | default `"0"` (ungrouped); resolve group names via group/list first |
| `name` | string | defaults to empty (UI shows the profile_no) |
| `os` | string | fingerprint OS, default `windows` |
| `platform` / `username` / `password` / `fakey` | string | target-site account bookkeeping (fakey = 2FA secret) |
| `cookie` | string | cookie JSON to inject on first launch |
| `fingerprint_config` | object | fingerprint overrides; empty = auto-generate |
| `user_proxy_config` | object | e.g. `{"proxy_soft":"no_proxy"}` or full proxy fields |
| `proxyid` / `proxy_id` | string | reference a saved proxy instead of inline config |
| `remark` | string | free-form note |

**Response `data`**: `{ profile_id, profile_no }`.

## POST /api/v2/browser-profile/update

`{ profile_id | profile_no, ...fields }` — same fields as create; only passed fields change.

## POST /api/v2/browser-profile/delete

`{ profile_id: ["<id>", ...] }` — array or single string. Soft-deletes to trash (restorable).

## GET (or POST) /api/v2/browser-profile/cookies

Query/body `profile_id` or `profile_no`. → `{ profile_id, cookies: "<JSON string>", list: [...] }`.
`cookies` is a JSON **string** (AdsPower compatibility); `list` is the same data as a real array —
prefer `list`.

## POST /api/v2/browser-profile/delete-cache

Selective per-profile data wipe. Running profiles are skipped and reported in `skipped_active`.

| field | type | notes |
|---|---|---|
| `profile_id` | string[] | required (array or single string) |
| `type` | string[] | any of `cookie`, `local_storage`, `indexeddb`, `history`, `extension_cache`, `image_file`; default `image_file` (plain browser cache) |

`extension_cache` is destructive: wallets / signed-in extensions must be set up again.

## POST /api/v1/user/delete-cache

No params. Wipes the plain browser cache of **every** profile. Errors unless all browsers are closed.

## POST /api/v1/user/regroup

`{ user_ids: ["<profile_id>", ...], group_id }` — move profiles into another group.

## GET /api/v1/trash · POST /api/v1/trash/restore

- Trash list: no params → `{ list: [...] }` of soft-deleted profiles (with `deleted_at`).
- Restore: `{ profile_id }` → `{ profile_id, restored: true }`.
