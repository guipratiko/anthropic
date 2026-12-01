# Recipe: Meta WhatsApp template

When the user asks to **create** an official template, output in this structure (PT or EN matching the user). Ask for: business niche, language (`pt_BR` default), category if unclear, and plan (Official API needs Advance+).

This recipe drafts template **copy** for the user to paste in the UI. It does **not** send messages or build recipient lists.

## Output format

```markdown
### Template Meta — {nome_sugerido}

**Apply in OnlyFlow:** Menu Disparos Oficial → `/disparo-api` → Create template → wait for Meta APPROVED.

| Field | Value |
|-------|--------|
| name | snake_case_name |
| language | pt_BR |
| category | MARKETING \| UTILITY \| AUTHENTICATION |
| header | none \| TEXT: "..." \| IMAGE (user uploads) |
| body | full text with {{1}} {{2}} ... |
| footer | optional short text |
| buttons | QUICK_REPLY / URL / PHONE (max titles 20 chars) |

**Body example:**
...

**Variable mapping (suggested):**
- {{1}} = ...
- {{2}} = ...

**Meta rejection tips:** no prohibited claims; clear opt-out for marketing; variables must make sense in context.

**UI steps:**
1. Connections → official instance connected (Embedded Signup)
2. `/disparo-api` → create template
3. Paste fields above → submit for approval
4. When APPROVED → the user creates any campaign themselves in the UI
```

## If Official is unavailable
If the plan has no Official WhatsApp (e.g. Start), say so and do **not** offer unofficial/paired-device alternatives in this directory plugin.
