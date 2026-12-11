# vault-mcp — Obsidian vault connector (read-only + AI chat inbox)

**Version:** `v1.2.0 · 2026-12-09` (see [CHANGELOG.md](CHANGELOG.md)). Client setup for saving chats: [clients/README.md](clients/README.md)

[Vault Cortex](https://github.com/aliasunder/vault-cortex) serving `/home/drew/wiki`
to remote MCP clients (claude.ai, ChatGPT, Grok) as a custom connector.

| Item | Value |
|------|-------|
| Image | `ghcr.io/aliasunder/vault-cortex:v1.3.0` (pinned by digest) |
| Container | `vault-mcp`, `restart: unless-stopped` |
| Local port | `127.0.0.1:8765` → container `8000` |
| Vault mount | `/home/drew/wiki:/vault:ro`, plus `/home/drew/wiki/inbox/ai-chats:/vault/inbox/ai-chats:rw` on top |
| Mode | `READONLY_MODE=false`, `MEMORY_ENABLED=false`, `DISABLED_TOOLS` = every write tool except `vault_write_note` (17 read tools + `vault_write_note`), fixed in `docker-compose.yml` |
| Writable | `inbox/ai-chats/` only. Writes anywhere else fail with `EROFS` (read-only filesystem) |
| Hidden folders | `private/`, `personal/`, `wiki-external-backups/`, each covered by an empty read-only tmpfs in the container |
| Readable | 727 notes (+ `.canvas`/`.base` files via file tools), as of 2026-12-08 |
| Index | named volume `vault-mcp_mcp_data` (not in the vault) |
| Public front | Tailscale **Funnel** `https://atlas.tail401605.ts.net` (443) → `127.0.0.1:8765` |
| Connector URL | `https://atlas.tail401605.ts.net/mcp` (OAuth; consent password = token) |

## Tailscale layout on Atlas (since 2026-12-08)

| Port | Mode | Target |
|------|------|--------|
| 443 | **Funnel (public)** | vault-mcp `127.0.0.1:8765` |
| 9443 | Serve, tailnet only | Hermes dashboard via mobile-proxy nginx `100.71.165.80:9119` → `127.0.0.1:9119` (moved from 443) |
| 8443 | not Tailscale | system nginx `n8n-tailscale` → n8n (untouched) |

Why through the mobile proxy: Hermes rejects any Host that isn't its bound host or
`dashboard.public_url`. The mobile proxy (`~/hermes-mobile-proxy/nginx.conf`) rewrites
Host to `127.0.0.1:9119`, so `https://atlas.tail401605.ts.net:9443/` loads.
Don't set `dashboard.public_url` instead: it turns on Hermes's login gate for every
caller, and World Atlas reads the session token from the dashboard HTML.
`hermes.drewbefree.com` is a different service (Cloudflare → hermes-webui `:9121`).

Unpublish: `tailscale funnel --https=443 off`.

## Operate

```bash
cd ~/GitHub/infra/vault-mcp
docker compose ps
docker compose logs -f
docker compose up -d          # apply .env / compose changes
grep '^MCP_AUTH_TOKEN=' .env | cut -d= -f2   # view token locally (do not paste anywhere public)
```

The token is both the static bearer token and the OAuth consent-page password.
Rotate: generate a new value with `openssl rand -hex 32`, replace it in `.env`,
`docker compose up -d`, then reconnect each client.

## Backups

| What | Where |
|------|-------|
| Compose, `.env.example`, README | this repo (git) |
| `.env` (token) | `~/backups/vault-mcp/env.<timestamp>` (dir 700, file 600, local only) |
| Tailscale Serve config before any change | `~/backups/vault-mcp/tailscale-serve.<timestamp>.json`; `*-pre-move.json` = Hermes on 443 only; `*-post-publish.json` = current layout. Roll back: `tailscale funnel --https=443 off; tailscale serve --https=9443 off; tailscale serve --bg --https=443 http://127.0.0.1:9119` (Hermes on 443 answered 400 before the move) |
| Vault | existing hourly snapshots, see `../obsidian/` (this service writes only to `inbox/ai-chats/`) |
| Search index | not backed up; rebuilt from the vault on start |

Before each change, `.env` and `docker-compose.yml` are copied to `~/backups/vault-mcp/` (`*-before-write` for v1.1.0). Take a fresh `.env` copy after rotating the token, and a fresh Serve snapshot before changing Serve or Funnel.

## Rules

- `.env` is gitignored and `chmod 600`. Never commit it.
- Do not change the vault mount to `:rw`. Syncthing owns `/home/drew/wiki`; notes written to
  `inbox/ai-chats/` sync to other devices through Syncthing like any other note.
- Keep write access to that one bind mount. To allow another folder, add another `:rw` bind mount, never widen the vault mount.
- `vault_write_note` can overwrite an existing note in `inbox/ai-chats/` (`overwrite: true`); nothing outside it.
- To hide another folder, add a matching tmpfs line in `docker-compose.yml`, run `docker compose up -d`,
  and confirm with `vault_search_by_folder`. First check that no symlink elsewhere in the vault points into it.
- Upgrade by changing tag **and** digest together after reading upstream `CHANGELOG.md`.
