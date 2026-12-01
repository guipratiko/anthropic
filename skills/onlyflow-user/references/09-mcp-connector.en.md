# MCP connector (outside this directory plugin)

This Claude directory plugin is **skill-only** (UI guidance). It does **not** include an MCP connector.

If you later need API access (list instances, create workflows via API, etc.), that is a **separate** setup under Account → Connectors (`https://onlyflow.com.br/conta/connectors`), outside this directory package. In this plugin, **always prefer the web UI**.

## What this plugin does

| Need | Use |
|------|-----|
| Explain UI, Menu → route → tab, ManyFlow rules | **Skill** `onlyflow-user` |
| Create template / flow / report | **Artifact** (recipes) for the user to apply in the browser |
| Connect WhatsApp / Instagram | **UI only** at `/gerenciador-conexoes` |
| Dispatches and sending | **UI only** in the OnlyFlow app (this plugin does not send messages) |

## Safety

- Do not ask for WhatsApp/Instagram passwords or tokens.
- Do not start live campaigns without explicit user confirmation in the UI.
- Do not invent routes or buttons that are not in the app.
