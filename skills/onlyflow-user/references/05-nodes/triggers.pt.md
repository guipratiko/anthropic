# ManyFlow — Gatilhos

Tipos: `whatsappTrigger` | `instagramDmTrigger` | `messengerDmTrigger` | `typebotTrigger` | `webhookTrigger` | `formFlowTrigger`

## whatsappTrigger
- Instância **`[of]`** ou **`[no]`**
- Menus clicáveis: `[of]` → `officialResponse`; `[no]` → `response` `interactive_buttons`/`interactive_list` — depois Condição `whatsappInteractive`
- **`[of]`**: **nunca** “digite 1/2/3”
- Opcional Cloud: ouvir botões de template oficial → `whatsappInteractive`

## instagramDmTrigger
- `all` | `keyword` | `automation`
- Pares: `instagramResponse`, Condição `instagramPostback` / `instagramFollower`

## messengerDmTrigger
- `all` | `keyword`
- Pares: `messengerResponse`

## typebotTrigger / webhookTrigger / formFlowTrigger
- Payload externo → ramificar com **webhookCondition**
