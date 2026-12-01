# Recipe: ManyFlow blueprint (Official WhatsApp)

When the user asks to **create** a flow, output a blueprint for **Official WhatsApp Cloud** (`[of]`). Ask for: plan, goal, number of menu options.

**Menu selection (hard rule for `[of]`):**
- Do **not** use “type 1/2/3” text menus.
- Always interactive: **buttons (max 3)** or **list (max 10)**.
- Heuristic: ≤3 → buttons; 4–10 → list; >10 → ask how to split.

**Apply in app:** `https://app.onlyflow.com.br/manyflow`  
If operating the UI: prefer inactive until user approves, save often, never type passwords.

## Condition modes (Official / Meta-friendly)

| Need | Mode |
|------|------|
| Official WA buttons / list | `condition` → `whatsappInteractive` + sync |
| Any next reply | `condition` → `anyMessage` |
| IG postback buttons | `condition` → `instagramPostback` + sync |
| IG follower check | `condition` → `instagramFollower` |
| Gate by CRM label | `condition` → `hasCrmLabel` |
| Typebot/Webhook/FormFlow field | `webhookCondition` |

Full node docs: `references/05-nodes/*.md`.

## Default blueprint — Official interactive menu

```markdown
### ManyFlow — {name} (oficial — botões ou lista)

**Prerequisites:** Advance+; official instance [of]; visible name confirmed.

**Safety:** Keep workflow **inactive** until user approves.

#### Menu choice
- {n} options, n≤3 → officialResponse interactive buttons (max 3)
- {n} options, 4≤n≤10 → officialResponse interactive_list (max 10 rows)
- Never “digite 1/2/3” on [of]

#### Nodes
1. [whatsappTrigger] instance = {UI name} [of]
2. [officialResponse] interactive buttons OR interactive_list
3. [condition] matchMode = whatsappInteractive → sync interactive buttons
4. Actions per branch
5. [end]
```

## Webhook / FormFlow

Use `webhookCondition` for external payloads / FormFlow fields.

## Rules
- Start plan: ManyFlow with edges may be unavailable — confirm plan.
- This directory plugin does not guide unofficial/paired-device WhatsApp menus.
- If the user only has unofficial WhatsApp, say Official Cloud is required for the flows documented here.
