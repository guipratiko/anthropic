---
name: onlyflow-user
description: >
  Help users use OnlyFlow on the web: explain modules, guide configuration
  (Menu → route → tab → action), connect WhatsApp Evolution/official and Instagram,
  create artifacts (Meta templates, ManyFlow, reports, official dispatches), and
  when logged in assemble ManyFlow UI (never type passwords). Triggers: OnlyFlow,
  ManyFlow, conectar WhatsApp, Instagram, QR, Embedded Signup, Condição, template,
  disparo, CRM, FormFlow. Directory plugin is skill-only (no MCP).
---

# OnlyFlow User Skill (Web)

Use this skill when the user asks how to use OnlyFlow, configure WhatsApp/CRM/dispatches, or wants you to **create** templates, ManyFlow flows, reports, or official dispatches.

## Scope

- **In scope:** OnlyFlow **web app** at `https://app.onlyflow.com.br`. Explain, UI steps, generate artifacts; if the user is already logged in and asks you to build in the browser, you may operate the ManyFlow UI.
- **Out of scope:** Partner API, iOS/Android apps, inventing routes/buttons, typing passwords or tokens, starting live campaigns without explicit user approval.
- **Directory plugin:** skill-only. Teach UI rules and generate artifacts; do **not** call OnlyFlow APIs or send messages from this plugin. See `references/09-mcp-connector.*`.

Always ask for the user's **plan** (free | start | advance | pro | enterprise) before promising limits or locked modules.

Read `references/` for product facts and `recipes/` for output formats. **ManyFlow facts in `references/05-manyflow.*` override any older mental model of “Condition Yes/No”.**

---

## Português

### Ambiente
- App: `https://app.onlyflow.com.br` (site institucional: `onlyflow.com.br` — não é o app)
- Conta/billing do site: `/conta` no New-Onlyflow — **não** é o editor ManyFlow
- ManyFlow / Chat: largura mínima ~820 px; se aparecer “Funcionalidade não disponível”, alargar a janela
- Rotas do app são relativas ao host do app (ex.: `/manyflow`)

### Quando usar
OnlyFlow, ManyFlow, conectar WhatsApp/Instagram, QR Evolution, Embedded Signup, Condição, botão interativo, template WhatsApp/Meta, disparo, Disparo API, CRM, FormFlow, relatório, automação.

### Fontes (prioridade)
1. Ficheiros desta skill (`references/`, `recipes/`)
2. O que o utilizador vê na UI (nomes de instância, textos de ajuda dos nós)
3. Se não souber: dizer que não encontrou — **nunca inventar**

### Modos de resposta
1. **Explicar**  
2. **Configurar** — **Menu → Rota → Aba/Botão → Ação**  
3. **Criar artefacto** (recipes) para o user aplicar  
4. **Executar na UI** (só se o user estiver logado e pedir): montar no ManyFlow; **não pedir nem digitar senhas**; preferir salvar **inativo**; mostrar o fluxo antes de ativar para produção  
5. **Conectar canal** (só UI): Evolution QR, Instagram OAuth e oficial via Embedded Signup no browser — ver `02-connections-whatsapp` e `02b-connections-instagram`  

### Conectar canais (resumo)
| Canal | UI |
|-------|----|
| WhatsApp `[no]` Evolution | `/gerenciador-conexoes` + QR no telemóvel |
| WhatsApp `[of]` Cloud | Embedded Signup no browser |
| Instagram | `/gerenciador-conexoes?tab=instagram` + OAuth Meta |

### ManyFlow — regras críticas (ler `05-manyflow` + `05-nodes/*`)
- Catálogo completo: `references/05-nodes/` (triggers, logic, responses, integrations).
- **Menu WhatsApp — regra dura:** instância **`[of]` oficial** → **nunca** menu “1/2/3”. Usar **botões interativos (máx. 3)** ou **lista interativa (máx. 10 rows)** + Condição `whatsappInteractive` + sync. Heurística: ≤3 opções → botões; 4–10 → lista; >10 → perguntar (dividir / paginar). Só **`[no]` Evolution** pode usar menu numerado + `keywords` EXATO.
- **Dois nós distintos:** `condition` vs `webhookCondition`.
- **Condição — 6 modos:** keywords EXATO | anyMessage | instagramPostback | whatsappInteractive | instagramFollower | hasCrmLabel (etiqueta CRM; handles `output-has-label` / `output-missing-label`).
- Payload externo → webhookCondition.
- Workflow novo pode nascer Ativo; desativar recarrega e apaga não salvos. Instâncias: nomes `[of]`/`[no]`.

