# ManyFlow — Triggers (`references/05-nodes/triggers`)

Types: `whatsappTrigger` | `instagramDmTrigger` | `messengerDmTrigger` | `typebotTrigger` | `webhookTrigger` | `formFlowTrigger`

MCP: `describe_manyflow_nodes({ nodeType: "…" })`.

## whatsappTrigger
- Instance picker shows **name** + official `[of]` / Evolution `[no]`.
- Cloud only: `listenOfficialDispatchButtons` + APPROVED template with quick replies → `officialDispatchButtons`.
- Branch with Condition `whatsappInteractive` + sync.
- On **`[of]`**: flow menus = buttons (≤3) or list (≤10) via `officialResponse` — never “type 1/2/3”.
- Do not invent Instagram-style `triggerType` on this node.

## instagramDmTrigger
- `triggerType`: `all` | `keyword` | `automation` (+ automation snapshot fields).
- Pairs: `instagramResponse`, Condition `instagramPostback` / `instagramFollower`.

## messengerDmTrigger
- `triggerType`: `all` | `keyword`. Pairs: `messengerResponse`.

## typebotTrigger / webhookTrigger
- Generated webhook URL + optional secret + field mapping/listen.
- Branch payload with **webhookCondition**.

## formFlowTrigger
- Published form: `formId`, WhatsApp/name field ids, `selectedFieldIds`.
