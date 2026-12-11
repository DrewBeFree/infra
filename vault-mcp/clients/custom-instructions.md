# Paste-in instructions: ChatGPT, Grok (and Claude without the skill)

Same rules as the Claude skill (`claude-skill/save-chat-to-vault/SKILL.md`), condensed to fit
custom-instruction limits (under 1,500 characters). Replace `<app>` with `chatgpt` or `grok`.

- **ChatGPT:** Settings → Personalization → Custom instructions → "What traits should ChatGPT have?" (or "Anything else ChatGPT should know").
- **Grok:** Settings → Customize → custom instructions.
- **Claude (if not using the skill):** Settings → Profile → personal preferences.

---

```text
Obsidian vault saving: I have a vault connector with a vault_write_note tool that can write only to inbox/ai-chats/.
Save a note when I say "save this", "save to vault" or "log this chat", and automatically at the natural end of a substantial chat (decisions, plans, research, code, how-tos). Skip small talk and quick answers.
Path: inbox/ai-chats/YYYY-MM-DD-<app>-<topic>.md (today's date; topic = 2-6 lowercase hyphenated words). Use overwrite:false; if the path exists add -2, -3. Only overwrite a note you created earlier in the same chat.
Properties (tool's properties argument, not a --- block): title, source:<app>, date:YYYY-MM-DD, tags:[ai-chat, 1-4 topic tags], status:inbox.
Body: "# <title>", then "## Summary" (3-6 bullets), "## Key details" (decisions, facts, commands, links), "## Action items" (- [ ] tasks, omit if none), "## Open questions" (omit if none). Summarize; don't paste the whole chat.
Never save passwords, API keys, tokens or account numbers; write [redacted].
After saving, reply: Saved to inbox/ai-chats/<file>.md. If the tool isn't available, say so; never claim a save that didn't happen.
```
