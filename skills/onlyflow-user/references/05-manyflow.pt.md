# ManyFlow — workflows (UI real)

Rota: `https://app.onlyflow.com.br/manyflow`  
Limite (workflows **com arestas**): Start=0, Advance=2, Pro=4, Enterprise=ilimitado.  
Editor: ~820 px.

## Catálogo de nós (detalhe)

| Grupo | Ficheiro |
|-------|----------|
| Gatilhos (6) | [`05-nodes/triggers.pt.md`](05-nodes/triggers.pt.md) |
| Lógica / CRM (7) | [`05-nodes/logic.pt.md`](05-nodes/logic.pt.md) |
| Respostas (4) | [`05-nodes/responses.pt.md`](05-nodes/responses.pt.md) |
| Integrações (5) | [`05-nodes/integrations.pt.md`](05-nodes/integrations.pt.md) |

**MCP:** `describe_manyflow_nodes` (sem args = índice; `nodeType` = schema). Compat: `describe_condition_nodes`.

Tipos API: `whatsappTrigger`, `instagramDmTrigger`, `messengerDmTrigger`, `typebotTrigger`, `webhookTrigger`, `formFlowTrigger`, `condition`, `webhookCondition`, `delay`, `moveContact`, `addLabel`, `splitLead`, `end`, `response`, `officialResponse`, `instagramResponse`, `messengerResponse`, `cnpjLookup`, `spreadsheet`, `webhookSend`, `openai`, `aiAgent` (Enterprise).

## Criar / editar com segurança
1. Criar Workflow (nome) → nós → arestas → Salvar.
2. Novo pode nascer **Ativo** — desative antes de ligar instância de produção.
3. **Desativar recarrega do servidor** e apaga alterações não salvas.
4. Preferir **inativo** até o user confirmar. Organizar fluxo após ligar nós.

## Instâncias WhatsApp
- UI: **nome** + `[of]` Cloud / `[no]` Evolution. Sem IDs na lista.
- Nomes repetidos: confirmar posição.

## Regras críticas (Condição + menus)
- **Sem ramo Sim/Não** genérico (exceto Seguidor IG: é / não é).
- 6 modos: `keywords` (EXATO) | `anyMessage` | `instagramPostback` | `whatsappInteractive` | `instagramFollower` | `hasCrmLabel`.
- **Menu WhatsApp (obrigatório):**
  - Instância **`[of]`** → botões interativos (**máx. 3**) **ou** lista interativa (**máx. 10** rows). Depois Condição `whatsappInteractive` + sync. **Proibido** “digite 1 / 2 / 3” no oficial.
  - Heurística: 1–3 opções → botões; 4–10 → lista; >10 → perguntar ao user (dividir fluxo / outro canal).
  - Instância **`[no]`** Evolution → menu numerado + `keywords` `1`,`2`,`3` (só neste canal).
- Payload Typebot/Webhook/FormFlow → nó **`webhookCondition`**, não `condition`.
- Detalhe: [`05-nodes/logic.pt.md`](05-nodes/logic.pt.md) e [`05-nodes/responses.pt.md`](05-nodes/responses.pt.md).

## Variáveis comuns
`$firstName`, `$lastName`, `$fullName`, `$formattedPhone`, `$originalPhone` (+ `$cnpj_*` após Consulta CNPJ; campos de webhook/FormFlow quando mapeados). Não usar `$nome`.

## Blueprint
Ver `recipes/recipe-manyflow-blueprint.md`. Antes de `create_workflow`, chamar `describe_manyflow_nodes`.
