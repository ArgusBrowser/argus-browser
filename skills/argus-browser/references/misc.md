# Extensions, marketplace, members, account

Base URL `http://127.0.0.1:50325`. Success = `code === 0`.

Several of these proxy to the Argus cloud and require the desktop app to be **logged in**; when
logged out they return a well-formed empty list (not an error) — treat an unexpected empty list as
"possibly logged out", not "definitely none".

## Extensions

### GET /api/v1/extensions

No params. → `{ list: [{ id, dir, enabled }] }` — locally installed extension directories.

### POST /api/v1/extensions

`{ name (required) }` — records extension metadata. Real installs go through the desktop UI.

### GET /api/v2/category/list

Extension categories (cloud-backed). Query: `category_id?`, `page?`, `limit?` (default 10, max 100).
→ `{ list: [{ category_id, category_name, remark, extension_count }], page, page_size }`

## Marketplace (profile templates)

### GET /api/v1/marketplace

Query: `category?`, `search?`. → `{ list: [{ template_id, ... }] }` (cloud-backed).

### POST /api/v1/marketplace/import

`{ template_id (required) }` — imports a template into the account.

## Members / account

### GET /api/v1/members

No params. → `{ list: [{ user_id, ... }] }` — team members (cloud-backed).

### GET /api/v1/account/me

No params. → `{ user_id: "local", team_id: "local", role: "admin", mode: "local" }` — a local stub
(the Local API has no real auth); useful only as a liveness probe.

## Service status

### GET /status

No params. → `{ code: 0 }` when the Local API is up. Use as the preflight check.
