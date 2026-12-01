# Recipe: report / metrics plan

When the user asks for a **report**, dashboard, or KPIs, do not invent charts that do not exist. Map to real OnlyFlow screens.

## Output format

```markdown
### Relatório — {título}

**Business question:** ...
**Plan assumed:** ...

| KPI | How to read it in OnlyFlow | Cadence |
|-----|----------------------------|---------|
| ... | `/inicio` / `/disparos` / `/disparo-api` / `/crm-flow` / `/formflow` / ManyFlow CSV | daily/weekly |

**Suggested table (export manually or CSV where available):**
| Date | Metric | Value | Notes |
|------|--------|-------|-------|

**UI steps:**
1. Open {route}
2. Filter / select campaign or form
3. Export or screenshot as needed

**Interpretation tips:** ...
**Next actions if KPI is bad:** ...
```

## Mapping hints
- Broadcast performance → `/disparos` or `/disparo-api`
- Pipeline → `/crm-flow`
- Form conversion → `/formflow`
- Automation volume → ManyFlow contact list / CSV
- Overall pulse → `/inicio`
