# Conector MCP (ChatGPT e Claude) vs Skill

O mesmo endpoint MCP (`/api/mcp`) serve **ChatGPT** e **Claude**. `[of]` = WhatsApp Cloud oficial; `[no]` = Evolution.

## Quando usar o quê

| Necessidade | Usar |
|-------------|------|
| Explicar UI, passos Menu → rota → aba, regras ManyFlow (Condição, sync botões) | **Skill** `onlyflow-user` |
| Listar instâncias/workflows/templates/disparos na conta via API | **MCP** (ChatGPT ou Claude) |
| Ver qualidade da conta Meta e limite diário de conversas (ex.: Alta / 2.000) | **MCP** `get_official_instance_quality` (só `[of]`) |
| Ler conversas do CRM e descarregar mídias (foto, vídeo, áudio, PDF, etc.) | **MCP** `search_contacts` / `list_contacts` → `get_conversation_messages` → `download_message_media` (`crm:read`) |
| Conectar WhatsApp Evolution (QR), Instagram (OAuth link), finalizar oficial com IDs Meta | **MCP** (`instances:write` / `instagram:write`) |
| Criar workflow inativo / template / disparo via API | **MCP** com scopes de escrita |
| Ativar workflow, iniciar disparo, iniciar conversa ou enviar texto livre | **MCP** `set_workflow_active` / `start_dispatch` / `startMode=immediate` / `start_conversation` / `send_text` **só** com confirmação explícita do user |
| Montar nós no canvas ManyFlow no browser | Skill + browser (user já logado); ou MCP `create_workflow` se o user quiser API |

## Como o user liga o MCP (recomendado: OAuth)

1. ChatGPT (Connectors) ou Claude.ai / Desktop / Code → Add custom connector
2. Cole **só** o caminho do endpoint MCP `/api/mcp` no host de backend OnlyFlow (sem cabeçalhos)
3. Abre o login OnlyFlow → autorize (escrita marcada por padrão; desmarque se quiser só-leitura)
4. Ative as tools e peça: “roda whoami no OnlyFlow”

Se o ChatGPT/Codex reportar `Unknown tool: onlyflow.list_instances` (ou outro `onlyflow.*`): o Backend aceita o prefixo do servidor; faça deploy recente, **desligue/religue** o conector e abra um **chat novo**.

Página de apoio: conectores da conta (`/conta/connectors`)

## Método avançado: token `ofc_…`

1. Login → conectores da conta (`/conta/connectors`) → secção **Método avançado / API key**
2. Gerar token `ofc_…` (padrão já inclui escrita)
3. No cliente MCP: mesmo URL + cabeçalho `x-api-key` = `ofc_…` (sem Bearer)
4. Se trocou o token: desconecte, reconecte e **abra um chat novo**

## Templates e disparos (oficial vs Evolution)

| Canal | Listar templates | Criar template | Listar disparos | Criar / agendar |
|-------|------------------|----------------|-----------------|-----------------|
| Cloud `[of]` | `list_official_templates` | `create_official_template` | `list_official_dispatches` | `create_official_dispatch` (`schedule: {date,time}` ou `confirmImmediateSend`) |
| Evolution `[no]` | `list_evolution_templates` | `create_evolution_template` | `list_dispatches` | `create_evolution_dispatch` (`startMode` + `schedule`) |

### Evolution — `create_evolution_template`

Tipos: `text`, `image`, `image_caption`, `video`, `video_caption`, `audio`, `file`, `sequence`, `location`, `contact`.

Mídia: passe **URLs HTTPS** no `content` (ex. `imageUrl`). Não há upload multipart no MCP — use URLs já hospedadas (MidiaService/UI).

### Evolution — `create_evolution_dispatch` (`startMode`)

- `draft` (default): cria sem enviar; use `start_dispatch` depois com confirmação.
- `scheduled`: exige `schedule` com `startDate` (YYYY-MM-DD), `startTime` e `endTime` (HH:mm); o scheduler do Disparo-Clerky inicia no horário (opcional `suspendedDays`, `timezone`).
- `immediate`: exige `confirmImmediateSend=true`; inicia envio na criação.

### Oficial — `create_official_dispatch`

