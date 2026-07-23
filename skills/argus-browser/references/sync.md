# Synchronizer endpoints (同步器 / 群控)

Drive many open browser windows at once: one **master** window is operated (by the user or via CDP)
and every other running window mirrors keyboard / mouse / scroll input.

Base URL `http://127.0.0.1:50325`. All are POST with JSON bodies. Success = `code === 0`.

**Requires at least 2 running browser windows** — `sync/start` errors otherwise. Launch profiles
with `/api/v2/browser-profile/start` first.

## POST /api/v2/sync/start

| field | type | notes |
|---|---|---|
| `sync_keyboard` | bool | default on |
| `sync_mouse` | bool | default on |
| `sync_scroll` | bool | default on |

Only passed keys change the saved config. → current status (connected window count, master, config).

## POST /api/v2/sync/stop

No params. → `{ stopped: true }`

## POST /api/v2/sync/status

No params. → status plus `displays: [{ id, index, label, primary }]` (for arrange-windows targeting).

## POST /api/v2/sync/set-master

`{ profile_id | profile_no }` — which window others follow.

## POST /api/v2/sync/navigate

| field | type | notes |
|---|---|---|
| `urls` | string[] or string | required. One URL → every window navigates there. Multiple URLs → distributed across windows |
| `open_in_current` | bool | open in the current tab (default) vs new tabs |

## POST /api/v2/sync/type-text

Either:
- `{ text: "same for all", delay_ms? }` — every window types the same text, or
- `{ texts: ["a","b","c"], mode: "order" | "random", delay_ms? }` — each window gets its own text.

## POST /api/v2/sync/manage-tabs

`{ action: "close_others" | "mirror_master" }`
- `close_others` — every window keeps only its active tab.
- `mirror_master` — every window's tabs are made identical to the master's.

## POST /api/v2/sync/arrange-windows

- `{ "action": "tile", "display_id"?: number }` — tile all windows in a grid.
- `{ "action": "uniform_size", "width": number, "height": number }` — same size for every window.

## Typical flow

1. Launch N profiles (`browser-profile/start`, one call each).
2. `sync/start` → `sync/arrange-windows {"action":"tile"}`.
3. `sync/set-master` on the window to operate.
4. Operate the master (manually or via CDP on its `debug_port`); others follow live.
5. Use `sync/navigate` / `sync/type-text` for one-shot bulk actions (these do not need a master).
6. `sync/stop` when done.
