# Recipe: report / metrics plan

When the user asks for a **report**, dashboard, or KPIs, do not invent charts that do not exist. Map to real OnlyFlow screens.

## Output format

```markdown
### Relatório — {título}

**Business question:** ...
**Plan assumed:** ...

| KPI | How to read it in OnlyFlow | Cadence |
|-----|----------------------------|---------|
| ... | `/inicio` / `/disparo-api` / `/crm-flow` / `/formflow` | daily/weekly |

**UI steps:**
1. Open {route}
2. Filter as needed
3. Export or screenshot if available

**Interpretation tips:** ...
**Next actions if KPI is bad:** ...
```

## Mapping hints
- Official delivery / templates UI → `/disparo-api`
- Pipeline → `/crm-flow`
- Form conversion → `/formflow`
- Overall pulse → `/inicio`
