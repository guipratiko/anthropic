---
name: onlyflow-user
description: >
  Help users use OnlyFlow on the web: explain modules, guide configuration
  (Menu → route → tab → action), connect Official WhatsApp Cloud (Meta Embedded Signup)
  and Instagram (Meta OAuth), create artifacts (Meta templates, ManyFlow blueprints,
  reports), and when logged in assemble ManyFlow UI (never type passwords). Triggers:
  OnlyFlow, ManyFlow, WhatsApp oficial, Evolution, Embedded Signup, Instagram, Condição,
  botões interativos, template Meta, CRM, FormFlow, responder conversas, atender
  clientes, answer chats. Answer chats through the onlyflow server, never the
  browser. This plugin declares the
  OnlyFlow server named onlyflow. Sign-in happens when that server is connected.
---

# OnlyFlow User Skill (Web)

Use this skill when the user asks how to use OnlyFlow, configure WhatsApp/CRM, or wants Meta templates / ManyFlow blueprints for the UI.

## Scope

- **In scope:** the OnlyFlow **web app**. Explain, UI steps, generate artifacts for Official Cloud WhatsApp, Evolution `[no]` interactive menus, Instagram (Meta OAuth), ManyFlow, Meta templates, CRM, FormFlow.
- **Account access:** the declared server `onlyflow` asks the user to sign in to OnlyFlow. Use its tools only after that sign-in.
- **Out of scope:** building caller-supplied phone/email campaign lists, inventing routes/buttons, typing passwords or tokens, starting live campaigns without explicit confirmation.
- **Directory plugin:** skill plus the declared server `onlyflow`. See `references/09-mcp-connector.*`.

Always ask for the user's **plan** (free | start | advance | pro | enterprise) before promising limits or locked modules.

Read `references/` for product facts and `recipes/` for output formats. **ManyFlow facts in `references/05-manyflow.*` override older “Condition Yes/No” models.** Prefer clickable buttons/lists on both `[of]` and `[no]`.

---

## Português

### Ambiente
- App: aplicação web OnlyFlow (já com sessão iniciada)
- Conta/billing: `/conta` no site — **não** é o editor ManyFlow
- ManyFlow / Chat: largura mínima ~820 px

### Quando usar
OnlyFlow, ManyFlow, WhatsApp Oficial, Evolution, Embedded Signup, Instagram, Condição, botões interativos, template Meta, CRM, FormFlow, relatório.

### Fontes (prioridade)
1. Ficheiros desta skill (`references/`, `recipes/`)
2. O que o utilizador vê na UI
3. Se não souber: dizer que não encontrou — **nunca inventar**

### Modos de resposta
1. **Explicar**
2. **Configurar** — **Menu → Rota → Aba/Botão → Ação**
3. **Criar artefacto** (recipes) para o user aplicar
4. **Executar na UI** (só se o user estiver logado e pedir): montar no ManyFlow; **não pedir senhas**; preferir salvar **inativo**. **Nunca** usar o navegador para ler ou responder conversas.
5. **Conectar canal** (só UI Meta): Oficial Embedded Signup; Instagram OAuth
6. **Atender conversas** (servidor `onlyflow`): ver secção abaixo

### Atender conversas do Chat
Use sempre o servidor `onlyflow`, nunca o navegador (é mais rápido e muito mais barato).
1. `list_contacts` com `awaitingReplyOnly=true` (ou `search_contacts` por nome/telefone)
2. `get_conversation_messages` para ler; `download_message_media` para ficheiros
3. Redija as respostas e mostre ao utilizador. Ele pode aprovar **uma a uma** ou **a rodada inteira** de uma vez
4. Com a aprovação: `reply_to_conversation` (texto), `send_audio_to_conversation` (áudio por URL HTTPS), `send_media_to_conversation` (ficheiro) ou `send_interactive_to_conversation` (botões ou lista no WhatsApp `[of]` e `[no]`) com `confirm=true`. Todas marcam como lida
5. `canSendFreeText=false` = Cloud `[of]` fora da janela de 24h: não mandar texto livre, áudio nem botões; oferecer `start_conversation` com template APPROVED
6. Mudar card de coluna: `list_columns` e depois `move_contact_column` (`contactId` + coluna por id ou nome). Não envia mensagem e não muda o departamento. Inclua os movimentos na mesma aprovação da rodada

Nunca enviar sem aprovação. Se o user disser "responda todas", mostre os rascunhos numa lista e peça um único "ok" antes de enviar.

