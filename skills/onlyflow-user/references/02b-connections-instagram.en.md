# Instagram (web + MCP)

UI route: `/gerenciador-conexoes?tab=instagram`  
App: `https://app.onlyflow.com.br/gerenciador-conexoes?tab=instagram`

## UI
1. Connections manager → Instagram tab  
2. Create connection → authorize on Meta (Instagram OAuth)  
3. Connected status required for Instagram modules (per plan)  

## MCP (`instagram:write` / `instagram:read`)
1. `create_instagram_instance()` — creates empty record  
2. `get_instagram_oauth_url({ instanceId })` → returns `authUrl`  
3. Ask the user to **open authUrl in the browser** and authorize (never ask for password)  
4. `list_instagram_instances` to confirm  
5. Guide: `get_connection_guide({ channel: "instagram" })`  

## Notes
- Instagram OAuth always happens in Meta’s browser; MCP only starts it and returns the link.  
- Confirm the user’s plan before promising multiple accounts.  
