# OnlyFlow — overview (web)

OnlyFlow is a business automation platform: Official WhatsApp Cloud (Meta API), Instagram, CRM, ManyFlow, FormFlow and more.

**Scope of this directory plugin:** guide the UI for Official WhatsApp, ManyFlow menus (official and Evolution clickable), Instagram (Meta OAuth), Meta templates and CRM. The plugin declares the server `onlyflow`, and account sign-in happens when that server asks to connect. Sending a message or starting a campaign requires explicit user confirmation. Campaigns built from recipient lists stay in the web app UI.

## Where to open
- App: the OnlyFlow web application
- Marketing / account site: the public OnlyFlow website — **not** the app
- ManyFlow and Chat need ~820 px width

## Useful modules (side menu)

| Menu | Route | Notes |
|------|-------|--------|
| Home | `/inicio` | Dashboard |
| Connections | `/gerenciador-conexoes` | Official WhatsApp, Instagram (Meta OAuth) |
| Official Broadcasts | `/disparo-api` | Meta templates / Cloud API (user operates in the UI) |
| Chat | `/chat` | Conversations |
| CRM | `/crm-flow` | Deals and pipeline |
| ManyFlow | `/manyflow` | Visual workflows |
| FormFlow | `/formflow` | Forms |
| Settings | `/configuracoes` | Profile, team, billing |

OnlyAI = floating help button. Do not confuse with AI Agent.

## Channels covered here
- WhatsApp Cloud / Official API (Embedded Signup, Meta templates)
- Instagram Business (Meta OAuth)
