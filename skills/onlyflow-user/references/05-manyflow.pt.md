# ManyFlow — workflows (UI)

Rota: aplicação web OnlyFlow, ManyFlow (`/manyflow`)  
Limite (workflows **com arestas**): Start=0, Advance=2, Pro=4, Enterprise=ilimitado.  
Editor: ~820 px.

## Catálogo de nós

| Grupo | Ficheiro |
|-------|----------|
| Gatilhos | [`05-nodes/triggers.pt.md`](05-nodes/triggers.pt.md) |
| Lógica / CRM | [`05-nodes/logic.pt.md`](05-nodes/logic.pt.md) |
| Respostas | [`05-nodes/responses.pt.md`](05-nodes/responses.pt.md) |
| Integrações | [`05-nodes/integrations.pt.md`](05-nodes/integrations.pt.md) |

## Criar / editar com segurança
1. Criar Workflow → nós → arestas → Salvar.
2. Preferir **inativo** até o user confirmar.
3. Desativar pode recarregar do servidor e apagar alterações não salvas.
4. Organizar fluxo após ligar nós.

## Regras críticas (menus)
- **`[of]`** → `officialResponse` botões (máx. 3) ou lista (máx. 10) + Condição `whatsappInteractive` + sync. **Proibido** “digite 1 / 2 / 3”.
- **`[no]`** Evolution → preferir `response` `interactive_buttons` / `interactive_list` + `whatsappInteractive` + sync. Sempre preencher `responseInteractiveTitle` (a Evolution GO rejeita botões/lista sem título: HTTP 400 `title is required`; título curto, sem copiar o corpo). Numerado + `keywords` só como fallback.
- Heurística: 1–3 → botões; 4–10 → lista; >10 → perguntar.
- Payload Typebot/Webhook/FormFlow → `webhookCondition`.
- Blueprint: `recipes/recipe-manyflow-blueprint.md`.
- **Voltar** não vira saída da Condição. **Aguardar resposta por** usa a saída **Sem resposta**, ligada a Mover contato ou Distribuir lead.
