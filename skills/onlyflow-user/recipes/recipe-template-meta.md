# Recipe: Meta WhatsApp template

When the user asks to **create** an official template, output in this structure (PT or EN matching the user). Ask for: business niche, language (`pt_BR` default), category if unclear, and plan (Official API needs Advance+).

## Output format

```markdown
### Template Meta — {nome_sugerido}

**Apply in OnlyFlow:** Menu Disparos Oficial → `/disparo-api` (or official instance templates) → Create template → wait for Meta APPROVED → use in campaign.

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
1. Connections → official instance connected
2. `/disparo-api` or instance templates → create
3. Paste fields above → submit for approval
4. When APPROVED → create official dispatch
```

## Also offer
If the user only has Evolution (Start), provide an **Evolution template** for `/disparos` using `$firstName` instead of `{{1}}`, and explain Official is blocked on Start.
