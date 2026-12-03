# ManyFlow — Logic / CRM

Types: `condition` | `webhookCondition` | `delay` | `moveContact` | `addLabel` | `splitLead` | `end`

## condition
- Useful modes here: `anyMessage` | `instagramPostback` | `whatsappInteractive` | `instagramFollower` | `hasCrmLabel`
- Clickable menus → `whatsappInteractive` + sync (`officialResponse` **or** Evolution `response` `interactive_buttons`/`interactive_list`).
- **`[of]`**: **never** “type 1/2/3”. **`[no]`**: prefer buttons/list; numbered + `keywords` is fallback only.

## webhookCondition
- One `sourceField`; rules `eq` | `contains` | `neq` | `empty` | `gt` | `regex`
- Requires Typebot/Webhook/FormFlow trigger upstream

## delay
- `delay` + `delayUnit`: `seconds` | `minutes` | `hours`

## moveContact / addLabel / splitLead / end
- Move column or department; labels by real UI IDs; terminal end node
