# vault-mcp changelog

Format: `v{major}.{minor}.{patch} · YYYY-MM-DD` (see `wiki/docs/workflows/versioning.md`).

## v1.2.0 · 2026-12-09

**Added:** client setup for saving chats to the vault (`clients/`).
- Claude skill `save-chat-to-vault` (`clients/claude-skill/save-chat-to-vault/SKILL.md`; build the upload zip as `clients/README.md` describes).
- Paste-in custom instructions for ChatGPT and Grok (`clients/custom-instructions.md`, 1,128 characters).
- One shared note format: `inbox/ai-chats/YYYY-MM-DD-<app>-<topic>.md`, properties `title`/`source`/`date`/`tags`/`status`, sections Summary / Key details / Action items / Open questions, never overwrite another note, no secrets.

**Verified:** a sample note in this format was written through `vault_write_note`; the frontmatter rendered correctly and a second write to the same path was refused ("note already exists"). The sample was deleted. No server changes.

## v1.1.0 · 2026-12-09

**Added:** AI chat inbox. Claude, ChatGPT and Grok can save notes to `inbox/ai-chats/` with `vault_write_note`.
- New host folder `/home/drew/wiki/inbox/ai-chats` (drew:drew 775), bind-mounted `:rw` on top of the read-only vault.
- `READONLY_MODE=false`. `DISABLED_TOOLS` hides the other 13 write tools (patch, replace, span edits, insert, delete, move, properties, tasks, file write/delete/move). `MEMORY_ENABLED=false` is unchanged.
- Write-mode settings are now fixed in `docker-compose.yml` rather than read from `.env`.
- `private/`, `personal/` and `wiki-external-backups/` stay hidden.

**Verified (public URL, with token):** 18 tools (17 read + `vault_write_note`). A write to `inbox/ai-chats/` landed on disk as `.md`. Writes to `projects/`, `inbox/`, the vault root, `private/` and a `../` path were refused with `EROFS`. The test note was then removed.

## v1.0.0 · 2026-12-08

**Added:** read-only Vault Cortex `v1.3.0` connector (digest-pinned) published through Tailscale Funnel at `https://atlas.tail401605.ts.net/mcp`. Vault mounted `:ro`, `READONLY_MODE=true`, `MEMORY_ENABLED=false`. `private/`, `personal/` and `wiki-external-backups/` hidden with read-only tmpfs masks. Hermes's tailnet Serve moved from `:443` to `:9443`.
