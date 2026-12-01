# Instâncias WhatsApp (web)

Rota UI: **Instâncias** → `/gerenciador-conexoes`  
App: `https://app.onlyflow.com.br/gerenciador-conexoes`

Rótulos: **`[of]`** = oficial Cloud · **`[no]`** = Evolution (não oficial).

## Evolution (não oficial) `[no]`

1. Gerenciador de Conexões → criar/conectar WhatsApp Evolution  
2. Escaneiar QR no telemóvel (WhatsApp → Aparelhos ligados)  
3. Estado **conectado** necessário para `/disparos`, ManyFlow (gatilho WhatsApp) e Follow-up  

Não pedir a password do WhatsApp; só o scan do QR na UI.

## API Oficial (Cloud / Meta) `[of]`

1. Gerenciador de Conexões → **Embedded Signup** (popup Meta/Facebook)  
2. Concluir até obter WABA + número  
3. Usar em `/disparo-api`, templates Meta, nó ManyFlow "Resposta WhatsApp Oficial"  
4. Plano **Start: 0 oficiais** (bloqueado)  

O popup Meta corre só no browser OnlyFlow.

## Boas práticas
- Nomear instâncias de forma clara (ex.: "Vendas SP")  
- Não misturar campanhas Evolution e Cloud no mesmo pedido sem esclarecer o canal  
- Neste plugin do diretório: orientar sempre pela UI (sem API/MCP)  
