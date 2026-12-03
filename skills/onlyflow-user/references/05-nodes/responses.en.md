# ManyFlow — Responses

Types: `response` | `officialResponse` | `instagramResponse` | `messengerResponse`

## Menu rule
| Instance | How to build |
|----------|--------------|
| **`[of]`** Cloud | Buttons (max 3) or list (max 10) via `officialResponse` + Condition `whatsappInteractive` + sync. **Never** “type 1/2/3”. |
| **`[no]`** Evolution | Prefer `response` `interactive_buttons` (≤3) or `interactive_list` (≤10) + `whatsappInteractive` + sync. Optional `responseInteractiveTitle` (if empty, do not repeat body). Numbered + `keywords` is fallback only. |

Heuristic: 1–3 → buttons; 4–10 → list; >10 → ask.

## response — Evolution WhatsApp `[no]`
- `responseType`: text/media + **`interactive_buttons`** | **`interactive_list`**
- `content` = body; `responseInteractiveTitle` = optional bold title (do not duplicate body)
- Buttons: `responseButtons` (max 3); list: `responseListButtonText` + `responseListSections` (max 10)
- Then: Condition `whatsappInteractive` + sync

## officialResponse — Official WhatsApp `[of]`
- Cloud `[of]` instance
- Types: `text` | `image_caption` | `video` | `file` | `location`
- Buttons: `interactive_*` → `officialButtons` (max 3)
- List: `interactive_list` → `officialListSections` (max 10)
- CTA URL: `interactive_cta_*`
- Then: Condition `whatsappInteractive` + sync

## instagramResponse — Instagram DM
- `text` | `image` | `video` | `quick_replies` | `postback`
- Postback → Condition `instagramPostback` + sync

## messengerResponse — Messenger
- After `messengerDmTrigger`
