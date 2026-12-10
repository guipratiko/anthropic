# ManyFlow — Respostas

Tipos: `response` | `officialResponse` | `instagramResponse` | `messengerResponse`

## Regra de menu
| Instância | Como montar |
|-----------|-------------|
| **`[of]`** Cloud | Botões (máx. 3) ou lista (máx. 10) via `officialResponse` + Condição `whatsappInteractive` + sync. **Proibido** “digite 1/2/3”. |
| **`[no]`** Evolution | Preferir `response` `interactive_buttons` (≤3) ou `interactive_list` (≤10) + `whatsappInteractive` + sync. Sempre preencher `responseInteractiveTitle` (a Evolution GO rejeita botões/lista sem título: HTTP 400 `title is required`; título curto, sem copiar o corpo). Numerado + `keywords` só como fallback. |

Heurística: 1–3 → botões; 4–10 → lista; >10 → perguntar.

## response — WhatsApp Evolution `[no]`
- `responseType`: texto/mídia + **`interactive_buttons`** | **`interactive_list`**
- `content` = corpo; `responseInteractiveTitle` = título em negrito, obrigatório na Evolution GO para botões/lista (não duplicar o corpo)
- Botões: `responseButtons` (máx. 3); lista: `responseListButtonText` + `responseListSections` (máx. 10)
- Depois: Condição `whatsappInteractive` + sincronizar

## officialResponse — WhatsApp Oficial `[of]`
- Instância Cloud `[of]`
- Tipos: `text` | `image_caption` | `video` | `file` | `location`
- Botões: `interactive_text` / image / video → `officialButtons` (máx. 3)
- Lista: `interactive_list` → `officialListSections` (máx. 10)
- CTA URL: `interactive_cta_*`
- Depois: Condição `whatsappInteractive` + sincronizar

## instagramResponse — Instagram DM
- `text` | `image` | `video` | `quick_replies` | `postback`
- Postback → Condição `instagramPostback` + sync

## messengerResponse — Messenger
- Após `messengerDmTrigger`
