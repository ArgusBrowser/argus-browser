---
name: argus-browser
description: "Operate Argus Browser via its Local API (http://127.0.0.1:50325). Use when the user asks to open/launch/start a browser profile or environment (打开环境、打开浏览器、启动 profile、开窗口), create/update/delete/list profiles (创建环境、批量建号), manage groups/proxies/cookies (分组、代理、指纹环境), take over a running browser with Playwright/Puppeteer via CDP, or drive many windows at once with the synchronizer (同步器、群控). Applies whenever the user mentions Argus, ArgusBrowser, or argus-browser."
---

# Argus Browser Local API

Argus Browser is a multi-account browser automation platform (antidetect browser + RPA). The desktop
app runs a **Local API** on `http://127.0.0.1:50325` — an AdsPower-compatible REST interface. Every
operation in this skill is a plain `curl` call; no SDK or CLI is required.

> **If the Argus MCP server is configured** in this agent (`@argus-browser/mcp-server`, tools like
> `launch_browser` / `list_profiles`), prefer those MCP tools. Use this skill's direct HTTP calls
> when MCP is not set up.

## Prerequisites

The Argus desktop app must be running (the Local API starts with it). Always verify first:

```bash
curl -s http://127.0.0.1:50325/status
# → {"code":0,"msg":"success","data":{}}
```

If this fails, tell the user to start the Argus Browser desktop app. Do not retry in a loop.

- Localhost requests require `Authorization: Bearer <api-key>` when API verification is enabled.
- Remote clients require the configured key when remote exposure is enabled. Do not enable remote exposure or disable verification just to fix a connection.
- Obtain credentials through the user's configured secret mechanism; never put keys in this Skill, chat output or committed examples. On HTTP 401, stop and ask the user to check API settings.

For a first read-only sample, check `/status`, then request page 1 with limit 3 from
`POST /api/v2/browser-profile/list`. Print only profile IDs/numbers and the returned total,
not raw responses, proxy credentials or account fields. Do not launch a profile to test connectivity.
Installing this Skill does not configure MCP or grant permission to mutate profiles.

## Response envelope

Every endpoint returns `{"code": 0, "msg": "success", "data": {...}}`. Success is **`code === 0`**
(both HTTP success and `code === 0` are required). Authentication/rate-limit failures can use
non-200 HTTP statuses. Do not dump raw failure payloads into logs or chat.

## Core workflow: launch a profile and take over via CDP

```bash
# 1. Find the profile (by name, group, etc.)
curl -s -X POST http://127.0.0.1:50325/api/v2/browser-profile/list \
  -H 'Content-Type: application/json' -d '{"name":"hello"}'

# 2. Launch it (profile_id and profile_no are interchangeable everywhere)
curl -s -X POST http://127.0.0.1:50325/api/v2/browser-profile/start \
  -H 'Content-Type: application/json' -d '{"profile_id":"<uuid>"}'
# → data: { ws: { puppeteer: "ws://...", selenium: "127.0.0.1:xxxx" },
#           debug_port: "xxxx", webdriver: "<chromedriver path>" }
```

Then drive the browser with Playwright over CDP:

```js
const { chromium } = require('playwright');
const browser = await chromium.connectOverCDP('http://127.0.0.1:' + debug_port);
const ctx = browser.contexts()[0];
const page = ctx.pages()[0] ?? await ctx.newPage();
await page.goto('https://example.com');
```

Current macOS 148/149 kernels are regression-tested with `Network.enable` and a cookie-bearing
response. Playwright `connectOverCDP`, page enumeration/new pages, and raw CDP Network sessions are
supported on those builds. For an older or unverified kernel—especially a Windows build whose
release predates this gate—prefer the basic flow above and run the repository's
`verify:cdp-network` check before depending on Network events.

Launching a browser consumes the account's daily-open quota — launch deliberately, not
speculatively.

## Essential operations

