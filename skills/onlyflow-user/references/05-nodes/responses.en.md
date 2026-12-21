# ManyFlow — Responses

Types: `response` | `officialResponse` | `instagramResponse` | `messengerResponse`

## Menu rule
| Instance | How to build |
|----------|--------------|
| **`[of]`** Cloud | Buttons (max 3) or list (max 10) via `officialResponse` + Condition `whatsappInteractive` + sync. **Never** “type 1/2/3”. |
| **`[no]`** Evolution | Prefer `response` `interactive_buttons` (≤3) or `interactive_list` (≤10) + `whatsappInteractive` + sync. Always set `responseInteractiveTitle` (Evolution GO rejects buttons/list without a title: HTTP 400 `title is required`; short title, never copy the body). Numbered + `keywords` is fallback only. |

Heuristic: 1–3 → buttons; 4–10 → list; >10 → ask.

## response — Evolution WhatsApp `[no]`
- `responseType`: text/media + **`interactive_buttons`** | **`interactive_list`**
- `content` = body; `responseInteractiveTitle` = bold title, required by Evolution GO for buttons/list (do not duplicate body)
- Buttons: `responseButtons` (max 3); list: `responseListButtonText` + `responseListSections` (max 10)
- Then: Condition `whatsappInteractive` + sync
- A button or list row marked **Back** (`isBackButton`) gets no condition output

## officialResponse — Official WhatsApp `[of]`
- Cloud `[of]` instance
- Types: `text` | `image_caption` | `video` | `file` | `location`
- Buttons: `interactive_*` → `officialButtons` (max 3)
- List: `interactive_list` → `officialListSections` (max 10)
- CTA URL: `interactive_cta_*`
- Then: Condition `whatsappInteractive` + sync
- A button or list row marked **Back** (`isBackButton`) gets no condition output

## instagramResponse — Instagram DM
- `text` | `image` | `video` | `quick_replies` | `postback`
- Postback → Condition `instagramPostback` + sync
- **Back** (`isBackButton`) gets no condition output

## messengerResponse — Messenger
- After `messengerDmTrigger`
