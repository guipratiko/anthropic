# ManyFlow — Gatilhos

Tipos: `whatsappTrigger` | `instagramDmTrigger` | `messengerDmTrigger` | `typebotTrigger` | `webhookTrigger` | `formFlowTrigger`

## whatsappTrigger
- Neste plugin: usar instância **oficial `[of]`**
- Menus do fluxo = botões (≤3) ou lista (≤10) via `officialResponse` — **nunca** “digite 1/2/3”
- Opcional Cloud: ouvir botões de template oficial → depois Condição `whatsappInteractive`

## instagramDmTrigger
- `all` | `keyword` | `automation`
- Pares: `instagramResponse`, Condição `instagramPostback` / `instagramFollower`

## messengerDmTrigger
- `all` | `keyword`
- Pares: `messengerResponse`

## typebotTrigger / webhookTrigger / formFlowTrigger
- Payload externo → ramificar com **webhookCondition**
