# ManyFlow — Triggers

Types: `whatsappTrigger` | `instagramDmTrigger` | `messengerDmTrigger` | `typebotTrigger` | `webhookTrigger` | `formFlowTrigger`

## whatsappTrigger
- Instance **`[of]`** or **`[no]`**
- Clickable menus: `[of]` → `officialResponse`; `[no]` → `response` `interactive_buttons`/`interactive_list` — then Condition `whatsappInteractive`
- **`[of]`**: **never** “type 1/2/3”
- Optional Cloud: listen to official template buttons → `whatsappInteractive`

## instagramDmTrigger
- `all` | `keyword` | `automation`
- Pair with `instagramResponse`, Condition `instagramPostback` / `instagramFollower`

## messengerDmTrigger
- `all` | `keyword`
- Pair with `messengerResponse`

## typebotTrigger / webhookTrigger / formFlowTrigger
- External payload → branch with **webhookCondition**
