# Templates Meta e Disparo Oficial

Rota: **Disparos Oficial** → `/disparo-api`  
Instâncias oficiais: `/gerenciador-conexoes`

## O que é
Envio pela WhatsApp Cloud API com **templates aprovados** pela Meta. Variáveis `{{1}}`, `{{2}}`, etc.

## Criar / gerir templates
- Na instância oficial ou em Disparo API
- Componentes: HEADER, BODY, FOOTER, BUTTONS (quick reply ou CTA URL/telefone)
- Aguardar aprovação Meta (horas/dias)
- Só disparar templates **APPROVED**

## Disparo API
1. Menu Disparos Oficial → `/disparo-api`
2. Escolher template aprovado + instância oficial
3. Mapear variáveis `{{1}}`… às colunas da lista
4. Importar contactos (CSV/colar), validar, iniciar ou agendar na UI
5. Acompanhar entrega/relatórios na própria área

Para a IA organizar lista + variáveis + passos de iniciar/agendar: ver `recipes/recipe-official-dispatch.md`.

## Diferença
- `/disparos` = Evolution, templates internos OnlyFlow (`$firstName`, etc.)
- `/disparo-api` = Meta Cloud, templates oficiais
- `/documentacao` = REST para sistemas externos (só se pedirem código)
