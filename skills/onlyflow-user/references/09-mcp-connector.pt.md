# Conector MCP (fora deste plugin do diretório)

Este plugin do diretório Claude é **apenas skill** (orientação de UI). **Não inclui** conector MCP.

Se no futuro precisares de API (listar instâncias, criar workflows via API, etc.), isso é configuração **separada** em Conta → Conectores (`https://onlyflow.com.br/conta/connectors`), fora do pacote do diretório. Neste plugin, **preferir sempre a UI** do app.

## O que este plugin faz

| Necessidade | Usar |
|-------------|------|
| Explicar UI, passos Menu → rota → aba, regras ManyFlow | **Skill** `onlyflow-user` |
| Criar template / fluxo / relatório | **Artefacto** (recipes) para o user aplicar no browser |
| Conectar WhatsApp / Instagram | **Só UI** em `/gerenciador-conexoes` |
| Disparos e envios | **Só UI** no app OnlyFlow (este plugin não envia mensagens) |

## Segurança

- Não pedir passwords do WhatsApp/Instagram nem tokens.
- Não iniciar campanhas reais sem confirmação explícita do user na UI.
- Não inventar rotas ou botões que não existam no app.
