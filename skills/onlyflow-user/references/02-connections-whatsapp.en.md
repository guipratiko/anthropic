# WhatsApp connections (web + MCP)

UI route: **Connections** → `/gerenciador-conexoes`  
App: `https://app.onlyflow.com.br/gerenciador-conexoes`

Labels: **`[of]`** = Cloud official · **`[no]`** = Evolution (unofficial).

## Evolution (unofficial) `[no]`

### UI
1. Connections manager → create/connect Evolution WhatsApp  
2. Scan QR on the phone  
3. Connected status required for `/disparos`, ManyFlow WhatsApp trigger, and Follow-up  

### MCP (Claude connector, `instances:write`)
1. `create_evolution_instance({ name })` — creates and returns QR image  
2. If QR expires: `refresh_evolution_qrcode({ instanceId })`  
3. `get_instance` / `list_instances` until `status: connected`  
4. Guide: `get_connection_guide({ channel: "evolution" })`  

Never ask for the WhatsApp password; only the QR scan.

## Official API (Cloud / Meta) `[of]`

### UI
1. Connections manager → **Embedded Signup** (Meta popup)  
2. Finish until WABA + phone are linked  
3. Use in `/disparo-api`, Meta templates, ManyFlow "Official WhatsApp Reply"  
4. **Start plan: 0 official** (blocked)  

### MCP
- The Meta popup **cannot** run inside Claude. User completes Embedded Signup in the OnlyFlow browser.  
- Then (with `waba_id` / `phone_number_id` / optional `code`):  
  `create_official_instance({ name, waba_id, phone_number_id, code?, is_coex? })`  
- Guide: `get_connection_guide({ channel: "official" })`  

## Best practices
- Clear instance names (e.g. "Sales SP")  
- Do not mix Evolution and Cloud campaigns in one request without clarifying the channel  
