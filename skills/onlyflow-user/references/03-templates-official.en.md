# Meta templates and Official Dispatch

Route: **Official Broadcasts** → `/disparo-api`  
Official instances: `/gerenciador-conexoes`

## What it is
Sending via WhatsApp Cloud API with Meta-**approved** templates. Variables `{{1}}`, `{{2}}`, etc.

## Create / manage templates
- On the official instance or Official Dispatch
- Components: HEADER, BODY, FOOTER, BUTTONS (quick reply or CTA URL/phone)
- Wait for Meta approval (hours/days)
- Only send **APPROVED** templates

## Official Dispatch
1. Menu Official Broadcasts → `/disparo-api`
2. Pick approved template + official instance
3. Map `{{1}}`… variables to list columns
4. Import contacts (CSV/paste), validate, start or schedule in the UI
5. Track delivery/reports in that area

For AI-assisted list + variables + start/schedule steps: see `recipes/recipe-official-dispatch.md`.

## Difference
- `/disparos` = Evolution, internal OnlyFlow templates (`$firstName`, etc.)
- `/disparo-api` = Meta Cloud, official templates
- `/documentacao` = REST for external systems (only if they ask for code)
