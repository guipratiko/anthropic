# ManyFlow — Triggers

Types: `whatsappTrigger` | `instagramDmTrigger` | `messengerDmTrigger` | `typebotTrigger` | `webhookTrigger` | `formFlowTrigger`

## whatsappTrigger
- In this plugin: use **official `[of]`** instances
- Flow menus = buttons (≤3) or list (≤10) via `officialResponse` — **never** “type 1/2/3”
- Optional Cloud: listen to official template buttons → then Condition `whatsappInteractive`

## instagramDmTrigger
- `all` | `keyword` | `automation`
- Pair with `instagramResponse`, Condition `instagramPostback` / `instagramFollower`

## messengerDmTrigger
- `all` | `keyword`
- Pair with `messengerResponse`

## typebotTrigger / webhookTrigger / formFlowTrigger
- External payload → branch with **webhookCondition**
