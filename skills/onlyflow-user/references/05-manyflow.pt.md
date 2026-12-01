# ManyFlow — workflows (UI)

Rota: `https://app.onlyflow.com.br/manyflow`  
Limite (workflows **com arestas**): Start=0, Advance=2, Pro=4, Enterprise=ilimitado.  
Editor: ~820 px.

## Catálogo de nós

| Grupo | Ficheiro |
|-------|----------|
| Gatilhos | [`05-nodes/triggers.pt.md`](05-nodes/triggers.pt.md) |
| Lógica / CRM | [`05-nodes/logic.pt.md`](05-nodes/logic.pt.md) |
| Respostas | [`05-nodes/responses.pt.md`](05-nodes/responses.pt.md) |
| Integrações | [`05-nodes/integrations.pt.md`](05-nodes/integrations.pt.md) |

Este plugin do diretório foca **WhatsApp Oficial `[of]`** (botões/lista interativos).

## Criar / editar com segurança
1. Criar Workflow → nós → arestas → Salvar.
2. Preferir **inativo** até o user confirmar.
3. Desativar pode recarregar do servidor e apagar alterações não salvas.
4. Organizar fluxo após ligar nós.

## Regras críticas (menus oficiais)
- Instância **`[of]`** → botões interativos (máx. 3) **ou** lista (máx. 10) + Condição `whatsappInteractive` + sync.
- **Proibido** “digite 1 / 2 / 3” no oficial.
- Payload Typebot/Webhook/FormFlow → `webhookCondition`.
- Blueprint: `recipes/recipe-manyflow-blueprint.md`.
