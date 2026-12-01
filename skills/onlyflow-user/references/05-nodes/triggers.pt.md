# ManyFlow — Gatilhos (`references/05-nodes/triggers`)

Tipos: `whatsappTrigger` | `instagramDmTrigger` | `messengerDmTrigger` | `typebotTrigger` | `webhookTrigger` | `formFlowTrigger`

Com MCP: `describe_manyflow_nodes({ nodeType: "…" })`.

## whatsappTrigger — Gatilho WhatsApp
- Instância: seletor mostra **nome** + oficial `[of]` / não oficial `[no]`.
- `data.instanceId`, `instanceName`.
- Só Cloud (`WHATSAPP-CLOUD`): `listenOfficialDispatchButtons` + template APPROVED com quick replies → `officialDispatchButtons`.
- Depois: Condição `whatsappInteractive` + **Sincronizar botões interativos** para ramificar QR do disparo.
- Em **`[of]`**: menus do fluxo = botões (≤3) ou lista (≤10) via `officialResponse` — **nunca** “digite 1/2/3”.
- **Não** confundir com triggerType keyword do Instagram — neste nó a entrada é a mensagem na instância; ramificação é na Condição.

## instagramDmTrigger — Gatilho Instagram DM
- `triggerType`: `all` | `keyword` | `automation`.
- `keyword`: lista `keywords` (no gatilho o match de keywords da automação/IG usa contains; na **Condição** keywords é EXATO).
- `automation`: automação DM ativa da instância; snapshot de postbacks/QR/keywords.
- `allowRepeatEntry`.
- Pares: `instagramResponse`, Condição `instagramPostback` / `instagramFollower`.

## messengerDmTrigger — Gatilho Messenger
- `triggerType`: `all` | `keyword` + `keywords`.
- Pares: `messengerResponse`.

## typebotTrigger — Gatilho Typebot
- URL webhook gerada + secret opcional + mapeamento de campos.
- Ramificar payload → **webhookCondition** (não o nó Condição de mensagem).

## webhookTrigger — Webhook
- URL `…/workflows/webhook/{nodeId}` + secret + campos ouvidos (listen/mapper).
- Pares: `webhookCondition`, `webhookSend`.

## formFlowTrigger — FormFlow
- Escolher formulário publicado elegível.
- `whatsappFieldId`, `nameFieldId`, `selectedFieldIds`, `formFieldLabels`.
- Pares: respostas WhatsApp, `moveContact`, `addLabel`, `webhookCondition`.