All `POST` bodies are JSON (`-H 'Content-Type: application/json'`). Base URL `http://127.0.0.1:50325`.

### Browser lifecycle

```bash
POST /api/v2/browser-profile/start      '{"profile_id":"..."}'   # headless?, launch_args?, device_scale?, cdp_mask? ...
POST /api/v2/browser-profile/stop       '{"profile_id":"..."}'
POST /api/v2/browser-profile/stop-all   '{}'
GET  /api/v2/browser-profile/active?profile_id=...               # Active / Inactive
GET  /api/v1/browser/local-active                                # all running, with debug ports
POST /api/v2/browser-profile/open-url   '{"profile_id":"...","url":"https://..."}'  # tab in a RUNNING profile; does NOT auto-launch
```

### Profile management

```bash
POST /api/v2/browser-profile/list    '{"group_id":"...","name":"...","page":1,"limit":200}'
POST /api/v2/browser-profile/create  '{"group_id":"0","name":"...","user_proxy_config":{"proxy_soft":"no_proxy"}}'
POST /api/v2/browser-profile/update  '{"profile_id":"...", ...fields}'
POST /api/v2/browser-profile/delete  '{"profile_id":["..."]}'     # soft-delete to trash
GET  /api/v2/browser-profile/cookies?profile_id=...               # data.cookies is a JSON *string*; data.list is the array
POST /api/v1/user/regroup            '{"user_ids":["..."],"group_id":"..."}'
```

**Pagination**: `list` defaults to `page=1, limit=200` (max 1000) and returns `total`. If
`total > page*limit`, keep calling with `page+1` until every page is collected. For "operate on all
profiles in a group" tasks, gather all pages first, then act on every `profile_id` — never just the
first page.

### Groups and proxies

```bash
GET  /api/v1/group/list?group_name=...
POST /api/v1/group/create   '{"group_name":"..."}'
POST /api/v1/group/update   '{"group_id":"...","group_name":"..."}'
POST /api/v2/proxy-list/list    '{"page":1,"limit":50}'
POST /api/v2/proxy-list/create  '[{"type":"socks5","host":"1.2.3.4","port":"1080","username":"u","password":"p"}]'
POST /api/v2/proxy-list/update  '{"proxy_id":"...", ...fields}'
POST /api/v2/proxy-list/delete  '{"proxy_id":["..."]}'
POST /api/v1/proxies/check      '{"type":"http","host":"...","port":"..."}'   # → ok + latency + exit IP
```

Proxy `type` must be `http`, `https`, or `socks5`.

### Synchronizer (drive many windows at once — 群控/同步器)

Requires **at least 2 running browser windows** (launch them first).

```bash
POST /api/v2/sync/start           '{"sync_keyboard":true,"sync_mouse":true,"sync_scroll":true}'
POST /api/v2/sync/set-master      '{"profile_id":"..."}'
POST /api/v2/sync/navigate        '{"urls":["https://..."]}'          # 1 url → all windows; N urls → distributed
POST /api/v2/sync/type-text       '{"text":"same text for all"}'      # or {"texts":[...],"mode":"order|random"}
POST /api/v2/sync/manage-tabs     '{"action":"close_others|mirror_master"}'
POST /api/v2/sync/arrange-windows '{"action":"tile"}'                 # or {"action":"uniform_size","width":...,"height":...}
POST /api/v2/sync/status          '{}'
POST /api/v2/sync/stop            '{}'
```

Typical flow: launch N profiles → `sync/start` → `arrange-windows` tile → `set-master` →
operate the master window (by hand or CDP) while the rest follow → `sync/stop`.

## Full parameter reference

- [references/browser-profile.md](references/browser-profile.md) — start/stop/list/create/update/delete, cookies, cache clearing, trash
- [references/group-proxy.md](references/group-proxy.md) — groups, proxy CRUD, proxy check
- [references/sync.md](references/sync.md) — synchronizer endpoints and parameters
- [references/misc.md](references/misc.md) — extensions, members, account
