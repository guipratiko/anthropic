# ManyFlow — Lógica / CRM (`references/05-nodes/logic`)

Tipos: `condition` | `webhookCondition` | `delay` | `moveContact` | `addLabel` | `splitLead` | `end`

MCP: `describe_manyflow_nodes({ nodeType })`. Detalhe completo da Condição também em `05-manyflow` + tool `describe_condition_nodes` (compat).

## condition — Condição
- **Sem Sim/Não genérico** (exceto follower / etiqueta). Modos: `keywords` (EXATO) | `anyMessage` (`output-any`) | `instagramPostback` | `whatsappInteractive` | `instagramFollower` (`output-follower` / `output-not-follower`) | `hasCrmLabel` (`output-has-label` / `output-missing-label`; `labelIds` UUID via `list_labels`).
- Máx. 10 condições em modos com lista. Sync de botões na UI.
- **Menus:** em WhatsApp **`[of]`**, usar sempre `whatsappInteractive` (botões ≤3 ou lista ≤10). **Nunca** “digite 1/2/3” no oficial. Menu numerado + `keywords` só em **`[no]`**.

## webhookCondition — Condição Webhook
- Um `sourceField`; até 10 regras: `eq` | `contains` | `neq` | `empty` | `gt` | `regex`.
- Primeira que bater vence; senão o fluxo para.
- Exige gatilho Typebot/Webhook/FormFlow a montante.

## delay — Delay
- `delay` + `delayUnit`: `seconds` | `minutes` | `hours`.

## moveContact — Mover contato
- `moveContactAction`: `moveColumn` | `transferDepartment`.
- `columnId` / `columnName`; `departmentId` / `departmentName`.

## addLabel — Etiqueta
- **`labelIds` obrigatório** (IDs reais — MCP `list_labels`). `labelNames` é só espelho UI; o runtime aplica só IDs.

## splitLead — Split Lead
- `splitLeadMode`: `column` | `department`.
- Até 10 `splitLeadRules`; `sourceHandle` = `outputId` da regra.

## end — Fim de Fluxo
- Terminal; `data` vazio. No MCP, folhas sem saída recebem `end` automaticamente no create/update.
