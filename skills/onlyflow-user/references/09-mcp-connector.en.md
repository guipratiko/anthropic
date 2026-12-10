# MCP connector (ChatGPT and Claude) vs Skill

The same MCP endpoint (`/api/mcp`) serves **ChatGPT** and **Claude**. `[of]` = official WhatsApp Cloud; `[no]` = Evolution.

## When to use what

| Need | Use |
|------|-----|
| Explain UI, Menu → route → tab, ManyFlow rules (Condition, sync buttons) | **Skill** `onlyflow-user` |
| List instances/workflows/templates/dispatches via API | **MCP** (ChatGPT or Claude) |
| See Meta account quality and daily messaging limit (e.g. High / 2,000) | **MCP** `get_official_instance_quality` (`[of]` only) |
| Read CRM chats and download media (photos, video, audio, PDF, etc.) | **MCP** `search_contacts` / `list_contacts` → `get_conversation_messages` → `download_message_media` (`crm:read`) |
| Connect WhatsApp Evolution (QR), Instagram (OAuth link), finish official with Meta IDs | **MCP** (`instances:write` / `instagram:write`) |
| Create inactive workflow / template / dispatch via API | **MCP** with write scopes |
| Activate workflow, start a dispatch, start a conversation, or send free text | **MCP** `set_workflow_active` / `start_dispatch` / `startMode=immediate` / `start_conversation` / `send_text` **only** with explicit user confirmation |
| Build nodes on the ManyFlow canvas in the browser | Skill + browser (user logged in); or MCP `create_workflow` if API path |

## How the user connects MCP (recommended: OAuth)

1. ChatGPT (Connectors) or Claude.ai / Desktop / Code → Add custom connector
2. Paste **only** the OnlyFlow MCP endpoint path `/api/mcp` on the OnlyFlow backend host (no extra headers)
3. OnlyFlow login opens → authorize (write enabled by default; uncheck for read-only)
4. Enable tools and ask: “run whoami on OnlyFlow”

If ChatGPT/Codex reports `Unknown tool: onlyflow.list_instances` (or another `onlyflow.*`): the Backend accepts the server-name prefix; deploy a recent build, **disconnect/reconnect** the connector, and open a **new chat**.

Support page: account connectors (`/conta/connectors`)

## Advanced method: `ofc_…` token

1. Sign in → account connectors (`/conta/connectors`) → **Advanced / API key**
2. Create `ofc_…` token (write scopes are the default)
3. In the MCP client: same MCP URL + header `x-api-key` = `ofc_…` (no Bearer)
4. If you rotated the token: disconnect, reconnect, and open a **new chat**

## Templates and dispatches (official vs Evolution)

| Channel | List templates | Create template | List dispatches | Create / schedule |
|---------|----------------|-----------------|-----------------|-------------------|
| Cloud `[of]` | `list_official_templates` | `create_official_template` | `list_official_dispatches` | `create_official_dispatch` (`schedule: {date,time}` or `confirmImmediateSend`) |
| Evolution `[no]` | `list_evolution_templates` | `create_evolution_template` | `list_dispatches` | `create_evolution_dispatch` (`startMode` + `schedule`) |

### Evolution — `create_evolution_template`

Types: `text`, `image`, `image_caption`, `video`, `video_caption`, `audio`, `file`, `sequence`, `location`, `contact`.

Media: pass **HTTPS URLs** in `content` (e.g. `imageUrl`). No multipart upload on MCP — use already-hosted URLs (MidiaService/UI).

### Evolution — `create_evolution_dispatch` (`startMode`)

- `draft` (default): create without sending; use `start_dispatch` later with confirmation.
- `scheduled`: requires `schedule` with `startDate` (YYYY-MM-DD), `startTime` and `endTime` (HH:mm); Disparo-Clerky scheduler starts at the window (optional `suspendedDays`, `timezone`).
- `immediate`: requires `confirmImmediateSend=true`; starts sending on create.

