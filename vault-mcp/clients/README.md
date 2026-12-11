# Client setup: saving chats to the vault

Claude, ChatGPT and Grok connect to `https://atlas.tail401605.ts.net/mcp` and can write notes
to `inbox/ai-chats/` only (see `../README.md`). The server can't see chats; an app saves a note
only when it calls `vault_write_note`. These files tell each app when and how to do that, using
one shared note format.

| App | What to install | Where |
|-----|-----------------|-------|
| Claude | Skill `save-chat-to-vault` | Settings → Capabilities → Skills → upload `save-chat-to-vault.zip` |
| ChatGPT | Text block from `custom-instructions.md` (`<app>` = `chatgpt`) | Settings → Personalization → Custom instructions |
| Grok | Text block from `custom-instructions.md` (`<app>` = `grok`) | Settings → Customize |

For all three, also set **`vault_write_note` → Always allow** in the app's connector settings,
so saves don't stop for an approval prompt each time.

Build the Claude upload zip:

```bash
cd ~/GitHub/infra/vault-mcp/clients/claude-skill
zip -r save-chat-to-vault.zip save-chat-to-vault
```

## Note format (all apps)

- Path: `inbox/ai-chats/YYYY-MM-DD-<app>-<topic>.md`, never overwriting another note
- Properties: `title`, `source` (`claude` / `chatgpt` / `grok`), `date`, `tags` (`ai-chat` + topics), `status: inbox`
- Sections: Summary, Key details, Action items, Open questions
- No secrets; `[redacted]` instead

## Limits

"Automatic" means the app's model decides a chat is worth saving at its end. It's usually right
but not guaranteed, so "save this" is the reliable trigger. Notes land in `inbox/ai-chats/` and
sync to other devices through Syncthing. Triage them from there in Obsidian.
