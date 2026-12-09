# vault-mcp — read-only Obsidian vault connector

[Vault Cortex](https://github.com/aliasunder/vault-cortex) serving `/home/drew/wiki`
to remote MCP clients (claude.ai, ChatGPT, Grok) as a custom connector.

| Item | Value |
|------|-------|
| Image | `ghcr.io/aliasunder/vault-cortex:v1.3.0` (pinned by digest) |
| Container | `vault-mcp`, `restart: unless-stopped` |
| Local port | `127.0.0.1:8765` → container `8000` |
| Vault mount | `/home/drew/wiki:/vault:ro` |
| Mode | `READONLY_MODE=true`, `MEMORY_ENABLED=false` (17 read tools, no write tools) |
| Index | named volume `vault-mcp_mcp_data` (not in the vault) |
| Public front | Tailscale Funnel → `PUBLIC_URL` in `.env` |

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

## Rules

- `.env` is gitignored and `chmod 600`. Never commit it.
- Do not change the vault mount to `:rw`. Syncthing owns `/home/drew/wiki`.
- Upgrade by changing tag **and** digest together after reading upstream `CHANGELOG.md`.
