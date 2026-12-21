# ManyFlow — Lógica / CRM

Tipos: `condition` | `webhookCondition` | `delay` | `moveContact` | `addLabel` | `splitLead` | `distributeLead` | `end`

## condition
- Modos úteis aqui: `anyMessage` | `instagramPostback` | `whatsappInteractive` | `instagramFollower` | `hasCrmLabel`
- Menus clicáveis → `whatsappInteractive` + sync (`officialResponse` **ou** `response` Evolution `interactive_buttons`/`interactive_list`).
- **`[of]`**: **nunca** “digite 1/2/3”. **`[no]`**: preferir botões/lista; numerado + `keywords` só fallback.
- **Aguardar resposta por**: em palavras-chave, qualquer mensagem, botões do Instagram e botões do WhatsApp. O usuário define o tempo e a unidade (`seconds`, `minutes` ou `hours`). Com a espera ligada, o nó ganha a saída **Sem resposta** (`output-no-reply`).
- Sem clique ou resposta nesse prazo, o fluxo segue **Sem resposta**. Ligue essa saída a **Mover contato** para um destino fixo, ou a **Distribuir lead** para vários departamentos ou colunas. Sem ligação, a condição continua esperando.
- **Voltar** (`isBackButton`) não tem saída na condição. Não sincronize esse item como ramo e não ligue seta nele. O clique volta ao menu anterior.

## webhookCondition
- Um `sourceField`; regras `eq` | `contains` | `neq` | `empty` | `gt` | `regex`
- Exige gatilho Typebot/Webhook/FormFlow a montante

## delay
- `delay` + `delayUnit`: `seconds` | `minutes` | `hours`

## moveContact / addLabel / splitLead / distributeLead / end
- Mover coluna ou departamento; etiquetas por IDs reais da UI; fim de fluxo terminal
- **Distribuir lead**: vários destinos, por departamento ou coluna, em rodízio ou aleatório. Use na saída **Sem resposta** quando o contato sem resposta puder ir para mais de um departamento.