- Com `schedule: { date, time }` no fuso do perfil → status `scheduled` (poller).
- Sem schedule → exige `confirmImmediateSend=true` + `optInConfirmed=true`.

### Chat CRM — ler conversas e mídias (`crm:read`)

1. Opcional: `list_departments` → ids/nomes. `departmentId` em list/search aceita **UUID ou nome** (ex. `Administrador`).
2. `search_contacts` (`q` = nome/telefone) ou `list_contacts` (`instanceId?`, …) → `contactId`. **Sem `departmentId` pesquisa/lista TODOS os departamentos** (não só cards sem departamento).
3. `get_conversation_messages` (`contactId`, `page?`, `limit?` ≤100) — **não marca como lidas**; devolve texto + `mediaUrl` HTTPS quando existir
4. `download_message_media` (`contactId`, `messageId`) — base64 (imagens também como content MCP `image`); **máx. 8 MB** (acima disso use `mediaUrl` no browser)

`whoami` → `capabilities.canReadCrm`. Tokens sem `crm:read`: reautorizar OAuth / gerar `ofc_` e abrir chat novo.

### Chat CRM — `start_conversation`

Paridade com **Iniciar conversa** na página Chat (`POST /api/crm/conversations/start`). Exige scope `crm:write` e `confirm=true`.

- **Cloud `[of]`:** `instanceId`, `phone`, `templateName`, `languageCode` (obrigatórios); opcional `name`, `bodyParams`, `bodyParameterNames`, `columnId`, `departmentId`. Envia o template APPROVED.
- **Evolution `[no]`:** `instanceId`, `phone`; opcional `name`, `columnId`, `departmentId`. Só cria/reabre o card (sem mensagem).
- Pré-requisitos: `list_instances`; se oficial → `list_official_templates`.

Tokens/sessões antigas sem `crm:write`: reautorizar OAuth (ou gerar `ofc_` com escrita) e abrir chat novo. `whoami` → `capabilities.canStartConversation` / `canSendText`.

### Texto livre — `send_text`

Paridade com a API documentada `POST /api/v1/webhook/send-text`. Exige `crm:write` e `confirm=true`.

Args: `instanceId`, `phone`, `text`, `name?`, `confirm`.

- **Evolution `[no]`:** envia texto e abre/atualiza o card no CRM (mensagens personalizadas 1:1).
- **Cloud `[of]`:** só funciona na **janela de 24h** (cliente escreveu recentemente). Fora da janela → erro; use `start_conversation` com template ou `create_official_dispatch`.
- Resposta: `{ messageId, contactId, timestamp, channel }`.

## Diagnóstico e catálogo ManyFlow

1. Tool `whoami` — ver `capabilities.canCreateWorkflow` e `scopes`.
2. Tool `describe_manyflow_nodes` — sem args = índice de todos os nós; com `nodeType` = schema completo.
3. Tool `list_labels` — IDs para `addLabel.data.labelIds` (obrigatório; nomes sozinhos não executam).
4. Tool `list_instances` — IDs para `responseInstanceId` nos nós de resposta.
5. Tool `get_official_instance_quality` — qualidade Meta (Alta/Média/Baixa) + limite diário de conversas iniciadas (ex.: `2.000`); só instâncias Cloud `[of]` (`instances:read`).
6. Compat: `describe_condition_nodes` = condition + webhookCondition.
7. Se `canCreateWorkflow: false`: sem escrita ou sessão antiga → reautorizar OAuth com escrita (ou gerar `ofc_` com escrita), **chat novo**.

## Regras para a IA com MCP ativo

- Preferir workflows **inativos** ao criar; ativar só com confirmação.
- Não pedir nem colar o token `ofc_` no chat.
- Antes de `create_workflow`: `describe_manyflow_nodes`; se usar etiquetas → `list_labels`; se respostas → `list_instances` e `responseInstanceId` (não `instanceId` no nó de resposta).
- `create_workflow` / `update_workflow` validam `labelIds`, exigem instância nas respostas e anexam `end` (Fim de Fluxo) às folhas.
- Instâncias: tags `[of]` = Cloud oficial, `[no]` = Evolution.
- A skill continua a ser a fonte das regras de UI (`05-manyflow` + `05-nodes/*`).