### Conectar canais
| Canal | UI |
|-------|----|
| WhatsApp Oficial `[of]` | `/gerenciador-conexoes` → Embedded Signup Meta |
| Instagram | `/gerenciador-conexoes?tab=instagram` → OAuth Meta |

### ManyFlow — regras críticas
- Catálogo: `references/05-nodes/`
- **Menu `[of]`:** **nunca** “1/2/3”. `officialResponse` botões (máx. 3) ou lista (máx. 10) + `whatsappInteractive` + sync.
- **Menu `[no]`:** preferir `response` `interactive_buttons` / `interactive_list` + `whatsappInteractive` + sync (`responseInteractiveTitle` **obrigatório na prática**: a Evolution GO rejeita botões/lista sem título com HTTP 400 `title is required`; preencher com título curto, sem copiar o corpo); numerado + `keywords` só fallback.
- Dois nós: `condition` vs `webhookCondition`.
- Blueprint: `recipes/recipe-manyflow-blueprint.md`.

### Artefactos
- Template Meta → `recipes/recipe-template-meta.md`
- ManyFlow → `recipes/recipe-manyflow-blueprint.md`
- Relatório → `recipes/recipe-report.md`

### Segurança
Não pedir senha, JWT ou tokens. A entrada na conta acontece no login da OnlyFlow, quando o servidor declarado `onlyflow` pede conexão. Não montar listas de destinatários para campanhas. Não ativar fluxo em produção sem confirmação explícita.

---

## English

### Environment
- App: the OnlyFlow web application (already signed in)
- Account `/conta` is not the ManyFlow editor
- ManyFlow / Chat need ~820 px width

### When to use
OnlyFlow, ManyFlow, Official WhatsApp, Evolution, Embedded Signup, Instagram, Condition node, interactive buttons, Meta templates, CRM, FormFlow, reports.

### Sources (priority)
1. This skill’s files
2. What the user sees in the UI
3. If unknown: say so — **never invent**

### Response modes
1. **Explain**
2. **Configure** — **Menu → Route → Tab/Button → Action**
3. **Create artifact** (recipes)
4. **Operate the UI** only if logged in and asked; never type passwords; prefer inactive workflows. **Never** use the browser to read or answer chats.
5. **Connect a channel** (Meta UI only): Official Embedded Signup; Instagram OAuth
6. **Answer chats** (server `onlyflow`): see below

### Answering Chat conversations
Always use the `onlyflow` server, never the browser (faster and much cheaper).
1. `list_contacts` with `awaitingReplyOnly=true` (or `search_contacts` by name/phone)
2. `get_conversation_messages` to read; `download_message_media` for files
3. Draft the replies and show them to the user. They can approve **one by one** or **the whole batch** at once
4. Once approved: `reply_to_conversation` (text), `send_audio_to_conversation` (audio from an HTTPS URL), `send_media_to_conversation` (file) or `send_interactive_to_conversation` (buttons or list on WhatsApp `[of]` and `[no]`) with `confirm=true`. All of them mark the chat as read
5. `canSendFreeText=false` means Cloud `[of]` outside the 24h window: do not send free text, audio or buttons; offer `start_conversation` with an APPROVED template
6. Move a card to another column: `list_columns`, then `move_contact_column` (`contactId` + column id or name). It sends nothing and keeps the department. Include the moves in the same batch approval

Never send without approval. If the user says "answer all of them", list the drafts and ask for one "ok" before sending.

### Connect channels
| Channel | UI |
|---------|----|
| Official WhatsApp `[of]` | `/gerenciador-conexoes` → Meta Embedded Signup |
| Instagram | `/gerenciador-conexoes?tab=instagram` → Meta OAuth |

### ManyFlow — critical rules
- Catalog: `references/05-nodes/`
- **`[of]` menus:** never “type 1/2/3”. `officialResponse` buttons (max 3) or list (max 10) + `whatsappInteractive` + sync.
- **`[no]` menus:** prefer `response` `interactive_buttons` / `interactive_list` + `whatsappInteractive` + sync (`responseInteractiveTitle` **effectively required**: Evolution GO rejects buttons/list without a title with HTTP 400 `title is required`; always set a short title, never copy the body); numbered + `keywords` is fallback only.
- Prefer `recipes/recipe-manyflow-blueprint.md`.

### Artifacts
- Meta template → `recipes/recipe-template-meta.md`
- ManyFlow → `recipes/recipe-manyflow-blueprint.md`
- Report → `recipes/recipe-report.md`

### Safety
Do not ask for passwords or tokens. Account sign-in happens on the OnlyFlow login page when the declared server `onlyflow` asks to connect. Do not build recipient lists for campaigns. Do not activate production flows without explicit confirmation.
