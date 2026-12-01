# Recipe: ManyFlow blueprint

When the user asks to **create** a flow, output a blueprint matching the **real** Condition node (no Yes/No else). Ask: channel (Evolution `[no]` vs Official `[of]`), plan, goal.

**Menu selection (hard rule):**
- If instance is **`[of]`**: do **not** ask “buttons or numbered menu”. Always interactive: **buttons (max 3)** or **list (max 10)**. Heuristic: ≤3 → buttons; 4–10 → list; >10 → ask how to split.
- If instance is **`[no]`**: numbered text menu + exact `keywords` is OK.

If MCP is available, call `describe_manyflow_nodes` (catalog or specific `nodeType`) before inventing node `data` / handles. For Condition-only compat: `describe_condition_nodes`.

**Apply in app:** `https://app.onlyflow.com.br/manyflow`  
If operating the UI: deactivate first (or leave inactive), save often, use Organizar fluxo, never type passwords.

## Condition modes cheat-sheet

| Need | `matchMode` / node |
|------|-------------------|
| Exact text / numbered menu (**`[no]` only**) | `condition` → `keywords` |
| Any next reply | `condition` → `anyMessage` (`output-any`) |
| IG postback buttons | `condition` → `instagramPostback` + sync |
| Official WA buttons / list / dispatch QR (**`[of]`**) | `condition` → `whatsappInteractive` + sync |
| IG follower check | `condition` → `instagramFollower` |
| Gate by CRM label | `condition` → `hasCrmLabel` + `labelIds` |
| Typebot/Webhook/FormFlow field | **`webhookCondition`** |

Full node docs: `references/05-nodes/*.md`.

## A) Official `[of]` — default for any menu (buttons ≤3 or list ≤10)

```markdown
### ManyFlow — {name} (oficial — botões ou lista)

**Prerequisites:** Advance+; official instance [of]; visible name confirmed.

**Safety:** Keep workflow **inactive** until user approves.

#### Menu choice
- {n} options, n≤3 → officialResponse interactive_* + officialButtons (max 3)
- {n} options, 4≤n≤10 → officialResponse interactive_list + rows (max 10)
- Never “digite 1/2/3” on [of]

#### Nodes
1. [whatsappTrigger] instance = {UI name} [of]
2. [officialResponse] interactive buttons OR interactive_list
3. [condition] matchMode = whatsappInteractive → **Sincronizar botões interativos**
4. Actions per branch
5. [end]
```

## B) Numbered text menu (Evolution `[no]` only)

```markdown
### ManyFlow — {name} (menu 1/2/3 — só [no])

**Note:** Keywords EXACT. Do **not** use for official Cloud.

#### Nodes
1. [whatsappTrigger] [no]
2. [response] menu 1/2/3
3. [condition] keywords "1","2","3"
4. [response] per output → [end]
```

## C) Webhook / Typebot / FormFlow → webhookCondition

## D) Generic skeleton — never numbered menus on WhatsApp [of]

## Rules
- Start plan: ManyFlow with edges unavailable.
- Official `[of]` menus: path A only (never path B).
- If user gives instance ID: ask for visible name `[of]`/`[no]`.
