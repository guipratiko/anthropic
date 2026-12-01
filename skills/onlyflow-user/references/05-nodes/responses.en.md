# ManyFlow — Replies (`references/05-nodes/responses`)

Types: `response` | `officialResponse` | `instagramResponse` | `messengerResponse`

## Menu rule (read first)

| Instance | How to build a menu |
|----------|---------------------|
| WhatsApp **`[of]`** Cloud | Interactive **buttons (max 3)** or interactive **list (max 10 rows)** + Condition `whatsappInteractive` + sync. **Never** “type 1/2/3”. |
| WhatsApp **`[no]`** Evolution | Numbered text + Condition exact `keywords`. |

Heuristic `[of]`: 1–3 → buttons; 4–10 → list; >10 → ask user.

## response (Evolution)
Text/media types; numbered menus **only** on `[no]`.
Use **`responseInstanceId`** (Evolution `[no]`). MCP requires it (or inherits workflow/trigger). Not `instanceId` on this node.

## officialResponse (Cloud)
- **`responseInstanceId`** Cloud `[of]` **required** (MCP validates).
- Buttons max **3** (`interactive_*` + `officialButtons`).
- List max **10** rows (`interactive_list` + `officialListSections`).
- Then Condition `whatsappInteractive` + sync. Never numbered menus on official.

## instagramResponse / messengerResponse
As before (postback → `instagramPostback`; Messenger after its trigger).
