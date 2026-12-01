# Recipe: Official dispatch (lista + variáveis)

When the user wants to **create / organize / schedule an official WhatsApp dispatch** (Disparo Oficial / Meta templates), use this recipe. Ask for: plan (needs Official API = Advance+), template name/status, contact list format, and variable columns.

The AI prepares everything for the user to apply in `/disparo-api`. The AI does **not** start the campaign in the account.

## Português — formato de saída

```markdown
### Disparo Oficial — {nome_campanha}

**Pré-requisitos**
- Plano com WhatsApp Oficial (Advance+)
- Instância oficial conectada em `/gerenciador-conexoes`
- Template Meta **APPROVED** (criar antes se necessário → recipe-template-meta)

**Aplicar na UI:** Menu **Disparos Oficial** → `/disparo-api` → criar/usar campanha com template aprovado.

#### 1) Template e variáveis
| Placeholder Meta | Significado | Coluna na lista / valor |
|------------------|-------------|-------------------------|
| {{1}} | ... | ... |
| {{2}} | ... | ... |

Se faltar template aprovado, gerar também o bloco do recipe-template-meta.

#### 2) Lista de contactos (pronta a colar / CSV)
Cabeçalho sugerido:
phone;nome;var1;var2

Exemplos (normalizar para E.164 BR, ex. 5562...):
5562999999999;Maria;valor1;valor2

**Regras de limpeza feitas pela IA**
- Remover duplicados por telefone
- Alertar números inválidos / sem DDI
- Mapear colunas do ficheiro do user → {{1}}, {{2}}, ...

#### 3) Organização do disparo
- Nome da campanha: ...
- Instância oficial: (user escolhe na UI)
- Template: {name} / idioma {pt_BR}
- Envio: **agora** | **agendar** (data/hora no fuso do user; se a UI não tiver agendar, indicar “criar agora” ou agendar manualmente)
- Ordem das variáveis alinhada ao template

#### 4) Passos UI
1. `/gerenciador-conexoes` → confirmar oficial conectada
2. Garantir template APPROVED (instância ou `/disparo-api`)
3. `/disparo-api` → nova campanha / disparo
4. Selecionar template → mapear {{n}} às colunas
5. Importar lista (CSV/colar) → validar
6. Revisar amostra de 2–3 linhas
7. Iniciar **ou** agendar conforme opções do ecrã
8. Acompanhar entrega no próprio `/disparo-api`

#### 5) Checklist anti-erro
- [ ] Template APPROVED (não PENDING)
- [ ] Nº de variáveis = colunas preenchidas
- [ ] Marketing: opt-in / tom adequado às políticas Meta
- [ ] Plano Start: **bloquear** e sugerir Evolution `/disparos` ou upgrade
```

## English — output format

Same structure: prerequisites → variable map → cleaned contact list → campaign organization → UI steps on `/disparo-api` → checklist. Never claim the AI launched the campaign; the user clicks Start/Schedule in the UI.

## When user pastes a raw list
1. Detect delimiter (`;`, `,`, tab)
2. Infer phone + name + extra columns
3. Propose mapping to `{{1}}`…
4. Return cleaned CSV + invalid rows aside
5. Tie to an APPROVED template (ask name or draft one)
