# Group & proxy endpoints

Base URL `http://127.0.0.1:50325`. Success = `code === 0`.

## Groups

### GET /api/v1/group/list

Query: `group_name` (substring filter), `page` (default 1), `page_size` (default 50, max 2000).
→ `{ list: [{ group_id, group_name, remark }], page, page_size }`

When the user names a group ("put it in the TikTok group"), resolve the name to `group_id` here first.

### POST /api/v1/group/create

`{ group_name (required), remark? }` → `{ group_id, ... }`

### POST /api/v1/group/update

`{ group_id (required), group_name?, remark? }`

## Proxies

Supported `type`: `http`, `https`, `socks5`.

### POST /api/v2/proxy-list/list

`{ page? (default 1), limit? (default 50, max 200), proxy_id?: string[] }`
→ `{ list: [{ proxy_id, type, host, port, username, password, proxy_url, remark, ... }], total, page, page_size }`

### POST /api/v2/proxy-list/create

Body is a **top-level array** (a single object also works):

```json
[{ "type": "socks5", "host": "1.2.3.4", "port": "1080",
   "username": "u", "password": "p", "proxy_url": "https://refresh.example.com", "remark": "note" }]
```

`host` + `port` required per item. → `{ proxy_id: ["<id>", ...] }`

### POST /api/v2/proxy-list/update

`{ proxy_id (required), ...fields }` — only passed fields change.

### POST /api/v2/proxy-list/delete

`{ proxy_id: ["<id>", ...] }` — profiles that used a deleted proxy fall back to no proxy.

### POST /api/v1/proxies/check

`{ type, host, port, username?, password? }` — probes connectivity.
→ `{ ok: true|false, latency_ms, ip, country, ... }` (exit IP and geo when reachable).

Legacy v1 equivalents also exist (`GET /api/v1/proxies` list with `?search=`, `POST /api/v1/proxies`
single create) — prefer the v2 `proxy-list` family above.
