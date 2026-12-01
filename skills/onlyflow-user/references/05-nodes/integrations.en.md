# ManyFlow — Integrations (`references/05-nodes/integrations`)

Types: `cnpjLookup` | `spreadsheet` | `webhookSend` | `openai` | `aiAgent`

## cnpjLookup
- `selectedFields` → writes `$cnpj_*` (e.g. `$cnpj_tradeName`). Use `$firstName`/`$fullName` for contact name — not `$nome`.

## spreadsheet (UI: Registry)
- Google Sheet mapping; palette blocks a second spreadsheet node.

## webhookSend
- URL + POST|PUT|PATCH + selected context fields, aliases, custom fields.

## openai
- apiKey (UI only — never in chat), model, prompt, delay. Not the account AI Agent.

## aiAgent
- Enterprise palette only. `aiAgentId` + `handoffText`. See `08-ai-agent-vs-onlyai`.
