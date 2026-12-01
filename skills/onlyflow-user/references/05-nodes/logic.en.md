# ManyFlow — Logic / CRM (`references/05-nodes/logic`)

Types: `condition` | `webhookCondition` | `delay` | `moveContact` | `addLabel` | `splitLead` | `end`

MCP: `describe_manyflow_nodes({ nodeType })`. Full Condition detail also in parent `05-manyflow` + `describe_condition_nodes` (compat).

## condition
- **No generic Yes/No** (except follower / CRM label). Modes: `keywords` (EXACT) | `anyMessage` (`output-any`) | `instagramPostback` | `whatsappInteractive` | `instagramFollower` (`output-follower` / `output-not-follower`) | `hasCrmLabel` (`output-has-label` / `output-missing-label`; `labelIds` UUID via `list_labels`).
- Max 10 list conditions. Sync buttons from UI.
- **Menus:** on WhatsApp **`[of]`**, always `whatsappInteractive` (buttons ≤3 or list ≤10). **Never** “type 1/2/3” on official. Numbered + `keywords` only on **`[no]`**.

## webhookCondition
- One `sourceField`; up to 10 rules: `eq` | `contains` | `neq` | `empty` | `gt` | `regex`.
- First match wins; else flow stops.
- Needs Typebot/Webhook/FormFlow upstream.

## delay
- `delay` + `delayUnit`: `seconds` | `minutes` | `hours`.

## moveContact
- `moveContactAction`: `moveColumn` | `transferDepartment`.
- `columnId` / `columnName`; `departmentId` / `departmentName`.

## addLabel
- **`labelIds` required** (real IDs — MCP `list_labels`). `labelNames` is UI mirror only; runtime applies IDs.

## splitLead
- `splitLeadMode`: `column` | `department`.
- Up to 10 `splitLeadRules`; `sourceHandle` = rule `outputId`.

## end
- Terminal node; empty `data`. MCP appends `end` to leaf branches on create/update.
