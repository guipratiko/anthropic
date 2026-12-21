# ManyFlow — Logic / CRM

Types: `condition` | `webhookCondition` | `delay` | `moveContact` | `addLabel` | `splitLead` | `distributeLead` | `end`

## condition
- Useful modes here: `anyMessage` | `instagramPostback` | `whatsappInteractive` | `instagramFollower` | `hasCrmLabel`
- Clickable menus → `whatsappInteractive` + sync (`officialResponse` **or** Evolution `response` `interactive_buttons`/`interactive_list`).
- **`[of]`**: **never** “type 1/2/3”. **`[no]`**: prefer buttons/list; numbered + `keywords` is fallback only.
- **Wait for a reply**: on keywords, any message, Instagram buttons and WhatsApp buttons. The user sets the time and unit (`seconds`, `minutes` or `hours`). When it is on, the node gets the **No reply** output (`output-no-reply`).
- If the contact does not reply within that time, the flow follows **No reply**. Connect that output to **Move contact** for one destination, or to **Distribute lead** for several departments or columns. With no connection, the condition keeps waiting.
- **Back** (`isBackButton`) has no condition output. Do not sync it as a branch and do not connect an arrow to it. The click returns to the previous menu.

## webhookCondition
- One `sourceField`; rules `eq` | `contains` | `neq` | `empty` | `gt` | `regex`
- Requires Typebot/Webhook/FormFlow trigger upstream

## delay
- `delay` + `delayUnit`: `seconds` | `minutes` | `hours`

## moveContact / addLabel / splitLead / distributeLead / end
- Move column or department; labels by real UI IDs; terminal end node
- **Distribute lead**: several destinations, by department or column, round robin or random. Use it on **No reply** when a contact who does not answer may go to more than one department.
