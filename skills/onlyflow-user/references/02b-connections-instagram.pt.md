# Instagram (web + MCP)

Rota UI: `/gerenciador-conexoes?tab=instagram`  
App: `https://app.onlyflow.com.br/gerenciador-conexoes?tab=instagram`

## UI
1. Gerenciador de Conexões → aba Instagram  
2. Criar conexão → autorizar na Meta (OAuth Instagram)  
3. Estado conectado necessário para módulos Instagram (publicação/DM conforme plano)  

## MCP (scopes `instagram:write` / `instagram:read`)
1. `create_instagram_instance()` — cria registo vazio  
2. `get_instagram_oauth_url({ instanceId })` → devolve `authUrl`  
3. Pedir ao utilizador para **abrir authUrl no browser** e autorizar (nunca pedir password)  
4. `list_instagram_instances` para confirmar  
5. Guia: `get_connection_guide({ channel: "instagram" })`  

## Notas
- OAuth Instagram é sempre no browser Meta; o MCP só inicia e devolve o link.  
- Plano/limites: confirmar plano do user antes de prometer várias contas.  
