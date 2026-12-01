# ManyFlow — workflows (real UI)

Route: `https://app.onlyflow.com.br/manyflow`  
Edge-workflow limits: Start=0, Advance=2, Pro=4, Enterprise=unlimited. ~820 px editor.

## Node catalog

| Group | File |
|-------|------|
| Triggers (6) | [`05-nodes/triggers.en.md`](05-nodes/triggers.en.md) |
| Logic / CRM (7) | [`05-nodes/logic.en.md`](05-nodes/logic.en.md) |
| Replies (4) | [`05-nodes/responses.en.md`](05-nodes/responses.en.md) |
| Integrations (5) | [`05-nodes/integrations.en.md`](05-nodes/integrations.en.md) |

**MCP:** `describe_manyflow_nodes` (no args = index; `nodeType` = full schema). Compat: `describe_condition_nodes`.

## Safety
New flows may start Active — deactivate before production instances. Deactivate reloads and drops unsaved work. Prefer inactive until approval.

## Condition + menus (critical)
No generic Yes/No (except follower / hasCrmLabel). Modes: keywords (EXACT) | anyMessage | instagramPostback | whatsappInteractive | instagramFollower | hasCrmLabel.

**WhatsApp menu hard rule:**
- **`[of]` official** → interactive **buttons (max 3)** or interactive **list (max 10 rows)** + Condition `whatsappInteractive` + sync. **Never** “type 1/2/3”.
- Heuristic: 1–3 → buttons; 4–10 → list; >10 → ask user.
- **`[no]` Evolution** only → numbered text + exact `keywords`.

External payloads → `webhookCondition`. Details in `05-nodes/logic.en.md` and `05-nodes/responses.en.md`.

## Variables
`$firstName`, `$lastName`, `$fullName`, phones, `$cnpj_*`, mapped webhook fields. Not `$nome`.

## Blueprint
`recipes/recipe-manyflow-blueprint.md` + MCP `describe_manyflow_nodes` before `create_workflow`.
