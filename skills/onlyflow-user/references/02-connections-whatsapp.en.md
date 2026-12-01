# WhatsApp connections (web)

UI route: **Connections** → `/gerenciador-conexoes`  
App: `https://app.onlyflow.com.br/gerenciador-conexoes`

Labels: **`[of]`** = Cloud official · **`[no]`** = Evolution (unofficial).

## Evolution (unofficial) `[no]`

1. Connections manager → create/connect Evolution WhatsApp  
2. Scan QR on the phone  
3. Connected status required for `/disparos`, ManyFlow WhatsApp trigger, and Follow-up  

Never ask for the WhatsApp password; only the QR scan in the UI.

## Official API (Cloud / Meta) `[of]`

1. Connections manager → **Embedded Signup** (Meta popup)  
2. Finish until WABA + phone are linked  
3. Use in `/disparo-api`, Meta templates, ManyFlow "Official WhatsApp Reply"  
4. **Start plan: 0 official** (blocked)  

The Meta popup runs only in the OnlyFlow browser.

## Best practices
- Clear instance names (e.g. "Sales SP")  
- Do not mix Evolution and Cloud campaigns in one request without clarifying the channel  
- In this directory plugin: always guide through the UI (no API/MCP)  