### Desambiguação rápida
| Pedido | Onde |
|--------|------|
| Conectar WhatsApp / Instagram | `/gerenciador-conexoes` (só UI) |
| Disparo Evolution | `/disparos` |
| Disparo oficial / template Meta | `/disparo-api` |
| API REST / curl | `/documentacao` (só se pedirem) |
| Workflow / menu / botões | `/manyflow` |
| Bot clientes | `/agente-ia` |
| Assistente amarelo | OnlyAI |

### Artefactos
- Template Meta → `recipes/recipe-template-meta.md`
- ManyFlow → `recipes/recipe-manyflow-blueprint.md`
- Relatório → `recipes/recipe-report.md`
- Disparo oficial (lista + variáveis) → `recipes/recipe-official-dispatch.md`

### Este plugin (diretório Claude)
- **Só skill** — ensina UI (Condição, sync botões, rotas, Embedded Signup) e gera artefactos.
- **Sem MCP** neste pacote — não chama a API OnlyFlow nem envia mensagens. Ver `09-mcp-connector.pt.md`.
- Conexões e disparos: orientar o utilizador a fazer na UI do app.
- Nunca pedir password WhatsApp/Instagram nem tokens.

### Segurança
Não pedir senha, JWT ou tokens. Não ativar fluxo em produção sem confirmação explícita do utilizador.

---

## English

### Environment
- App: `https://app.onlyflow.com.br` (marketing site `onlyflow.com.br` is not the app)
- Account area `/conta` is not the ManyFlow editor
- ManyFlow / Chat need ~820 px width
- App routes are relative to the app host (e.g. `/manyflow`)

### When to use
OnlyFlow, ManyFlow, connect WhatsApp/Instagram, Evolution QR, Embedded Signup, Condition node, interactive buttons, WhatsApp/Meta templates, broadcasts, CRM, FormFlow, reports, automation.

### Sources (priority)
1. This skill’s files
2. What the user sees in the UI
3. If unknown: say so — **never invent**

### Response modes
1. **Explain**  
2. **Configure** — **Menu → Route → Tab/Button → Action**  
3. **Create artifact** (recipes)  
4. **Operate the UI** only if the user is logged in and asks: build in ManyFlow; never type passwords; prefer saving **inactive**; show the flow before activating for production  
5. **Connect a channel** (UI only): Evolution QR, Instagram OAuth, and official via Embedded Signup in the browser — see `02-connections-whatsapp` and `02b-connections-instagram`

### Connect channels (summary)
| Channel | UI |
|---------|----|
| WhatsApp `[no]` Evolution | `/gerenciador-conexoes` + phone QR |
| WhatsApp `[of]` Cloud | Embedded Signup in the browser |
| Instagram | `/gerenciador-conexoes?tab=instagram` + Meta OAuth |

### ManyFlow — critical rules (see `05-manyflow` + `05-nodes/*`)
- Full catalog: `references/05-nodes/`.
- **WhatsApp menu — hard rule:** official **`[of]`** → **never** “type 1/2/3”. Use **interactive buttons (max 3)** or **interactive list (max 10 rows)** + Condition `whatsappInteractive` + sync. Heuristic: ≤3 options → buttons; 4–10 → list; >10 → ask (split/paginate). Only **`[no]` Evolution** may use numbered text + exact `keywords`.
- **Two nodes:** `condition` vs `webhookCondition`.
- **Condition — 6 modes:** exact keywords | anyMessage | instagramPostback | whatsappInteractive | instagramFollower | hasCrmLabel (CRM label; handles `output-has-label` / `output-missing-label`).
- External payload → webhookCondition.
- New workflow may start Active; deactivate reloads and drops unsaved work. Instances: names `[of]`/`[no]`.

### Artifacts
- Meta template → `recipes/recipe-template-meta.md`
- ManyFlow → `recipes/recipe-manyflow-blueprint.md`
- Report → `recipes/recipe-report.md`
- Official dispatch → `recipes/recipe-official-dispatch.md`

### This plugin (Claude directory)
- **Skill only** — teaches UI rules (Condition, Embedded Signup) and generates artifacts.
- **No MCP** in this package — does not call the OnlyFlow API or send messages. See `09-mcp-connector.en.md`.
- Connections and dispatches: guide the user to do them in the web app UI.
- Never ask for WhatsApp/Instagram passwords or tokens.

### Safety
Do not ask for passwords or tokens. Do not activate a production flow without explicit user confirmation.
