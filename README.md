<div align="center">

<img src="frontend/public/icon-512.png" width="96" height="96" alt="Docket icon">

# Docket

**A self-hosted tracker for the work on all your products, with an API your AI assistant can use.**

[![Latest release](https://img.shields.io/github/v/release/OddOmens/Docket?style=flat-square&color=000000)](https://github.com/OddOmens/Docket/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/OddOmens/Docket/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/OddOmens/Docket/actions/workflows/ci.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-000000?style=flat-square)](LICENSE)
[![Image on GHCR](https://img.shields.io/badge/image-ghcr.io%2Foddomens%2Fdocket-000000?style=flat-square&logo=docker&logoColor=white)](https://github.com/OddOmens/Docket/pkgs/container/docket)

[Run it](#run-it) · [Connect Claude](#connect-claude-mcp) · [REST API](#rest-api) · [Configuration](#configuration) · [Security](#security) · [Changelog](CHANGELOG.md)

<br>

<img src="docs/screenshots/home.png" alt="Docket's home screen: open, in-progress and urgent counts, items that need attention and items due soon, with products grouped in the sidebar" width="900">

</div>

<br>

Apps, sites, servers, tools, games: one person, many products, one place for every feature, bug and chore. A board, a calendar, a filterable list, and a REST API plus an MCP server so Claude (or any MCP client) can read and update your tracker with a token you can revoke.

## Highlights

| | |
| --- | --- |
| 🗂️ **Products** | A short key (`PLN`), a status (planning, active, beta, maintenance, paused, deprecated, archived), an icon, colour, current version and links. Group them under your own sidebar headings and drag them around; a heading opens an overview, board and list for a whole product family. Archived products leave the everyday views but keep their history. |
| ✅ **Items** | Features, bugs, tasks, improvements, chores and ideas, numbered per product (`PLN-12`), with status (backlog → to do → in progress → in review → done, or cancelled), severity, labels, start and due dates, a milestone, a Markdown body with checklists, comments and a full change history that says who changed what (you, or the API token's name, such as "Claude"). |
| 📥 **Inbox** | Capture now, decide later: items without a product (`IN-3`) wait in the inbox. |
| 📋 **Views** | A home overview (urgent, due soon, in progress, recent changes), a board across every product or one, a filterable list, a calendar of due dates and milestones, and milestones with progress. |
| 🤖 **API and MCP** | Everything the web app does with products and items is a REST API, and `/mcp` speaks the Model Context Protocol. |
| 🔒 **Safe by default** | Argon2id passwords, optional two-factor codes, a one-time setup code, sign-in limits, read-only or read-write API tokens, a trash, and a daily database snapshot. |

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/board.png" alt="The board: backlog, to do, in progress and in review columns with cards for several products"></td>
    <td width="50%"><img src="docs/screenshots/item.png" alt="An item open beside the board: Markdown description with a checklist, comments, and status, severity, milestone and labels"></td>
  </tr>
  <tr>
    <td align="center"><sub>The board, across every product or one</sub></td>
    <td align="center"><sub>An item with its checklist, comments and history</sub></td>
  </tr>
</table>

### Part of a family

Docket is one of three self-hosted apps from Odd Omens that are made to work together.

| | App | For |
| --- | --- | --- |
| 📝 | [Quire](https://github.com/OddOmens/Quire) | Notes and documents, as plain Markdown files |
| 🗄️ | [Coffer](https://github.com/OddOmens/Coffer) | Files, sharing and encrypted backups |
| ✅ | **Docket** | Tracking the work on your products |

## Run it

**You need** Docker with Compose on any Linux machine (x86-64 or ARM64). Docket is for one person: a single account, with API tokens for scripts and AI assistants.

```sh
cp .env.example .env            # optional
docker compose up -d --build
docker compose logs docket      # look for the setup code
```

Open `http://127.0.0.1:8200`. Docker publishes the port on this machine only; reach it from other devices through Tailscale Serve or a reverse proxy, or set `DOCKET_BIND` in `.env`. Enter the setup code from the log, your name and a password. For unattended installs, set `DOCKET_PASSWORD` (and optionally `DOCKET_NAME`) on the first start instead.

Prefer the published image (x86-64 and ARM64)? Set `DOCKET_VERSION=0.1.1` in `.env` and run `docker compose pull && docker compose up -d` instead of building.

Behind a proxy, set `DOCKET_TRUSTED_PROXIES` so Docket sees real client addresses, and if you reach it at your own domain (not an IP address, `localhost` or a `*.ts.net` name), add that name to `DOCKET_HOSTS`. Set `TZ` so "today", "overdue" and "due this week" match your day.

<details>
<summary><b>Forgot your password</b></summary>

```sh
docker compose stop docket
docker compose run --rm docket reset-account
docker compose start docket
docker compose logs docket      # new setup code
```

This removes the account, its sessions and every API token. Products and items stay.

</details>

## Connect Claude (MCP)

1. In Docket, open **Settings → API & MCP** and create a token (it asks for your password). Choose **Read and write** to let Claude add and change items, or **Read only** to let it look.
2. Copy the token (it's shown once) and add the server to Claude Code:

   ```sh
   claude mcp add --transport http docket https://docket.example.ts.net/mcp \
     --header "Authorization: Bearer dkt_…"
   ```

   Use the address you open Docket at. Any MCP client that supports Streamable HTTP and a bearer header works the same way.

<details>
<summary><b>All MCP tools</b></summary>

| Tool | What it does |
| --- | --- |
| `overview` | Today's date, every product with open counts, urgent items, due soon, in progress |
| `list_products`, `get_product` | Products, their keys, status, counts and milestones |
| `create_product`, `update_product` | Add a product or change its status, version, group, links… |
| `list_items` | Find items by product or sidebar section, status, type, severity, label, milestone, words, due date |
| `get_item` | One item with its body, comments and history |
| `create_item`, `create_items` | Add one item, or up to 50 at once |
| `update_item` | Change any field, append to the body, add or remove labels, move to another product |
| `add_comment` | Leave a progress note on an item |
| `delete_item` | Move an item to the trash (restorable for 30 days) |
| `list_milestones`, `create_milestone`, `update_milestone` | Releases and goals |
| `list_labels`, `recent_activity` | Labels in use; what changed lately |

</details>

A read-only token only sees the tools that read. Tokens can never reach your account, sessions, other tokens, or delete a product; changing your password revokes them all.

## REST API

Send a token as `Authorization: Bearer dkt_…` (or use the web session). All bodies are JSON.

```sh
curl -H "Authorization: Bearer $DOCKET_TOKEN" "http://127.0.0.1:8200/api/items?product=PLN&open=1&severity=high,critical"
curl -H "Authorization: Bearer $DOCKET_TOKEN" -H "Content-Type: application/json" \
  -d '{"product":"PLN","title":"Subtitles drift after seek","type":"bug","severity":"high","labels":["playback"]}' \
  http://127.0.0.1:8200/api/items
```

<details>
<summary><b>All endpoints</b></summary>

| Method and path | |
| --- | --- |
| `GET /api/meta` | The allowed statuses, types and severities |
| `GET /api/overview` | Home screen data |
| `GET/POST /api/products`, `GET/PATCH /api/products/{key}` | Products |
| `POST /api/products/order` | Sidebar order, each product's section, and the order of section headings |
| `GET /api/groups`, `POST /api/sections`, `PATCH/DELETE /api/sections/{name}` | Sidebar section headings |
| `GET /api/items?product=&section=&status=&type=&severity=&label=&milestone=&q=&open=1&closed=1&overdue=1&dueFrom=&dueTo=&sort=&limit=&offset=` | Find items (`product=IN` for the inbox; lists take commas) |
| `POST /api/items`, `GET/PATCH/DELETE /api/items/{ref}` | One item (`DELETE` moves it to the trash) |
| `POST /api/items/{ref}/restore` | Bring it back from the trash |
| `GET/POST /api/items/{ref}/comments`, `PATCH/DELETE /api/comments/{id}` | Comments |
| `GET/POST /api/milestones`, `PATCH/DELETE /api/milestones/{id}` | Milestones |
| `GET /api/labels`, `GET /api/activity?product=&section=`, `GET /api/calendar?from=&to=`, `GET /api/search?q=` | The rest |

</details>

Item fields: `product`, `type`, `title`, `body`, `status`, `severity`, `labels`, `startDate`, `due`, `milestone`, `position`; on `PATCH` also `appendBody`, `addLabels`, `removeLabels`. Errors come back as `{"error": "…"}` with a 4xx status.

## Configuration

| Variable | Default | |
| --- | --- | --- |
| `DOCKET_DATA_DIR` | `./data` | Database and daily snapshots |
| `DOCKET_LISTEN` | `127.0.0.1:8200` (`:8080` in the image) | Address to serve on |
| `DOCKET_BIND`, `DOCKET_PORT` | `127.0.0.1`, `8200` | Compose: where the port is published |
| `DOCKET_TRUSTED_PROXIES` | | CIDR ranges allowed to set `X-Forwarded-For` |
| `DOCKET_HOSTS` | | Names you open Docket at besides IP addresses, `localhost` and `*.ts.net` (e.g. `docket.example.com`, `*.example.com`); others are refused |
| `DOCKET_TRASH_DAYS` | `30` | How long deleted items can be restored |
| `DOCKET_SNAPSHOTS` | `7` | Daily database copies kept in `data/snapshots/` (0 turns them off) |
| `DOCKET_PASSWORD`, `DOCKET_NAME` | | Create the account on first start, without the setup code |
| `TZ` | `UTC` | Time zone for dates |

## Backups

Everything is in `DOCKET_DATA_DIR/docket.db`. Docket keeps a copy of it each day in `data/snapshots/` (the last 7), but those sit on the same disk: back up the whole data folder somewhere else too. To restore, stop Docket and put a snapshot in place of `docket.db`.

## Security

| What | How |
| --- | --- |
| Sign-in | One owner account, created with a one-time setup code from the server log. Argon2id password hashes, optional two-factor codes (TOTP) with single-use recovery codes, and lockouts after repeated wrong guesses. |
| Sessions and tokens | Random 256-bit values; only their SHA-256 hashes are stored. API tokens are read-only or read-write, need your password to create, and can't touch the account, sessions or other tokens. |
| Browser | CSRF checks on every write, a strict Content Security Policy, sanitised Markdown, and a Host allowlist that blocks DNS rebinding. |
| Container | Non-root, read-only file system, no capabilities, published on 127.0.0.1 only by default. |
| In transit | Docket itself speaks plain HTTP on its local port. Put it behind HTTPS with TLS 1.3 for anything beyond this machine. Tailscale Serve does this for you and negotiates the hybrid post-quantum key exchange X25519MLKEM768 with current browsers. |
| At rest | The database is **not** encrypted on disk: anyone who can read the data folder can read your items. Keep it on an encrypted disk if that matters. |

[SECURITY.md](SECURITY.md) has the details, a deployment checklist and how to report a problem privately.

## Development

Docker and Node are all you need; Go runs in a container.

```sh
make test     # Go tests
make run      # build everything and serve on 127.0.0.1:8200 with ./data (setup code in the output)
make dev      # Vite on 127.0.0.1:5173 with hot reload, proxying /api to make run
```

The backend is Go (standard library HTTP, SQLite through modernc.org/sqlite, no cgo); the web app is React, Vite, Tailwind and shadcn/ui, embedded in the binary.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[AGPL-3.0](LICENSE) © Odd Omens LLC
