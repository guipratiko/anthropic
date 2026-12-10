# Official WhatsApp (Cloud / Meta) — UI

Route: **Connections** → `/gerenciador-conexoes`  
App: OnlyFlow web app, Connections (`/gerenciador-conexoes`)

This directory plugin covers **only Official Cloud WhatsApp** (`[of]`) via Meta’s Business API.

## Connect Official WhatsApp `[of]`

1. Open `/gerenciador-conexoes`
2. Start **Embedded Signup** (Meta/Facebook popup)
3. Finish until the WABA and phone number are linked
4. Use for Meta templates, ManyFlow (official reply / interactive buttons) and CRM

Notes:
- **Start plan: 0 official** (blocked) — confirm the user’s plan
- The Meta popup runs only in the OnlyFlow browser
- Never ask for Facebook/WhatsApp passwords

## Notes
- Connecting Evolution `[no]` (QR) and campaigns with caller-supplied recipient lists: user operates in the app UI; this plugin **does not** document phone lists.
- ManyFlow menus on `[no]` (clickable buttons/list): see `05-nodes/responses` and `05-manyflow`.
