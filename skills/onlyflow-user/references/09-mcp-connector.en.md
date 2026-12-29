# OnlyFlow server declared by this plugin

This plugin declares the OnlyFlow server named `onlyflow`.

When the plugin is enabled, Claude asks to connect that server. The user signs in on the OnlyFlow login page and authorizes access. The skill does not ask for a password, token, or key.

| Need | Use |
|------|-----|
| Explain UI / ManyFlow / Meta templates | This skill |
| Connect Official WhatsApp / Instagram | Meta UI at `/gerenciador-conexoes` |
| Read account data after sign-in | Declared server `onlyflow` |
| Read and answer Chat conversations | Server `onlyflow`: `list_contacts` (`awaitingReplyOnly`) → `get_conversation_messages` → `reply_to_conversation` / `send_audio_to_conversation` / `send_media_to_conversation` / `send_interactive_to_conversation`. Audio, buttons and lists: WhatsApp `[of]` and `[no]`. **Never through the browser** |
| Move a Chat card to another column | Server `onlyflow`: `list_columns` → `move_contact_column` (column id or name). **Never through the browser** |
| Send a message or start a campaign | Declared server `onlyflow`, only with explicit user confirmation |
| Build campaigns from recipient lists | Only the user in the web app UI |
