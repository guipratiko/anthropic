# Recipe: ManyFlow blueprint

When the user asks to **create** a flow, output a blueprint. Ask: channel (`[of]` vs `[no]`), plan, goal, number of menu options.

**Menu selection:**
- **`[of]`**: never “type 1/2/3”. Always interactive buttons (max 3) or list (max 10). Heuristic: ≤3 → buttons; 4–10 → list; >10 → ask how to split.
- **`[no]`**: prefer clickable `interactive_buttons` / `interactive_list` + `whatsappInteractive`. Numbered + `keywords` is fallback only.

**Apply in app:** OnlyFlow web app, ManyFlow editor (`/manyflow`)  
If operating the UI: prefer inactive until user approves, save often, never type passwords.

## Condition modes

| Need | Mode |
|------|------|
| WA buttons / list (`[of]` or `[no]` clickable) | `condition` → `whatsappInteractive` + sync |
| Numbered menu fallback (`[no]` only) | `condition` → `keywords` |
| Any next reply | `condition` → `anyMessage` |
| IG postback buttons | `condition` → `instagramPostback` + sync |
| IG follower check | `condition` → `instagramFollower` |
| Gate by CRM label | `condition` → `hasCrmLabel` |
| Typebot/Webhook/FormFlow field | `webhookCondition` |

Full node docs: `references/05-nodes/*.md`.

## A) Official `[of]` — interactive menu

Use this outline:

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
6. Do not add a branch for Back (isBackButton). If the contact must move when they do not reply, enable Wait for a reply and connect No reply to Move contact or Distribute lead.

## B) Evolution `[no]` — preferred clickable menu

Use this outline:

### ManyFlow — {name} (Evolution — botões ou lista)

**Prerequisites:** Evolution instance [no]; visible name confirmed.

**Safety:** Keep workflow **inactive** until user approves.

#### Menu choice
- {n} options, n≤3 → response interactive_buttons (max 3)
- {n} options, 4≤n≤10 → response interactive_list (max 10)
- Always set responseInteractiveTitle (short, not a copy of the body): Evolution GO rejects buttons/list without a title (HTTP 400 `title is required`)

#### Nodes
1. [whatsappTrigger] instance = {UI name} [no]
2. [response] interactive_buttons OR interactive_list
3. [condition] matchMode = whatsappInteractive → sync interactive buttons
4. Actions per branch
5. [end]
6. Do not add a branch for Back (isBackButton). If the contact must move when they do not reply, enable Wait for a reply and connect No reply to Move contact or Distribute lead.

## C) Webhook / FormFlow

Use `webhookCondition` for external payloads / FormFlow fields.

## Rules
- Start plan: ManyFlow with edges may be unavailable — confirm plan.
- Official `[of]` menus: path A only.
- Evolution `[no]` menus: path B preferred.