### Official — `create_official_dispatch`

- With `schedule: { date, time }` in the profile timezone → `scheduled` status (poller).
- Without schedule → requires `confirmImmediateSend=true` + `optInConfirmed=true`.

### Chat CRM — read conversations and media (`crm:read`)

1. Optional: `list_departments` → ids/names. `departmentId` on list/search accepts **UUID or name** (e.g. `Administrador`).
2. `search_contacts` (`q` = name/phone) or `list_contacts` (`instanceId?`, …) → `contactId`. **Without `departmentId`, searches/lists ALL departments** (not only undepartmented cards).
3. `get_conversation_messages` (`contactId`, `page?`, `limit?` ≤100) — **does not mark as read**; returns text + HTTPS `mediaUrl` when present
4. `download_message_media` (`contactId`, `messageId`) — base64 (images also as MCP `image` content); **max 8 MB** (larger files: open `mediaUrl` in the browser)

`whoami` → `capabilities.canReadCrm`. Tokens without `crm:read`: re-authorize OAuth / mint `ofc_` and open a new chat.

### Chat CRM — `start_conversation`

Parity with **Start conversation** on the Chat page (`POST /api/crm/conversations/start`). Requires scope `crm:write` and `confirm=true`.

- **Cloud `[of]`:** `instanceId`, `phone`, `templateName`, `languageCode` (required); optional `name`, `bodyParams`, `bodyParameterNames`, `columnId`, `departmentId`. Sends the APPROVED template.
- **Evolution `[no]`:** `instanceId`, `phone`; optional `name`, `columnId`, `departmentId`. Only creates/reopens the card (no message).
- Prerequisites: `list_instances`; if official → `list_official_templates`.

Older tokens/sessions without `crm:write`: re-authorize OAuth (or mint `ofc_` with write) and open a new chat. `whoami` → `capabilities.canStartConversation` / `canSendText`.

### Free text — `send_text`

Parity with the documented API `POST /api/v1/webhook/send-text`. Requires `crm:write` and `confirm=true`.

Args: `instanceId`, `phone`, `text`, `name?`, `confirm`.

- **Evolution `[no]`:** sends text and opens/updates the CRM card (personalized 1:1 messages).
- **Cloud `[of]`:** only within the **24h window** (customer messaged recently). Outside the window → error; use `start_conversation` with a template or `create_official_dispatch`.
- Response: `{ messageId, contactId, timestamp, channel }`.

## Diagnostics and ManyFlow catalog

1. Tool `whoami` — check `capabilities.canCreateWorkflow` and `scopes`.
2. Tool `describe_manyflow_nodes` — no args = full node index; with `nodeType` = full schema.
3. Tool `list_labels` — IDs for `addLabel.data.labelIds` (required; names alone do not apply).
4. Tool `list_instances` — IDs for `responseInstanceId` on reply nodes.
5. Tool `get_official_instance_quality` — Meta quality (High/Medium/Low) + daily initiated-conversation limit (e.g. `2.000`); Cloud `[of]` only (`instances:read`).
6. Compat: `describe_condition_nodes` = condition + webhookCondition.
7. If `canCreateWorkflow: false`: no write scopes or stale session → re-authorize OAuth with write (or mint `ofc_` with write), **new chat**.

## Rules for the AI with MCP enabled

- Prefer **inactive** workflows on create; activate only with confirmation.
- Never paste `ofc_` tokens into chat.
- Before `create_workflow`: `describe_manyflow_nodes`; if labels → `list_labels`; if replies → `list_instances` and `responseInstanceId` (not `instanceId` on reply nodes).
- `create_workflow` / `update_workflow` validate `labelIds`, require instances on reply nodes, and append `end` to leaf branches.
- Instance tags: `[of]` = Cloud official, `[no]` = Evolution.
- The skill remains the source of UI rules (`05-manyflow` + `05-nodes/*`).
