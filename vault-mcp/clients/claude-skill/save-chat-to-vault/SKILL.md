---
name: save-chat-to-vault
description: Save a summary of the current chat as a note in Drew's Obsidian vault through the vault connector's vault_write_note tool, in inbox/ai-chats/. Use when Drew says "save this", "save to vault", "log this chat", "save chat" or similar, and also at the natural end of a substantial chat that produced decisions, plans, research findings, code or instructions worth keeping.
---

# Save chat to vault

Write one Markdown note per chat to Drew's Obsidian vault using the vault connector
(Vault Cortex). The connector can write **only** to `inbox/ai-chats/`; every other path is
refused, so never try another folder.

## When to save

- **On request:** "save this", "save to vault", "log this chat", "save chat", "put this in Obsidian".
- **Automatically:** when a substantial chat reaches a natural end (Drew wraps up, says thanks/done,
  or a plan, decision, research result, code or how-to has been produced), save it without asking,
  then say where it went.
- **Skip:** small talk, quick one-line answers, and chats Drew asks not to save.

## Path

`inbox/ai-chats/YYYY-MM-DD-claude-<topic>.md`

- `YYYY-MM-DD` = today's date. If you don't know it for sure, ask once.
- `<topic>` = 2–6 lowercase words joined by hyphens, no special characters (e.g. `atlas-vault-connector-setup`).
- Never overwrite another note. Call `vault_write_note` with `overwrite: false`. If the path exists,
  add `-2`, `-3`, … before `.md` and try again.
- Saving the same chat again later: overwrite **only** the note you created earlier in this chat
  (`overwrite: true`, same path).

## Properties

Pass these in the tool's `properties` argument, not as a `---` block in the body:

```yaml
title: <short human title>
source: claude
date: YYYY-MM-DD
tags: [ai-chat, <1-4 topic tags>]
status: inbox
```

## Body template

```markdown
# <title>

## Summary
- 3–6 bullets: what the chat was about and what came out of it

## Key details
- Decisions, facts, commands, settings, links — the things worth finding again

## Action items
- [ ] Next steps for Drew (omit the section if none)

## Open questions
- Unresolved points (omit if none)
```

Add a `## Code` or `## Excerpts` section only for short snippets that matter; summarize rather
than pasting the whole conversation.

## Rules

- **Never save secrets:** passwords, API keys, tokens, private keys, recovery codes, full card or
  account numbers. Write `[redacted]` instead.
- Write in plain, factual language. Note uncertainty where it exists.
- After saving, reply with one line: `Saved to inbox/ai-chats/<file>.md`.
- If `vault_write_note` isn't available, say the vault connector needs to be connected/refreshed;
  don't claim the note was saved.
