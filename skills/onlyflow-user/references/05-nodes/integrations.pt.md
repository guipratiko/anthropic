# ManyFlow — Integrações (`references/05-nodes/integrations`)

Tipos: `cnpjLookup` | `spreadsheet` | `webhookSend` | `openai` | `aiAgent`

MCP: `describe_manyflow_nodes({ nodeType })`.

## cnpjLookup — Consulta CNPJ
- `selectedFields`: subset das chaves disponíveis (defaults / todos / nenhum).
- Escreve variáveis `$cnpj_*` (ex. razão/`tradeName` → `$cnpj_tradeName`) para usar em respostas seguintes.
- **Não** existe `$nome` genérico — use `$firstName` / `$fullName` ou campos CNPJ.

## spreadsheet — Registro (Planilha Google)
- Rótulo UI: **Registro**. Liga planilha/aba e mapeamento de colunas.
- A paleta evita múltiplos nós spreadsheet no mesmo editor (`hasSpreadsheetNode`).

## webhookSend — Enviar Webhook
- `webhookUrl`, `httpMethod`: `POST` | `PUT` | `PATCH`.
- `webhookSecret` opcional; `selectedFields` do contexto; `fieldAliases`; `customFields` `[{ key, value }]`.
- Precisa caminho ligado a um gatilho para listar parâmetros.

## openai — OpenAI
- `apiKey` (só na UI — **nunca** pedir/colar no chat MCP), `model`, `prompt`, `responseDelay`.
- Prompt pontual no fluxo; não substitui o Agente IA da conta.

## aiAgent — Agente IA
- **Enterprise** na paleta (`isEnterprise`).
- `aiAgentId` (lista da conta; pode estar inativo / só-funil), `handoffText` para humano.
- Ver também `references/08-ai-agent-vs-onlyai.*`.
