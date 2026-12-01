# ManyFlow — Logic / CRM

Types: `condition` | `webhookCondition` | `delay` | `moveContact` | `addLabel` | `splitLead` | `end`

## condition
- Useful modes here: `anyMessage` | `instagramPostback` | `whatsappInteractive` | `instagramFollower` | `hasCrmLabel`
- On WhatsApp **`[of]`**, menus always use `whatsappInteractive` (buttons ≤3 or list ≤10). **Never** “type 1/2/3”.

## webhookCondition
- One `sourceField`; rules `eq` | `contains` | `neq` | `empty` | `gt` | `regex`
- Requires Typebot/Webhook/FormFlow trigger upstream

## delay
- `delay` + `delayUnit`: `seconds` | `minutes` | `hours`

## moveContact / addLabel / splitLead / end
- Move column or department; labels by real UI IDs; terminal end node
