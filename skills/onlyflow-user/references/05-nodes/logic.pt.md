# ManyFlow — Lógica / CRM

Tipos: `condition` | `webhookCondition` | `delay` | `moveContact` | `addLabel` | `splitLead` | `end`

## condition
- Modos úteis aqui: `anyMessage` | `instagramPostback` | `whatsappInteractive` | `instagramFollower` | `hasCrmLabel`
- Menus clicáveis → `whatsappInteractive` + sync (`officialResponse` **ou** `response` Evolution `interactive_buttons`/`interactive_list`).
- **`[of]`**: **nunca** “digite 1/2/3”. **`[no]`**: preferir botões/lista; numerado + `keywords` só fallback.

## webhookCondition
- Um `sourceField`; regras `eq` | `contains` | `neq` | `empty` | `gt` | `regex`
- Exige gatilho Typebot/Webhook/FormFlow a montante

## delay
- `delay` + `delayUnit`: `seconds` | `minutes` | `hours`

## moveContact / addLabel / splitLead / end
- Mover coluna ou departamento; etiquetas por IDs reais da UI; fim de fluxo terminal
