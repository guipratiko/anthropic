# WhatsApp Oficial (Cloud / Meta) — UI

Rota: **Instâncias** → `/gerenciador-conexoes`  
App: aplicação web OnlyFlow, Conexões (`/gerenciador-conexoes`)

Este plugin do diretório cobre **apenas** WhatsApp **oficial Cloud** (`[of]`), via API Business da Meta.

## Ligar WhatsApp Oficial `[of]`

1. Abrir `/gerenciador-conexoes`
2. Iniciar **Embedded Signup** (popup Meta/Facebook)
3. Concluir até a conta WABA e o número ficarem ligados
4. Usar em templates Meta, ManyFlow (resposta oficial / botões interativos) e CRM

Notas:
- Plano **Start: 0 oficiais** (bloqueado) — confirmar plano do utilizador
- O popup Meta corre só no browser OnlyFlow
- Nunca pedir password do Facebook/WhatsApp

## Notas
- Ligar Evolution `[no]` (QR) e campanhas com listas de destinatários: o utilizador opera na UI do app; este plugin **não** detalha listas de telefones.
- Menus ManyFlow em instância `[no]` (botões/lista clicáveis): ver `05-nodes/responses` e `05-manyflow`.
