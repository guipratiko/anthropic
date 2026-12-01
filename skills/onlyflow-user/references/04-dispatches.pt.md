# Disparos Evolution (não oficial)

Rota: **Disparos** → `/disparos`  
Pré-requisito: instância Evolution **conectada** em `/gerenciador-conexoes`.

## Etapa 1 — Template (aba Templates)
1. `/disparos` → aba **Templates**
2. **Criar Template**
3. Nome, tipo (texto, imagem, vídeo, áudio, ficheiro, localização, contacto, sequência)
4. Variáveis: `$firstName`, `$lastName`, `$fullName`, `$formattedPhone`, `$originalPhone`
5. **Salvar Template**

## Etapa 2 — Disparo (aba Disparos)
1. Aba **Disparos** → **Criar Disparo**
2. Básico: nome, instância Evolution, template
3. Contatos: lista `nome;número`, CSV ou colunas do Kanban Chat → validar
4. Configurações: velocidade (Normal ~30s recomendado), espelhar no CRM, etc.
5. Revisar e iniciar

## Limites Start
Máx. 1.000 contatos/mês (renova na data da assinatura).

## Nunca
Responder "disparo não oficial" com `/documentacao` REST, a menos que peçam código/integração externa.
