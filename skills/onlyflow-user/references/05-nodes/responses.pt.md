# ManyFlow — Respostas

Tipos cobertos neste plugin: `officialResponse` | `instagramResponse` | `messengerResponse`

## Menu WhatsApp Oficial `[of]`
- **Botões interativos** (máx. 3) **ou** **lista interativa** (máx. 10 rows)
- Depois: Condição `whatsappInteractive` + sincronizar
- **Proibido** “digite 1 / 2 / 3”
- Heurística: 1–3 → botões; 4–10 → lista; >10 → perguntar

## officialResponse — WhatsApp Oficial
- Instância Cloud `[of]`
- Tipos: `text` | `image_caption` | `video` | `file` | `location`
- Botões: `interactive_text` / image / video → `officialButtons` (máx. 3)
- Lista: `interactive_list` → `officialListSections` (máx. 10)
- CTA URL: `interactive_cta_*`

## instagramResponse — Instagram DM
- `text` | `image` | `video` | `quick_replies` | `postback`
- Postback → Condição `instagramPostback` + sync

## messengerResponse — Messenger
- Após `messengerDmTrigger`
