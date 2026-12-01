# ManyFlow — Respostas (`references/05-nodes/responses`)

Tipos: `response` | `officialResponse` | `instagramResponse` | `messengerResponse`

MCP: `describe_manyflow_nodes({ nodeType })`.

## Regra de menu (ler primeiro)

| Instância | Como montar menu |
|-----------|------------------|
| WhatsApp **`[of]`** Cloud | **Botões interativos** (máx. **3**) **ou** **lista interativa** (máx. **10** rows). Condição `whatsappInteractive` + **Sincronizar**. **Proibido** “digite 1 / 2 / 3”. |
| WhatsApp **`[no]`** Evolution | Menu em texto numerado + Condição `keywords` EXATO (`1`,`2`,`3`…). |

Heurística `[of]`: 1–3 opções → botões (`interactive_text` / image / video); 4–10 → `interactive_list`; >10 → perguntar ao user.

## response — Resposta WhatsApp (Evolution / [no])
- `responseType`: `text` | `image` | `image_caption` | `video` | `video_caption` | `audio` | `file`.
- `content`, `mediaUrl`, `caption`, `responseDelay` (ms; UI em segundos).
- **`responseInstanceId`** (instância `[no]`). No MCP é obrigatório (ou herda do workflow/trigger). Não usar `instanceId` neste nó.
- Opcional: `setDestinationPhone` + `destinationPhone`.
- Variáveis: `$firstName`, `$lastName`, `$fullName`, `$formattedPhone`, `$originalPhone`, campos webhook/CNPJ.
- Menu numerado **só** neste canal `[no]`.

## officialResponse — Resposta WhatsApp Oficial ([of])
- **`responseInstanceId`** Cloud `[of]` **obrigatório** (MCP valida). Sem isto a mensagem não envia.
- `officialResponseType`:
  - Conteúdo: `text` | `image_caption` | `video` | `file` | `location`
  - Botões (máx. **3**): `interactive_text` | `interactive_image_caption` | `interactive_video_caption` → `officialButtons`
  - Lista (máx. **10** rows no total): `interactive_list` → `officialListSections`
  - CTA URL: `interactive_cta_text` | `interactive_cta_image` | `interactive_cta_video`
- Depois de botões/lista: Condição `whatsappInteractive` → **Sincronizar botões interativos**.
- **Nunca** propor menu “1 para X, 2 para Y” quando a instância for oficial.

## instagramResponse — Resposta Instagram DM
- `responseType`: `text` | `image` | `image_caption` | `video` | `audio` | `quick_replies` | `postback`.
- Texto DM máx. **1000** chars; título postback máx. **80**.
- Postback → Condição `instagramPostback` + sync.

## messengerResponse — Resposta Messenger
- Envio na conversa Messenger. Após `messengerDmTrigger`.
