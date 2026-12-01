# Instâncias WhatsApp (web + MCP)

Rota UI: **Instâncias** → `/gerenciador-conexoes`  
App: `https://app.onlyflow.com.br/gerenciador-conexoes`

Na UI e no MCP, rótulos: **`[of]`** = oficial Cloud · **`[no]`** = Evolution (não oficial).

## Evolution (não oficial) `[no]`

### UI
1. Gerenciador de Conexões → criar/conectar WhatsApp Evolution  
2. Escaneiar QR no telemóvel (WhatsApp → Aparelhos ligados)  
3. Estado **conectado** necessário para `/disparos`, ManyFlow (gatilho WhatsApp) e Follow-up  

### MCP (conector Claude, scope `instances:write`)
1. `create_evolution_instance({ name })` — cria e devolve QR (imagem)  
2. Se o QR expirar: `refresh_evolution_qrcode({ instanceId })`  
3. `get_instance` / `list_instances` até `status: connected`  
4. Guia: `get_connection_guide({ channel: "evolution" })`  

Não pedir a password do WhatsApp; só o scan do QR.

## API Oficial (Cloud / Meta) `[of]`

### UI
1. Gerenciador de Conexões → **Embedded Signup** (popup Meta/Facebook)  
2. Concluir até obter WABA + número  
3. Usar em `/disparo-api`, templates Meta, nó ManyFlow "Resposta WhatsApp Oficial"  
4. Plano **Start: 0 oficiais** (bloqueado)  

### MCP
- O **popup Meta não corre dentro do Claude**. O utilizador completa o Embedded Signup no browser OnlyFlow.  
- Depois (se tiver `waba_id` / `phone_number_id` / `code`):  
  `create_official_instance({ name, waba_id, phone_number_id, code?, is_coex? })`  
- Guia: `get_connection_guide({ channel: "official" })`  

## Boas práticas
- Nomear instâncias de forma clara (ex.: "Vendas SP")  
- Não misturar campanhas Evolution e Cloud no mesmo pedido sem esclarecer o canal  
- Com MCP: preferir criar Evolution via tools; oficial preferir UI Embedded Signup + tool só para finalizar  
