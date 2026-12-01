# ManyFlow — Responses

Types covered in this plugin: `officialResponse` | `instagramResponse` | `messengerResponse`

## Official WhatsApp `[of]` menus
- **Interactive buttons** (max 3) **or** **interactive list** (max 10 rows)
- Then: Condition `whatsappInteractive` + sync
- **Never** “type 1 / 2 / 3”
- Heuristic: 1–3 → buttons; 4–10 → list; >10 → ask

## officialResponse — Official WhatsApp
- Cloud `[of]` instance
- Types: `text` | `image_caption` | `video` | `file` | `location`
- Buttons: `interactive_*` → `officialButtons` (max 3)
- List: `interactive_list` → `officialListSections` (max 10)
- CTA URL: `interactive_cta_*`

## instagramResponse — Instagram DM
- `text` | `image` | `video` | `quick_replies` | `postback`
- Postback → Condition `instagramPostback` + sync

## messengerResponse — Messenger
- After `messengerDmTrigger`
