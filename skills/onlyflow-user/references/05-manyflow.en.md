# ManyFlow — workflows (UI)

Route: OnlyFlow web app, ManyFlow (`/manyflow`)  
Limits (workflows **with edges**): Start=0, Advance=2, Pro=4, Enterprise=unlimited.  
Editor: ~820 px.

## Node catalog

| Group | File |
|-------|------|
| Triggers | [`05-nodes/triggers.en.md`](05-nodes/triggers.en.md) |
| Logic / CRM | [`05-nodes/logic.en.md`](05-nodes/logic.en.md) |
| Responses | [`05-nodes/responses.en.md`](05-nodes/responses.en.md) |
| Integrations | [`05-nodes/integrations.en.md`](05-nodes/integrations.en.md) |

## Create / edit safely
1. Create Workflow → nodes → edges → Save.
2. Prefer **inactive** until the user confirms.
3. Deactivating may reload from the server and drop unsaved changes.
4. Organize the flow after linking nodes.

## Critical rules (menus)
- **`[of]`** → `officialResponse` buttons (max 3) or list (max 10) + Condition `whatsappInteractive` + sync. **Never** “type 1 / 2 / 3”.
- **`[no]`** Evolution → prefer `response` `interactive_buttons` / `interactive_list` + `whatsappInteractive` + sync. Always set `responseInteractiveTitle` (Evolution GO rejects buttons/list without a title: HTTP 400 `title is required`; short title, never copy the body). Numbered + `keywords` is fallback only.
- Heuristic: 1–3 → buttons; 4–10 → list; >10 → ask.
- Typebot/Webhook/FormFlow payload → `webhookCondition`.
- Blueprint: `recipes/recipe-manyflow-blueprint.md`.
- **Back** does not become a Condition output. **Wait for a reply** uses the **No reply** output, connected to Move contact or Distribute lead.
